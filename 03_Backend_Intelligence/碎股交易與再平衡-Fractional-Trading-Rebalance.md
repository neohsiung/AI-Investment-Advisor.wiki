# 碎股交易與自動再平衡 (Fractional Trading & Automated Rebalancing)

## 概述 (Overview)
本系統專為支持 eToro 等提供碎股 (Fractional Shares) 交易的券商而設計。與傳統以「股」為最小單位的交易不同，碎股交易允許系統以金額 (USD) 進行買入，並以極小單位 (0.01 股) 進行賣出。這對於精確的資產配置 (Asset Allocation) 與風險管理至關重要。

## 碎股交易邏輯 (Fractional Trading Logic)

### 1. 交易模式與精度 (Modes & Precision)
系統在 `AutomatedTradingService` 中強制執行以下精度規則，以確保符合券商規範並減少訂單被拒絕的風險：

| 交易動作 (Action) | 定價模式 (Sizing Mode) | 精度要求 (Precision) | 說明 |
| :--- | :--- | :--- | :--- |
| **BUY (買入)** | `AMOUNT_USD` | 2 位小數 (0.01 USD) | 以美金金額下單，確保符合最低買入限制 (e.g. eToro $10/$50)。 |
| **SELL (賣出)** | `UNIT_SHARES` | 2 位小數 (0.01 Units) | 以股數下單，支持碎股平倉。 |

### 2. 執行守門員 (Execution Guard)
所有交易請求必須通過 `AutomatedTradingService.evaluate_and_execute_trade`。該服務會自動根據 `OrderSizingMode` 進行四捨五入處理：

```python
# BUY 模式：確保金額為兩位小數且檢核 min_trade_amount ($10.0)
if action == "BUY":
    amount_usd = round(amount, 2)
# SELL 模式：確保股數為 0.01 精度
elif action == "SELL":
    shares = round(quantity, 2)
```

---

## 雙軌再平衡機制 (Dual-Track Rebalancing Architecture)

系統採取「動態防禦（即時）」與「自主最佳化（定期）」雙軌並行機制：

```mermaid
flowchart TD
    subgraph Track1["軌道一：哨兵集中度即時防禦 (Sentinel Real-Time Drift)]"]
        Tick["Sentinel 15分鐘巡檢]"] --> DriftCheck{"單一部位 > max_single_position_weight (25%)？}"}
        DriftCheck -- "是" --> Trim["調節過重部位至 0.9*max_weight<br/>(防禦性減碼，防止黑天鵝)]"]
        DriftCheck -- "否" --> Healthy["維持部位]"]
    end

    subgraph Track2["軌道二：置信度驅動自主再平衡 (Weekly Confidence Rebalance)]"]
        Beat["Celery Beat 每週一 09:35 EST<br/>weekly-confidence-rebalance]"] --> Opt["TickerUniverseService.optimize_allocations()<br/>- 清除舊 targets<br/>- 依信心度計算 Top 8 目標權重 (各 ~11.7%-12.1%)]"]
        Opt --> Weights["_get_current_weights()<br/>錨定 tradable_capital ($500) 授權上限]"]
        Weights --> Plan["ConfidenceRebalanceService.get_rebalance_plan()]"]
        
        Plan --> Filter{"【下單物理門檻過濾】<br/>abs(delta_amount) < min_trade_amount ($10)？}"}
        Filter -- "是" --> Drop["略過微幅碎單 (零磨損)]"]
        Filter -- "否" --> GenTrade["生成有效調倉訂單 (≥ $10)]"]
        
        GenTrade --> Step1["步驟 1：先賣 (Sells First)<br/>- 清算 11 檔 candidate 出池部位 (Target=0%)<br/>- 調節超配標的]"]
        Step1 --> FreedCash["釋放可動用現金流]"]
        FreedCash --> Step2{"轉倉機會成本判斷<br/>ΔScore ≥ 2.0 或 Score ≥ 8.0？}"}
        Step2 -- "是" --> Buy["步驟 2：後買 (Buys)<br/>依信心加權買入 Top 8 核心標的]"]
        Step2 -- "否" --> CashBuffer["保留現金緩衝]"]
    end
```

### 1. 軌道一：哨兵集中度即時防禦 (Sentinel Drift Protection)
在 `process_tick` 循環中，哨兵調用 `_check_allocation_drift`：
- **觸發閾值**: `max_single_position_weight` (預設 25.0%)。
- **目標權重**: 觸發後降至 `max_weight * 0.9` 緩衝區。
- **計算公式**: `shares_to_sell = round(((current_weight - target_weight) * total_portfolio_value) / current_price, 2)`。

### 2. 軌道二：置信度驅動自主再平衡 (`ConfidenceRebalanceService`)
每週一定期執行全組合優化，專為 **$500 受託資本** 與 **eToro $10 最小委託限制** 嚴格調校：
- **$500 資本單一母體**: 資產總值與持倉比例計算一律受 `tradable_capital` 鉗制，杜絕帳戶總資產（$1,267）導致的計算膨脹。
- **$10 最小下單門檻強制過濾**: 在 `get_rebalance_plan` 中直接檢查 `abs(delta_amount) < min_trade_usd ($10)`，過濾微幅碎單（例如 NVDA 微調 $5.15、MSFT 微調 -$4.60），消除券商拒單與摩擦手續費。
- **非活躍標的自動平倉**: 檢查當前持倉中未列於 Top 8 active 目標的標的（已轉為 candidate），自動生成 `target_weight = 0.0` 的平倉賣單（實測 12 筆平倉單金額均介於 $12.55 ~ $167.95，全數大於 $10）。
- **先賣後買執行流**: 嚴格先清算釋放流動性，再以釋出資金依機會成本買入不足部位。

---

## 配置設定 (Configuration Registry)

相關參數儲存於 `settings` 表中，可透過 [系統設定操作手冊](LLM系統設定操作手冊-LLM-Settings-User-Guide) 調整：

| 參數鍵名 | 設定值 | 說明 |
| :--- | :---: | :--- |
| `tradable_capital_usd` | `500.0` | 受託法定資本上限（不可分性計算之母體） |
| `universe_max_active_tickers` | `8` | 活躍龍頭持倉上限（每檔部位自然提升至 $55~$65） |
| `alloc_min_position` | `0.08` | 最小單一部位 8%（$40），確保調倉訂單 $\ge \$10$ |
| `alloc_max_position` | `0.20` | 最大單一部位 20%（$100），分散單一個股風險 |
| `target_cash_ratio` | `0.10` | 保留 10% 現金緩衝（$50），90% 資金捕捉 Alpha |
| `min_trade_amount` | `10.0` | eToro 美股現貨最低下單金額門檻 |
| `preferred_broker` | `etoro` | 設定為 `etoro` 啟用實盤碎股邏輯 |

---

## 常見問題 (FAQ)

- **Q: 為什麼每週再平衡會自動賣出不在池內的股票？**
  - A: 標的池經 `QualityGateService` 審查後，弱勢標的會降級為 `candidate` 或 `removed`。`ConfidenceRebalanceService` 會自動將其目標權重設為 `0.0` 並產生平倉委託，將資金集中於 Top 8 活躍龍頭。
- **Q: eToro 最低買入限制為何？**
  - A: eToro 美股現貨最低買入與賣出單筆金額為 **$10 USD**。系統已在 `get_rebalance_plan` 與 `AutomatedTradingService` 雙重內嵌門檻檢查，金額不足 $10 的微幅調倉會被自動略過，確保送出訂單 100% 合規。
- **Q: $500 規模下如何避免調倉金額太小？**
  - A: 透過收斂至 8 檔活躍標的（單一部位 $55~$65），任何常態部位更替或停損清算金額均為 $50 以上，徹底克服 $10 最小顆粒度的不可分性問題。
