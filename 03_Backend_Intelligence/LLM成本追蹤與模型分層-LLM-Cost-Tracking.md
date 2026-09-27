# LLM 成本追蹤與模型分層 (LLM Cost Tracking & Model Tiering)

### 版本紀錄 (Version History)
| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-04-18 | v3.1 | **自動備援與使用追蹤 (Fallback & Usage)**：導入 `TierAccessDeniedError` 自動降級與 `429` 技術性備援機制；新增 `check_llm_usage.py` 監控工具與本地 SQLite 韌性支援。 | Antigravity |
| 2026-04-06 | v3.0 | **ITierRouter Strategy Pattern + infra 遷移**：`BudgetAwareModelRouter` 移至 `src/infrastructure/llm/`；Tier 任務分配全面調整 (downgrade intensive tasks)；`LoggingLLMGateway` 全面 `async def chat()`；修復 `AI_PROVIDER` env var 測試洩漏。 | Antigravity |
| 2026-03-20 | v2.0 | `CouncilTierRouter` + 4-Tier 架構初版。 | Antigravity |

> **繁體中文 (Traditional Chinese) | English**

---

## 1. 概覽 (Overview)

為在維持分析品質的同時優化 API 支出（目標預算控制在每週 **$20 USD** 以內），系統導入：
- **4 層模型分層架構 (4-Tier Architecture)**
- **ITierRouter 策略模式 (Strategy Pattern)** — 可插拔路由器抽象介面
- **BudgetAwareModelRouter** — 預算守衛與 Tier→Model 映射（v9.0 移至 infra 層）

### 核心原則
- **情境導向**: 簡單任務使用低成本模型，複雜推理升級至高階模型。
- **動態升級**: 市場高波動 (VIX > 25) 或深度辯論時，自動升級 Tier。
- **預算守衛**: 超過週預算限額時自動降級至 Fast 以下。
- **非同步優先**: `LoggingLLMGateway.chat()` 為 `async def`，所有 LLM 調用非阻塞。

---

## 2. 模型分層定義 (4-Tier Definition)

| 層級 (Tier) | 認知對應 | 典型模型 (via OpenRouter) | 成本估算 ($/MTok) |
| :--- | :--- | :--- | :--- |
| **Nano (反射)** | System 0 | `openai/gpt-4o-mini` | $0.15 In / $0.60 Out |
| **Fast (快思)** | System 1 | `google/gemini-flash-2.0` | $0.07 In / $0.30 Out |
| **Smart (慢想)** | System 2 | `google/gemini-pro-1.5` | $1.25 In / $5.00 Out |
| **Advanced (深思)** | System 2+ | `anthropic/claude-3-5-sonnet` | $3.00 In / $15.00 Out |

---

## 3. ITierRouter Strategy Pattern (v9.0 新架構)

```mermaid
graph TB
    subgraph "Application Layer (src/services/)"
        CS["CouncilService]]]]"]
        SS["SentinelService]]]]"]
    end

    subgraph "Infrastructure Layer (src/infrastructure/llm/)"
        ITR(["《interface》\nITierRouter\n.select_tier(context) → str"])
        CTR["CouncilTierRouter\n(情境感知)]]]]"]
        BAMR["BudgetAwareModelRouter\n(預算守衛)\nbudget_aware_model_router.py]]]]"]
        LLM["LoggingLLMGateway\n(async def chat)\nllm_gateway.py]]]]"]
        LLMRouter["LLMRouter\nllm_router.py]]]]"]
    end

    CS & SS -->|inject ITierRouter| CTR
    CTR -.->|implements| ITR
    CTR -->|Tier String| BAMR
    BAMR -->|LLMConfig| LLM
    LLM -->|usage.total_tokens| DB[("llm_calls\nPostgreSQL")]
    LLM --> OR["OpenRouter API]]]]"]
    BAMR -.->|config lookup| LLMRouter
    DB --> BD["Budget Dashboard]]]]"]
```

### 3.1 雙層路由器說明

1. **`CouncilTierRouter`（情境感知）**: 根據 VIX、主題關鍵字、辯論輪次選擇目標 Tier string。實作 `ITierRouter.select_tier(context)`。
2. **`BudgetAwareModelRouter`（配置映射 + 預算守衛）**: 將 Tier string 映射為具體 `LLMConfig`，並檢查剩餘預算。路徑：`src/infrastructure/llm/budget_aware_model_router.py`。

> [!IMPORTANT]
> **v9.0 架構異動**: `BudgetAwareModelRouter` 已從 `src/services/budget_aware_model_router.py` **遷移至** `src/infrastructure/llm/budget_aware_model_router.py`。舊路徑已廢棄 (deprecated)，所有調用端必須使用新路徑。

### 3.2 成本記錄循環 (The Feedback Loop)

```mermaid
graph LR
    A["CouncilService / SentinelService]]]]"] --> B["ITierRouter\n(CouncilTierRouter)]]]]"]
    B --> C["BudgetAwareModelRouter]]]]"]
    C --> D["LoggingLLMGateway\n(async def chat)]]]]"]
    D --> E{{"LoggingProxy"}}
    E --> F[("PostgreSQL\nllm_calls table")]
    E --> G["OpenRouter API]]]]"]
    F --> H["Budget Dashboard\n(SettingsService)]]]]"]
```

1. **攔截**: `LoggingLLMGateway.chat()` 攔截所有 LLM 非同步調用。
2. **記錄**: 提取 `usage.total_tokens` 存入 `llm_calls` 資料表。
3. **統計**: 每週任務開始前，`SettingsService` 讀取累計支出。
4. **反應**: 累計支出 > `$THRESHOLD`，全部請求降限至 Fast 以下。

---

## 4. 元件 Tier 分配表 (Component Allocation — v9.0)

> [!NOTE]
> v9.0 執行「降密集任務 Tier」優化（downgrade intensive tasks to nano/fast）以降低週成本。

| 元件類型 | 元件名稱 | 分配 Tier | 理由 |
| :--- | :--- | :--- | :--- |
| **NLP 基礎** | `IntentClassifier` | **Nano** | 純分類任務 |
| **資訊萃取** | `ActionExtractorAgent` | **Nano** | 結構化數據轉換，不需複雜推理 |
| **基礎服務** | `RiskKeywordService` | **Nano** | 關鍵字識別，async bridge via ThreadPoolExecutor |
| **記憶管理** | `ChannelMemoryManager` | **Nano** | 記憶壓縮與歸檔 |
| **分析代理** | `SentimentAgent` | **Fast** | 摘要與情緒判斷 |
| **協調中心** | `CouncilService` | **Fast (Default)** | 標準辯論，升級條件: 辯論輪次 > 3 |
| **哨兵系統** | `SentinelAgent` | **Smart** | 路由可靠性關鍵，P1-P5 分流準確度優先 |
| **復盤系統** | `ExperienceReplayService` | **Smart** | 需理解複雜歷史邏輯與 async execution |
| **戰略中心** | `CIOAgent` | **Advanced** | 最終投資指令：深度 CoT 推理 |
| **Thematic** | `ThematicAgent` | **Smart** | 供應鏈知識圖譜更新 |
| **Macro** | `MacroAgent` | **Smart** | 多時間框架總經分析 |
| **NarrativeDrift** | `NarrativeDriftAgent` | **Fast** | ⬇️ v9.0 降級：週報摘要對比無需深思 |

---

## 5. 環境變數與配置 (Configuration)

```bash
# .env 中設定 (透過 SettingsService / Dashboard 動態管理)
MODEL_TIER_NANO=openai/gpt-4o-mini
MODEL_TIER_FAST=google/gemini-flash-2.0
MODEL_TIER_SMART=google/gemini-pro-1.5
MODEL_TIER_ADVANCED=anthropic/claude-3-5-sonnet

# 預算守衛
LLM_WEEKLY_BUDGET_USD=20.0

# 提供者選擇 (勿在 CI 設定，否則洩漏影響測試)
# AI_PROVIDER 必須在 test fixture 中使用 monkeypatch 清除
```

> [!WARNING]
> `AI_PROVIDER` 環境變數會被 provider resolution 邏輯讀取。CI 環境若設置為 `mock`，會導致 `test_router_normal_budget` 斷言失敗 (`'mock' == 'OpenRouter'`)。已在 `conftest.py` 的 `env_reset` monkeypatch 清除列表中加入此變數。

---

## 6. 工程實作規範 (Engineering Checklist)

- **介面實作**: 所有新路由器必須繼承 `ITierRouter` 抽象基類並實作 `select_tier(context) -> str`。
- **Gateway 呼叫**: 使用 `await gateway.chat(messages, config)` 非同步調用，勿使用已廢棄的 `call_llm`。
- **單元測試**:
    - Mock gateway 時使用 `AsyncMock`（因 `chat()` 為 `async def`）。
    - `test_council_tier_router.py` 涵蓋邊界條件（VIX > 25、預算耗盡、辯論輪次）。
- **import 路徑**: `from src.infrastructure.llm.budget_aware_model_router import BudgetAwareModelRouter`（舊 services 路徑已棄用）。

---

## 7. 工程實作參考 (Code Reference)

| 檔案 | 路徑 | 說明 |
| :--- | :--- | :--- |
| `ITierRouter` | `src/infrastructure/llm/llm_router.py` | 抽象介面 |
| `BudgetAwareModelRouter` | `src/infrastructure/llm/budget_aware_model_router.py` | Tier→Model 映射 + 預算守衛 |
| `LoggingLLMGateway` | `src/infrastructure/llm/llm_gateway.py` | async chat + token logging |
| `CouncilTierRouter` | `src/services/council_service.py` | 情境感知路由邏輯 |
| `agent_llm_provider` | `src/infrastructure/agent_llm_provider.py` | Agent 級 LLM 提供者綁定 |
| `UsageRepository` | `src/repositories/usage_repository.py` | 成本與使用量資料存取層 |
| `TokenLoggerService` | `src/services/token_logger_service.py` | 負責記錄 LLM 呼叫的 Token 使用量與成本的服務 |
| `LLMUsageLog` | `src/data/models.py` | 記錄每次 LLM 請求的 Token 數與計費金額的資料模型 |

---

## 8. 自動化備援機制 (Automated Fallback Architecture)

為確保系統在高負載或權限變動時仍能運作，`LoggingLLMGateway` 實作了雙軌備援邏輯：

### 8.1 訂閱權限降級 (Billing Fallback)
- **觸發條件**: 捕捉到 `TierAccessDeniedError` (用戶嘗試調用未含在其訂閱計畫內的等級)。
- **行為**: 自動降級至 `fast` 層級模型。
- **通知**: 在回傳內容頂部標註 `*(注意：...您的計畫尚未包含此層級...已自動切換)*`。

### 8.2 技術性負載備援 (Technical Fallback)
- **觸發條件**: 捕捉到 API 拋出 `429` (Rate Limit) 或 `Quota Exceeded` 錯誤。
- **行為**: 對於 `smart` 或 `advanced` 的請求，自動切換至 `fast` 模型作為備援。
- **通知**: 在回傳內容頂部標註 `*(注意：由於高階模型目前負載過高...由高速模型生成備援)*`。

---

## 9. 使用監控與本地韌性 (Monitoring & Local Resilience)

系統提供 `scripts/check_llm_usage.py` 工具，具備以下特性：
- **環境自動偵測**: 優先連接實體 PostgreSQL，若容器環境不可用則自動回退至本地 `data/portfolio.db` (SQLite)。
- **自動補丁 (Auto-Patching)**: 對於舊版 SQLite，工具會自動修補缺少的 `subscription_id` 等欄位，確保報表生成不中斷。
- **多維度分析**: 支援依用戶 (`--user`)、日期範圍或訂閱計費週期進行成本統計。


## 🔗 Bidirectional Links
- **Architecture**: [System Landscape](系統全景圖-System-Landscape)
- **Agent Swarm**: [Agent Swarm Protocol](代理人戰略協定-Agent-Swarm-Protocol)
- **Service Layer**: [Service Layer Blueprints](服務層開發指南-Service-Layer-Blueprints)
- **Config Standards**: [Configuration Management](系統設定與金鑰管理-System-Configuration)
