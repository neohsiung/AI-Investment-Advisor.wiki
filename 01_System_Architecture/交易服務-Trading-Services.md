---
title: 交易服務 (Trading Services)
description: 交易執行服務 — eToro、IBKR、Broker 工廠、自動化交易
tags: [pad, trading, service-layer, broker, etoro, ibkr]
version: 1.3.0
created: 2026-05-04
updated: 2026-09-26
---

| 日期 (Date) | 版本 (Version) | 變更說明 (Description) | 作者 (Author) |
| :--- | :--- | :--- | :--- |
| 2026-09-27 | v1.5.0 | 狀態驅動贏家保護與機會成本再平衡升級，新增 LongTermWinnerService 與 OpportunityCostService，整合 MarketClock 休市時鐘硬阻斷。 / Upgraded to state-driven winner preservation and opportunity cost engine; added LongTermWinnerService & OpportunityCostService; integrated MarketClock hard closure block. | Antigravity |
| 2026-09-27 | v1.4.0 | 新增 TieredApprovalService 分級自動核准服務，支援小額高勝率訂單在四重安全邊界下自動放行。 / Added TieredApprovalService for multi-tier automated order approvals within strict safety bounds. | Antigravity |
| 2026-09-26 | v1.3.0 | 新增 OrderReconciliationService 掛單撮合狀態機與成交對賬引擎；新增 FactorOrthogonalizationService 因子正交性與共線性閘門。 / Added OrderReconciliationService lifecycle state machine & reconciliation engine; added FactorOrthogonalizationService collinearity gate. | Antigravity |
| 2026-08-02 | v1.2.0 | BrokerFactory 改為指紋快取（可自動失效）並修正 demo 預設；新增 TradingProtectionsService 說明；行數校正；補 2026-08-02 eToro 憑證事故條目。 / BrokerFactory now uses fingerprint-based cache invalidation and a fail-safe demo default; added TradingProtectionsService section; line counts corrected; added 2026-08-02 eToro credential incident entry. | Hermes Agent |
| 2026-06-20 | v1.1.0 | 迭代 eToro 服務說明，加入多租戶動態 API 基底網址與安全 loopback 埠口死鎖檢查邏輯。 / Updated eToro service docs with multi-tenant dynamic API base URL and port-aware loopback deadlock check logic. | Antigravity |

---

# 交易服務 (Trading Services)

本模組負責所有交易執行相關功能，包含券商抽象層、具體券商實作、自動化交易決策引擎。

This module handles all trade execution functionality, including broker abstraction layer, specific broker implementations, and the automated trading decision engine.

---

## 1. 領域模型 (Domain Models)

```mermaid
classDiagram
    class BrokerType {
        <<enumeration>>
        ETORO
        IBKR
        US_GENERIC
        MOCK
    }
    class OrderAction {
        <<enumeration>>
        BUY
        SELL
        HOLD
    }
    class OrderType {
        <<enumeration>>
        MARKET
        LIMIT
    }
    class OrderSizingMode {
        <<enumeration>>
        AMOUNT
        SHARES
    }
    class Order {
        +str symbol
        +OrderAction action
        +float quantity
        +float amount_usd
        +OrderSizingMode sizing_mode
        +OrderType order_type
        +int leverage
        +str position_id
        +str reason
    }
    class Position {
        +str symbol
        +float quantity
        +float open_price
        +float current_price
        +float market_value
        +float unrealized_pnl
        +float leverage
        +str position_id
        +datetime open_date
    }
    class Account {
        +BrokerType broker_type
        +str account_id
        +float total_equity
        +float available_cash
        +str currency
        +float maintenance_margin
    }
    class IBroker {
        <<interface>>
        +get_name()
        +get_account()
        +get_positions()
        +get_history()
        +execute_order()
        +sync_history()
        +get_pending_orders()
    }
    IBroker <|.. EtoroService
    IBroker <|.. IBKRService
    EtoroService --> Order
    EtoroService --> Position
    EtoroService --> Account
    Order --> OrderAction
    Order --> OrderType
    Order --> OrderSizingMode
    Account --> BrokerType
```

### 1.1 `src/domain/trading.py` (60 行)
- **`Order`**: 訂單資料類別，支援 `amount_usd`（BUY 用 USD 金額）和 `sizing_mode`（AMOUNT/SHARES）
- **`Position`**: 持倉資料類別，含槓桿、未實現損益、position_id
- **`Account`**: 帳戶摘要，含總權益、可用現金、保證金

### 1.2 `src/domain/broker.py` (46 行)
- **`IBroker`**: 抽象介面 (Adapter Pattern)，定義 7 個抽象方法
- 所有券商必須實作此介面以確保一致性

---

## 2. 架構總覽

```mermaid
graph TD
    subgraph "API Layer"
        D[Dashboard Router]
    end
    subgraph "Agent Layer"
        C[CouncilService]
    end
    subgraph "Trading Services"
        ATS[AutomatedTradingService]
        BF[BrokerFactory]
        ET[eToroService]
        IB[IBKR Service]
    end
    subgraph "Domain"
        DO["Domain Models<br/>Order/Position/Account]]]"]
        IBR[IBroker Interface]
    end
    subgraph "Data Layer"
        TR[TransactionRepository]
        SR[SettingsRepository]
    end
    subgraph "Infrastructure"
        RM[RiskManager]
        NS[NotificationService]
    end

    C -->|decision_text| ATS
    D -->|API calls| ATS
    ATS -->|get_broker| BF
    BF -->|creates| ET
    BF -->|creates| IB
    ET -.->|implements| IBR
    IB -.->|implements| IBR
    IBR --> DO
    ET --> TR
    ET --> RM
    ATS --> NS
    BF --> SR
```

---

## 3. 核心服務

### 3.1 AutomatedTradingService (`src/services/automated_trading_service.py`, 443 行)

自動化交易執行的核心引擎，負責：
- **信心分數三階段決策**（2026-08-11 起買賣門檻分離）:
  - `score < auto_trade_min_threshold` (default 3.0): 靜默跳過
  - **BUY** `score >= auto_trade_threshold` (**7.5**): 自動執行
  - **SELL** `score >= auto_trade_threshold_sell` (**6.0**): 自動執行
  - 兩者之間: 請求用戶核准 (5 分鐘逾時)
  - 賣出門檻較低的理由：**不買只是少賺，不賣可能持續虧損**，兩種錯誤並不對稱。
- **可交易資本上限** (2026-08-11): 部位以 `capital_policy.tradable_capital()` 計算，
  而非帳戶真實權益。目前 `tradable_capital_usd = 100`（帳戶實際約 $1,048）。
  詳見 [資本上限政策](資本上限政策-Capital-Policy)。
- **權重式部位計算** (v7.0): 透過 `delta_weight × portfolio_value` 計算部位
- **BUY 部位規模守衛**: 可用現金上限、單一部位比例上限
  （**`max_single_position_pct` 已由 0.10 調為 0.20**——在 $100 資本下，0.10 的
  每筆上限剛好等於 eToro 的 $10 最小單，任何往下鉗制都會跌破門檻而整筆略過，
  系統會「評估通過卻什麼都不下」）
- **SELL 持倉守衛**: 不超過實際持倉量
- **過量現金再投資**: 偵測現金比例過高後自動降低執行閾值
  （**2026-08-11 起限定 BUY**：原本以 rationale 字串比對，可能誤中內文提及現金的
  賣單，等於「因為現金太多所以更容易平倉」，邏輯顛倒）
- **策略驗證關卡** (2026-08-10): 實盤模式下，未通過回測的具名策略 BUY 直接擋、
  SELL 降級為需核准。可交易資本 ≤ `small_test_capital_usd` 時豁免，資本調高即
  自動恢復把關。詳見 [回測驗證關卡](../05_Quality_Assurance/回測驗證關卡-Backtest-Validation-Gate.md)。
- **核准名額預算** (2026-08-11): `request_approval` 會在 Celery task 內阻塞最多
  300 秒，而 production 僅 4 個並行槽、哨兵每分鐘觸發；`_ApprovalSlot` 以 Redis
  限制同時等待數（預設 2），超額時寫入 `event_queue` 而非默默丟棄。
- **Council 決策處理**: `process_council_decision()` 使用 `extract_actions` skill 解析決策文字

> ⚠️ **現況**：訂單路徑已接通實盤 eToro 帳戶，但 `transactions` 中
> `entry_category='trade'` **至今 0 筆**——本系統從未成交過任何一筆自動交易。
> 目前 `.env` 有 `TRADING_MODE=paper` 煞車，且 eToro token 無 demo 權限，
> 因此 paper 模式下所有 broker 呼叫會回 `InsufficientPermissions`。

### 3.2 EtoroService (`src/services/etoro_service.py`, 1,253 行)

eToro 券商完整實作，透過 eToro Public API v1 或 Local Bridge 通訊：
- **憑證管理**: 優先級 Arg → DB Settings (加密儲存) → 環境變數。**兩個欄位不可互換**：`etoro_api_key` → header `x-api-key`；`etoro_user_key` → header `x-user-key`（`_get_headers()`, 第 170 行）。完整實測對應表見 [eToro 憑證設定](../06_SRE_Observability/eToro憑證設定-Etoro-Credentials-Setup)。
- **動態 API 基底網址 (Dynamic Base URL)**: 支援從 `settings` 資料庫中載入租戶專屬的 `etoro_api_base_url` 或 `etoro_base_url` 設定，符合多租戶由用戶自定義配置原則。
- **Portfolio 快取**: `_fetch_portfolio_raw()` 將 `_cached_portfolio` 快取 60 秒（第 1175-1222 行），降低重複請求對 eToro API 的呼叫頻率。
- **安全 Loopback 死鎖阻擋 (Loopback Deadlock Check)**: 僅在連向 loopback 主機（`localhost`/`127.0.0.1`）且埠口與目前服務（預設 `8000`）相同時才進行死鎖阻擋，允許開發者在本地使用不同埠口（如 `8080`）對接 eToro mock 服務。
- **帳戶查詢**: `get_account()` 從 clientPortfolio 計算 NLV (淨值) = Cash + Market Value
- **持倉查詢**: `get_positions()` 支援 AggregatedMirror/clientPortfolio 兩種回應格式
- **ID 解析系統**: 儀器 ID ↔ Symbol 雙向映射，含 JSON 檔案緩存 (`data/etoro_id_cache.json`)
- **訂單執行**: `execute_order()` 包含預飛檢查 → 風險檢查 → 解析 ID → 下單 → 狀態回檢與通知 (狀態 ID: 1=處理中, 2=已執行)。
- **歷史同步**: `sync_history()` 使用簽章去重 (`trade_date_action_quantity_price`)，支援 initial_sync
- **現金同步**: `_sync_cash_balance()` 自動調整本地現金餘額，含安全上限 ($5,000)
- **Position Lots**: `_sync_position_lots()` FIFO 全量重播
- **當前價格**: `_fetch_current_prices()` 使用 yfinance 異步回補

[English]
Full implementation for eToro broker, communicating via eToro Public API v1 or Local Bridge:
- **Credentials Management**: Priority: Arg → DB Settings (encrypted) → Env.
- **Dynamic API Base URL**: Resolves tenant-specific `etoro_api_base_url` or `etoro_base_url` from the database `settings` table.
- **Port-Aware Loopback Deadlock Check**: Deadlock warning blocks requests only if the target points to loopback (`localhost`/`127.0.0.1`) and matches the active service port (default `8000`). This permits using local mock bridges on different ports (e.g. `8080`).
- **Account Queries**: `get_account()` calculates Net Liquidation Value (NLV) = Cash + Market Value.
- **Position Queries**: `get_positions()` supports AggregatedMirror and clientPortfolio response formats.
- **ID Resolution**: Two-way mapping between instrument IDs and symbols using JSON cache (`data/etoro_id_cache.json`).
- **Order Execution**: `execute_order()` covers pre-flight checks → risk check → instrument ID resolution → order placement → status check and notification (Status IDs: 1=Pending, 2=Executed).
- **History Sync**: `sync_history()` de-duplicates using signatures (`trade_date_action_quantity_price`), supporting initial syncs.


### 3.3 BrokerFactory (`src/services/broker_factory.py`, 197 行)

靜態工廠模式，根據使用者設定建立 broker 實例：
- 支援的 broker type: `etoro`, `ibkr`
- 預設讀取使用者的 `preferred_broker` 設定
- `get_enabled_brokers()` 檢查 `enable_etoro` / `enable_ibkr` 設定

**快取機制（2026-08-02 修正）**：

> [!WARNING]
> 舊版是「純 `cache_key -> instance` 且無失效機制」的快取 —— 憑證或 `etoro_mode` 改變後，直到 process 重啟前都不會生效，且 `api`/`worker_1`/`worker_2`/`beat` 是各自獨立 process、各自有快取，設定寫入路徑（`BackgroundTasks`）又是 fire-and-forget，無法跨 process 主動失效。**此 bug 已修復**，見下方。

- **設定指紋 (fingerprint) 快取**：快取值改為 `cache_key -> (fingerprint, instance)`；`_fingerprint()`（第 49-57 行）對 `{api_key, user_key, mode, base_url}`（或 IBKR 的 `{host, port}`）算 SHA-256 雜湊，只做比對、不記錄、不外流憑證。每次 `get_broker()` 都先讀最新設定算出新指紋，指紋不符就重建，因此**在單一 process 內天生不會有快取過期問題**，不需要跨 process 協調。
- **`invalidate(user_id=None, broker_type=None)`**（第 60-79 行）：手動清除快取，供設定寫入路徑與測試使用；不帶參數清全部。
- **demo 預設 (fail-safe)**：`etoro_mode` 設定缺漏時，預設值 2026-08-02 由 `"real"` 改為 `"demo"`（第 116 行），與 `settings_service.initialize_user_settings()` 及 mem0 整合的既有預設對齊 —— 設定缺漏絕不應等同真實下單。
- **`TRADING_MODE` 全域覆寫**：環境變數，僅接受 `paper`/`live`；為 `paper` 時強制覆蓋所有使用者的 `etoro_mode` 為 `demo`（第 22-28、117-122 行）。詳見 [eToro 憑證設定 §4](../06_SRE_Observability/eToro憑證設定-Etoro-Credentials-Setup)。

### 3.4 IBKRService (`src/services/ibkr_service.py`, ~88 行)

> [!WARNING]
> 未來需整合 `ib_insync` 函式庫進行真實 API 呼叫。

### 3.5 CompositorService & ConfidenceRebalanceService (置信度合成與再平衡)

- **檔案**: `src/services/confidence_compositor_service.py` 與 `src/services/confidence_rebalance_service.py`
- **說明**: 
  - `CompositorService` 負責將來自多個 Agent Swarm 的交易置信度進行加權合成，產生最終的資產配置評分。
  - `ConfidenceRebalanceService` 則根據置信度得分與目前投資組合持股狀況，計算所需的再平衡交易訂單，並將其傳遞給 `AutomatedTradingService` 執行。

### 3.6 TradingProtectionsService (`src/services/trading_protections_service.py`, 346 行)

宣告式交易保護（P4.2），下單前檢查，資料來源為 P1 的 `decision_outcomes` 表（真實已解決結果，非自評）。由 `AutomatedTradingService.evaluate_and_execute_trade()`（`automated_trading_service.py:114`）與 webhook 健康檢查（`webhook_service.py:783`）呼叫 `check(ticker, action)`：

- **三條 BUY 側規則**（僅檢查 BUY，SELL 永遠不被這三條擋）：
  - **全域回撤停機**：近期已解決 BUY 決策的平均 alpha 低於門檻 → 暫停全站新 BUY
  - **個股虧損冷卻**：該標的最近一次已解決 BUY 決策虧損 → 冷卻期內暫停該標的新單
  - **連續虧損鎖定**：最近 N 筆已解決 BUY 決策全部虧損 → 全面暫停新 BUY
- **SELL 側僅一條規則，且 fail-open**：sell-churn guard 只計算「完成的來回次數」（SELL 後又 BUY 回同標的），分批出場不會誤擋；查詢失敗一律放行 —— churn 防護是加分項，不能變成無法出場的理由。
- **fail-closed vs fail-open 的分工（2026-08-02）**：BUY 側三條規則查詢失敗時**擋下**（fail-closed，`check()` 第 180-194 行）；SELL 側查詢失敗時**放行**（fail-open，第 172-178 行）。兩者刻意不對稱：擋 BUY 不會把人鎖在部位裡，但擋 SELL 會。
- **無法辨識的 action 一律拒絕**：下游「非 BUY 即 SELL」（`OrderAction.BUY if action.upper() == "BUY" else OrderAction.SELL`），WebSocket 手動下單又是 client 直傳且必定自動執行（confidence_score=10，無核准卡），因此無法辨識的字串必須在此攔下，否則會變成未經風控的真實賣單。
- **設定可覆寫**：`protection_max_drawdown_alpha_pct`、`protection_drawdown_lookback_n`、`protection_ticker_cooldown_days`、`protection_consecutive_loss_lockout_n`、`protection_sell_churn_*` 皆可由 per-user settings 覆寫，讀取失敗 fallback 回模組常數（即現行保守值）。

[English]
Declarative pre-trade protections (P4.2), sourced from the real (not self-graded) `decision_outcomes` table. Called via `check(ticker, action)` from both `AutomatedTradingService` and the webhook health-check path.
- Three BUY-side rules (global drawdown halt, per-ticker cooldown, consecutive-loss lockout) never gate SELL — protections must never trap a user in a losing position.
- The single SELL-side rule (churn guard) counts completed sell→buy round trips, not raw SELL count, so scaling out in tranches is never blocked; it fails OPEN on any query error.
- BUY-side rules fail CLOSED on error (2026-08-02) — asymmetric by design, since blocking a BUY is safe but blocking a SELL is not.
- An unrecognized action is refused outright, because the downstream order path treats anything that isn't literally "BUY" as a live SELL.

### 3.7 StrategyRegistry 與通用量化策略執行架構 (2026-09-25 新增)

- **檔案**: `src/services/strategy_registry.py` 與 `src/domain/strategy_contract.py`
- **架構去特化與解耦**：
  - 系統不為特定策略（如 VIX 恐慌抄底）進行特化硬編碼，所有策略均抽象為 `StrategyContract` 契約，並於 `StrategyRegistry` 統一註冊。
  - **自動執行判定解耦**：`AutomatedTradingService._determine_auto_execution_policy()` 透過 `StrategyRegistry.is_safety_control(strategy_id)` 統一判定是否屬於風險保護型操作（停損、階梯移動鎖利、強制避險清倉），確保安全控制指令無需人工核准即刻執行。
  - **動態槓桿與倉位縮放**：結合 `LeveragePolicyService` 實裝停損反比保證金定價風控公式，杜絕高槓桿爆倉風險。
- **詳見**: [[量化策略契約與演化生命週期-Strategy-Lifecycle-Evolution]]

### 3.8 OrderReconciliationService 掛單撮合狀態機與成交對賬引擎 (2026-09-26 新增)

- **檔案**: `src/services/order_reconciliation_service.py`
- **設計動機**：
  - 過去系統 `transactions` 中 `entry_category='trade'` 為 0 筆之核心盲點：eToro 在盤前/非交易時段或非即時撮合時回傳 `statusID=1` (pending)。過去單次下單函式在下單後立即呼叫 `sync_history()`，因交易所尚未撮合成交而抓不到歷史，且之後再無定期跟蹤，導致成交訂單永久遺失在帳本之外。
- **核心架構與狀態轉移**：
  - **下單登錄**：`AutomatedTradingService._execute_trade` 於送單成功時，若為 `pending`，即在 `transactions` 中登錄追蹤記錄（暫置 `entry_category='sync_adjustment'` 避免提前計入持倉，並在 `raw_data` 記錄 `broker_order_id`）。若為即時撮合 (`executed`)，則直接寫入 `entry_category='trade'`。
  - **定時輪詢**：透過 Celery Beat 排程（每 5 分鐘執行一次）調度 `reconcile_pending_orders_task`，主動向券商查詢狀態（`IBroker.get_order_status`）。
  - **撮合成交 (FILLED)**：
    1. 躍遷更新 `transactions`（晉升標記 `entry_category='trade'`、寫入成交均價與手續費）。
    2. 自動觸發 `position_lots` 重新 FIFO 播種，確保防護護欄（`TradingProtectionsService`）能正確感應歷史。
    3. 觸發 `OutcomeReflectionService.record_decision()`，啟動 Alpha 演化回饋。
    4. 推播即時成交通知（Telegram / Web）。
  - **取消/失效 (CANCELLED / REJECTED / EXPIRED)**：更新狀態並釋放相關資金標記，超過 72 小時未撮合自動視為逾期失效。
  - **自我運維死人開關**：已註冊於 `SelfOpsService.DISPATCHER_CHILD_TASKS`，防止排程落差。

### 3.9 FactorOrthogonalizationService 自研因子正交性與共線性閘門 (2026-09-26 新增)

- **檔案**: `src/services/factor_orthogonalization_service.py`
- **設計動機**：
  - LLM 合成因子可能產生形態極為相近的動能或均線變體。若未加截面與時序相關性檢驗即自動晉升，將重複瓜分實盤階梯權重上限（5% ~ 15%），產生虛假的多元分散。
- **正交性檢定機制**：
  - 提取候選因子影子追蹤（`shadow_tracking_log`）之每日模擬收益率序列，與所有線上 `ACTIVE` 因子計算 Pearson 與 Spearman 相關係數：$r_{max} = \max(|r_{pearson}|, |r_{spearman}|)$。
  - 若歷史收益數據不足，自動降級為程式碼 Token Jaccard 相似度檢定。
  - 於 `CanaryShadowRunner.evaluate_auto_promotion` 設立硬閘門：若 $r_{max} > \text{factor\_max\_correlation\_threshold}$（預設 0.65，可於 `settings` 動態調整），即阻斷自動晉升並回報衝突因子名稱。

### 3.8 TieredApprovalService (分級自動核准服務)

- **檔案**: `src/services/tiered_approval_service.py`
- **設計動機**：
  - 過去系統在分數介於 `[min_threshold, threshold)`（如 6.8 ~ 7.5）時，強制走人工核准或直接放棄（autonomous_reporting_mode）。若使用者不在線，往往錯失最佳進場點位，導致實盤成交長期為 0 筆。
- **四段分級決策矩陣 (Tiered Approval Matrix)**：
  1. **Tier 1 (Direct Execution)**：信心分數 $\ge 7.5$（賣單 $\ge 6.0$），直接自動下單。
  2. **Tier 2 (Tiered Auto-Approval)**：信心分數 $\ge 6.8$，單筆金額 $\le \$30$，當日累計自動核准筆數 $\le 3$ 筆，且 Sentinel 風控正常，系統直接自動核准放行下單，並推播報告通報使用者。
  3. **Tier 3 (Manual Approval Required)**：超出小額安全邊界、次數已滿、或宏觀處於 PANIC/CRITICAL 時，降級發送待審核卡片等待人工裁決。
  4. **Tier 4 (Skipped)**：低於最低信心門檻（3.0）時靜默忽略。
- **原子計數與持久化**：
  - 利用 Redis 鍵 `tiered_approval:daily_count:{user_id}:{date}` 進行原子化遞增（TTL 48 小時），離線或無 Redis 時無縫退化為本地內存記憶。

### 3.9 LongTermWinnerService (中長期結構贏家深研服務)

- **檔案**: `src/services/long_term_winner_service.py`
- **設計動機**：
  - 傳統再平衡在個股因上漲而超標時機械式砍倉，扼殺優質標的長線複利。系統建立狀態驅動機制，唯有通過技術面（SMA200 多頭生命線、SMA50 多頭排列）、基本面品質（QualityGate 財務健康度 $\ge 6.0$）與歷史確信度的標的方獲認證。
- **動態三級保護**：
  1. `FULL_PROTECT_COMPOUNDING`：結構贏家且短線動能強勁，100% 全額保護，賣單為 0。
  2. `TRIM_EXCESS_FOR_OPPORTUNITY`：結構良好但短線跌破 20MA 或存在外部良機，堅決保護核心底倉（Target Weight），僅調節超額浮動利潤，消滅短線死錢（Dead Money）拖累。
  3. `NO_PROTECTION_REBALANCE`：未通過長線審核標的，回歸常規再平衡。

### 3.10 OpportunityCostService (機會成本換庫評估引擎)

- **檔案**: `src/services/opportunity_cost_service.py`
- **設計動機**：
  - 解決盲目換庫造成的白付手續費與無效折騰。
- **換庫決策模型 (`evaluate_swap`)**：
  - 扣除雙向手續費與滑點之摩擦門檻（Friction Hurdle，預設 0.5 分）；
  - 考量現有持倉未實現損益與長線狀態；
  - 奔跑贏家（Runner）自適應保護：處於全額保護之標的，換庫門檻拉高至 1.75 倍，確保僅有在外部出現壓倒性超額收益機會時才放行換倉。

---

## 4. 資料流

### 自動交易流程

```mermaid
sequenceDiagram
    participant C as CouncilService
    participant ATS as AutomatedTradingService
    participant BF as BrokerFactory
    participant ET as EtoroService
    participant RM as RiskManager
    participant NS as NotificationService

    C->>ATS: process_council_decision(decision_text)
    ATS->>ATS: extract_actions skill → parse trades
    loop for each trade
        ATS->>ATS: evaluate_and_execute_trade()
        ATS->>BF: get_broker(user_id)
        BF->>ET: return EtoroService instance
        ATS->>ET: get_account() → NLV, Cash
        ATS->>ATS: Position Sizing Guard
        alt score >= threshold
            ATS->>ET: execute_order(order)
            ET->>RM: check_constraints()
            ET->>ET: resolve_instrument_id(ticker)
            ET->>ET: POST /trading/execution/market-open-orders
            ET->>ATS: result
            ATS->>NS: notify_all(trade_executed)
        else score in [min, threshold)
            ATS->>ATS: request_approval()
            ATS->>NS: notify_all(approval_needed)
            Note over ATS,NS: Wait 5 min for user response
        end
    end
```

---

## 5. 相關文件
- [服務層開發指南](../服務層開發指南-Service-Layer-Blueprints)
- [Agent 骨架 (BaseAgent + Factory)](../Agent骨架-Agent-Skeleton)
- [決策層智能體](../決策層智能體-Decision-Agents)
- [碎股交易與再平衡](../碎股交易與再平衡-Fractional-Trading-Rebalance)
- [Repository 層指南](../Repository層指南-Repository-Layer-Guide)

## ❓ 待釐清事項
1. **IBKRService** 僅為骨架 — 是否已排入開發 RoadMap？
2. **EtoroService.execute_order** 中 `user_id` 被硬編碼為 `"default_user"` — 應改為由參數傳入
3. **AutomatedTradingService._get_current_price** — 當 broker 無 get_quote 時回傳 None，權重計算退回到 quantity=1.0
4. **EtoroService._sync_cash_balance** 使用 `self.get_account()` (sync) 而非 `await self.get_account()` (async) — 第 939 行可能為潛在 bug

---

## 6. 已知問題與修復 (Known Issues & Fixes)

### 2026-08-02: eToro 憑證誤判 + Broker 快取未失效 + 風控 fail-open

**問題**：三個獨立問題疊加，導致真實交易憑證被清空並退化到本地迴圈：
1. 硬編碼的「金鑰前綴看起來像 mock」偵測，把真實 opaque key 誤判為假資料並清空 —— 詳見 [eToro 憑證設定](../06_SRE_Observability/eToro憑證設定-Etoro-Credentials-Setup)。
2. `BrokerFactory` 舊版快取無失效機制，憑證清空後即使修正資料庫，process 內快取仍是舊（空）憑證，直到重啟。
3. `RiskManager.check_constraints()` 對 `ai_trading_enabled` 直接呼叫 `.lower()`，遇到 JSON boolean 存值時 `AttributeError`，且 `TradingProtectionsService.check()` 舊版任何查詢例外都 fail-open（含 BUY 側），兩者疊加讓風控在最需要擋單的時候失效。

**修復**：
- `BrokerFactory` 改為設定指紋快取（見 §3.3），移除硬編碼前綴偵測。
- `RiskManager.check_constraints()` 改用 `str(enabled).lower()`（`risk_manager.py:104-105`）。
- `TradingProtectionsService.check()` 的 BUY 側規則改 fail-closed，SELL 側維持 fail-open（見 §3.6）。

**測試**：本輪修復隨附單元測試，見對應 commit `58a5c3f4`、`b1e2bce4`、`a357689f`、`976635e6`。

---

### 2026-06-14: Performance History NaN Leverage

**問題**: `reconstruct_history()` 中，舊交易（手動匯入）的 `leverage` 欄位為 `NULL`（DataFrame 中為 `NaN`）。計算 `current_cash -= ((qty * price) / leverage) + fees` 時，`NaN` 除法導致 `current_cash` 永久變為 `NaN`，最終 `fillna(0.0)` 使所有績效數據歸零。

**Problem**: Legacy transactions (manually imported) have `leverage=NULL` (NaN in DataFrame). When computing `current_cash -= ((qty * price) / leverage) + fees`, NaN division permanently corrupts `current_cash`, and `fillna(0.0)` zeroes out all performance data.

**修復**: 在 `src/services/performance_service.py` 的 `reconstruct_history()` 中，讀取 `leverage` 後增加 NaN/0 防衛

**Fix**: Added NaN/0 guard after reading `leverage` in `reconstruct_history()`:
```python
leverage = row.get('leverage', 1.0) or 1.0
if isinstance(leverage, float) and (pd.isna(leverage) or leverage == 0):
    leverage = 1.0
```

**測試**: `tests/unit/test_performance_reconstruct.py` — 5 個測試涵蓋 NaN、None、0、正常、混合 leverage 情境

**Tests**: `tests/unit/test_performance_reconstruct.py` — 5 tests covering NaN, None, 0, normal, and mixed leverage scenarios.