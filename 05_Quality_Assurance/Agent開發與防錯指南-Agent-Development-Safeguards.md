# Agent 開發與防錯指南 (Agent Development Safeguards)

本指南旨在為全專案的自主智能體 (Agent Swarm) 及開發者提供剛性防錯守則，避免在自主交易、風控攔截、跨頻道推播與模型調用中產生重複開發、邏輯漏洞或財務折損。

---

## 🏛️ 五大剛性防錯守則 (Five Core Safeguards)

```mermaid
flowchart TD
    subgraph S1 ["1. 單一真理風控閘門"]
        UNIFIED["UnifiedRiskGatewayService"]
        BUY["BUY: Fail-Closed"]
        SELL["SELL: Fail-Open"]
        UNIFIED --> BUY
        UNIFIED --> SELL
    end

    subgraph S2 ["2. 防禦性型別解包"]
        TUPLE["Tuple[bool, str] 解包"]
        NO_TRUTH["嚴禁 if func(): 直接判斷"]
        TUPLE --> NO_TRUTH
    end

    subgraph S3 ["3. 跨渠道通知標準化"]
        NL2BR["Email: nl2br 換行保護"]
        TG_HTML["Telegram: 安全 HTML 子集"]
        MIRROR["行動按鈕 <--> 0-LLM 快捷指令鏡像"]
    end

    subgraph S4 ["4. 推理成本收益門檻 (ROI Hurdle)"]
        SMALL["小額訂單 (<$250) -> 0-LLM 數理引擎"]
        MACRO["重大決策/大額開倉 -> 喚醒評議會 Swarm"]
        NET_ALPHA["保證年化淨超額 +10%"]
    end

    subgraph S5 ["5. 知識庫與代碼雙向同步"]
        WIKI_SYNC["Wiki + _Sidebar + Home 同步"]
        FLAT_LINKS["verify_wiki_links.py 0 斷鏈"]
        GATE_615["615+ 回歸測試全綠 + Bandit 0 漏洞"]
    end
```

---

### 1. 單一真理風控閘門原則 (Single Source of Truth for Risk)

#### 核心問題 (The Anti-Pattern)
過去系統中，`BatchCashDeploymentService`、`AutomatedTradingService` 與 `SentinelService` 各自建立守衛實例（如 `CalendarBlackoutGuardService`, `JumpDiffusionGuardService`, `SlippageGuardService` 等），造成：
1. **邏輯重複**：相同的事前檢查在多個服務中重複撰寫。
2. **維護脫節**：修改某個守衛規則時，容易遺漏其他業務服務。
3. **多重樣板代碼**：分散的 try/except 使得代碼臃腫且脆弱。

#### 剛性準則 (The Rule)
- **嚴禁分散呼叫**：所有事前交易風險審查一律強制注入並調用 `UnifiedRiskGatewayService.evaluate_trade_risk(ticker, action, amount_usd)`。
- **Fail-Safe 剛性語義**：
  - **BUY 買單 Fail-Closed**：風控任一環節報警、未捕捉例外或網絡超時，必須無條件判定為 `allowed=False` 阻斷買入開倉，捍衛本金安全。
  - **SELL 出場 Fail-Open**：風控子系統異常時不得阻斷平倉或賣出（`allowed=True`），確保止損、移動停利與停滯修剪能順利出場。

---

### 2. 防禦性型別解包與 Truthiness 零陷阱 (Tuple Truthiness & Strict Unpacking)

#### 核心問題 (The Anti-Pattern)
在 Python 中，非空元組轉布林值恆為 `True`：
```python
bool((False, "非開盤時間"))  # 結果為 True！
```
若守衛函式回傳 `Tuple[bool, str]`（例如 `SlippageGuardService.is_opening_auction_window()`），寫成 `if guard_func():` 將導致非開盤時段也被當成開盤極端價差而全盤阻斷所有交易。

#### 剛性準則 (The Rule)
- **嚴禁隱式布林判斷**：
  ```python
  # ❌ 嚴禁寫法 (Fatal Bug)：
  if slip_svc.is_opening_auction_window():
      return block_order()

  # ✅ 正確寫法：
  is_window, win_reason = slip_svc.is_opening_auction_window()
  if is_window:
      return block_order(f"Opening window active: {win_reason}")
  ```
- **測試覆蓋要求**：單元測試中必須強制編寫反向邊界測試（Assert 當回傳 `(False, ...)` 時絕不觸發阻斷）。

---

### 3. 跨渠道通知格式化與互動鏡像標準 (Cross-Channel Notification Standards)

#### 核心問題 (The Anti-Pattern)
1. Telegram 與 Email 的渲染引擎機制不同。Telegram 原生將 `\n` 當作換行，但 Markdown 轉 HTML 預設遵循 CommonMark 規範，單一換行會被瀏覽器折疊為一個空格，導致多行清單在 Email 裡黏成單一橫長行。
2. Telegram 支援 Inline Keyboard 按鈕，而 Email 不支援，若 Email 中未提供對應文字指令，用戶無法在郵件中得知如何採取行動。

#### 剛性準則 (The Rule)
- **換行擴充強制啟用**：`EmailNotifier` 必須啟用 `extensions=['tables', 'fenced_code', 'nl2br']`。
- **標籤子集相容**：僅使用 Telegram 嚴格支援之標籤：`<b>`, `<i>`, `<code>`, `<a>`。
- **行動能力 100% 鏡像**：
  - Telegram：顯示 Inline Buttons（如 `[🔄 重設熔斷]`）。
  - Email：文末必須同步附上對等之 0-LLM 快捷指令（如 `💡 快捷指令：可發送 /guard reset 解除熔斷`）。

---

### 4. 財務約束與 0-LLM 推理成本門檻 (Inference ROI Hurdle)

#### 核心問題 (The Anti-Pattern)
對於幾十美元或幾百美元的小額例行調倉，頻繁喚醒多 Agent 評議會 (Council Swarm) 會產生數千至上萬 Tokens 消耗。高昂的模型推理費用會迅速侵蝕投資組合的超額報酬。

#### 剛性準則 (The Rule)
- **財務底線**：**扣除所有模型調用與訂閱成本後，年化報酬率超越大盤 10%**。
- **分流機制 (`InferenceHurdleGateService`)**：
  - **小額訂單 (<$250 USD)**：100% 走數理引擎（0-LLM Fast-Path，包含逆波動平價、分數凱利、因子權重），每筆成本 \$0.00。
  - **高額/重大事件**：僅在預期 Alpha 收益足以覆蓋推論成本，或遭遇黑天鵝事件時，才允許喚醒評議會專家。

---

### 5. 知識庫 (Wiki) 與代碼庫雙向同步紀律 (Wiki & Codebase Sync)

- **文檔即代碼**：任何架構重構或新服務落地，必須同步更新 `wiki/` 文檔。
- **扁平連結**：遵循 GitHub Wiki 扁平結構規範，所有檔案名稱對應錨點。
- **自動化門檻**：
  - 執行 `verify_wiki_links.py` 確保 0 斷鏈。
  - 核心回歸測試 615+ 全綠。
  - Bandit SAST 0 漏洞。
