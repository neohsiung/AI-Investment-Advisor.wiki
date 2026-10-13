# 統一中央風控閘門與自適應熔斷架構 (Unified Risk Gateway)

本模組文檔定義 AI Investment Advisor 系統的核心事前風控閘門（Pre-Trade Risk Gateway），將分散於交易系統中的多層防禦守衛、流動性偵測與自適應熔斷機制進行單一職責整合，確立「買單嚴格防守（Fail-Closed）、賣單絕對放行（Fail-Open）」的資本安全基石。

---

## 1. 架構動機與問題背景 (Context & Problem)

在 Phase 39 以前，系統的事前風控邏輯分散於多個獨立模組：
1. `TradingProtectionsService`：負責決策結果勝率、連虧計數（Consecutive Loss Lockout）與全局回撤（Global Drawdown）。
2. `CalendarBlackoutService`：負責財報公佈前後二元波動視窗與 FOMC / CPI 宏觀黑名單。
3. `VPINToxicityGuardService`：負責盤中逐筆成交量同步毒性流（Volume-Synchronized Probability of Toxicity）。
4. `BayesianJumpDiffusionGuardService`：負責 Merton 跳躍擴散突波強度（$\lambda_J$）與價格不連續跳空衝擊。
5. `SlippageGuardService`：負責美股開盤前 5 分鐘（09:30 - 09:35 EST）極端競價價差防護。

**歷史痛點**：
* **重複校驗與邏輯分散**：`AutomatedTradingService` 與 `BatchCashDeploymentService` 各自維護獨立的守衛實例，造成多次重複初始化與例外處理樣板代碼。
* **熔斷手動重設假性鎖死**：舊版連虧判定直接取資料庫最新 3 筆結算買單，若未引入重設時間戳浮水印，投資人手動解除後，下次下單仍會被歷史虧損再度阻斷。
* **單一重設介面缺失**：當觸發多重警報時，缺乏統一的狀態歸檔與一鍵解鎖端點。

---

## 2. 核心架構與狀態流水線 (Architecture Pipeline)

`UnifiedRiskGatewayService` 提供單一評估入口 `evaluate_trade_risk(ticker, action, amount_usd)`，依序串聯 5 大嚴格檢查節點：

```mermaid
flowchart TD
    Start([收到交易委託 Request]) --> ActionCheck{Action 判定}
    
    ActionCheck -->|SELL 賣單| SellPath[賣單出場通道]
    SellPath --> ChurnCheck{日內翻轉檢驗}
    ChurnCheck -->|無頻繁摩擦| AllowSell([🟢 放行出場 SELL - Fail Open])
    
    ActionCheck -->|BUY 買單| Node1[1. 交易保護守衛 TradingProtections]
    Node1 -->|連虧/回撤超標| Block1([🔴 阻斷 BUY: 熔斷鎖定])
    Node1 -->|通過| Node2[2. 行事曆避開期 CalendarBlackout]
    
    Node2 -->|財報前後 48h/24h| Block2([🔴 阻斷 BUY: 二元事件避開])
    Node2 -->|通過| Node3[3. 微觀毒性守衛 VPINToxicity]
    
    Node3 -->|VPIN 毒性超標 / HALT| Block3([🔴 阻斷 BUY: 毒性訂單流])
    Node3 -->|通過| Node4[4. 跳躍擴散守衛 JumpDiffusion]
    
    Node4 -->|急性閃崩跳躍 JUMP_CRASH| Block4([🔴 阻斷 BUY: 價格不連續跳躍])
    Node4 -->|通過| Node5[5. 開盤競價價差守衛 SlippageGuard]
    
    Node5 -->|09:30-09:35 EST 開盤前 5 分鐘| Defer5([🟡 暫緩 BUY: 開盤撮合緩衝])
    Node5 -->|通過| AllowBuy([🟢 放行買進 BUY: All Guards Cleared])
```

---

## 3. 熔斷時間戳浮水印機制 (Reset Watermark & Grace Window)

為徹底消滅「解除熔斷後又被歷史虧損二次鎖死」的技術缺陷，系統實作時間戳浮水印：

1. **設定項註冊**：`protection_lockout_reset_at: Optional[str] = None`（儲存於 `user_settings`）。
2. **重設觸發**：當投資人於 Telegram 點選「🔄 重設熔斷 (Reset)」或發送 `/guard reset` 時，系統呼叫 `reset_lockout()`：
   - 寫入當前 UTC ISO 時間戳至 `protection_lockout_reset_at`。
   - 將 `ai_trading_enabled` 設為 `true`。
3. **查詢過濾歸檔**：
   ```sql
   SELECT alpha_pct FROM decision_outcomes
   WHERE user_id = :user_id 
     AND resolved_at IS NOT NULL
     AND resolved_at > :reset_at
   ORDER BY resolved_at DESC LIMIT :n;
   ```
   重設時間點之前的負 Alpha 決策自動視為「歷史已歸檔處置」，不再計入當前連續虧損考評，賦予策略乾淨的新起點。

---

## 4. 閘門回傳結構標準 (RiskGatewayResult Specification)

```python
class RiskSeverity(str, Enum):
    NORMAL = "NORMAL"        # 全數通過
    DEGRADED = "DEGRADED"    # 降級警告（如開盤暫緩，延後重試）
    BLOCKED = "BLOCKED"      # 硬性阻斷（熔斷、黑天鵝、財報）

@dataclass
class RiskGatewayResult:
    allowed: bool
    severity: RiskSeverity
    primary_blocker: Optional[str]
    reasons: List[str]
    guard_details: Dict[str, Any]
    evaluated_at: str
```

---

## 5. 相關指令與整合服務

* **0-LLM 查詢與重設指令**：
  * `/guard`：輸出 5 大守衛健康狀態、連虧計數、回撤水準與開盤狀態。
  * `/guard reset`：一鍵寫入浮水印並歸檔歷史連虧，立即恢復 `ai_trading_enabled = true`。
* **對接服務**：
  * `BatchCashDeploymentService`：在分批建倉前以單一呼叫驗證候選標的。
  * `AutomatedTradingService`：在正式委託券商前進行強制事前審查。
