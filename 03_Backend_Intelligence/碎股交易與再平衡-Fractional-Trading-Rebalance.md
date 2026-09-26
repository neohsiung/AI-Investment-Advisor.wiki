---
title: 碎股交易與再平衡 (Fractional Trading & Rebalance)
description: 雙軌再平衡架構、券商最低單限制與微型資本最佳化調倉機制
tags: [trading, rebalance, fractional, etoro, risk, portfolio]
version: 2.0.0
created: 2026-08-15
updated: 2026-09-24
---

# ⚖️ 碎股交易與再平衡 (Fractional Trading & Rebalance)

系統專為支援美股碎股交易（Fractional Shares）與不同資產規模之自動調倉而設計。為兼顧「即時風險防禦」與「週期多因子優化」，架構採用**雙軌再平衡機制 (Dual-Track Rebalancing Architecture)**。

---

## 雙軌再平衡機制架構 (Dual-Track Architecture)

```mermaid
flowchart TD
    subgraph Track1["軌道一：哨兵集中度即時防禦 (Sentinel Real-Time Drift)]"]
        Tick["Sentinel 15分鐘巡檢]"] --> DriftCheck{"單一部位 > max_single_position_weight (25%)？}"}
        DriftCheck -- "是" --> Trim["調節過重部位至 0.9*max_weight<br/>(防禦性減碼，防止黑天鵝)]"]
        DriftCheck -- "否" --> Healthy["維持部位]"]
    end

    subgraph Track2["軌道二：置信度驅動自主再平衡 (Weekly Confidence Rebalance)]"]
        Beat["Celery Beat 每週排程<br/>weekly-confidence-rebalance]"] --> Opt["TickerUniverseService.optimize_allocations()<br/>- 依信心度計算活躍標的目標權重]"]
        Opt --> Weights["_get_current_weights()<br/>錨定 tradable_capital 授權上限]"]
        Weights --> Plan["ConfidenceRebalanceService.get_rebalance_plan()]"]
        
        Plan --> Filter{"【下單物理門檻過濾】<br/>abs(delta_amount) < min_trade_amount ($10)？}"}
        Filter -- "是" --> Drop["略過微幅碎單 (零磨損)]"]
        Filter -- "否" --> GenTrade["生成有效調倉訂單 (≥ $10)]"]
        
        GenTrade --> Step1["步驟 1：先賣 (Sells First)<br/>- 清算 candidate / removed 出池部位 (Target=0%)<br/>- 調節超配標的]"]
        Step1 --> FreedCash["釋放可動用現金流]"]
        FreedCash --> Step2{"轉倉機會成本判斷<br/>ΔScore ≥ 2.0 或 Score ≥ 8.0？}"}
        Step2 -- "是" --> Buy["步驟 2：後買 (Buys)<br/>依信心加權買入核心活躍標的]"]
        Step2 -- "否" --> CashBuffer["保留現金緩衝]"]
    end
```

### 1. 軌道一：哨兵集中度即時防禦 (Sentinel Drift Protection)
在 `process_tick` 循環中，哨兵調用 `_check_allocation_drift`：
- **觸發閾值**: `max_single_position_weight` (預設 25.0%)。
- **目標權重**: 觸發後降至 `max_weight * 0.9` 緩衝區。
- **計算公式**: `shares_to_sell = round(((current_weight - target_weight) * total_portfolio_value) / current_price, 2)`。

### 2. 軌道二：置信度驅動自主再平衡 (`ConfidenceRebalanceService`)
週期性執行全組合優化，專為**券商最低委託限制（如 eToro $10 美元）**與**可交易資本上限**嚴格調校：
- **可交易資本單一母體**: 資產總值與持倉比例計算一律受 `tradable_capital` 鉗制，確保部位與下單計算受限於授權資金範圍，杜絕溢出風險。
- **最小下單門檻強制過濾**: 在 `get_rebalance_plan` 中直接檢查 `abs(delta_amount) < min_trade_usd`（例如 $10），過濾微幅碎單，消除券商拒單與摩擦手續費。
- **非活躍與淘汰部位主動清倉**: 檢查當前持倉中未列於活躍標的目標的部位（已轉為 candidate 或 removed）或市值低於 `alloc_prune_micro_threshold_usd`（預設 $30）之碎片持倉，自動標記為 `is_pruned = true` 並生成 `target_weight = 0.0` 的平倉賣單，主動騰出流動性。
- **先賣後買執行流**: 嚴格先清算釋放流動性，再以釋出資金依機會成本買入不足部位。

### 3. 高訊驅動主動資本置換 (`reclaim_capital_for_buy`)
當市場盤中或掃描時出現極高置信度之買入機會（例如置信度評分 $\ge 8.5$），但帳戶可用現金不足以支付目標下單金額時：
1. **逆向排序末位部位**：系統即時掃描當前持倉，依「置信度評分由低至高」、「淘汰/微型持倉優先」之原則建立資本置換候選隊列。
2. **計算最低必要平倉額**：僅平倉必要之末位資產（避免過度殺跌），平倉所得資金直接滿足新進高置信度標的買入。
3. **無縫串接實盤執行**：支援預先規劃（Dry-Run）與即時執行（`execute = True`），徹底消除「看得到買不到」的現金機會成本流失。

---

## 配置設定 (Configuration Registry)

相關參數儲存於 `settings` 表中，可透過 [系統設定操作手冊](LLM系統設定操作手冊-LLM-Settings-User-Guide) 調整：

| 參數鍵名 | 建議預設值 | 說明 |
| :--- | :---: | :--- |
| `tradable_capital_usd` | 依配置 | 受託法定資本上限（不可分性計算之母體） |
| `alloc_max_holdings` | `10` | 組合最大核心持倉數（Top-K 集中化，排除碎屑部位） |
| `alloc_prune_micro_threshold_usd` | `30.0` | 微型碎片主動清倉門檻（美元，低於此值且目標為 0 優先清倉） |
| `universe_max_active_tickers` | `8` | 活躍標的持倉上限（避免微型資本過度分散） |
| `alloc_min_position` | `0.08` | 最小單一部位 8%，確保調倉訂單具備流動性 |
| `alloc_max_position` | `0.20` | 最大單一部位 20%，分散單一個股風險 |
| `target_cash_ratio` | `0.10` | 保留 10% 現金緩衝，其餘資金捕捉 Alpha |
| `min_trade_amount` | `10.0` | 券商美股現貨最低下單金額門檻 |
| `preferred_broker` | `etoro` | 設定為 `etoro` 啟用實盤碎股邏輯 |

---

## 常見問題 (FAQ)

- **Q: 為什麼每週再平衡會自動賣出不在池內的股票？**
  - A: 標的池經 `QualityGateService` 審查後，弱勢標的會降級為 `candidate` 或 `removed`。`ConfidenceRebalanceService` 會自動將其目標權重設為 `0.0` 並產生平倉委託，將資金集中於活躍核心標的。
- **Q: 券商最低買入限制為何？**
  - A: 以 eToro 美股現貨為例，最低單筆委託為 **$10 USD**。系統已在 `get_rebalance_plan` 與 `AutomatedTradingService` 雙重內嵌門檻檢查，金額不足 $10 的微幅調倉會被自動略過，確保送出訂單 100% 合規。
- **Q: 小額或微型資本規模下如何避免調倉金額太小？**
  - A: 透過收斂活躍持倉上限（例如 6 ~ 8 檔），拉大單一部位權重，確保常態調倉或再平衡金額皆可順利跨越券商最低委託門檻。

---

## 🔗 相關頁面 (Related)

- [資本上限政策](資本上限政策-Capital-Policy)
- [標的池品質把關與生命週期](標的池品質把關與生命週期-Ticker-Universe-Lifecycle)
- [哨兵與風控服務](哨兵與風控服務-Sentinel-Risk-Services)
