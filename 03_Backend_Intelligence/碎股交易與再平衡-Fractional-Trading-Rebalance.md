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
# BUY 模式：確保金額為兩位小數
if action == "BUY":
    amount_usd = round(amount, 2)
# SELL 模式：確保股數為 0.01 精度
elif action == "SELL":
    shares = round(quantity, 2)
```

---

## 自動再平衡機制 (Automated Rebalancing)

再平衡由 `SentinelService` (哨兵服務) 自動執行，旨在防止單一持倉過重 (Concentration Risk)。

### 1. 偵測階段 (Detection Phase)
在 `process_tick` 循環中，哨兵會調用 `_check_allocation_drift`：
- **觸發閾值**: `max_single_position_weight` (預設 25.0%)。
- **目標權重**: 觸發後，系統會嘗試將該部位降至 `max_weight * 0.9` (緩衝區設計，避免頻繁觸發)。
- **計算公式**: 
  `usd_to_sell = (current_weight - target_weight) * total_portfolio_value`
  `shares_to_sell = round(usd_to_sell / current_price, 2)`

### 2. 執行階段 (Execution Phase)
偵測到的 triggers 會傳遞給 `_handle_rebalance_logic`：
- 僅執行 `sell_quantity >= 0.01` 的訂單。
- 透過 `AutomatedTradingService` 進行異步執行。
- 記錄詳細日誌以便審計。

---

## 配置設定 (Configuration)

相關參數儲存於 `settings` 表中，可透過 `SettingsService` 調整：

- `max_single_position_weight`: 單一持倉最大百分比 (例如 `20.0` 代表 20%)。
- `preferred_broker`: 設定為 `etoro` 以啟用碎股邏輯，或 `mock` 進行測試。

## 基礎設施集成 (Infrastructure Integration)

### n8n Webhook
- **Heartbeat**: n8n 透過 `/webhook/heartbeat` 定期觸發 Sentinel 掃描。
- **Market Alert**: 外部訊號觸發 `/webhook/market-alert` 立即啟動 EventAnalysisWorkflow。

---

## 常見問題 (FAQ)
- **為什麼不使用 100% 賣出？** 再平衡是為了「修正偏離」，而非完全平倉，除非該標的已不符合策略。
- **eToro 最低買入限制？** 系統會自動記錄 eToro 的買入失敗日誌，若金額不足 $50，訂單將被券商拒絕，系統會捕獲該異常。
