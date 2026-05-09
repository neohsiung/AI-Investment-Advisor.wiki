# 2026 系統技術債審計報告 (System Audit Report 2026)

| Date | Version | Status | Author |
| :--- | :--- | :--- | :--- |
| 2026-05-09 | v1.0 | **FINALIZED** | Antigravity |

---

## 📋 審計摘要 (Executive Summary)

本報告針對 PAD Task Board 中的 9 項「調研/審計」任務進行技術深度分析。目的是在不變動核心架構的前提下，釐清設計意圖、潛在風險與未來優化方向。

This report provides a technical analysis of 9 "Audit/Investigation" tasks from the PAD Task Board. The goal is to clarify design intent, identify risks, and outline future optimizations without disruptive architectural changes.

---

## 🔍 詳細審計結果 (Detailed Audit Results)

### T1: ReadwiseProvider 介面統一 (Interface Alignment)
- **[TW]** `ReadwiseProvider` 主要用於非結構化知識（文章、筆記）的攝取，其輸出格式為文摘而非實時行情。現狀：**不建議**繼承 `MarketDataProvider`。兩者職責 (Market Data vs. Knowledge Ingestion) 不同。
- **[EN]** `ReadwiseProvider` is designed for unstructured knowledge ingestion. **Conclusion**: Do NOT inherit `MarketDataProvider` as their responsibilities (Market Data vs. Knowledge Ingestion) are fundamentally different.

### T2: TradeIngestor 棄用風險 (Deprecation Risk)
- **[TW]** 經查 `src/data/ingestor.py` 已無任何核心代碼引用。系統已全面遷移至基於 `strategies.py` 的裝飾器模式。**建議**：可安全移除或移動至 `archive/`。
- **[EN]** Audit confirms `src/data/ingestor.py` is unreferenced. System has fully migrated to the decorator pattern in `strategies.py`. **Action**: Safe to delete or archive.

### T4: 提供者優先級矩陣 (Priority Matrix)
- **[TW]** 優先級由 `SettingsAwareModelRouter` 根據用戶設定與 Tier 級別動態決定。優先級順序：(1) 用戶指定專屬模型 -> (2) Tier 預設模型 -> (3) 系統全域備援模型。
- **[EN]** Priorities are determined by `SettingsAwareModelRouter`. Order: (1) User-specific settings -> (2) Tier-default configuration -> (3) Global system fallback.

### T5: Polygon 備援監控 (Polygon Fallback Monitoring)
- **[TW]** 目前 v3 → v2 → prev_close 的三層降級缺乏計數器。**建議方案**：在 `PolygonProvider` 中實作一個 `fallback_counter`，若一小時內觸發次數 > 100，則透過 `SensoryAgent` 發送「API 降級告警」。
- **[EN]** Current 3-tier fallback lacks observability. **Proposal**: Implement a `fallback_counter` in `PolygonProvider`. Trigger an alert via `SensoryAgent` if failures > 100/hr.

### T6: AlphaEngineer Stub 狀態 (Stub Analysis)
- **[TW]** `system_engineer_agent.py` 目前使用 random 模擬回測。**判定**：在生產環境中應保留此行為，直到 `BacktestRunner` 整合真實引擎（如 VectorBT）。目前 stub 具備完整的 logging 鏈結，不影響系統穩定。
- **[EN]** `system_engineer_agent.py` uses random simulation for backtesting. **Decision**: Maintain current stub behavior until a real engine (e.g., VectorBT) is integrated. Stubs are functionally complete for the current agent swarm.

### T9: CIO Ticker Data 用途 (Ticker Data Usage)
- **[TW]** `ticker_data` 用於「標準模式」的數據聚合，而 `council_transcript` 用於「評議模式」。系統保留雙軌制以兼容不同複雜度的決策路徑。
- **[EN]** `ticker_data` is used for "Standard Mode" aggregation, while `council_transcript` is for "Council Mode". The dual-path architecture exists for flexibility across different decision complexities.

### T10: PortfolioGuard 實作分析 (Implementation Audit)
- **[TW]** 原實作使用脆弱的 Regex (T20 已修復)。邏輯層面：該組件負責對 AI 生成的文字報告進行「最後防線」式的權重校準，確保發送到用戶端的報告符合風控上限。
- **[EN]** Original implementation was regex-fragile (Fixed in T20). **Logic**: It acts as the "Last Line of Defense" to calibrate AI-generated weights before user delivery.

### T15: 價格退回計劃 (Price Fallback Strategy)
- **[TW]** `_get_current_price` 在無報價時回傳 `None`。**優化建議**：若 `get_quote` 失敗，應嘗試從 `get_positions` 獲取最後成交價 (Last Price)，若皆無則標記為「價格不可靠」並跳過交易。
- **[EN]** Currently returns `None` on quote failure. **Recommendation**: Fallback to `get_positions` last price. If both fail, mark as "Price Unreliable" and skip the trade.

### T19: TF-IDF sklearn 建議 (TF-IDF Migration)
- **[TW]** 目前 `RiskKeywordService` 使用自實作的簡易 Counter。考慮到系統資源與對 N-gram 的需求：**建議**繼續使用自實作版本以避免引入大型依賴 (sklearn)，但應增加 N-gram 支援（T19 已在代碼中增加 Bigram 邏輯）。
- **[EN]** Currently using a custom lightweight Counter. **Recommendation**: Stay with custom implementation to avoid heavy dependencies like `sklearn`. Support for Bigrams has been added to the custom logic.

---

## 📈 下一步行動 (Next Steps)

1. **[T2]** 執行 `rm src/data/ingestor.py`
2. **[T5]** 將備援監控納入 Q3 路線圖
3. **[T15]** 在下一版本更新 `_get_current_price` fallback 邏輯
