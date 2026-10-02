# 影子交易與紙上驗證軌道 (Shadow Ledger & Paper Trading Validation Track) 🛡️

### 版本紀錄 (Version History)
| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-10-02 | v1.0.0 | **Shadow Ledger & Paper Trading Validation Track**: 建立影子交易帳本儲存庫 (`AlchemyShadowLedgerRepository`) 與核心服務 (`ShadowLedgerService`)，提供模擬滑價與摩擦成本、逐日 MTM 盯市、峰值最大回撤追蹤、主力籌碼防線檢驗、7~14 天畢業考核門檻，並與 `UniverseLifecycleService` 及 `AutomatedTradingService` 深度整合，杜絕未經實戰檢驗之實盤資金風險。 | Antigravity |

---

## 1. 架構背景與設計願景 (Context & Objectives)

在過往架構中，量化篩選模型（如金字塔選股器 Pyramid Screener 或生命週期候選池）產生的候選標的 (Candidate Tickers)，若通過質量門檻（Quality Gate），常直接晉升至活躍池 (`status="active"`)，並立即開放自動化下單服務 (`AutomatedTradingService`) 動用實盤資金。

然而，歷史回測（Backtest）容易產生過度擬合 (Overfitting) 或倖存者偏差 (Survivorship Bias)；且即使回測表現優異，進入實時市場時仍可能面臨：
1. **即時市場滑價衝擊 (Execution Slippage)**
2. **短期盤整或假突破誘多 (False Breakouts)**
3. **主力資金成本防線瞬間失守 (Institutional Support Breakdown)**

為解決此痛點，本模組引入 **P2: 影子交易 / 模擬跟單驗證軌道 (Shadow Ledger & Paper Trading Validation Track)**。任何新篩選之標的在動用真金白銀前，必須在真實即時市場中進行為期 7~14 天的影子部位預演，考核其即時獲利能力、回撤控制與主力籌碼結構，考試合格後方可畢業晉升為實盤可交易標的。

```mermaid
flowchart TD
    A["候選股篩選<br/>(Pyramid Screener / Discovery)"] --> B["Quality Gate 品質審查<br/>(Hard Gates + Score >= 6.5)"]
    B -->|通過| C["進入影子交易軌道<br/>(status='shadow')"]
    C --> D["開立影子部位<br/>ShadowLedgerService.open_shadow_position()"]
    D --> E["記錄主力機構支撐<br/>SmartMoneySupportService (AVWAP / POC)"]
    
    subgraph DailyEval ["每日盤後 MTM 與考核心跳 (Celery Beat 16:45 EST)"]
        F["即時市價盯市 (MTM)<br/>mark_to_market()"]
        F --> G["高水位與峰值回撤追蹤<br/>Peak Price & Max Drawdown %"]
        G --> H["主力防線檢驗<br/>Support Breached?"]
        H --> I{"畢業考核門檻<br/>evaluate_graduation()"}
    end
    
    D --> DailyEval
    
    I -->|天數 >= 7天 & 報酬 >= 0%<br/>& 回撤 <= 5% & 主力支撐未破| J["畢業晉升實盤活躍池<br/>status='active' (graduate_position)"]
    I -->|嚴重回撤 (>7.5%) 或<br/>主力防線跌破或逾期未獲利| K["考核失敗淘汰<br/>status='candidate'/'removed' (fail_position)"]
    I -->|觀察期天數未滿| L["維持影子跟單<br/>status='IN_PROGRESS'"]
    
    J --> M["開放實盤自動化下單<br/>AutomatedTradingService (eToro / IBKR)"]
```

---

## 2. 核心元件與資料庫架構 (Core Architecture)

### 2.1 影子部位資料模型 (`shadow_positions`)

影子交易追蹤記錄持久化於資料庫獨立表格 `shadow_positions`，支援 PostgreSQL (生產環境) 與 SQLite (測試環境)：

| 欄位名稱 | 型態 | 說明 |
| :--- | :--- | :--- |
| `id` | UUID / VARCHAR(64) | 影子部位唯一識別碼 (Primary Key) |
| `user_id` | UUID / VARCHAR(64) | 租戶 / 用戶識別碼 |
| `ticker` | VARCHAR(20) | 標的代碼 (如 `NVDA`, `AAPL`) |
| `strategy_name` | VARCHAR(64) | 觸發策略名稱 (如 `lifecycle_admission`, `pyramid_stage1`) |
| `status` | VARCHAR(20) | 部位狀態：`OPEN` (進行中), `GRADUATED` (已畢業), `FAILED` (淘汰), `CLOSED` |
| `entry_date` | TIMESTAMPTZ | 虛擬開倉時間 |
| `entry_price` | NUMERIC(14, 4) | 模擬成交均價（含 0.05% 滑價買入加成） |
| `simulated_quantity` | NUMERIC(14, 4) | 虛擬持倉股數 |
| `allocated_capital` | NUMERIC(14, 2) | 虛擬分配資金規模 (預設 $1,000 美元) |
| `current_price` | NUMERIC(14, 4) | 最新 MTM 市價 |
| `peak_price` | NUMERIC(14, 4) | 持倉期間最高成交價（高水位 High-Water Mark） |
| `peak_pnl_pct` | NUMERIC(8, 4) | 歷史最高未實現報酬率 (%) |
| `unrealized_pnl` | NUMERIC(14, 2) | 當前未實現浮動損益 (USD) |
| `unrealized_pnl_pct` | NUMERIC(8, 4) | 當前未實現浮動損益率 (%) |
| `max_drawdown_pct` | NUMERIC(8, 4) | 持倉期間自峰值之最大回撤幅度 (%) |
| `fees_and_slippage` | NUMERIC(14, 2) | 累計模擬摩擦成本 (0.1% 手續費 + 0.05% 滑價) |
| `institutional_support_price` | NUMERIC(14, 4) | 開倉時計算之主力機構平均成本防線 |
| `support_breached` | BOOLEAN | 是否曾跌破主力機構成本防線 |
| `evaluation_days` | INTEGER | 已觀察有效交易天數 |
| `graduation_date` | TIMESTAMPTZ | 畢業或淘汰時間 |
| `graduation_metrics` | JSONB / TEXT | 畢業/淘汰時之完整指標快照 |
| `notes` | TEXT | 備註與審計資訊 |

---

## 3. 影子交易核心業務邏輯 (`ShadowLedgerService`)

### 3.1 擬真摩擦開倉 (`open_shadow_position`)
開倉時杜絕「零成本理想化」偏差：
- **成交價滑價模型**:
  $$P_{\text{entry}} = P_{\text{market}} \times (1 + \text{slippage\_pct}) \quad (\text{預設滑價 } 0.05\%)$$
- **交易手續費**:
  $$\text{Fee} = \text{AllocatedCapital} \times 0.1\%$$
- **可投資份額**:
  $$Q_{\text{simulated}} = \frac{\text{AllocatedCapital} - \text{Fee}}{P_{\text{entry}}}$$
- **主力籌碼防線錨定**:
  自動調用 [`SmartMoneySupportService`](file:///Users/neohsiung/Work/Projects/investment-advisor/src/services/smart_money_support_service.py) 計算 Anchored VWAP 與 Volume Profile POC，取 $P_{\text{support}} = \max(\text{AVWAP}, \text{POC})$ 寫入部位。
- **標的池狀態聯動**: 將 `ticker_universe` 的狀態更新為 `status="shadow"`，寫入審計日誌。

### 3.2 逐日盯市與動態回撤計算 (`mark_to_market`)
每日或每時段獲取最新市場價格，更新部位指標：
- **未實現損益率**:
  $$\text{PnL\%} = \left(\frac{P_{\text{current}}}{P_{\text{entry}}} - 1\right) \times 100\%$$
- **高水位與峰值回撤**:
  $$P_{\text{peak}} = \max(P_{\text{peak}}, P_{\text{current}})$$
  $$\text{Drawdown}_{\text{current}} = \frac{P_{\text{peak}} - P_{\text{current}}}{P_{\text{peak}}} \times 100\%$$
  $$\text{MaxDrawdown\%} = \max(\text{MaxDrawdown\%}_{\text{prev}}, \text{Drawdown}_{\text{current}})$$
- **主力防線穿透判定**:
  $$\text{if } P_{\text{current}} < P_{\text{support}} \implies \text{support\_breached} = \text{True}$$

### 3.3 畢業考核機制 (`evaluate_graduation`)
對持倉部位執行嚴格的 4 重多維考核：
1. **觀察期門檻**: $\text{evaluation\_days} \ge 7 \text{ 天}$（預設 7~14 天）。
2. **正向報酬率門檻**: $\text{unrealized\_pnl\_pct} \ge 0.0\%$（必須在實盤環境下證明盈利動能）。
3. **回撤容忍上限**: $\text{max\_drawdown\_pct} \le 5.0\%$（若超過 $7.5\%$ 觸發緊急熔斷失敗）。
4. **主力防線完整性**: $\text{support\_breached} == \text{False}$（不可跌破機構主力持倉成本防線）。

---

## 4. 全流程整合與防護 (System Integration)

### 4.1 生命週期整合 (`UniverseLifecycleService`)
- 在 `screen_and_admit_candidates` 中：
  若設定開啟 `universe_require_shadow_validation`（預設支援），新篩選通過的標的不會直接進入 `active`，而是統一納入 `status="shadow"` 並啟動虛擬跟單。
- 在 `run_lifecycle_cycle` 週循環中：
  在主動輪動前執行 `batch_step_and_evaluate()`，提拔合格的影子標的為 `active`，並淘汰失效標的。

### 4.2 實盤下單自動攔截 (`AutomatedTradingService`)
在自動交易決策核心 `evaluate_and_execute_trade` 中增設 **1d. Shadow Validation Gate**：
```python
# 1d. Shadow Validation Gate (P2: 影子交易 / 模擬跟單驗證軌道)
shadow_records = ticker_repo.get_all(user_id=user_id, status="shadow")
if sym_upper in shadow_tickers:
    logger.info(f"Ticker {sym_upper} is in Shadow Validation track. Routing to Shadow Ledger.")
    # 攔截真實券商下單，轉由 ShadowLedgerService 記錄虛擬交易，100% 保護實盤資金
    return await shadow_svc.open_shadow_position(...)
```
若標的處於影子驗證階段，任何買入信號均被自動導向影子帳本進行虛擬增持，絕不向 eToro 或 IBKR 送出真實市場委託單！

### 4.3 Celery 盤後自動化排程 (`src/infrastructure/tasks.py`)
- **任務名稱**: `src.infrastructure.tasks.dispatch_shadow_ledger_eval` / `run_shadow_ledger_eval`
- **排程頻率**: 每個美股交易日收盤後（週一至週五 16:45 EST），透過 Celery Beat 自動觸發
- **執行內容**:
  1. 對全體租戶所有 `OPEN` 影子部位進行即時 MTM 估值更新
  2. 執行畢業條件檢核
  3. 自動將合格標的晉升至實盤活躍池 (`status="active"`)，失敗標的淘汰歸檔

---

## 5. 測試驗證矩陣 (Verification & Testing)

本模組具備 100% 獨立單元測試與跨模組整合測試（位於 [`tests/unit/services/test_shadow_ledger_service.py`](file:///Users/neohsiung/Work/Projects/investment-advisor/tests/unit/services/test_shadow_ledger_service.py)）：

| 測試案例 | 驗證項目 | 驗證結果 |
| :--- | :--- | :--- |
| `test_open_shadow_position_with_slippage_and_friction` | 0.05% 滑價、0.1% 費用扣除、主力支撐鎖定 | ✅ PASS |
| `test_open_shadow_position_idempotent_if_already_open` | 冪等性防護，避免同一標的重複重複建倉 | ✅ PASS |
| `test_mark_to_market_gains_and_peak_drawdown` | 價格上升高水位刷新、回撤 5% 精確計算 | ✅ PASS |
| `test_institutional_support_breach_detection` | 現價跌破主力 AVWAP/POC 時標記 `support_breached` | ✅ PASS |
| `test_evaluate_graduation_in_progress_when_days_insufficient` | 未滿 7 天維持 `IN_PROGRESS` 觀察狀態 | ✅ PASS |
| `test_evaluate_graduation_qualified` | 8 天、獲利達標、低回撤、主力未破評為 `QUALIFIED` | ✅ PASS |
| `test_evaluate_graduation_failed_when_support_breached` | 主力防線失守直接判定 `FAILED` | ✅ PASS |
| `test_graduate_position_promotes_to_active` | 畢業關閉影子部位並晉升標的池為 `active` | ✅ PASS |
| `test_fail_position_demotes_to_candidate` | 淘汰關閉影子部位並降級為 `candidate` | ✅ PASS |
| `test_batch_step_and_evaluate` | 多標的批次評估、合格者自動晉升、進行中保持 | ✅ PASS |
| `test_automated_trading_service_intercepts_shadow_ticker_buy` | 實盤下單自動攔截轉入影子追蹤，實盤資金零風險 | ✅ PASS |
| `test_universe_lifecycle_screen_and_admit_routes_to_shadow` | 生命週期新標的自動分流至影子驗證管道 | ✅ PASS |
| `test_run_shadow_ledger_eval_task` | Celery 盤後排程工作正確執行批次 MTM 與晉升 | ✅ PASS |
