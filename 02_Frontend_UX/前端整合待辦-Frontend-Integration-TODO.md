# 前端整合待辦清單 (Frontend Integration TODO)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-05-01 | v1.0 | 初版：彙整 Phase 1-6 後端已就緒之新功能 | Antigravity |

---

## 📋 概覽

本文件列出後端 API 已經實作完成並經過測試，但前端尚未實作對接或視覺化呈現的功能項目。前端開發團隊可依此清單進行後續開發。

## 🚀 待辦項目清單

- [ ] **Allocation Drift Dashboard**
  - **說明**: 後端 `SentinelService._check_allocation_drift()` 已具備偵測投資組合權重偏移的能力。
  - **前端需求**: 需在儀表板新增「偏移警示視覺化面板」，顯示目標權重與實際權重的差異。
  - **後端關聯**: `src/services/sentinel_service.py`

- [ ] **LLM Cost Dashboard**
  - **說明**: 後端 `WeeklyCostReportService` 已能計算每週 LLM 消耗成本並判斷預算健康度。
  - **前端需求**: 需在設定或分析頁面整合「週報表顯示」，以圖表呈現當前週期的花費與預算上限。
  - **後端關聯**: `src/services/weekly_cost_report_service.py`

- [ ] **Telegram Integration Settings**
  - **說明**: 後端 `TelegramAdapter` 已經就緒，支援從使用者的設定中讀取 Bot Token 與 Chat ID。
  - **前端需求**: 需在「設定 (Settings)」頁面新增 Telegram 相關的設定欄位，供使用者輸入並儲存其 Token 與 Chat ID。
  - **後端關聯**: `src/adapters/telegram_adapter.py` / `src/services/settings_service.py`

- [ ] **Active Positions & Market Value**
  - **說明**: 後端 `TransactionService.get_active_positions()` 已更新，現在會正確回傳各部位的 `market_value`。
  - **前端需求**: 需在「投資組合 (Portfolio)」頁面更新部位列表的顯示邏輯，加入市值 (Market Value) 欄位。
  - **後端關聯**: `src/services/transaction_service.py`
