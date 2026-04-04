# LLM 成本追蹤與模型分層 (LLM Cost Tracking & Model Tiering)

> **繁體中文 (Traditional Chinese) | English**

## 1. 概覽 (Overview)

為了在維持分析品質的同時優化 API 支出（目標預算控制在每週 $20 USD 以內），系統導入了 **4 層模型分層架構 (4-Tier Architecture)** 與 **規則式動態路由 (CouncilTierRouter)**。

### 核心原則

- **情境導向**: 簡單任務（意圖分類、簡單萃取）使用低成本模型。
- **動態升級**: 在市場高波動 (VIX > 25) 或深度辯論時，自動升級至高階模型。
- **預算守衛**: 超過預算限額時執行自動降級 (Downgrade)。

---

## 2. 模型分層定義 (4-Tier Definition)

| 層級 (Tier) | 認知對應 (Cognition) | 模型 (Provider/Model) | 成本 (Est. MTok) |
| :--- | :--- | :--- | :--- |
| **Nano (反射)** | System 0 | `openai/gpt-4o-mini` | $0.15 (In) / $0.60 (Out) |
| **Fast (快思)** | System 1 | `google/gemini-flash-1.5` | $0.07 (In) / $0.30 (Out) |
| **Smart (慢想)** | System 2 | `google/gemini-pro-1.5` | $1.25 (In) / $5.00 (Out) |
| **Advanced (深思)** | System 2+ | `anthropic/claude-3-5-sonnet` | $3.00 (In) / $15.00 (Out) |

---

## 3. 元件 Tier 分配表 (Component Allocation)

| 元件類型 | 元件名稱 | 分配 Tier | 理由 |
| :--- | :--- | :--- | :--- |
| **NLP 基礎** | `IntentClassifier` | **Nano** | 純分類任務 |
| **資訊萃取** | `ActionExtractorAgent` | **Nano** | 結構化數據轉換 |
| **基礎服務** | `RiskKeywordService` | **Nano** | 關鍵字識別 |
| **記憶管理** | `ChannelMemoryManager` | **Nano** | 記憶壓縮與歸檔 |
| **分析代理** | `SentimentAgent` | **Fast** | 摘要與情緒判斷 |
| **協調中心** | `CouncilService` | **Fast (Default)** | 標準辯論流程 |
| **哨兵系統** | `SentinelAgent` | **Smart** | 路由可靠性關鍵 |
| **復盤系統** | `ExperienceReplay` | **Smart** | 需理解複雜歷史邏輯 |
| **戰略中心** | `CIOAgent` | **Advanced** | 最終投資指令潤飾 |

---

## 4. 路由與追蹤架構 (Routing & Tracking Architecture)

### 4.1 雙層路由器

系統使用組合模式 (Composition) 處理路由：

1. **`CouncilTierRouter` (情境感知)**: 根據 VIX、主題關鍵字、辯論輪次選擇目標 Tier 字符串。
2. **`BudgetAwareModelRouter` (配置映射)**: 將 Tier 字符串映射為具體的 `LLMConfig`，並檢查剩餘預算。 (路徑: `src/infrastructure/llm/budget_aware_model_router.py`)

### 4.2 成本記錄循環 (The Feedback Loop)

```mermaid
graph LR
    A[CouncilService] --> B(ITierRouter)
    B --> C[LLMGateway]
    C --> D{LoggingProxy}
    D --> E[(PostgreSQL)]
    D --> F[OpenRouter API]
    E --> G[Budget Dashboard]
```

1. **攔截**: `LoggingLLMGateway` 攔截所有 LLM 調用。
2. **記錄**: 提取 `usage.total_tokens` 並存入 `llm_calls` 數據表。
3. **統計**: 每週任務開始前，`SettingsService` 讀取累計支出。
4. **反應**: 若累計支出 > `$THRESHOLD`，路由器自動將所有請求限制在 Fast 以下。

---

## 5. 工程實作參考 (Engineering Checklist)

- **環境變數**: 需在 `.env` 設定 `MODEL_TIER_NANO`, `MODEL_TIER_FAST` 等。
- **介面實作**: 新的路由器必須繼承 `ITierRouter` 抽象基類。
- **單元測試**: 確保 `test_council_tier_router.py` 涵蓋邊界條件。
