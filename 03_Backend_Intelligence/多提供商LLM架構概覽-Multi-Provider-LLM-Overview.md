# 多模型多提供商機制 — 完整技術概覽

> **文件版本**：v1.0
> **最後更新**：2026-04-18
> **適用系統版本**：投資顧問系統 Phase A / B / C（多模型多提供商完整實作）
> **相關設計文件**：[`docs/architecture/multi_provider_multi_model_design.md`](architecture/multi_provider_multi_model_design.md)

---

## 目錄

1. [概覽](#1-概覽)
2. [資料模型](#2-資料模型)
3. [API 端點](#3-api-端點)
4. [後端架構](#4-後端架構)
5. [前端界面](#5-前端界面)
6. [設定與部署](#6-設定與部署)
7. [Ollama 本地備援](#7-ollama-本地備援)
8. [測試](#8-測試)
9. [已知限制與後續改進](#9-已知限制與後續改進)

---

## 1. 概覽

### 1.1 功能目的

在多代理人投資顧問系統中，不同 Agent 對 LLM 的需求差異極大：

- **CIO Agent** 需要最高品質的推理能力（advanced tier）
- **意圖分類器** 只需要快速輕量的模型（nano tier）
- **成本控制** 要求在雲端模型超出配額時自動切換到本地 Ollama

舊架構以環境變數 `AI_MODEL_NANO/FAST/SMART/ADVANCED` 硬編碼模型字串，無法動態切換、無法 fallback、無法 per-Agent 覆寫。

**多模型多提供商機制**解決以下問題：

| 問題 | 解決方案 |
|------|---------|
| 單一模型無備援 | Tier → 主 Model FK + fallback Model FK 鏈 |
| 無法動態切換 Provider | Provider / Model / Tier 三層獨立 DB 實體 |
| 無 per-Agent 控制 | `llm_agent_overrides` 表驅動覆寫 |
| 本地模型無整合 | Ollama 作為 Provider 之一，透過 `/api/tags` 探索 |
| API Key 明文儲存 | `LLMCredentialCipher`（Fernet AES-128-CBC）加密 |

### 1.2 三層脫鉤架構圖

```mermaid
flowchart TB
    subgraph UI[Next.js 設定 UI]
        TabA[Tab A: Providers]
        TabB[Tab B: Models]
        TabC[Tab C: Tier Bindings]
        TabD[Tab D: Agent Overrides]
    end

    subgraph API[FastAPI /api/v1/settings/llm/]
        EP1[/providers CRUD]
        EP2[/models CRUD + discover]
        EP3[/tiers GET+PUT]
        EP4[/agent-overrides GET+PUT]
    end

    subgraph SVC[Service 層]
        PSV[LLMProviderService]
        MSV[LLMModelService]
        TSV[LLMTierBindingService]
        ASV[LLMAgentOverrideService]
        CIP[LLMCredentialCipher]
    end

    subgraph DB[PostgreSQL]
        T1[(llm_providers)]
        T2[(llm_models)]
        T3[(llm_tier_bindings)]
        T4[(llm_agent_overrides)]
    end

    subgraph INFRA[基礎設施層]
        CAT[ProviderCatalog YAML]
        CHAIN[build_config_chain]
        PIPE[ResilientLLMPipeline]
        EC[ErrorClassifier]
        GW[Gateway: OpenRouter / Gemini / OpenAI / Ollama / Anthropic / Groq]
    end

    UI --> API
    API --> SVC
    SVC --> DB
    SVC --> CIP
    PSV --> CAT
    CHAIN --> T3
    CHAIN --> T2
    CHAIN --> T1
    CHAIN --> PIPE
    PIPE --> EC
    PIPE --> GW
    ASV --> CHAIN
```

### 1.3 主要特性

| 特性 | 說明 |
|------|------|
| **本地備援（Ollama）** | Ollama 作為 Provider，`qwen2.5:7b/14b` 可作為 fallback 候選 |
| **Fallback 鏈** | 每個 Tier 最多 1 primary + 4 fallback，共 5 個候選 |
| **Agent 覆寫** | 11 個已知 Agent 可設定獨立的 primary + fallback 鏈 |
| **成本控制** | `budget_aware` 旗標 + `estimated_daily_cost` 估算 |
| **錯誤分類** | `ErrorClassifier` 區分 9 種錯誤類型，決定是否 fallback |
| **加密儲存** | API Key 以 Fernet AES-128-CBC 加密後存入 DB |
| **模型探索** | `POST /providers/{id}/discover-models` 自動探索可用模型 |
| **健康檢查** | `POST /providers/{id}/test` 測試 Provider 連線（OllamaGateway 實作 ping） |

---

## 2. 資料模型

### 2.1 ER 圖

```mermaid
erDiagram
    users {
        string id PK
    }

    llm_providers {
        string id PK
        string user_id FK
        string provider_code
        string display_name
        text base_url
        text encrypted_api_key
        boolean enabled
        jsonb extra_config
        string health_status
        jsonb health_detail
        timestamptz last_checked_at
        timestamptz created_at
        timestamptz updated_at
    }

    llm_models {
        string id PK
        string provider_id FK
        string model_code
        string display_name
        boolean capability_tool_calling
        boolean capability_vision
        boolean capability_json_mode
        boolean capability_streaming
        boolean capability_embeddings
        integer context_window
        numeric input_cost_per_1k
        numeric output_cost_per_1k
        string source
        jsonb raw_discovery
        boolean enabled
        text notes
        timestamptz created_at
        timestamptz updated_at
    }

    llm_tier_bindings {
        string id PK
        string user_id FK
        string tier
        string primary_model_id FK
        jsonb fallback_model_ids
        jsonb per_candidate_config
        boolean budget_aware
        timestamptz updated_at
    }

    llm_agent_overrides {
        string id PK
        string user_id FK
        string agent_name
        string override_tier
        string primary_model_id FK
        jsonb fallback_model_ids
        boolean forbid_local
        boolean forbid_fallback
        boolean enabled
        text notes
        timestamptz created_at
        timestamptz updated_at
    }

    users ||--o{ llm_providers : "user_id CASCADE"
    users ||--o{ llm_tier_bindings : "user_id CASCADE"
    users ||--o{ llm_agent_overrides : "user_id CASCADE"
    llm_providers ||--o{ llm_models : "provider_id RESTRICT"
    llm_models ||--o{ llm_tier_bindings : "primary_model_id RESTRICT"
    llm_models ||--o{ llm_agent_overrides : "primary_model_id RESTRICT"
```

### 2.2 `llm_providers` — Provider 實體

| 欄位 | 型別 | 說明 |
|------|------|------|
| `id` | `String` PK | UUID v4 |
| `user_id` | `String` FK → `users.id` | 擁有者；`ON DELETE CASCADE` |
| `provider_code` | `String` NOT NULL | 必須存在於 `ProviderCatalog`（YAML）中，例如 `openrouter`、`ollama` |
| `display_name` | `String` NOT NULL | 使用者自訂顯示名稱 |
| `base_url` | `Text` nullable | 覆寫 spec 預設 URL；`null` 表示繼承 YAML 預設值 |
| `encrypted_api_key` | `Text` nullable | 以 `LLMCredentialCipher` 加密後儲存；前綴 `FERN:` 或 `B64H:` |
| `enabled` | `Boolean` NOT NULL | 停用後其下所有 Model 無法被 Pipeline 使用 |
| `extra_config` | `JSONB` NOT NULL | 額外設定（預設 `{}`） |
| `health_status` | `String` nullable | `ok` / `error` / `unknown`；由 `test_connection` 更新 |
| `health_detail` | `JSONB` nullable | 最後一次健康檢查的詳細資訊 |
| `last_checked_at` | `TIMESTAMPTZ` nullable | 最後一次健康檢查時間 |
| `created_at` | `TIMESTAMPTZ` NOT NULL | 建立時間 |
| `updated_at` | `TIMESTAMPTZ` NOT NULL | 最後更新時間 |

**約束**：

- `UNIQUE(user_id, provider_code, display_name)` — `uq_llm_providers_user_code_name`
- Index: `ix_llm_providers_user_enabled(user_id, enabled)`
- Index: `ix_llm_providers_provider_code(provider_code)`

### 2.3 `llm_models` — Model 實體

| 欄位 | 型別 | 說明 |
|------|------|------|
| `id` | `String` PK | UUID v4 |
| `provider_id` | `String` FK → `llm_providers.id` | 所屬 Provider；`ON DELETE RESTRICT`（有 Model 時不可刪 Provider） |
| `model_code` | `String` NOT NULL | 模型識別碼，例如 `gemini-2.5-pro`、`qwen2.5:7b` |
| `display_name` | `String` NOT NULL | 顯示名稱 |
| `capability_tool_calling` | `Boolean` NOT NULL | 是否支援 Tool Calling |
| `capability_vision` | `Boolean` NOT NULL | 是否支援視覺輸入 |
| `capability_json_mode` | `Boolean` NOT NULL | 是否支援 JSON Mode |
| `capability_streaming` | `Boolean` NOT NULL | 是否支援串流（預設 `true`） |
| `capability_embeddings` | `Boolean` NOT NULL | 是否支援 Embedding |
| `context_window` | `Integer` nullable | Context window 大小（tokens） |
| `input_cost_per_1k` | `Numeric(12,6)` nullable | 每 1K input tokens 費用（USD） |
| `output_cost_per_1k` | `Numeric(12,6)` nullable | 每 1K output tokens 費用（USD） |
| `source` | `String` NOT NULL | `manual` / `auto_discovered` / `seed` |
| `raw_discovery` | `JSONB` nullable | 探索時的原始回應資料 |
| `enabled` | `Boolean` NOT NULL | 停用後不會出現在 Pipeline 候選中 |
| `notes` | `Text` nullable | 備註 |
| `created_at` | `TIMESTAMPTZ` NOT NULL | 建立時間 |
| `updated_at` | `TIMESTAMPTZ` NOT NULL | 最後更新時間 |

**約束**：

- `UNIQUE(provider_id, model_code)` — `uq_llm_models_provider_code`
- `CHECK(source IN ('manual', 'auto_discovered', 'seed'))` — `chk_llm_models_source`
- Index: `ix_llm_models_provider_enabled(provider_id, enabled)`
- Index: `ix_llm_models_enabled(enabled)`

### 2.4 `llm_tier_bindings` — Tier 綁定

| 欄位 | 型別 | 說明 |
|------|------|------|
| `id` | `String` PK | UUID v4 |
| `user_id` | `String` FK → `users.id` | 擁有者；`ON DELETE CASCADE` |
| `tier` | `String` NOT NULL | `nano` / `fast` / `smart` / `advanced` |
| `primary_model_id` | `String` FK → `llm_models.id` | 主要模型；`ON DELETE RESTRICT` |
| `fallback_model_ids` | `JSONB` NOT NULL | 有序 fallback Model UUID 陣列（最多 4 個）；邏輯 FK，應用層驗證 |
| `per_candidate_config` | `JSONB` NOT NULL | 每個候選的個別設定（`max_retries`、`timeout_seconds`、`conditions`） |
| `budget_aware` | `Boolean` NOT NULL | 是否啟用成本感知路由（預設 `true`） |
| `updated_at` | `TIMESTAMPTZ` NOT NULL | 最後更新時間 |

**約束**：

- `UNIQUE(user_id, tier)` — `uq_llm_tier_bindings_user_tier`（每個 user 每個 tier 只有一筆）
- `CHECK(tier IN ('nano', 'fast', 'smart', 'advanced'))` — `chk_llm_tier_bindings_tier`
- Index: `ix_llm_tier_bindings_primary_model(primary_model_id)`

### 2.5 `llm_agent_overrides` — Agent 覆寫

| 欄位 | 型別 | 說明 |
|------|------|------|
| `id` | `String` PK | UUID v4 |
| `user_id` | `String` FK → `users.id` | 擁有者；`ON DELETE CASCADE` |
| `agent_name` | `String(100)` NOT NULL | Agent 識別名稱，例如 `cio`、`fundamental` |
| `override_tier` | `String(20)` nullable | 若設定，使用此 Tier 的鏈取代 primary_model_id |
| `primary_model_id` | `String` FK → `llm_models.id` nullable | 覆寫主要模型；`ON DELETE RESTRICT` |
| `fallback_model_ids` | `JSONB` nullable | 有序 fallback Model UUID 陣列（最多 4 個）；邏輯 FK |
| `forbid_local` | `Boolean` NOT NULL | 若 `true`，過濾掉所有 `provider_code == "ollama"` 的候選 |
| `forbid_fallback` | `Boolean` NOT NULL | 若 `true`，只保留 primary 候選，失敗立即拋出 |
| `enabled` | `Boolean` NOT NULL | 停用後退回 default tier 鏈 |
| `notes` | `Text` nullable | 備註 |
| `created_at` | `TIMESTAMPTZ` NOT NULL | 建立時間 |
| `updated_at` | `TIMESTAMPTZ` NOT NULL | 最後更新時間 |

**約束**：

- `UNIQUE(user_id, agent_name)` — `uq_llm_agent_overrides_user_agent`
- `CHECK(override_tier IN ('nano','fast','smart','advanced') OR override_tier IS NULL)` — `chk_llm_agent_overrides_tier`
- Index: `ix_llm_agent_overrides_user_id(user_id)`
- Index: `ix_llm_agent_overrides_agent_name(agent_name)`
- Index: `ix_llm_agent_overrides_primary_model(primary_model_id)`

### 2.6 FK 關係與 ON DELETE 行為摘要

| 子表 | 欄位 | 父表 | ON DELETE |
|------|------|------|-----------|
| `llm_providers` | `user_id` | `users` | CASCADE |
| `llm_models` | `provider_id` | `llm_providers` | **RESTRICT**（有 Model 時不可刪 Provider） |
| `llm_tier_bindings` | `user_id` | `users` | CASCADE |
| `llm_tier_bindings` | `primary_model_id` | `llm_models` | **RESTRICT**（被 Tier 引用時不可刪 Model） |
| `llm_agent_overrides` | `user_id` | `users` | CASCADE |
| `llm_agent_overrides` | `primary_model_id` | `llm_models` | **RESTRICT**（被 Override 引用時不可刪 Model） |

> **注意**：`fallback_model_ids` 為 JSONB 陣列，PostgreSQL 無法對 JSONB 元素設定 FK，因此由應用層（[`LLMTierBindingService.validate_chain`](../src/services/llm_tier_binding_service.py) 和 [`LLMAgentOverrideService._validate_override`](../src/services/llm_agent_override_service.py)）在寫入前驗證。

---

## 3. API 端點

### 3.1 掛載路徑

所有端點掛載於 `/api/v1/settings/llm/`。

### 3.2 認證方式

使用 Bearer Token（JWT），透過 [`get_current_user_id`](../src/api/v1/router.py) dependency 取得 `user_id`。所有操作均以 `user_id` 隔離，使用者只能存取自己的 Provider / Model / Tier / Override。

### 3.3 Provider 端點

| 方法 | 路徑 | 說明 |
|------|------|------|
| `GET` | `/providers` | 列出當前使用者的所有 Provider |
| `POST` | `/providers` | 建立新 Provider（`provider_code` 必須存在於 ProviderCatalog） |
| `PATCH` | `/providers/{provider_id}` | 部分更新 Provider（`api_key: null` = 不變；`""` = 清除；字串 = 加密後更新） |
| `DELETE` | `/providers/{provider_id}` | 刪除 Provider（若有 Model 存在則回傳 `409 Conflict`） |
| `POST` | `/providers/{provider_id}/test` | 測試 Provider 連線（目前僅 OllamaGateway 實作 ping；其他回傳 `ok: false`） |
| `GET` | `/providers/{provider_id}/usages` | 取得 Provider 下所有 Model 的引用摘要 |
| `POST` | `/providers/{provider_id}/discover-models` | 探索 Provider 可用模型（快取 5 分鐘） |
| `GET` | `/providers/{provider_id}/models` | 列出特定 Provider 下的所有 Model |

**`POST /providers` 請求欄位**：

| 欄位 | 型別 | 必填 | 說明 |
|------|------|------|------|
| `provider_code` | `string` | ✓ | 必須符合 ProviderCatalog 中的 code |
| `display_name` | `string` | ✓ | 1–200 字元 |
| `base_url` | `string\|null` | — | `null` 表示繼承 YAML 預設值 |
| `api_key` | `string\|null` | — | 明文；加密後儲存 |
| `enabled` | `boolean` | — | 預設 `true` |
| `extra_config` | `object` | — | 額外設定 |

**`POST /providers/{id}/test` 回應**：

```json
{
  "status": "success",
  "ok": true,
  "latency_ms": 45.2,
  "detail": {"available_models": 3},
  "error": null
}
```

### 3.4 Model 端點

| 方法 | 路徑 | 說明 |
|------|------|------|
| `GET` | `/models` | 列出所有 Model（可用 `provider_id`、`enabled`、`capability` 過濾） |
| `POST` | `/models` | 手動建立 Model（`source='manual'`；Provider 必須啟用） |
| `POST` | `/models/batch-import` | 批次匯入探索到的 Model（`source='auto_discovered'`；跳過已存在的） |
| `PATCH` | `/models/{model_id}` | 部分更新 Model（`provider_id` 和 `model_code` 不可變更） |
| `DELETE` | `/models/{model_id}` | 刪除 Model（若被 Tier 或 Override 引用則回傳 `409 Conflict`） |
| `GET` | `/models/{model_id}/usages` | 取得 Model 的引用詳情（tier_bindings、agent_overrides） |

**`POST /models` 請求欄位**：

| 欄位 | 型別 | 必填 | 說明 |
|------|------|------|------|
| `provider_id` | `string` | ✓ | Provider UUID |
| `model_code` | `string` | ✓ | 1–200 字元 |
| `display_name` | `string` | ✓ | 1–200 字元 |
| `capabilities` | `object` | — | `tool_calling`、`vision`、`json_mode`、`streaming`、`embeddings` |
| `context_window` | `integer\|null` | — | ≥ 1 |
| `input_cost_per_1k` | `decimal\|null` | — | ≥ 0 |
| `output_cost_per_1k` | `decimal\|null` | — | ≥ 0 |
| `notes` | `string\|null` | — | 備註 |

### 3.5 Tier Binding 端點

| 方法 | 路徑 | 說明 |
|------|------|------|
| `GET` | `/tiers` | 取得當前使用者的 4 個 Tier 綁定（含展開的 Model 詳情） |
| `PUT` | `/tiers` | 批次更新 Tier 綁定（驗證失敗回傳 `422` 含詳細錯誤） |

**`PUT /tiers` 請求格式**：

```json
{
  "bindings": [
    {
      "tier": "fast",
      "primary_model_id": "<uuid>",
      "fallback_model_ids": ["<uuid1>", "<uuid2>"],
      "per_candidate_config": {
        "<uuid>": {"max_retries": 2, "timeout_seconds": 30.0}
      },
      "budget_aware": true
    }
  ]
}
```

**驗證規則**（[`LLMTierBindingService.validate_chain`](../src/services/llm_tier_binding_service.py)）：

1. `tier` 必須為 `nano/fast/smart/advanced`
2. `primary_model_id` 必須存在且啟用
3. Primary Model 的 Provider 必須啟用
4. 每個 `fallback_model_id` 必須存在且啟用
5. 每個 fallback Model 的 Provider 必須啟用
6. 鏈中不可有重複的 `model_id`
7. 鏈長度（1 primary + fallbacks）≤ 5

### 3.6 Agent Override 端點

| 方法 | 路徑 | 說明 |
|------|------|------|
| `GET` | `/agent-overrides` | 取得當前使用者的所有 Agent Override（含展開的 Model 詳情） |
| `PUT` | `/agent-overrides` | 批次 upsert Agent Override（驗證失敗回傳 `422`） |

**`PUT /agent-overrides` 請求格式**：

```json
{
  "overrides": [
    {
      "agent_name": "cio",
      "override_tier": null,
      "primary_model_id": "<uuid>",
      "fallback_model_ids": ["<uuid1>"],
      "forbid_local": true,
      "forbid_fallback": false,
      "enabled": true,
      "notes": "CIO 強制使用雲端模型"
    }
  ]
}
```

**驗證規則**：

- `override_tier` 或 `primary_model_id` 至少設定一個
- `override_tier` 若設定，必須為 `nano/fast/smart/advanced`
- `primary_model_id` 若設定，必須存在且啟用
- 所有 `fallback_model_ids` 必須存在且啟用
- 鏈中不可有重複 model_id
- 鏈長度 ≤ 5

### 3.7 錯誤回應格式

| HTTP 狀態碼 | 情境 |
|------------|------|
| `404 Not Found` | Provider / Model 不存在或不屬於當前使用者 |
| `409 Conflict` | 刪除 Provider 時有 Model 存在；刪除 Model 時被 Tier/Override 引用 |
| `422 Unprocessable Entity` | Tier / Override 驗證失敗（含 `errors` 陣列詳情） |
| `400 Bad Request` | `provider_code` 不在 ProviderCatalog 中；Provider 已停用 |

---

## 4. 後端架構

### 4.1 服務層（Service Layer）

#### `LLMProviderService`

**職責**：Provider CRUD + 連線測試 + 使用量查詢

- [`src/services/llm_provider_service.py`](../src/services/llm_provider_service.py)
- 建立時驗證 `provider_code` 是否在 `ProviderCatalog` 中
- API Key 透過 [`LLMCredentialCipher.encrypt()`](../src/services/llm_credential_cipher.py) 加密後儲存
- `test_connection()` 呼叫 `ProviderCatalog.build_gateway()` 取得 Gateway 實例，再呼叫 `gateway.ping()`；結果寫回 `health_status / health_detail / last_checked_at`
- 刪除前檢查 `count_models(provider_id)`，有 Model 時拋出 `ProviderHasModelsError`

#### `LLMModelService`

**職責**：Model CRUD + 探索 + 批次匯入

- [`src/services/llm_model_service.py`](../src/services/llm_model_service.py)
- `discover()` 呼叫 `gateway.list_models()`，結果快取 5 分鐘（in-memory TTL；`_DISCOVERY_CACHE_TTL = 300`）
- `batch_import()` 以 `source='auto_discovered'` 寫入，跳過已存在的 `(provider_id, model_code)`
- `update()` 禁止修改 `provider_id` 和 `model_code`（不可變欄位）
- `delete()` 先呼叫 `model_repo.get_references()` 確認無引用

#### `LLMTierBindingService`

**職責**：Tier Binding CRUD + 鏈驗證

- [`src/services/llm_tier_binding_service.py`](../src/services/llm_tier_binding_service.py)
- `get_tier_bindings()` 回傳 4 個 Tier（`nano/fast/smart/advanced`），缺少的 Tier 以空白佔位
- `update_tier_bindings()` 先全部驗證，有任何錯誤則拋出 `ValueError(errors_list)`，不寫入 DB
- `_estimate_daily_cost()` 以 100K input + 20K output tokens/day 估算每日費用

#### `LLMAgentOverrideService`

**職責**：Agent Override CRUD + 模型鏈解析

- [`src/services/llm_agent_override_service.py`](../src/services/llm_agent_override_service.py)
- `resolve(agent_name, default_tier)` 是核心路由邏輯：
  1. 查詢 `(user_id, agent_name)` 的 Override
  2. 若有啟用的 Override：
     - `override_tier` 設定 → 呼叫 `build_config_chain(user_id, override_tier)`
     - `primary_model_id` 設定 → 呼叫 `_build_custom_chain(primary_model_id, fallback_model_ids)`
  3. 套用 `forbid_local`（過濾 `provider_code == "ollama"` 的候選）
  4. 套用 `forbid_fallback`（只保留第一個候選）
  5. 無 Override → 呼叫 `build_config_chain(user_id, default_tier)`
- 已知 Agent 名稱：`cio`、`fundamental`、`macro`、`momentum`、`sentiment`、`thematic`、`risk`、`sentinel`、`engineer`、`conversation`、`skill_router`

### 4.2 Repository 層

| Repository | 對應表 | 主要方法 |
|-----------|--------|---------|
| [`LLMProviderRepository`](../src/repositories/llm_provider_repository.py) | `llm_providers` | `list_by_user`, `get_for_user`, `create`, `update`, `delete`, `count_models` |
| [`LLMModelRepository`](../src/repositories/llm_model_repository.py) | `llm_models` | `list_by_user`, `list_by_provider`, `get`, `get_by_provider_and_code`, `create`, `batch_create`, `update`, `delete`, `get_references` |
| [`LLMTierBindingRepository`](../src/repositories/llm_tier_binding_repository.py) | `llm_tier_bindings` | `list_by_user`, `get_by_tier`, `upsert_all` |
| [`LLMAgentOverrideRepository`](../src/repositories/llm_agent_override_repository.py) | `llm_agent_overrides` | `list_by_user`, `get_by_agent`, `upsert`, `delete` |

### 4.3 加密機制（LLMCredentialCipher）

- [`src/services/llm_credential_cipher.py`](../src/services/llm_credential_cipher.py)
- 讀取環境變數 `LLM_CREDENTIAL_KEY`（URL-safe base64 編碼的 32-byte Fernet key）
- **優先策略**：若 `cryptography` 套件已安裝且 `LLM_CREDENTIAL_KEY` 存在，使用 **Fernet（AES-128-CBC + HMAC-SHA256）**
- **降級策略**：若 Fernet 不可用，降級為 base64 + HMAC-SHA256 obfuscation（僅開發環境）
- 密文前綴：`FERN:<fernet-token>`（生產）、`B64H:<base64>.<hex-hmac>`（降級）、無前綴（舊版明文）
- `mask()` 方法：回傳遮罩顯示形式，例如 `sk-****abcd`（API 回應中的 `api_key_masked` 欄位）

> **生產環境要求**：必須設定 `LLM_CREDENTIAL_KEY`，否則 API Key 僅以 base64 obfuscation 儲存。

### 4.4 Provider Catalog（YAML 驅動）

- [`src/infrastructure/llm/provider_catalog.py`](../src/infrastructure/llm/provider_catalog.py) + [`config/llm_providers.yaml`](../config/llm_providers.yaml)
- 啟動時載入 YAML，建立 `ProviderCatalog` 單例（`get_provider_catalog()`）

**已支援的 Provider**：

| `provider_code` | Gateway 類別 | 預設 Base URL |
|----------------|-------------|--------------|
| `openrouter` | `OpenRouterGateway` | `https://openrouter.ai/api/v1` |
| `openai` | `OpenAIGateway` | `https://api.openai.com/v1` |
| `gemini` | `GeminiGateway` | `https://generativelanguage.googleapis.com/v1beta` |
| `ollama` | `OllamaGateway` | `http://localhost:11434/v1` |
| `anthropic` | `OpenAIGateway`（Phase A 佔位） | `https://api.anthropic.com/v1` |
| `groq` | `OpenAIGateway` | `https://api.groq.com/openai/v1` |

### 4.5 ResilientLLMPipeline 運作流程

- [`src/infrastructure/llm/resilient_pipeline.py`](../src/infrastructure/llm/resilient_pipeline.py)
- 依序嘗試 `ModelCandidate` 鏈；失敗時呼叫 `ErrorClassifier.classify_error()` 決定是否 fallback
- 同一候選最多重試 `max_retries` 次（預設 2），指數退避：1s → 2s → 4s
- 所有候選失敗時拋出 `AllCandidatesFailedError`

**ErrorClassifier 分類**（[`src/infrastructure/llm/error_classifier.py`](../src/infrastructure/llm/error_classifier.py)）：

| 錯誤類別 | HTTP 狀態碼 | 是否 Fallback |
|---------|-----------|--------------|
| `RATE_LIMIT` | 429 | ✓ |
| `AUTH_FAILURE` | 401, 403 | ✗ |
| `TIMEOUT` | 408, 504 | ✓ |
| `SERVER_ERROR` | 500, 502, 503 | ✓ |
| `CONTEXT_TOO_LONG` | 413 | ✗ |
| `CONTENT_POLICY` | — | ✗ |
| `MODEL_NOT_FOUND` | 404 | ✓ |
| `NETWORK_ERROR` | — | ✓ |
| `UNKNOWN` | — | ✗ |

### 4.6 OllamaGateway 特殊說明

- [`src/infrastructure/llm/llm_gateway.py`](../src/infrastructure/llm/llm_gateway.py) — `OllamaGateway` 繼承 `OpenAIGateway`
- **覆寫 `ping()`**：探測 `GET /api/tags`（無需 API Key），回傳 `PingResult(ok, latency_ms, detail)`
- **覆寫 `list_models()`**：呼叫 `GET /api/tags`，透過 `parse_ollama_tags` 解析
- `_strip_v1(base_url)` 輔助方法：將 `/v1` 結尾的 URL 轉換為根路徑
- **唯一實作 `ping()` 的 Gateway**；其他 Gateway 拋出 `NotImplementedError`

### 4.7 LLMConfigChain — 從 DB 建立候選鏈

- [`src/infrastructure/llm/llm_config_chain.py`](../src/infrastructure/llm/llm_config_chain.py)
- `build_config_chain(user_id, tier)` 建立 `ModelCandidate` 列表：
  1. 從 `llm_tier_bindings` 讀取 `(user_id, tier)` 的綁定
  2. 依序解析 `primary_model_id` + `fallback_model_ids` → `LLMModel` + `LLMProvider`
  3. 跳過停用的 Model 或 Provider
  4. 若 Provider 無 `base_url`，從 `ProviderCatalog` 取得 `spec.default_base_url`
  5. 解密 `provider.encrypted_api_key`
  6. 若 DB 無綁定，降級到 `tier_config.py` 環境變數預設值（向後相容）

---

## 5. 前端界面

### 5.1 四個 Tab 功能說明

LLM 設定界面位於 [`frontend/src/app/settings/page.tsx`](../frontend/src/app/settings/page.tsx) 的「AI 引擎」Tab，由 [`LLMSettingsPanel`](../frontend/src/features/llm-settings/components/LLMSettingsPanel.tsx) 元件渲染，內含四個子 Tab：

#### Tab A：Providers（提供商管理）

- [`frontend/src/features/llm-settings/components/tabs/ProvidersTab.tsx`](../frontend/src/features/llm-settings/components/tabs/ProvidersTab.tsx)
- 顯示所有 Provider 卡片（[`ProviderCard`](../frontend/src/features/llm-settings/components/ProviderCard.tsx)）
- 每張卡片顯示：Provider 名稱、`provider_code`、健康狀態燈（🟢/🔴/⚪）、延遲時間、Model 數量、API Key 遮罩
- 操作：新增 Provider（[`ProviderFormModal`](../frontend/src/features/llm-settings/components/ProviderFormModal.tsx)）、編輯、刪除（刪除前顯示引用警告）、Test Connection

#### Tab B：Models（模型管理）

- [`frontend/src/features/llm-settings/components/tabs/ModelsTab.tsx`](../frontend/src/features/llm-settings/components/tabs/ModelsTab.tsx)
- 顯示所有 Model 的表格（[`ModelTable`](../frontend/src/features/llm-settings/components/ModelTable.tsx)）
- 欄位：Provider、Model Code、顯示名稱、能力 Chips（[`CapabilityChips`](../frontend/src/features/llm-settings/components/CapabilityChips.tsx)）、成本、來源、引用數（[`ModelUsageBadge`](../frontend/src/features/llm-settings/components/ModelUsageBadge.tsx)）
- 操作：手動新增（[`ModelFormModal`](../frontend/src/features/llm-settings/components/ModelFormModal.tsx)）、編輯、刪除、Discover（[`DiscoverModelsModal`](../frontend/src/features/llm-settings/components/DiscoverModelsModal.tsx)）、批次匯入

#### Tab C：Tier Bindings（Tier 綁定）

- [`frontend/src/features/llm-settings/components/tabs/TierBindingsTab.tsx`](../frontend/src/features/llm-settings/components/tabs/TierBindingsTab.tsx)
- 顯示 4 個 Tier 卡片（[`TierBindingCard`](../frontend/src/features/llm-settings/components/TierBindingCard.tsx)）
- 每張卡片顯示：Tier 名稱與說明、Primary Model 下拉選單（[`ModelSelect`](../frontend/src/features/llm-settings/components/ModelSelect.tsx)）、Fallback 鏈（最多 4 個）、每日費用估算
- Tier 說明（來自 [`TIER_DESCRIPTIONS`](../frontend/src/features/llm-settings/domain/types.ts)）：
  - **Nano**：快速分類 — 意圖識別、路由、是否判斷（System 0 反射層）
  - **Fast**：一般分析 — 摘要、提取、快速回應（System 1 快思層）
  - **Smart**：深度推理 — 分析、推論、複雜判斷（System 2 慢想層）
  - **Advanced**：最終決策 — 複雜策略、CIO 決策、深度研究（System 2+ 深思層）

#### Tab D：Agent Overrides（Agent 覆寫）

- [`frontend/src/features/llm-settings/components/tabs/AgentOverridesTab.tsx`](../frontend/src/features/llm-settings/components/tabs/AgentOverridesTab.tsx)
- 顯示所有 Agent Override 列表（[`AgentOverrideRow`](../frontend/src/features/llm-settings/components/AgentOverrideRow.tsx)）
- 每列顯示：Agent 名稱、Override Tier 或 Primary Model、Fallback 鏈、`forbid_local`/`forbid_fallback` 旗標、啟用狀態
- 操作：新增 Override、編輯、刪除

### 5.2 元件樹

```
frontend/src/features/llm-settings/
├── components/
│   ├── LLMSettingsPanel.tsx          # 頂層容器，管理 4 個 Tab 切換
│   ├── tabs/
│   │   ├── ProvidersTab.tsx          # Tab A
│   │   ├── ModelsTab.tsx             # Tab B
│   │   ├── TierBindingsTab.tsx       # Tab C
│   │   └── AgentOverridesTab.tsx     # Tab D
│   ├── ProviderCard.tsx
│   ├── ProviderFormModal.tsx
│   ├── ModelTable.tsx
│   ├── ModelFormModal.tsx
│   ├── ModelSelect.tsx
│   ├── ModelUsageBadge.tsx
│   ├── DiscoverModelsModal.tsx
│   ├── TierBindingCard.tsx
│   ├── AgentOverrideRow.tsx
│   ├── CapabilityChips.tsx
│   └── StatusBadge.tsx
├── domain/
│   └── types.ts                      # TypeScript 型別定義（鏡像後端 Schema）
├── infra/
│   └── llmSettingsApi.ts             # API 客戶端（封裝所有端點）
└── use-cases/
    ├── useProviders.ts
    ├── useModels.ts
    ├── useTierBindings.ts
    └── useAgentOverrides.ts
```

### 5.3 API 客戶端使用方式

[`frontend/src/features/llm-settings/infra/llmSettingsApi.ts`](../frontend/src/features/llm-settings/infra/llmSettingsApi.ts) 封裝所有端點，Base URL 為 `/api/v1/settings/llm`。主要函式：

- `listProviders()` / `createProvider(body)` / `updateProvider(id, body)` / `deleteProvider(id)`
- `testProvider(id)` / `getProviderUsages(id)` / `discoverModels(providerId)`
- `listModels(providerId?)` / `createModel(body)` / `updateModel(id, body)` / `deleteModel(id)` / `getModelUsages(id)`
- `batchImportModels(body)` — 批次匯入探索到的模型
- `getTierBindings()` / `updateTierBindings(body)` — Tier Binding CRUD
- `getAgentOverrides()` / `updateAgentOverrides(body)` — Agent Override CRUD

---

## 6. 設定與部署

### 6.1 環境變數

| 變數名稱 | 必填 | 說明 |
|---------|------|------|
| `LLM_CREDENTIAL_KEY` | **生產環境必填** | Fernet key（URL-safe base64 編碼的 32-byte）；缺少時降級為 base64+HMAC obfuscation |
| `SEED_USER_ID` | 選填 | Seed 腳本使用的 user_id（預設 `SYSTEM`） |

生成 `LLM_CREDENTIAL_KEY`：

```bash
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
# 將輸出值加入 .env：LLM_CREDENTIAL_KEY=<output>
```

### 6.2 Alembic Migration 指令

**Migration 鏈**：

```
a02089c0968b (add_user_custom_prompts)
    ↓
d3f8a1b2c4e5 (add_llm_multi_provider_tables)  ← Phase A：llm_providers / llm_models / llm_tier_bindings
    ↓
e5f6a7b8c9d0 (add_llm_agent_overrides)         ← Phase C：llm_agent_overrides
```

```bash
# 升級到最新版本
alembic upgrade head

# 回滾 Phase C（刪除 agent_overrides）
alembic downgrade d3f8a1b2c4e5

# 完全回滾（刪除所有 LLM 表）
alembic downgrade a02089c0968b
```

### 6.3 Seed 腳本使用方式

[`scripts/seed_llm_defaults.py`](../scripts/seed_llm_defaults.py) — 冪等 Seed 腳本，安全地多次執行：

```bash
python scripts/seed_llm_defaults.py           # 標準執行（跳過已存在的資料）
python scripts/seed_llm_defaults.py --force   # 強制覆寫 Tier Bindings
SEED_USER_ID=<uuid> python scripts/seed_llm_defaults.py
```

**預設 Tier 鏈**：

| Tier | Primary | Fallback |
|------|---------|---------|
| `nano` | `openai / gpt-4.1-nano` | — |
| `fast` | `gemini / gemini-2.5-flash` | `openai / gpt-4.1-nano` |
| `smart` | `gemini / gemini-2.5-pro` | `anthropic / claude-sonnet-4-5-20250929` |
| `advanced` | `anthropic / claude-sonnet-4-5-20250929` | `gemini / gemini-2.5-pro` |

### 6.4 啟動流程整合

**[`docker-compose.prod.yml`](../docker-compose.prod.yml)** 的 `mcp_server` 啟動指令：

```yaml
command: sh -c "alembic upgrade head && python scripts/seed_llm_defaults.py && uvicorn services.mcp_server.src.app.main:app --host 0.0.0.0 --port 8000"
```

啟動順序：① `alembic upgrade head` → ② `seed_llm_defaults.py` → ③ `uvicorn`

### 6.5 一次性遷移舊設定

```bash
# 預覽（不寫入 DB）
python scripts/migrate_llm_settings.py --dry-run

# 執行遷移（所有使用者）
./start.sh --migrate-llm

# 只遷移特定使用者
python scripts/migrate_llm_settings.py --user-id <user-uuid>
```

[`scripts/migrate_llm_settings.py`](../scripts/migrate_llm_settings.py) 從 `settings` 表讀取 `AI_MODEL_{NANO,FAST,SMART,ADVANCED}` 值，推斷 `provider_code`，建立對應的 `llm_providers` / `llm_models` / `llm_tier_bindings` 行（冪等）。

---

## 7. Ollama 本地備援

### 7.1 安裝與啟動

```bash
# macOS（Homebrew）
brew install ollama

# 啟動服務
ollama serve
# 或背景執行
brew services start ollama

# 驗證
ollama --version
curl http://localhost:11434/api/tags
```

### 7.2 建議模型

來源：[`config/llm_models_seed.yaml`](../config/llm_models_seed.yaml)

| 模型 | `model_code` | 適用 Tier | RAM 需求 | 特性 |
|------|-------------|---------|---------|------|
| Qwen 2.5 7B | `qwen2.5:7b` | nano / fast fallback | ≥ 8GB | 輕量快速，支援 Tool Calling、JSON Mode、Embedding，context 32K |
| Qwen 2.5 14B | `qwen2.5:14b` | smart fallback | ≥ 16GB | 較強推理，支援 Tool Calling、JSON Mode、Embedding，context 32K |

```bash
ollama pull qwen2.5:7b   # P0 必裝
ollama pull qwen2.5:14b  # P1 建議
ollama list              # 確認已安裝
```

### 7.3 在 UI 中新增 Ollama Provider

1. 開啟 `http://localhost:3000/settings` → 「AI 引擎」→ **Tab A: Providers** → 「+ 新增 Provider」
2. 填入：

   | 欄位 | 值 |
   |------|-----|
   | Provider 類型 | `ollama` |
   | 顯示名稱 | `Ollama (Local)` |
   | Base URL | `http://localhost:11434/v1` |
   | API Key | （留空） |
   | Enabled | ✓ |

3. 點選「**建立**」
4. 切換到 **Tab B: Models** → 找到「Ollama (Local)」→ 點選「**🔄 Discover**」
5. 勾選 `qwen2.5:7b`、`qwen2.5:14b` → 點選「**批次匯入所選**」
6. 回到 **Tab A** → 點選「**Test**」驗證連線（成功顯示 🟢 + 延遲時間）

### 7.4 Fallback 觸發條件

| 觸發條件 | ErrorCategory | 說明 |
|---------|--------------|------|
| 雲端 Provider 429 | `RATE_LIMIT` | 超出 API 配額 |
| 雲端 Provider 503 | `SERVER_ERROR` | 服務暫時不可用 |
| 雲端 Provider 超時 | `TIMEOUT` | 回應時間超過 `timeout_seconds` |
| 網路連線失敗 | `NETWORK_ERROR` | DNS / Socket 錯誤 |
| 模型不存在 | `MODEL_NOT_FOUND` | 404 回應 |

> **注意**：若 Agent Override 設定了 `forbid_local: true`，Ollama 候選會被過濾掉，不會作為 fallback。

---

## 8. 測試

### 8.1 測試檔案清單

**Unit Tests**（[`tests/unit/`](../tests/unit/)）：

| 測試檔案 | 測試對象 |
|---------|---------|
| [`tests/unit/test_error_classifier.py`](../tests/unit/test_error_classifier.py) | `ErrorClassifier` — 9 種錯誤類別分類 |
| [`tests/unit/test_resilient_pipeline.py`](../tests/unit/test_resilient_pipeline.py) | `ResilientLLMPipeline` — fallback 觸發、非 fallback 立即拋出 |
| [`tests/unit/test_llm_provider_service.py`](../tests/unit/test_llm_provider_service.py) | `LLMProviderService` — CRUD、加密、409 衝突 |
| [`tests/unit/test_llm_model_service.py`](../tests/unit/test_llm_model_service.py) | `LLMModelService` — CRUD、探索快取、批次匯入 |
| [`tests/unit/test_tier_binding_service.py`](../tests/unit/test_tier_binding_service.py) | `LLMTierBindingService` — 鏈驗證（7 條規則） |
| [`tests/unit/test_agent_override_service.py`](../tests/unit/test_agent_override_service.py) | `LLMAgentOverrideService` — resolve 邏輯、forbid 過濾 |
| [`tests/unit/test_ollama_gateway.py`](../tests/unit/test_ollama_gateway.py) | `OllamaGateway` — ping、list_models |
| [`tests/unit/test_discovery_parsers.py`](../tests/unit/test_discovery_parsers.py) | Discovery Parsers — OpenAI / Gemini / Ollama 格式 |

**Integration Tests**（[`tests/integration/`](../tests/integration/)）：

| 測試檔案 | 測試場景 |
|---------|---------|
| [`tests/integration/test_multi_provider_fallback.py`](../tests/integration/test_multi_provider_fallback.py) | 6 個場景：Gemini 429 → fallback Claude、Ollama 連線拒絕 → fallback OpenAI、CIO forbid_local 過濾、forbid_fallback 立即失敗、所有候選失敗（`AllCandidatesFailedError`）、Provider/Model CRUD + 409 衝突 |

### 8.2 執行指令

```bash
# 執行所有 LLM 相關 unit tests
pytest tests/unit/test_error_classifier.py \
       tests/unit/test_resilient_pipeline.py \
       tests/unit/test_llm_provider_service.py \
       tests/unit/test_llm_model_service.py \
       tests/unit/test_tier_binding_service.py \
       tests/unit/test_agent_override_service.py \
       tests/unit/test_ollama_gateway.py \
       tests/unit/test_discovery_parsers.py \
       -v

# 執行 integration tests
pytest tests/integration/test_multi_provider_fallback.py -v

# 執行所有測試
pytest tests/ -v --tb=short
```

### 8.3 測試覆蓋範圍說明

- **ErrorClassifier**：HTTP 狀態碼對應、例外類型名稱匹配、訊息關鍵字匹配、`should_fallback` 決策
- **ResilientLLMPipeline**：成功路徑、fallback 路徑、非 fallback 錯誤立即拋出（AUTH_FAILURE）、所有候選失敗、指數退避重試
- **Service 層**：CRUD 操作、加密/解密、ProviderCatalog 驗證、409 衝突保護、鏈驗證 7 條規則、resolve 邏輯（override_tier / primary_model_id / forbid_local / forbid_fallback）
- **Integration**：完整 fallback 鏈（mock gateway）、Agent Override 過濾行為

---

## 9. 已知限制與後續改進

### 9.1 已知限制

| 限制 | 說明 | 來源 |
|------|------|------|
| **只有 OllamaGateway 實作 `ping()`** | 其他 Provider 的 `test_connection` 回傳 `ok: false, error: "Gateway.ping not implemented"`，無法真正驗證連線 | [`llm_provider_service.py`](../src/services/llm_provider_service.py) NOTE |
| **`fallback_model_ids` 為邏輯 FK** | PostgreSQL 無法對 JSONB 陣列元素設定 FK，由應用層驗證；直接操作 DB 可能產生孤立引用 | [`models.py`](../src/data/models.py) NOTE |
| **探索快取為 in-memory** | `LLMModelService` 的探索結果快取為 process-local in-memory TTL（5 分鐘），多 worker 環境下各 worker 獨立快取 | [`llm_model_service.py`](../src/services/llm_model_service.py) |
| **Anthropic Gateway 為 Phase A 佔位** | `anthropic` provider_code 目前指向 `OpenAIGateway`（OpenAI 相容介面），原生 `/v1/messages` Gateway 延後到 Phase C | [`llm_providers.yaml`](../config/llm_providers.yaml) notes |
| **Groq Gateway 為 OpenAI 相容佔位** | `groq` provider_code 目前指向 `OpenAIGateway` | [`llm_providers.yaml`](../config/llm_providers.yaml) |
| **`LLM_CREDENTIAL_KEY` 缺少時降級** | 若未設定 `LLM_CREDENTIAL_KEY`，API Key 以 base64+HMAC obfuscation 儲存，不具備真正加密保護 | [`llm_credential_cipher.py`](../src/services/llm_credential_cipher.py) TODO |
| **JSONB 在 SQLite 降級為 JSON** | 本地開發使用 SQLite 時，`JSONB` 欄位降級為 `JSON`，失去 PostgreSQL 的 JSONB 索引與操作符優勢 | [`models.py`](../src/data/models.py) NOTE |
| **`budget_aware` 路由邏輯未完整實作** | `budget_aware` 旗標已存在，但路由邏輯目前僅估算費用，尚未實作基於預算的動態路由 | [`llm_tier_binding_service.py`](../src/services/llm_tier_binding_service.py) |

### 9.2 後續改進方向

| 優先級 | 改進項目 | 說明 |
|--------|---------|------|
| P0 | **為所有 Gateway 實作 `ping()`** | OpenRouter、Gemini、OpenAI 應實作輕量健康檢查端點 |
| P0 | **原生 AnthropicGateway** | 實作 `/v1/messages` 原生介面，取代 OpenAI 相容佔位 |
| P1 | **探索快取改用 Redis** | 多 worker 環境下共享探索快取，避免重複呼叫 Provider API |
| P1 | **Embedding 模型多 Provider** | 目前 Embedding 模型未納入多 Provider 管理（設計文件 §0.2 非目標） |
| P1 | **完整 `budget_aware` 路由邏輯** | 基於每日費用估算動態選擇成本最低的可用候選 |
| P2 | **原生 GroqGateway** | 實作 Groq 原生介面（目前使用 OpenAI 相容佔位） |
| P2 | **`fallback_model_ids` DB 層驗證** | 考慮使用觸發器或定期一致性檢查，確保 JSONB 中的 model UUID 有效 |
| P2 | **Provider 健康狀態定期輪詢** | 目前健康狀態僅在手動 Test 時更新，可加入背景定期輪詢 |
| P3 | **前端 Tier Binding 拖曳排序** | Fallback 鏈目前以下拉選單操作，可改為拖曳排序提升 UX |
| P3 | **使用量統計整合** | 將 `llm_usage_logs` 與 Provider/Model 頁面整合，顯示實際使用量與費用 |
