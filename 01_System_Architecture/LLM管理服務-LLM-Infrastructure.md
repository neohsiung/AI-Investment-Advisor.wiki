---
title: LLM 管理服務 (LLM Infrastructure)
description: Multi-provider, multi-tier LLM routing infrastructure — providers, models, tier bindings, agent overrides, onboarding, usages, gateways, and credential management.
tags: [pad, llm, infrastructure, service-layer, multi-provider, tier-routing]
---

# LLM 管理服務 (LLM Infrastructure)

**版本歷史 (Version History):**
| Date | Version | Description | Author |
|:---|:---:|:---|:---:|
| 2026-05-05 | 1.0.0 | 初始版 — 完整 LLM 基礎設施 | Hermes Agent |

---

LLM 管理服務負責管理 LLM Provider、Model、Tier Binding、Agent Override 的服務層，以及路由基礎設施，支援 4 層品質架構 (nano/fast/smart/advanced) 與跨 Provider fallback chain。

The LLM management layer handles the entire LLM routing infrastructure — providers, models, tier bindings, agent-level overrides, and credential management — supporting a 4-tier quality architecture with cross-provider fallback chains.

---

## 架構總覽 (Architecture Overview)

```mermaid
graph TD
    subgraph "Service Layer"
        PS[LLMProviderService]
        MS[LLMModelService]
        TB[LLMTierBindingService]
        AO[LLMAgentOverrideService]
        OB[LLMOnboardingService]
        US[LLMUsagesService]
        AL[AgentLLMProvider]
    end

    subgraph "Infrastructure Layer"
        GW[LLMGateway]
        RT[TierRouter]
        CT[CouncilTierRouter]
        ET[EnterpriseTierRouter]
        BR[BudgetAwareModelRouter]
        RP[ResilientLLMPipeline]
        EC[ErrorClassifier]
        PC[ProviderCatalog]
    end

    subgraph "Data Layer"
        ORM_LLMP[LLMProvider]
        ORM_LLMM[LLMModel]
        ORM_LLMT[LLMTierBinding]
        ORM_LLMA[LLMAgentOverride]
    end

    PS --> ORM_LLMP
    MS --> ORM_LLMM
    TB --> ORM_LLMT
    AO --> ORM_LLMA
    OB --> ORM_LLMP & ORM_LLMM & ORM_LLMT

    GW --> PS & MS & TB
    RT --> BR & RP
    RP --> EC
    CT --> GW
    ET --> GW
```

---

## 四層品質架構 (4-Tier Quality Architecture)

| Tier | 用途 (Purpose) | 預設 Chain (Default Chain) |
|:---|:---|:---|
| **nano** | 快速任務 / Quick tasks | openrouter/gpt-5.4-nano → ollama/qwen2.5:7b → ollama/gemma4:e4b → openrouter/auto |
| **fast** | 日常分析 / Daily analysis | openrouter/gemma-4-26b-a4b-it:free → nvidia/nemotron-3-super → nvidia/deepseek-v4-flash → openrouter/qwen3.6-plus |
| **smart** | 深度分析 / Deep analysis | openrouter/qwen3.6-plus → nvidia/minimax-m2.7 → nvidia/gemma-4-31b-it → openrouter/gemma-4 (free) |
| **advanced** | 複雜推理 / Complex reasoning | openrouter/claude-sonnet-4 → openrouter/gemini-3.1-pro → nvidia/kimi-k2.6 → nvidia/qwen3-coder-480b |

> Fallback chain 長度上限: **5** (1 primary + 4 fallback)，由 `MAX_CHAIN_LENGTH` 強制限制

---

## 核心服務 (Core Services)

### LLMProviderService (Phase A)
Provider CRUD + 憑證加密 (LLMCredentialCipher) + 刪除前檢查模型依附

- `GET/POST/PUT/DELETE /api/v1/llm/providers`
- API keys 為 strictly per-user（無環境變量 fallback）
- Delete 前先檢查 Models → 有則回 409

### LLMModelService (Phase A)
Model CRUD + Provider Model Discovery + Batch Import

- `POST /api/v1/llm/models/discover` — 對 Provider 執行 Discovery
- `POST /api/v1/llm/models/batch-import` — 批次匯入
- Discovery TTL cache: **300s** (5 分鐘)
- 支援 discovery_parsers 做名稱正規化

### LLMTierBindingService (Phase B)
Tier 綁定 CRUD + Fallback chain 管理

- 從 YAML seed (`DEFAULT_TIER_CHAIN`) 自動建立預設 chain
- `MAX_CHAIN_LENGTH = 5`
- Budget-aware 路由支援

### LLMAgentOverrideService (Phase C)
Agent-specific model overrides

- 支援 **11 個已知 Agents**: `cio`, `fundamental`, `macro`, `momentum`, `sentiment`, `thematic`, `risk`, `sentinel`, `engineer`, `conversation`, `skill_router`

### LLMOnboardingService
新用戶上線引導

- 從 `config/llm_providers.yaml` + `config/llm_models_seed.yaml` 自動建立
- `agent_llm_provider.py` — `AgentLLMProvider` 將 Agent 包裝為 `ILLMProvider` 供 `MemoryService` 呼叫

---

## 路由基礎設施 (Routing Infrastructure)

| 檔案 (File) | 說明 (Description) |
|:---|:---|
| `llm_gateway.py` | 核心 Gateway — Manager 注入 + 請求路由 + 回應正規化 |
| `llm_router.py` | 高階 Router — 根據 tier 選擇 Provider + Model |
| `tier_router_base.py` | `TierRouter(ABC)` 抽象基礎類別 |
| `council_tier_router.py` | Council-aware 路由實作 |
| `enterprise_router.py` | Enterprise 專用路由實作 |
| `budget_aware_model_router.py` | 成本感知路由 — 根據 budget constraint 選 model |
| `resilient_pipeline.py` | 容錯管線 — retry + fallback orchestration |
| `error_classifier.py` | 錯誤分類 — HTTP code/訊息 → `ErrorCategory` |

### 錯誤分類 (Error Classification)

| ErrorCategory | 觸發條件 |
|:---|:---|
| `RATE_LIMIT` | HTTP 429 |
| `AUTH_FAILURE` | HTTP 401, 403 + "invalid api key"/"auth failed" 關鍵字 |
| `TIMEOUT` | 請求逾時 |
| `SERVER_ERROR` | 5xx 服務器錯誤 |
| `CONTEXT_LENGTH_EXCEEDED` | Token 超限 |
| `MODEL_UNAVAILABLE` | Model 不可用 |

---

## ORM 模型 (Data Models)

| 模型 (Model) | 關鍵欄位 (Key Fields) |
|:---|:---|
| `LLMProvider` | id, user_id, provider_code, display_name, base_url, encrypted_api_key, enabled |
| `LLMModel` | id, provider_id, model_code, display_name, context_window, costs, capabilities*, enabled |
| `LLMTierBinding` | id, user_id, tier, primary_model_id, fallback_model_ids (JSON), per_candidate_config, budget_aware |
| `LLMAgentOverride` | id, user_id, agent_name, provider_id, model_id, enabled |

\*capabilities: tool_calling, vision, json_mode, streaming, embeddings

---

## 關鍵設計決策 (Key Design Decisions)

- **API keys**: strictly per-user, encrypted via `LLMCredentialCipher` — no env var fallback
- **Fallback chain**: max 5 models per tier (1 primary + 4 fallback)
- **Model discovery**: 300s TTL cache; normalizes names via `discovery_parsers`
- **Budget-aware routing**: `BudgetAwareModelRouter` selects model within cost limits
- **Resilience**: `ResilientLLMPipeline` orchestrates retry + fallback via `ErrorClassifier`

---

## 依賴關係 (Dependencies)

- [Data Layer](ORM-Models) — ORM Models + Repositories
- [Agent Layer](Agent骨架-Agent-Skeleton) — Agents consume tier bindings via AgentOverride
- [Service Layer](01_System_Architecture/模組地圖-Module-Map) — Parent section

---

## 待釐清事項 (Open Issues)

1. `AgentLLMProvider` 與 `LLMGateway` 之間的具體整合方式
2. 是否有完整的 Multi-Provider Router（非 tier-based）還是全部走 tier chain？
3. Cache 策略細節（除 Model Discovery 5min TTL 外尚有其他？）