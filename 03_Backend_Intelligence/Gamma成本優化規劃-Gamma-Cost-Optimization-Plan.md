# Gamma 成本優化規劃 (Gamma Cost Optimization Plan)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-05-01 | v1.0 | 初版：制定 LLM 成本控制與最佳化策略 | Antigravity |

---

## 📋 概覽 (Overview)

本文件概述 **Gamma 策略** 的核心目標與技術路徑。Gamma 策略旨在將系統的每週 LLM 總支出嚴格控制在 **$20 USD 以內**，同時不損害核心交易指令與總經分析的品質。本計畫聚焦於降低高頻調用（如每日摘要、常規意圖分類）的成本。

## 📊 現況分析 (Current State)

目前系統採用 4-Tier 認知分層架構，分配如下：

| 層級 (Tier) | 認知對應 | 典型模型 | 成本估算 ($/MTok) |
| :--- | :--- | :--- | :--- |
| **Nano (反射)** | System 0 | `openai/gpt-4o-mini` | $0.15 In / $0.60 Out |
| **Fast (快思)** | System 1 | `google/gemini-flash-2.0` | $0.07 In / $0.30 Out |
| **Smart (慢想)** | System 2 | `google/gemini-pro-1.5` | $1.25 In / $5.00 Out |
| **Advanced (深思)** | System 2+ | `anthropic/claude-3-5-sonnet` | $3.00 In / $15.00 Out |

## ⚖️ 認知分層權重 (Complexity Detector Weights)

當前 `SemanticComplexityDetectorV2` 的特徵權重配置如下，直接影響請求升級至高成本 Tier 的機率：
- `structural`: 0.05
- `semantic`: 0.15
- `temporal`: 0.10
- `numerical`: 0.10
- `domain`: 0.25
- `intent`: 0.30
- `context`: 0.05

## 🚀 優化策略 (Optimization Strategies)

為達成預算目標，我們將在未來的迭代中推進以下三項主要策略：

### 1. Semantic Cache Hit Rate 提升
- **現況**: 目前依賴標準的 TTL 快取。
- **行動**: 擴大 `LoggingLLMGateway` 的語意快取 (Semantic Caching) 覆蓋範圍。對於相似度極高（例如 > 95%）的例行性查詢（如每日市場摘要查詢），直接返回快取結果，完全免除 API 調用成本。

### 2. Prompt Compression (提示詞壓縮)
- **現況**: `CouncilService` 辯論輪次中會攜帶大量完整的歷史上下文。
- **行動**: 導入提示詞壓縮技術。在進入下一輪辯論前，由低成本模型 (Nano/Fast) 先行提煉關鍵論點，大幅降低傳入 Smart/Advanced 模型的 Input Token 數量。

### 3. 動態 Tier 降級 (Dynamic Tier Downgrade)
- **現況**: 預算守衛 (`BudgetAwareModelRouter`) 僅在預算耗盡時進行全局降級。
- **行動**: 實作漸進式降級。根據每週預算的**消耗速率 (Burn Rate)** 提早介入。例如，若週三已消耗 60% 預算，則將非關鍵的 Agent (如 `SentimentAgent`) 動態降級至更便宜的 Tier，而保留預算給 `CIOAgent`。

## 📈 成本追蹤基準 (Baseline Metrics)

優化成效將以以下 KPI 為衡量基準：
- **Cache Hit Rate**: 目標提升至 30% 以上。
- **Avg Cost / Request**: 目標降低 15%。
- **Weekly Total Spend**: 嚴格低於 $20 USD (`LLM_WEEKLY_BUDGET_USD=20.0`)。

## 🔗 相關連結 (Related Links)
- [LLM 成本追蹤與模型分層](LLM成本追蹤與模型分層-LLM-Cost-Tracking)
- [企業級 LLM 路由與容錯](企業級LLM路由與容錯-Enterprise-LLM-Routing)
