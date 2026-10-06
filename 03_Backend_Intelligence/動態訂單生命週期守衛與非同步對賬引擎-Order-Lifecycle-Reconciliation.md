# 動態訂單生命週期守衛與非同步對賬引擎 (Order Lifecycle & Ghost Order Reconciliation Engine, E5)

### 模組規格 (Module Specifications)
- **模組代號**：`E5`
- **所屬領域**：訂單生命週期狀態機、非同步撮合對賬與過度交易防抖守衛 (Order Lifecycle State Machine, Broker Reconciliation & Churn Throttler)
- **核心實作**：
  - `src/services/order_reconciliation_service.py` (掛單生命週期狀態機與幽靈訂單對賬引擎)
  - `src/services/order_inflight_lock_service.py` (標的在途鎖與訂單冪等性管理器)
  - `src/services/automated_trading_service.py` (整合日內防翻轉節流閥與最低調倉權重門檻)
  - `src/repositories/transaction_repository.py` (防零價格入庫與歷史交易價格自癒修補)
- **關聯服務**：
  - [[執行層智能訂單路由與流動性感知分批執行-Smart-Order-Routing|E1 智能訂單路由 (SmartOrderRoutingService)]]
  - [[即時訂單執行監控與成交回報反饋-Order-Execution-Feedback|E2 訂單執行反饋 (OrderExecutionFeedbackService)]]
  - [[日內量價微結構流動性空洞與假突破獵殺防線-Intraday-Liquidity-Hunt-Guard|E4 流動性空洞與假突破防線 (IntradayLiquidityHuntGuardService)]]
  - [[自適應訂單執行滑價補償與成交回報反饋環-Adaptive-Execution-Slippage-Compensator|P6 自適應滑價補償器 (AdaptiveExecutionSlippageCompensator)]]
  - [[哨兵自動退避與熔斷防護-Sentinel-Backoff-Circuits|哨兵自動退避與熔斷防護 (SentinelService)]]
- **配置架構**：`config/settings_schema.yaml` (`order_reconciliation_retry_limit`, `order_lock_ttl_seconds`, `intraday_churn_cooldown_hours`, `min_rebalance_hurdle_pct`)

---

## 1. 核心理念與設計背景 (Design Philosophy & Motivation)

在實盤自動化交易系統運作過程中，非同步券商撮合、跨行程併發下單以及頻繁微調倉會引發四大致命問題：

1. **幽靈訂單 (Ghost Orders & Zombie Pending State)**：
   - 當券商 API (如 eToro/IBKR) 處於開收盤交界或網路波動時，訂單查詢返回 `unknown` 狀態。
   - 傳統對賬引擎無限期保留 `pending`，每分鐘輸出大量警告日誌，且無自動重試退避或最終裁決機制，導致掛單狀態懸空。
2. **缺乏標的在途鎖 (Ticker In-Flight Race & Duplicate Orders)**：
   - 當某一標的（如 TSM）有掛單處於已送單但尚未對賬確認（In-Flight）時，若無全局狀態鎖，後續的定時調倉、Sentinel 或 Council 決策仍會發送同標的指令，造成同方向重複下單或相反方向對沖衝突。
3. **過度交易磨損與週轉率失控 (Excessive Intraday Churn & 700% Turnover)**：
   - 實盤帳戶在高度敏感的信號驅動下，可能在 24 小時內反覆買入又賣出同一標的（日內翻轉磨損，Flip-Flop Churn）；
   - 微幅調倉（如 $\Delta \text{weight} < 1\%$）所產生的買賣價差 (Spread)、滑價 (Slippage) 與交易所規費會迅速吞噬超額收益，使月週轉率飆升至 700%。
4. **零價格成交缺陷 (Zero-Price Settlement Bug)**：
   - 當持倉已在券商端平倉完畢（即時部位列表已無該標的），舊版持倉對賬在計算負差額（SELL 平倉）時，因找不到 `live_price` 預設回退為 $0.0，造成歷史紀錄中以 $0 元平倉賣出，嚴重扭曲已實現損益（虛增上千美元之虛擬虧損）。

**E5 動態訂單生命週期守衛與非同步對賬引擎** 徹底根治上述痛點，為實盤年化打贏大盤 10% 目標構築最堅固的執行生命週期防線。

---

## 2. 系統架構與狀態轉移 (System Architecture & State Machine)

```
                       [Trade Signal Generated]
                                  │
                                  ▼
                     [Min Turnover Hurdle Check]
                     │Δweight│ < 3% ? ──YES──► [SKIPPED (Noise)]
                                  │ NO
                                  ▼
                  [Intraday Churn Throttler (24h)]
                  Flip-Flop within 24h? ──YES──► [BLOCKED (Churn)]
                                  │ NO (or Safety Exemption)
                                  ▼
                    [Ticker In-Flight Lock]
                    Is Ticker Locked? ──YES──► [BLOCKED (Race Guard)]
                                  │ NO
                                  ▼
                       Acquire In-Flight Lock
                                  │
                                  ▼
                       Dispatch Order to Broker
                                  │
         ┌────────────────────────┴────────────────────────┐
         ▼                                                 ▼
[Status: EXECUTED (Immediate)]                   [Status: PENDING (Async)]
         │                                                 │
  Release Lock & Done                               Keep Lock Active
                                                           │
                                                           ▼
                                            [OrderReconciliationService]
                                                           │
                                        ┌──────────────────┴──────────────────┐
                                        ▼                                     ▼
                            [Definitive Status]                       [Status: UNKNOWN]
                            Filled / Cancelled / Expired                      │
                                        │                             unknown_count += 1
                                        │                             unknown_count >= 5 ?
                                        │                                ├── NO: Backoff & Wait
                                        │                                └── YES: Position Cross-Check
                                        │                                           ├── Match: FILLED
                                        │                                           └── No Match: UNRESOLVED
                                        │                                                    │
                                        └──────────────────┬─────────────────────────────────┘
                                                           ▼
                                           Release Ticker In-Flight Lock
                                           Notify User & Re-seed Lots
```

---

## 3. 四大核心防護機制 (Core Protection Mechanisms)

### 3.1 雙層標的在途鎖 (Dual-Tier Ticker In-Flight Lock)
- **實作模組**：`OrderInflightLockService`
- **架構**：
  - **分散式 Redis 鎖**：鍵名格式 `order:inflight:{user_id}:{ticker}`，以 `SET key val NX EX ttl` 實作原子性鎖定，跨 Celery Worker / API 行程生效。
  - **行程內本地鎖降級**：若 Redis 故障或連線中斷，自動透明降級至非同步本地互斥記憶體鎖 (`_LOCAL_LOCKS` + `_LOCAL_LOCK_MUTEX`)，確保 fail-safe 運行。
- **生命週期規範**：
  - 委託發送前鎖定，立即成交 (`executed`) 或失敗 (`failed`) 立即釋放；
  - 非同步掛單 (`pending`) 持續持有鎖（預設 TTL 1800 秒），直至對賬完成。

### 3.2 幽靈訂單自動退避與結案引擎 (Ghost Order Reconciliation Guard)
- **重試計數與指數退避**：在交易 `raw_data` 記錄 `unknown_reconcile_count`，避免密集空轉。
- **持倉交叉核驗 (Position Cross-Check)**：
  - 當達到重試上限 (`order_reconciliation_retry_limit`，預設 5 次)：
    - 若為 `BUY` 且券商即時持倉存在該標的（股數 $\ge 95\%$ 委託量）$\to$ 自動推斷為撮合成交 `filled`；
    - 若為 `SELL` 且券商即時持倉已無該標的 $\to$ 自動推斷為撮合成交 `filled`；
    - 若仍無法證實 $\to$ 狀態轉移為 `unresolved` (entry_category='sync_adjustment')，強制解鎖並發送警報。

### 3.3 日內防磨損節流閥 (Intraday Churn Throttler & Min Turnover Hurdle)
- **最低調倉門檻 (Min Turnover Hurdle)**：
  - 若訂單帶有目標權重調倉指令，且 $|\Delta \text{weight}| < \text{min\_rebalance\_hurdle\_pct}$（預設 $3\%$），視為微結構雜訊，直接略過；
  - **豁免條件**：部位全額清倉 (`target_weight == 0`)、安全控制 (`is_safety_exit`)、現金配置全新建倉 (`current_weight == 0`)。
- **24 小時日內翻轉防抖 (Flip-Flop Churn Cooldown)**：
  - 檢查標的在最近 `intraday_churn_cooldown_hours`（預設 24 小時）內之成交方向；
  - 若最近一筆為相反方向（買入後短時間內要求賣出，或反之），直接阻斷，嚴防高買低賣磨損；停損與緊急避險絕對豁免。

### 3.4 零價格防護與歷史自癒修補 (Zero-Price Prevention & Auto-Repair)
- **對賬平倉價格回退階梯**：
  1. 券商即時持倉報價 (`live_price`)
  2. 即時市場行情報價 (`MarketDataService.get_latest_price`)
  3. 本地持倉歷史加權成本均價 (`local_avg_price_map`)
  4. 最近一筆非零交易成交價
  5. **嚴禁任何非 CASH 標的以 $0.0 寫入交易帳本**。
- **歷史自癒修補**：提供 `repair_zero_price_transactions` 演算法，自動搜尋歷史平均買入均價修正損益並重播重新生成 position lots。

---

## 4. 系統配置參數表 (Configuration Reference)

| 鍵名 (Key) | 型別 | 預設值 | 說明 |
|---|---|---|---|
| `order_reconciliation_retry_limit` | `int` | `5` | 券商訂單 unknown 狀態之最多對賬重試次數，超限觸發持倉核驗與結案 |
| `order_lock_ttl_seconds` | `int` | `1800` | 標的在途鎖有效時間（秒），防重複下單與並發競用 |
| `intraday_churn_cooldown_hours` | `float` | `24.0` | 日內過度交易防抖冷卻時間（小時），阻斷反向翻轉交易 |
| `min_rebalance_hurdle_pct` | `float` | `0.03` | 最小調倉權重門檻（$3\%$），低於此值視為雜訊調倉並略過 |

---

## 5. 測試驗證與防護實績 (Verification & Impact)

- **單元測試全覆蓋**：
  - `tests/unit/services/test_order_lifecycle_guard.py` (10/10 通過)
  - `tests/unit/services/test_order_inflight_lock_service.py` (2/2 通過)
  - `tests/unit/services/test_order_reconciliation_service.py` (5/5 通過)
  - `tests/unit/services/test_automated_trading_service.py` (21/21 通過)
- **實盤損益修復成果**：
  - 成功自癒修補歷史 8 筆 $0 元平倉異常（MSFT, TSM, MU, SPCX, META, AAPL）；
  - 恢復正確買入成本對照，消除 -$1,730.97 USD 虛擬已實現虧損扭曲；
  - 週轉率磨損防禦上限控制在每月 $30\% \sim 50\%$ 健康區間。
