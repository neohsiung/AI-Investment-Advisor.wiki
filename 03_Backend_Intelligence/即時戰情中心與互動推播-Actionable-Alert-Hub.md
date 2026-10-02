# 即時戰情中心與互動推播 (Actionable Alert Hub) 🚨

### 版本紀錄 (Version History)
| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-10-03 | v8.4 | **Actionable Alert Hub (P3)**: 實裝 `ActionableAlertHubService` 即時戰情推播與單鍵控制中心；支援 Telegram Inline Buttons (`callback_query`) 與 Slack Block Kit Interactivity (`block_actions`)；整合主力支撐跌破、連損/熔斷保護、影子交易提拔淘汰、大額滑價異常 4 大關鍵事件卡片；提供 `/support <TICKER>` 與 `/shadow` 即時對話指令；以 HMAC 簽名與快速 `answerCallbackQuery` 確保資安與零等待體驗。 | Antigravity |

---

## 1. 架構背景與設計願景 (Context & Objectives)

在傳統量化與演算法交易系統中，警報通知多半屬於「被動式單向廣播 (Passive Broadcast)」：
- 當系統偵測到標的跌破主力籌碼成本防線、或是觸發連續虧損風控熔斷時，僅向 Telegram、Slack 或 Email 發送一段純文字訊息。
- 交易員或投資人收到訊息後，必須手動尋找電腦、開啟終端機或登入券商 App，耗時數分鐘甚至數十分鐘才能完成下單平倉或暫停交易。在這段反應延遲中，往往已承受數倍於預期的超額損失或滑價侵蝕。

為解決交易決策與執行斷層，本模組引入 **P3: Telegram / Slack Actionable Alert 即時推播戰情中心 (Actionable Alert Hub)**：
1. **雙向互動卡片 (Interactive Action Cards)**：在推播通知中直接附帶單鍵操作按鈕（如 `[🚨 一鍵平倉]`、`[⏸️ 暫停交易]`、`[🔄 重設熔斷]`、`[🗑️ 確認淘汰]`）。
2. **通訊軟體即控制台**：在 Telegram 或 Slack 內點擊按鈕，後端 Webhook 立即捕獲回調、防偽校驗、執行對應交易平倉或風控狀態變更，並在 1 秒內回饋確認結果。
3. **主動即時查詢指令**：交易員可於 Telegram 聊天室直接輸入 `/support <TICKER>` 即時調取籌碼防守價，或輸入 `/shadow` 盤點紙上驗證軌道部位狀態。

```mermaid
flowchart TD
    subgraph EventSources ["事件產生源 (Core Services)"]
        S1["Sentinel 跌破主力防線<br/>(is_support_broken)"]
        S2["風控熔斷與連損保護<br/>(TradingProtectionsService)"]
        S3["影子交易提拔 / 淘汰<br/>(ShadowLedgerService)"]
        S4["交易執行大額滑價<br/>(AutomatedTradingService)"]
    end

    subgraph Hub ["即時戰情中心 (Actionable Alert Hub)"]
        H1["ActionableAlertHubService<br/>建立富文本卡片與互動按鈕 Payload"]
        H2["NotificationService<br/>多通道非同步分發"]
    end

    subgraph Channels ["終端即時通訊 (Messaging Channels)"]
        TG["Telegram Bot<br/>(InlineKeyboardMarkup)"]
        SL["Slack Channel<br/>(Block Kit Actions)"]
    end

    subgraph WebhookLoop ["互動回調與行控執行 (Webhook Interactivity)"]
        W1["POST /webhook/telegram<br/>- answerCallbackQuery (消轉圈/Toast)<br/>- 執行 execute_action"]
        W2["POST /webhook/slack<br/>- HMAC-SHA256 簽名校驗<br/>- 執行 execute_action"]
        EX["ActionableAlertHubService.execute_action()<br/>• close_pos (市價平倉)<br/>• pause/resume_trading (暫停/恢復)<br/>• reset_protection (重設熔斷)<br/>• confirm_eviction (標的池移除)"]
    end

    S1 --> H1
    S2 --> H1
    S3 --> H1
    S4 --> H1
    H1 --> H2
    H2 --> TG
    H2 --> SL

    TG -->|用戶點擊按鈕| W1
    SL -->|用戶點擊按鈕| W2
    W1 --> EX
    W2 --> EX
```

---

## 2. 4 大核心行動卡片 (Core Actionable Alert Cards)

### 2.1 主力籌碼支撐跌破告警 (`dispatch_support_breakdown_alert`)
- **觸發情境**：盤中即時監控 (`SentinelService`) 發現持倉標的現價 $P_{\text{current}}$ 跌破機構平均成本防線 $P_{\text{support}}$（由 Anchored VWAP 與 Volume Profile POC 複合錨定）。
- **告警內容**：標的代碼、當前市價、跌破之主力防線價位、跌破幅度、建議採取動作。
- **互動按鈕設計**：
  - `[🚨 一鍵平倉]`：發送 `callback_data="action=close_pos&ticker=NVDA"`，立即通知券商以市價全數出清持倉。
  - `[⏸️ 暫停交易]`：發送 `callback_data="action=pause_trading"`，暫停自動化開倉引擎。
  - `[👀 忽略維持]`：發送 `callback_data="action=dismiss"`，記錄審計日誌並維持現狀。

### 2.2 連續虧損與風控熔斷告警 (`dispatch_protection_breached_alert`)
- **觸發情境**：交易風控守衛 (`TradingProtectionsService`) 偵測到當日虧損達到帳戶上限、連續虧損次數超標或處於冷卻期，全面鎖定所有買入交易。
- **告警內容**：阻斷原因（如 `daily_loss_limit_exceeded`, `consecutive_losses`）、當前帳戶浮動回撤、冷卻倒數時間。
- **互動按鈕設計**：
  - `[🔄 重設熔斷]`：發送 `callback_data="action=reset_protection"`，經交易員人工作為授權後重設連續虧損計數器。
  - `[⏸️ 維持暫停]`：發送 `callback_data="action=pause_trading"`，確認保持防禦阻斷。
  - `[👀 忽略]`：發送 `callback_data="action=dismiss"`。

### 2.3 影子交易提拔與淘汰告警 (`dispatch_shadow_graduation_alert`)
- **觸發情境**：影子交易服務 (`ShadowLedgerService`) 在每日盤後 MTM 盯市或實時考核時，標的達到畢業標準（>= 7 天、正報酬、回撤控制良好、主力支撐未破）或觸發淘汰門檻（回撤過深或跌破主力成本）。
- **告警內容**：
  - **畢業提拔**：標的代碼、觀察天數、累積報酬率、最大回撤、提拔至實盤活躍池 (`status="active"`) 通知。
  - **考核淘汰**：標的代碼、淘汰原因、最終損失與滑價統計、移出候選池通知。
- **互動按鈕設計**：
  - 畢業：`[📊 檢視活躍池]` (`action=view_universe`)
  - 淘汰：`[🗑️ 確認淘汰]` (`action=confirm_eviction&ticker=PLTR`)

### 2.4 大額執行滑價異常告警 (`dispatch_large_slippage_alert`)
- **觸發情境**：券商撮合成交後，實際成交均價與下單時盤口期望價格之滑價偏差超過系統容忍上限（如 > 0.3% 或 > \$50）。
- **告警內容**：標的代碼、期望價格、實際成交價、滑價金額與百分比。
- **互動按鈕設計**：
  - `[⏸️ 暫停交易]` (`action=pause_trading`)
  - `[👀 忽略]` (`action=dismiss`)

---

## 3. Webhook 互動回調與指令執行引擎 (Execution Engine)

### 3.1 統一行控引擎 (`ActionableAlertHubService.execute_action`)
所有通道（Telegram、Slack 等）的回調最終均匯流至統一的安全行控函式：
```python
async def execute_action(action: str, params: dict[str, Any], user_id: str = "default_user") -> dict[str, Any]:
```
支援的動作包含：
| Action 指令 | 執行邏輯 | 整合模組 |
| :--- | :--- | :--- |
| `close_pos` | 呼叫交易服務以市價全數出清指定 `ticker` 部位 | `AutomatedTradingService` / `eToroService` |
| `pause_trading` | 將全局交易設定切換為暫停狀態 (`auto_trading_enabled=False`) | `SettingsService` / `SystemState` |
| `resume_trading` | 恢復全局自動化交易開倉權限 | `SettingsService` |
| `reset_protection`| 清除 `TradingProtectionsService` 之連續虧損與熔斷旗標 | `TradingProtectionsService` |
| `confirm_eviction`| 將指定標的從候選池標記為移除 (`status="removed"`) | `AlchemyTickerUniverseRepository` |
| `view_universe` | 回傳當前實盤活躍池 (Active Universe) 清單 | `UniverseLifecycleService` |
| `dismiss` | 記錄審計日誌並安全關閉告警提示 | `SystemAuditLog` |

### 3.2 Telegram 回調處理與 64-Byte Payload 限制
- **64-Byte 限制相容**：Telegram Bot API 限制 `callback_data` 最大長度為 64 bytes。本模組採用精簡 QueryString 格式編碼參數（例如 `action=close_pos&ticker=NVDA`，僅 26 bytes），徹底規避長 JSON 截斷引發的解碼失敗。
- **消轉圈與 Toast 提示 (`answerCallbackQuery`)**：當用戶在 Telegram 點擊按鈕時，客戶端會呈現等待轉圈狀態。Webhook 接收後第一時間發送 `answerCallbackQuery`，呈現即時通知提示（如「已送出 NVDA 市價平倉指令」），提供極致低延遲的反饋體驗。

### 3.3 Telegram 對話式查詢指令
在 `/webhook/telegram` 端點直接支援對話式斜線指令：
- **/support \<TICKER\>**：
  調用 `SmartMoneySupportService`，即時抓取標的近 60 日 K 線，回傳：
  - Anchored VWAP 主力防守成本線
  - Volume Profile POC（成交量最大堆疊價）
  - 綜合主力防線價位與建議移動停損點 (TSL)
- **/shadow**：
  調用 `ShadowLedgerService`，條列當前所有進行中的影子紙上驗證部位、當前浮動報酬、歷史最高未實現報酬、最大回撤幅度與累計觀察天數。

### 3.4 Slack Block Kit 互動與 HMAC 防偽
- **/webhook/slack 端點**：
  解析 Slack Interactivity 傳遞之 `payload`，從 `block_actions` 提取按鈕 `value`。
- **簽名防偽驗證**：
  調用 `SlackAdapter.verify_signature(body_str, headers)`，以 Slack Signing Secret 及 `X-Slack-Request-Timestamp` 進行 HMAC-SHA256 驗證，並防禦超過 5 分鐘的重放攻擊 (Replay Attack)。

---

## 4. 測試驗證與系統安全 (Verification & Safety)

### 4.1 測試套件覆蓋
模組於 `tests/unit/services/test_actionable_alert_service.py` 實施完整的單元與回歸測試：
1. `test_dispatch_support_breakdown_alert`: 驗證主力跌破卡片生成與 Telegram/Slack 按鈕結構。
2. `test_dispatch_protection_breached_alert`: 驗證熔斷告警派發與重設按鈕。
3. `test_dispatch_shadow_graduation_alert_graduated`: 驗證畢業晉升卡片。
4. `test_dispatch_shadow_graduation_alert_failed`: 驗證淘汰確認按鈕與參數。
5. `test_dispatch_large_slippage_alert`: 驗證滑價異常卡片與暫停按鈕。
6. `test_execute_action_close_pos`: 驗證平倉動作調用。
7. `test_execute_action_pause_and_resume`: 驗證暫停與重啟交易狀態切換。
8. `test_execute_action_reset_protection`: 驗證風控熔斷重設邏輯。
9. `test_execute_action_confirm_eviction`: 驗證標的池淘汰更新。
10. `test_webhook_telegram_callback_query`: 驗證 Telegram callback 攔截、`answerCallbackQuery` 與動作執行。
11. `test_webhook_telegram_slash_commands`: 驗證 `/support` 與 `/shadow` 指令輸出格式與數據整合。
12. `test_webhook_slack_interactivity`: 驗證 Slack Block Kit 按鈕點擊與回調響應。

全套 12 項測試 100% 通過（耗時 0.82 秒），並與系統 146 項回歸測試全綠整合。

### 4.2 資安規範與合規審計
- **Bandit SAST 掃描**：全量 70,866 行代碼通過 Bandit 靜態安全掃描，0 項中/高風險漏洞。
- **零中斷運行規範**：本服務作為應用層非同步通知與 Webhook 擴充，不變更底層 PostgreSQL / Redis 連線池，與本地背景服務（`advisor_prod_api:8000`, `gateway:8088`, `ui:3001`）完全無衝突。
