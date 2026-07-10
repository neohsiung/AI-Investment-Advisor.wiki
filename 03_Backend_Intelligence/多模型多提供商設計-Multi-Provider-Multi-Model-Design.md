# 多提供商 / 多模型路由與 Fallback 架構設計

> **文件版本**：v2.0（階段 3b 設計精修）
> **所屬階段**：投資顧問系統多模型備援專案 — 階段 3b（架構設計精修）
> **前置文件**：
>
> - [`docs/architecture/local_model_fallback_research.md`](local_model_fallback_research.md:1)（階段 1：本地模型可行性研究）
> - [`docs/architecture/local_model_replacement_analysis.md`](local_model_replacement_analysis.md:1)（階段 2：替換分析與 P0/P1 決策）
> **後續階段**：階段 4（Code 模式實作）將依本文件落地

## v2.0 主要變更（相對 v1.0）

1. **Provider / Model / Tier 三層徹底脫鉤**：
   - v1.0 的 `llm_tier_bindings.candidates` 內嵌 `{provider_id, model: "字串"}` → v2.0 改為 `primary_model_id (FK)` + `fallback_model_ids JSONB[FK]`，全數以外鍵引用 [`llm_models.id`](#32-llm_models-模型獨立實體-新增)。
   - 新增 [`llm_models`](#32-llm_models-模型獨立實體-新增) 獨立表，Model 可手動新增、Provider 探索匯入或 seed；獨立於 Tier 建制。
   - [`llm_provider_configs`](#) 更名為 [`llm_providers`](#31-llm_providers-provider-獨立實體) 並與 Model 脫鉤（不再紀錄 tier 意圖）。
2. **API 拆為三組獨立 CRUD**：`/providers`、`/models`（含 `/providers/{id}/discover-models`）、`/tiers` + `/agent-overrides`；新增 [`GET /models/{id}/usages`](#453-get-modelsidusages) 查引用。
3. **Next.js 四 Tab 重新定義**：Tab A Providers / Tab B Models（含 Discover）/ Tab C Tier Bindings / Tab D Agent Overrides；移除 v1.0 的「本地模型 Tab D」獨立頁（Ollama 納入 Models 表，僅在 Provider 詳情頁放置 Ollama-specific 提示）。
4. **移除 Streamlit AI Config 入口**：[`services/dashboard/src/pages/settings_tabs/ai_config_tab.py`](../../services/dashboard/src/pages/settings_tabs/ai_config_tab.py:1) 徹底刪除，[`services/dashboard/src/pages/06_Settings.py`](../../services/dashboard/src/pages/06_Settings.py:1) 的「AI 模型」導覽項改為導引使用者至 Next.js `/settings` 頁面。詳見 [§10](#10-streamlit-ai-config-移除計劃)。
5. **實作任務重組為 Phase A / B / C**：以「Provider+Model 先行、Tier 後綁、Agent 覆寫 + Streamlit 清理收尾」為主線，共 19 項任務。詳見 [§8](#8-實作計劃-phase-a--b--c)。

---

## 0. 目標與範圍

### 0.1 目標

1. 讓系統能透過**設定**（DB / Next.js UI / 環境變數）動態切換 LLM Provider 與模型，無需改 code。
3. 將現有「Tier → 單一模型字串」升級為「**Tier → 主 Model (FK) + fallback Model 鏈 (FK 陣列)**」，當主模型故障、超時或觸發 rate-limit（或 404 Model Not Found）時自動切到下一候選。
4. **移除硬編碼預設值**：自 v2.1 起，系統不再於 `tier_config.py` 提供硬編碼模型預設值（避免 404），強制使用 DB 或環境變數設定。
4. 提供 per-Agent **覆寫層**，允許特定 Agent（例如 CIO）強制走高階雲端模型，或允許高頻 Agent（SkillRouter）偏向本地 Ollama。
5. 擴充前端 Next.js [`AIEnginePanel`](../../frontend/src/app/settings/page.tsx:1) 為四個獨立 Tab；**移除 Streamlit 的 `ai_config_tab`**，統一由 Next.js 管理 LLM 設定。
6. 整合 Ollama 本地模型（P0：`qwen2.5:7b` / P1：`qwen2.5:14b`）、保留 Anthropic 原生與 Groq 擴充點。

### 0.2 非目標

- 不在本文件中設計 embedding 模型的多 Provider（將延伸到後續階段）。
- 不重寫 [`budget_aware_model_router`](../../src/infrastructure/llm/budget_aware_model_router.py:1)，僅擴充其 `_build_config` 回傳多候選。
- 不變更 [`ILLMGateway`](../../src/domain/interfaces.py:1) 介面核心簽名（`chat` / `stream_chat` / `embed` 保留），僅新增 optional 的 `ping` / `list_models`。

### 0.3 限制

- **階段 3b 僅產出 Markdown**，不修改任何 `.py` / `.ts` / `.tsx` / SQL 檔案。本文件包含完整規格，供階段 4 逐條落地。

---

## 1. 系統架構總覽

### 1.1 現況與目標對比

| 維度           | 現況                                                                                   | 目標                                                                                                                                         |
| -------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Provider 註冊  | 硬編碼於 [`LLMGatewayFactory._REGISTRY`](../../src/infrastructure/llm/llm_gateway.py:1) | 設定檔（YAML seed）+ DB 驅動的 Provider Catalog；**Provider 為獨立實體**，可獨立 CRUD                                                        |
| Model 管理     | 模型僅以字串存在於環境變數 `AI_MODEL_*`                                                | **Model 為獨立實體**（`llm_models` 表），手動新增 / Provider 探索 / seed 三種來源；帶能力 flag 與成本                                        |
| Tier → 模型    | 1 Tier → 1 模型（字串）                                                                | 1 Tier → **主 Model FK + N 個 fallback Model FK**；永不內嵌模型字串                                                                          |
| Agent 覆寫     | 無                                                                                     | per-Agent / per-User 表驅動覆寫（[`llm_agent_overrides`](#34-llm_agent_overrides-改寫)），覆寫內容亦以 FK 引用 Model                          |
| Fallback       | [`RetryLLMGateway`](../../src/infrastructure/llm/llm_gateway.py:1) 僅同模型重試        | 分類錯誤 → 跨 Model / 跨 Provider 切換（`ResilientLLMPipeline`）                                                                             |
| 本地模型       | 無                                                                                     | Ollama 作為 Provider 之一，Model 透過 `/api/tags` 探索後匯入 `llm_models`                                                                   |
| UI             | 4 個模型字串輸入框 + 單一 API Key                                                      | **僅 Next.js**，四個獨立 Tab：Providers / Models / Tier Bindings / Agent Overrides；Streamlit `ai_config_tab` 移除                           |

### 1.2 目標架構圖

```mermaid
flowchart TB
    subgraph UI[設定 UI 僅 Next.js]
        NX[Next.js AIEnginePanel<br/>Tab A Providers<br/>Tab B Models<br/>Tab C Tier Bindings<br/>Tab D Agent Overrides]
    end

    subgraph ST[Streamlit]
        STX[06_Settings AI 模型項<br/>改為導引訊息<br/>指向 Next.js settings 頁]
    end

    subgraph API[FastAPI v1/settings/llm/*]
        EP1[Providers CRUD<br/>GET POST PATCH DELETE]
        EP2[Models CRUD<br/>GET POST PATCH DELETE]
        EP3[Discover<br/>POST /providers/:id/discover-models]
        EP4[Usages<br/>GET /models/:id/usages]
        EP5[Tiers CRUD<br/>GET PUT]
        EP6[Agent Overrides CRUD<br/>GET PUT]
        EP7[Test<br/>POST /providers/:id/test]
    end

    subgraph SVC[Service 層]
        PSV[ProviderService]
        MSV[ModelService 含 discovery]
        TSV[TierBindingService]
        ASV[AgentOverrideService]
    end

    subgraph REPO[Repository + DB]
        R1[(llm_providers)]
        R2[(llm_models)]
        R3[(llm_tier_bindings)]
        R4[(llm_agent_overrides)]
    end

    subgraph ROUTER[路由器]
        BR[BudgetAwareModelRouter<br/>擴充 resolve FK 到鏈]
        CR[CouncilTierRouter<br/>保持不變 只選 tier]
        RP[ResilientLLMPipeline<br/>執行 fallback]
    end

    subgraph GW[Gateway 工廠]
        PF[ProviderFactory<br/>plugin 註冊]
        GW1[OpenAIGateway]
        GW2[OpenRouterGateway]
        GW3[GeminiGateway]
        GW4[OllamaGateway]
        GW5[AnthropicGateway]
        GW6[GroqGateway]
    end

    NX --> API
    STX -.只顯示導引.-> NX
    API --> SVC
    SVC --> REPO
    R1 -->|FK| R2
    R2 -->|FK| R3
    R2 -->|FK| R4
    Agent[Agent 呼叫] --> BR
    BR -->|主+fallback 鏈 解析 FK| RP
    CR --> BR
    RP --> PF
    PF --> GW1 & GW2 & GW3 & GW4 & GW5 & GW6

    classDef new fill:#fff4d6,stroke:#f5a623,stroke-width:2px
    classDef removed fill:#f8d7da,stroke:#c0392b,stroke-width:2px,stroke-dasharray: 5 5
    class R1,R2,R3,R4,RP,PSV,MSV,TSV,ASV,EP1,EP2,EP3,EP4,EP5,EP6,EP7 new
    class STX removed
```

### 1.3 資料流：一次 LLM 調用的 Fallback 流程

```mermaid
sequenceDiagram
    participant Agent
    participant BR as BudgetAwareModelRouter
    participant AO as AgentOverrideResolver
    participant TSV as TierBindingService
    participant MSV as ModelService
    participant RP as ResilientLLMPipeline
    participant PF as ProviderFactory
    participant G1 as Gateway 主
    participant G2 as Gateway fallback

    Agent->>BR: get_config tier=smart agent=CIO
    BR->>AO: 查 agent override
    AO-->>BR: 無覆寫 或 回傳覆寫 model_ids 鏈
    BR->>TSV: 讀 llm_tier_bindings smart<br/>取 primary_model_id + fallback_model_ids
    TSV->>MSV: 解析 FK -> Model 物件含 provider_id model_code
    MSV-->>TSV: [Model gemini-2.5-pro, Model claude-sonnet-4.5, Model qwen-14b]
    TSV-->>BR: LLMConfigChain 含 3 個候選
    BR-->>Agent: chain
    Agent->>RP: execute messages chain
    RP->>PF: create gemini
    PF-->>RP: GeminiGateway
    RP->>G1: chat
    G1--xRP: 429 Rate Limit
    RP->>RP: 分類錯誤 可 fallback
    RP->>PF: create anthropic
    PF-->>RP: AnthropicGateway
    RP->>G2: chat claude-sonnet-4.5
    G2-->>RP: OK response
    RP-->>Agent: response 含 used_model 與 attempted 紀錄
```

---

## 2. 多提供商 Gateway 擴充設計

### 2.1 Provider 抽象：`ProviderSpec`

現有 [`ILLMGateway`](../../src/domain/interfaces.py:1) 只定義 `chat / stream_chat / embed`，缺乏「這個 Provider 是誰、支援什麼、怎麼認證」。本文件新增 `ProviderSpec` dataclass 作為 Provider 的 **自我描述**（仍然是程式層面的 plugin metadata，與 DB 的 `llm_providers` 表互補）。

```text
# 新增於 src/infrastructure/llm/provider_spec.py（階段 4 才建立）

@dataclass
class ProviderCapabilities:
    tool_calling: bool = False          # function calling 支援
    streaming: bool = True              # SSE 串流
    vision: bool = False                # 多模態圖像輸入
    json_mode: bool = False             # response_format=json_object
    embeddings: bool = False            # /embeddings endpoint
    local: bool = False                 # 是否本地（不計費）

@dataclass
class ProviderSpec:
    code: str                           # 唯一識別（kebab-case），例 "ollama"；對應 llm_providers.provider_code
    display_name: str                   # 人類可讀，例 "Ollama (Local)"
    gateway_class: str                  # 完整 import path，例 "src.infrastructure.llm.llm_gateway.OllamaGateway"
    default_base_url: str               # 預設 endpoint
    auth_type: Literal["bearer", "api_key_query", "none", "custom"]
    api_key_env: Optional[str]          # 環境變數名 例 "OPENAI_API_KEY"
    models_endpoint: Optional[str]      # Discovery 用，例 "/models" 或 "/api/tags"
    discovery_parser: str               # Parser 函式名稱 例 "parse_openai_models" / "parse_ollama_tags"
    pricing_source: Optional[str]       # "openrouter" | "static" | "zero"（local）
    default_capabilities: ProviderCapabilities
    healthcheck_endpoint: Optional[str]
    notes: str = ""
```

> **與 v1.0 差異**：欄位 `id` 改名 `code`（與 DB `provider_code` 對齊、避免與 UUID PK 混淆）；新增 `discovery_parser` 明示 `/models` 回應解析策略（因為 OpenAI `/v1/models` 與 Ollama `/api/tags` 回應結構不同）。

### 2.2 註冊機制：YAML seed + DB + Plugin

**三層優先順序**：

1. **內建清單（seed YAML）**：`config/llm_providers.yaml`，在 app 啟動時載入進 `ProviderCatalog`（僅提供 `ProviderSpec` metadata，不代表使用者已啟用）。
2. **DB（使用者實例）**：使用者在 UI 新增 / 編輯的 Provider 存在 `llm_providers` 表，包含 `provider_code`（對應到 `ProviderSpec.code`）、`base_url`、加密 api_key、enabled。
3. **程式碼 plugin**：保留 `ProviderCatalog.register(spec)` API，供 3rd-party（未來 Bedrock / Azure OpenAI）以 `entry_point` 或直接呼叫注入。

> **重要觀念（v2.0 強調）**：
>
> - YAML seed 只決定**支援哪些 Provider 類型（類別）**。
> - DB 的 `llm_providers` 表記錄**使用者實例化的 Provider**（同一 `provider_code` 可能有多個實例，例如多組 OpenRouter 金鑰——階段 4 可延伸為 `UNIQUE(user_id, provider_code, display_name)`）。
> - 使用者能新增「一個 Ollama」，不必同時決定「哪個 Tier 要用它」——這就是三層脫鉤的第一層。

**`config/llm_providers.yaml`（seed 範例）**：

```yaml
providers:
  - code: openrouter
    display_name: "OpenRouter"
    gateway_class: "src.infrastructure.llm.llm_gateway.OpenRouterGateway"
    default_base_url: "https://openrouter.ai/api/v1"
    auth_type: bearer
    api_key_env: OPENROUTER_API_KEY
    models_endpoint: "/models"
    discovery_parser: "parse_openai_models"
    pricing_source: openrouter
    healthcheck_endpoint: "/models"
    default_capabilities:
      tool_calling: true
      streaming: true
      vision: true
      json_mode: true
      embeddings: true
      local: false

  - code: openai
    display_name: "OpenAI"
    gateway_class: "src.infrastructure.llm.llm_gateway.OpenAIGateway"
    default_base_url: "https://api.openai.com/v1"
    auth_type: bearer
    api_key_env: OPENAI_API_KEY
    models_endpoint: "/models"
    discovery_parser: "parse_openai_models"
    pricing_source: static
    healthcheck_endpoint: "/models"
    default_capabilities:
      tool_calling: true
      streaming: true
      vision: true
      json_mode: true
      embeddings: true
      local: false

  - code: gemini
    display_name: "Google Gemini"
    gateway_class: "src.infrastructure.llm.llm_gateway.GeminiGateway"
    default_base_url: "https://generativelanguage.googleapis.com/v1beta"
    auth_type: api_key_query
    api_key_env: GEMINI_API_KEY
    models_endpoint: "/models"
    discovery_parser: "parse_gemini_models"
    pricing_source: static
    healthcheck_endpoint: "/models"
    default_capabilities:
      tool_calling: true
      streaming: true
      vision: true
      json_mode: true
      embeddings: true
      local: false

  - code: ollama
    display_name: "Ollama (Local)"
    gateway_class: "src.infrastructure.llm.llm_gateway.OllamaGateway"
    default_base_url: "http://localhost:11434/v1"
    auth_type: none
    api_key_env: null
    models_endpoint: "/api/tags"
    discovery_parser: "parse_ollama_tags"
    pricing_source: zero
    healthcheck_endpoint: "/api/tags"
    default_capabilities:
      tool_calling: true
      streaming: true
      vision: false
      json_mode: true
      embeddings: true
      local: true
    notes: "本地部署。需啟動 ollama serve 並 pull 模型；model discovery 透過 /api/tags 取得已下載列表。"

  - code: anthropic
    display_name: "Anthropic (Native)"
    gateway_class: "src.infrastructure.llm.llm_gateway.AnthropicGateway"
    default_base_url: "https://api.anthropic.com/v1"
    auth_type: custom
    api_key_env: ANTHROPIC_API_KEY
    models_endpoint: null       # Anthropic 無公開 /models → discovery 走靜態清單
    discovery_parser: "parse_anthropic_static"
    pricing_source: static
    healthcheck_endpoint: "/messages"
    default_capabilities:
      tool_calling: true
      streaming: true
      vision: true
      json_mode: false
      embeddings: false
      local: false

  - code: groq
    display_name: "Groq (Fast Inference)"
    gateway_class: "src.infrastructure.llm.llm_gateway.GroqGateway"
    default_base_url: "https://api.groq.com/openai/v1"
    auth_type: bearer
    api_key_env: GROQ_API_KEY
    models_endpoint: "/models"
    discovery_parser: "parse_openai_models"
    pricing_source: static
    healthcheck_endpoint: "/models"
    default_capabilities:
      tool_calling: true
      streaming: true
      vision: false
      json_mode: true
      embeddings: false
      local: false
```

### 2.3 Gateway 實作策略

| Provider      | 實作方式                                                                                     | 備註                                    |
| ------------- | -------------------------------------------------------------------------------------------- | --------------------------------------- |
| OpenRouter    | 保留現有 [`OpenRouterGateway`](../../src/infrastructure/llm/llm_gateway.py:1)                | 無改動                                  |
| Gemini        | 保留現有 [`GeminiGateway`](../../src/infrastructure/llm/llm_gateway.py:1)                    | 無改動                                  |
| OpenAI        | 保留現有 [`OpenAIGateway`](../../src/infrastructure/llm/llm_gateway.py:1)                    | 已支援 `base_url` 覆寫                  |
| **Ollama**    | 新類別 `OllamaGateway(OpenAIGateway)`，覆寫 `list_models`（走 `/api/tags`）與 `ping`          | Chat/embed 走 OpenAI 相容端點，省去重寫 |
| **Anthropic** | 全新 `AnthropicGateway`，獨立實作（`x-api-key` + `/v1/messages` 格式）                        | 參考階段 1 研究報告                     |
| **Groq**      | 新類別 `GroqGateway(OpenAIGateway)`，僅覆寫 `default_base_url`                                | OpenAI 相容                             |

### 2.4 健康檢查與 Model Discovery 介面

`ILLMGateway` **擴充**（非破壞性）：

```text
class ILLMGateway(Protocol):
    # 既有（保留）
    async def chat(self, messages, config) -> str: ...
    async def stream_chat(self, messages, config) -> AsyncGenerator[str, None]: ...
    async def embed(self, text, config) -> List[float]: ...

    # 新增 (可選；預設拋 NotImplementedError)
    async def ping(self, config: LLMConfig) -> PingResult: ...
    async def list_models(self, config: LLMConfig) -> List[DiscoveredModel]: ...


@dataclass
class PingResult:
    ok: bool
    latency_ms: float
    error: Optional[str] = None
    detail: Optional[dict] = None

@dataclass
class DiscoveredModel:
    model_code: str                     # e.g. "qwen2.5:7b" or "google/gemini-2.5-pro"
    display_name: str
    context_window: Optional[int] = None
    input_cost_per_1k: Optional[float] = None      # USD / 1K tokens
    output_cost_per_1k: Optional[float] = None
    capabilities: Optional[dict] = None            # {"tool_calling": True, ...}
    raw: Optional[dict] = None                     # 原始 API 回應，供 debug
```

> `DiscoveredModel` 是 discovery 回傳型別；與 DB `llm_models` 的記錄分開——使用者選擇哪些 discovered models 要寫入 DB 由 [`POST /providers/{id}/discover-models`](#444-post-providersiddiscover-models) 的「batch import」決定。

---

## 3. 資料模型（三層脫鉤 DB 設計）

> **設計原則**：
>
> 1. **Provider、Model、Tier Binding 為三張獨立表**，互相以外鍵引用，從不內嵌字串。
> 2. **外鍵一律 `ON DELETE RESTRICT`**：Model 被 Tier 引用不可刪、Provider 有 Model 不可刪；改以「停用 + 影響範圍查詢」流程處理。
> 3. **Tier 不能建立 Model**：Tier UI 的 Model 下拉選單只能從既有 `llm_models` 取；新增 Model 必須在 [Tab B Models](#52-tab-b-models-model-獨立-crud-含-discovery) 完成。
> 4. `user_id='SYSTEM'` 代表全域預設；首次啟動由 seed 腳本寫入。

資料庫使用 PostgreSQL。所有 PK 為 UUID、時間戳為 `TIMESTAMPTZ`。

### 3.1 `llm_providers`（Provider 獨立實體）

> 取代 v1.0 的 `llm_provider_configs`。僅描述「使用者擁有哪些 Provider 實例」，不涉及 Tier / Model 綁定。

| 欄位                    | 型別          | 約束                                                                                    | 說明                                                                 |
| ----------------------- | ------------- | --------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `id`                    | `UUID`        | PK, default `gen_random_uuid()`                                                         | 使用 UUID 因為同一 user 可能多組 provider 實例                       |
| `user_id`               | `TEXT`        | NOT NULL, FK → `users.id` ON DELETE CASCADE                                             | 或 `SYSTEM` 代表全域預設                                             |
| `provider_code`         | `TEXT`        | NOT NULL, CHECK IN (YAML seed 清單)                                                     | 對應 `ProviderSpec.code`，例 `openrouter`、`ollama`                  |
| `display_name`          | `TEXT`        | NOT NULL                                                                                | 使用者自訂（預設繼承 `ProviderSpec.display_name`）                   |
| `base_url`              | `TEXT`        |                                                                                         | 為 NULL 時 fallback 到 YAML `default_base_url`                       |
| `encrypted_api_key`     | `TEXT`        |                                                                                         | 加密後儲存（沿用既有 settings 加密策略）；明文不進 DB                |
| `enabled`               | `BOOLEAN`     | NOT NULL DEFAULT `TRUE`                                                                 |                                                                      |
| `extra_config`          | `JSONB`       | NOT NULL DEFAULT `'{}'`                                                                 | 預留（proxy、timeout、custom headers）                               |
| `health_status`         | `TEXT`        | CHECK IN (`ok`, `error`, `unknown`, NULL)                                               |                                                                      |
| `health_detail`         | `JSONB`       |                                                                                         | `{"latency_ms": ..., "error": "..."}`                                |
| `last_checked_at`       | `TIMESTAMPTZ` |                                                                                         |                                                                      |
| `created_at`            | `TIMESTAMPTZ` | NOT NULL DEFAULT `NOW()`                                                                |                                                                      |
| `updated_at`            | `TIMESTAMPTZ` | NOT NULL DEFAULT `NOW()`                                                                |                                                                      |

**索引與約束**：

- `UNIQUE (user_id, provider_code, display_name)` — 同一使用者同一類型可有多實例但顯示名不得重複
- `INDEX (user_id, enabled)` — UI 列表查詢
- `INDEX (provider_code)` — 跨使用者統計

**刪除規則**：

- 若 `llm_models WHERE provider_id = ?` 還有資料 → **API 層以 409 Conflict 拒絕**，訊息：「此 Provider 下仍有 N 個 Model，請先刪除或移至其他 Provider」。
- 可選「停用」替代刪除：`enabled=false`，此時該 Provider 下的 Model 仍可存在但不會被 Resilient pipeline 使用。

### 3.2 `llm_models`（Model 獨立實體，新增）

> v2.0 的關鍵新表。Model 的來源 (`source`) 區分：
>
> - `manual`：使用者手動輸入 model_code 與能力
> - `auto_discovered`：透過 `POST /providers/{id}/discover-models` 匯入（`raw_discovery JSONB` 保留原始 API 回應）
> - `seed`：YAML seed 或 `scripts/seed_llm_defaults.py` 建立

| 欄位                   | 型別          | 約束                                                                  | 說明                                                          |
| ---------------------- | ------------- | --------------------------------------------------------------------- | ------------------------------------------------------------- |
| `id`                   | `UUID`        | PK, default `gen_random_uuid()`                                       | Tier / Override 皆以此 FK 引用                                |
| `provider_id`          | `UUID`        | NOT NULL, **FK → `llm_providers.id` ON DELETE RESTRICT**              | 不可直接刪 Provider                                           |
| `model_code`           | `TEXT`        | NOT NULL                                                              | 例 `gpt-4.1-nano`、`qwen2.5:14b`、`google/gemini-2.5-pro`     |
| `display_name`         | `TEXT`        | NOT NULL                                                              | UI 顯示用                                                     |
| `capability_tool_calling` | `BOOLEAN`  | NOT NULL DEFAULT `FALSE`                                              | 能力 flag 平鋪為欄位（便於 SQL 篩選 Tier 候選）              |
| `capability_vision`    | `BOOLEAN`     | NOT NULL DEFAULT `FALSE`                                              |                                                               |
| `capability_json_mode` | `BOOLEAN`     | NOT NULL DEFAULT `FALSE`                                              |                                                               |
| `capability_streaming` | `BOOLEAN`     | NOT NULL DEFAULT `TRUE`                                               |                                                               |
| `capability_embeddings`| `BOOLEAN`     | NOT NULL DEFAULT `FALSE`                                              |                                                               |
| `context_window`       | `INTEGER`     |                                                                       | tokens 上限，例 `32768`                                       |
| `input_cost_per_1k`    | `NUMERIC(12,6)`|                                                                      | USD / 1K input tokens；本地模型為 `0`                         |
| `output_cost_per_1k`   | `NUMERIC(12,6)`|                                                                      | USD / 1K output tokens                                        |
| `source`               | `TEXT`        | NOT NULL, CHECK IN (`manual`, `auto_discovered`, `seed`)              |                                                               |
| `raw_discovery`        | `JSONB`       |                                                                       | 僅當 `source=auto_discovered` 時保留原始 API 回應             |
| `enabled`              | `BOOLEAN`     | NOT NULL DEFAULT `TRUE`                                               | 停用後不能被 Tier 選用（UI 灰顯）                             |
| `notes`                | `TEXT`        |                                                                       |                                                               |
| `created_at`           | `TIMESTAMPTZ` | NOT NULL DEFAULT `NOW()`                                              |                                                               |
| `updated_at`           | `TIMESTAMPTZ` | NOT NULL DEFAULT `NOW()`                                              |                                                               |

**索引與約束**：

- `UNIQUE (provider_id, model_code)` — 同一 Provider 下 model_code 不重複
- `INDEX (provider_id, enabled)` — Tier UI 的「某 Provider 底下的模型」下拉
- `INDEX (enabled)` — 全域篩選

**刪除規則**：

- 若 `llm_tier_bindings.primary_model_id = ?` 或 `fallback_model_ids @> ARRAY[?]::jsonb` 或 `llm_agent_overrides` 引用 → **API 層以 409 Conflict 拒絕**；訊息附上引用清單（透過 [`GET /models/{id}/usages`](#453-get-modelsidusages) 組出）。
- 替代方案：UI 提供「停用」(`enabled=false`)。停用後若仍被 Tier 引用，Resilient pipeline 會 skip 此候選（記錄 attempt = `skipped:disabled`）。

### 3.3 `llm_tier_bindings`（改寫 v1.0）

> v1.0 的 `candidates JSONB` 內嵌字串 → v2.0 改為 `primary_model_id` + `fallback_model_ids`，全數外鍵引用 `llm_models.id`。

| 欄位                   | 型別          | 約束                                                                                    | 說明                                                                  |
| ---------------------- | ------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `id`                   | `UUID`        | PK, default `gen_random_uuid()`                                                         |                                                                       |
| `user_id`              | `TEXT`        | NOT NULL, FK → `users.id` ON DELETE CASCADE                                             |                                                                       |
| `tier`                 | `TEXT`        | NOT NULL, CHECK IN (`nano`, `fast`, `smart`, `advanced`)                                |                                                                       |
| `primary_model_id`     | `UUID`        | NOT NULL, **FK → `llm_models.id` ON DELETE RESTRICT**                                   | 主模型                                                                |
| `fallback_model_ids`   | `JSONB`       | NOT NULL DEFAULT `'[]'`                                                                 | 有序 UUID 陣列，例 `["uuid-a", "uuid-b"]`；**邏輯 FK**（見下方驗證）  |
| `per_candidate_config` | `JSONB`       | NOT NULL DEFAULT `'{}'`                                                                 | 可選：per-model 的 `max_retries`/`timeout_seconds`/`conditions`；key 為 model_id，見 3.5 |
| `budget_aware`         | `BOOLEAN`     | NOT NULL DEFAULT `TRUE`                                                                 | 是否受 `BudgetAwareModelRouter` 降級影響                              |
| `updated_at`           | `TIMESTAMPTZ` | NOT NULL DEFAULT `NOW()`                                                                |                                                                       |

**索引與約束**：

- `UNIQUE (user_id, tier)`
- `INDEX (primary_model_id)` — 反查 usages 用
- **應用層驗證**：
  - `fallback_model_ids` 陣列中每個 UUID 必須存在於 `llm_models.id` 且 `enabled=true`（PostgreSQL 目前無法對 JSONB 陣列元素直接設 FK，所以由 `TierBindingService.validate_chain()` 統一檢查）。
  - `primary_model_id` 與 `fallback_model_ids` 總數 ≤ 5。
  - 同一 chain 中不得重複出現相同 model_id。

**`per_candidate_config` 結構範例**：

```json
{
  "uuid-of-ollama-qwen7b": {"max_retries": 2, "timeout_seconds": 30, "conditions": null},
  "uuid-of-openai-gpt4nano": {"max_retries": 2, "timeout_seconds": 30, "conditions": null}
}
```

### 3.4 `llm_agent_overrides`（改寫）

| 欄位                   | 型別          | 約束                                                                                 | 說明                                                   |
| ---------------------- | ------------- | ------------------------------------------------------------------------------------ | ------------------------------------------------------ |
| `id`                   | `UUID`        | PK, default `gen_random_uuid()`                                                      |                                                        |
| `user_id`              | `TEXT`        | NOT NULL, FK → `users.id` ON DELETE CASCADE                                          | 或 `SYSTEM`                                            |
| `agent_name`           | `TEXT`        | NOT NULL                                                                             | 例 `CIO`、`SkillRouter`                                |
| `override_tier`        | `TEXT`        | CHECK IN (`nano`, `fast`, `smart`, `advanced`, NULL)                                  | 若指定，使用該 tier 的鏈                               |
| `primary_model_id`     | `UUID`        | **FK → `llm_models.id` ON DELETE RESTRICT**                                           | 若非 NULL，取代 tier 的 primary                        |
| `fallback_model_ids`   | `JSONB`       | DEFAULT `'[]'`                                                                       | 有序 UUID 陣列，邏輯 FK；同 3.3 驗證規則               |
| `forbid_local`         | `BOOLEAN`     | NOT NULL DEFAULT `FALSE`                                                             | 禁止 fallback 到 `provider_code=ollama` 或 `local=true` |
| `forbid_fallback`      | `BOOLEAN`     | NOT NULL DEFAULT `FALSE`                                                             | 禁止 fallback，一旦主失敗即拋                          |
| `enabled`              | `BOOLEAN`     | NOT NULL DEFAULT `TRUE`                                                              |                                                        |
| `notes`                | `TEXT`        |                                                                                      |                                                        |
| `created_at`           | `TIMESTAMPTZ` | NOT NULL DEFAULT `NOW()`                                                             |                                                        |
| `updated_at`           | `TIMESTAMPTZ` | NOT NULL DEFAULT `NOW()`                                                             |                                                        |

**索引與約束**：

- `UNIQUE (user_id, agent_name)`
- `INDEX (agent_name)`
- **應用層驗證**：
  - `override_tier` 與 `primary_model_id` 至少擇一非空
  - `fallback_model_ids` 驗證同 3.3

### 3.5 三層關聯圖（ERD）

```mermaid
erDiagram
    llm_providers ||--o{ llm_models : "owns"
    llm_models ||--o{ llm_tier_bindings : "referenced as primary"
    llm_models }o--o{ llm_tier_bindings : "referenced in fallback JSONB array"
    llm_models ||--o{ llm_agent_overrides : "referenced as primary"
    llm_models }o--o{ llm_agent_overrides : "referenced in fallback JSONB array"
    users ||--o{ llm_providers : owns
    users ||--o{ llm_tier_bindings : owns
    users ||--o{ llm_agent_overrides : owns

    llm_providers {
        uuid id PK
        text user_id FK
        text provider_code
        text display_name
        text base_url
        text encrypted_api_key
        bool enabled
        text health_status
    }
    llm_models {
        uuid id PK
        uuid provider_id FK
        text model_code
        text display_name
        bool capability_tool_calling
        bool capability_vision
        bool capability_json_mode
        int context_window
        numeric input_cost_per_1k
        numeric output_cost_per_1k
        text source
        bool enabled
    }
    llm_tier_bindings {
        uuid id PK
        text user_id FK
        text tier
        uuid primary_model_id FK
        jsonb fallback_model_ids
        jsonb per_candidate_config
        bool budget_aware
    }
    llm_agent_overrides {
        uuid id PK
        text user_id FK
        text agent_name
        text override_tier
        uuid primary_model_id FK
        jsonb fallback_model_ids
        bool forbid_local
        bool forbid_fallback
        bool enabled
    }
```

### 3.6 執行期資料結構

```text
# 新增於 src/infrastructure/llm/llm_config_chain.py（階段 4）

@dataclass(frozen=True)
class ModelRef:
    """Tier / Override 解析後的 in-memory 表示，對應一筆 llm_models 記錄 + 其 Provider。"""
    model_id: UUID
    provider_id: UUID
    provider_code: str                  # e.g. "ollama"
    model_code: str                     # e.g. "qwen2.5:14b"
    base_url: str
    encrypted_api_key: Optional[str]    # 待 Gateway 解密
    capabilities: ProviderCapabilities  # 從 llm_models 欄位組出
    input_cost_per_1k: Optional[float]
    output_cost_per_1k: Optional[float]

@dataclass
class ModelCandidate:
    ref: ModelRef
    priority: int                       # 1 = primary, 2.. = fallback index
    max_retries: int = 2
    timeout_seconds: float = 30.0
    conditions: Optional[dict] = None   # {"min_vix": ..., "max_vix": ..., "allow_local_only": ...}

@dataclass
class LLMConfigChain:
    tier: str
    agent_name: Optional[str]
    candidates: List[ModelCandidate]    # 有序
    budget_aware: bool = True
    forbid_local: bool = False
    forbid_fallback: bool = False
```

### 3.7 預設 Tier 鏈（seed 資料）

> 依階段 2 [`local_model_replacement_analysis.md`](local_model_replacement_analysis.md:1) 的 P0/P1 決策；seed 腳本會 **先建 Provider，再建 Model，再建 Tier 綁定**。

| Tier     | Primary                       | Fallback 1                   | Fallback 2                    |
| -------- | ----------------------------- | ---------------------------- | ----------------------------- |
| nano     | `ollama/qwen2.5:7b`（P0 本地優先） | `openai/gpt-4.1-nano`       | `openrouter/openai/gpt-4.1-nano` |
| fast     | `gemini/gemini-2.5-flash`     | `ollama/qwen2.5:7b`（P1）    | `ollama/qwen2.5:14b`          |
| smart    | `gemini/gemini-2.5-pro`       | `anthropic/claude-sonnet-4.5` | `ollama/qwen2.5:14b`          |
| advanced | `anthropic/claude-sonnet-4.5` | `openrouter/anthropic/claude-opus-4` | `gemini/gemini-2.5-pro`   |

### 3.8 Alembic Migration 規格

階段 4 建立 `alembic/versions/YYYYMMDD_add_llm_multi_provider_tables.py`，`upgrade()` 步驟：

1. `op.create_table("llm_providers", ...)` — 依 3.1
2. `op.create_table("llm_models", ...)` — 依 3.2，`provider_id` FK `ON DELETE RESTRICT`
3. `op.create_table("llm_tier_bindings", ...)` — 依 3.3，`primary_model_id` FK `ON DELETE RESTRICT`
4. `op.create_table("llm_agent_overrides", ...)` — 依 3.4
5. 索引與 unique constraint（見各小節）

`downgrade()`：反向 drop（`llm_agent_overrides` → `llm_tier_bindings` → `llm_models` → `llm_providers`）。

---

## 4. API 端點規格

所有端點掛載在 `/api/v1/settings/llm/` 之下，沿用既有 [`get_current_user_id`](../../src/api/v1/router.py:1) 依賴注入。

### 4.1 Provider CRUD（獨立管 Provider）

#### 4.1.1 `GET /api/v1/settings/llm/providers`

列出該用戶所有 Provider。`encrypted_api_key` 一律以 mask 形式回傳（`sk-****xxxx`）。

**回應 200**：

```json
{
  "status": "success",
  "data": [
    {
      "id": "8c1a-uuid",
      "provider_code": "openrouter",
      "display_name": "OpenRouter (Main)",
      "base_url": "https://openrouter.ai/api/v1",
      "api_key_masked": "sk-or-****f7ba",
      "enabled": true,
      "extra_config": {},
      "default_capabilities": {"tool_calling": true, "streaming": true, "vision": true, "json_mode": true, "embeddings": true, "local": false},
      "health_status": "ok",
      "health_detail": {"latency_ms": 143},
      "last_checked_at": "2026-04-18T04:00:00Z",
      "model_count": 12
    },
    {
      "id": "4b72-uuid",
      "provider_code": "ollama",
      "display_name": "Ollama (Local)",
      "base_url": "http://localhost:11434/v1",
      "api_key_masked": null,
      "enabled": true,
      "extra_config": {},
      "default_capabilities": {"tool_calling": true, "streaming": true, "vision": false, "json_mode": true, "embeddings": true, "local": true},
      "health_status": "error",
      "health_detail": {"error": "connection refused to :11434"},
      "last_checked_at": "2026-04-18T04:00:00Z",
      "model_count": 2
    }
  ]
}
```

#### 4.1.2 `POST /api/v1/settings/llm/providers`

新增一個 Provider 實例。

**請求**：

```json
{
  "provider_code": "ollama",
  "display_name": "Ollama (Dev)",
  "base_url": "http://localhost:11434/v1",
  "api_key": null,
  "enabled": true
}
```

**驗證**：

- `provider_code` 必須存在於 `ProviderCatalog`（YAML seed）
- `display_name` 在 `(user_id, provider_code)` 下 unique
- `base_url` 必須為合法 URL；為 null 時 fallback 至 YAML `default_base_url`

**回應 201**：`{"status": "success", "data": { ...同 GET 單筆... }}`

#### 4.1.3 `PATCH /api/v1/settings/llm/providers/{id}`

更新指定 Provider。

**請求**（所有欄位可選，只送要改的）：

```json
{
  "display_name": "Ollama (Dev GPU Box)",
  "base_url": "http://gpu-box:11434/v1",
  "api_key": "",        // "" = 清空；null = 不變
  "enabled": true
}
```

**回應 200**：`{"status": "success", "data": { ...更新後... }}`

#### 4.1.4 `DELETE /api/v1/settings/llm/providers/{id}`

刪除 Provider。

**前置檢查**：若 `SELECT COUNT(*) FROM llm_models WHERE provider_id = ?` > 0 → 回 **409 Conflict**：

```json
{
  "status": "error",
  "error_code": "PROVIDER_HAS_MODELS",
  "detail": "此 Provider 下仍有 2 個 Model，請先移除 Models 或改用停用 (enabled=false)。",
  "models_count": 2
}
```

**回應 204**：無內容。

#### 4.1.5 `POST /api/v1/settings/llm/providers/{id}/test`

連線測試（呼叫 `Gateway.ping()`）。可選帶未儲存的 `base_url` / `api_key` 做即時驗證。

**請求**（皆 optional）：

```json
{ "base_url": "http://localhost:11434/v1", "api_key": null }
```

**回應 200**（成功）：

```json
{ "status": "success", "ok": true, "latency_ms": 45.2, "detail": {"available_models": 3}, "error": null }
```

**回應 200**（失敗，不回 5xx 以便前端顯示錯誤）：

```json
{ "status": "error", "ok": false, "latency_ms": 2000.0, "detail": null, "error": "ConnectionError: connection refused to localhost:11434" }
```

### 4.2 Model CRUD（Model 獨立管理）

#### 4.2.1 `GET /api/v1/settings/llm/models`

列出所有 Model（跨 Provider），支援篩選：

- `?provider_id=<uuid>` — 只列該 Provider 下的模型
- `?enabled=true` — 只列啟用的
- `?capability=tool_calling` — 只列具備特定能力的

**回應 200**：

```json
{
  "status": "success",
  "data": [
    {
      "id": "aa11-uuid",
      "provider_id": "8c1a-uuid",
      "provider_code": "openrouter",
      "provider_display_name": "OpenRouter (Main)",
      "model_code": "google/gemini-2.5-pro",
      "display_name": "Gemini 2.5 Pro (via OpenRouter)",
      "capabilities": {
        "tool_calling": true, "vision": true, "json_mode": true,
        "streaming": true, "embeddings": false
      },
      "context_window": 1048576,
      "input_cost_per_1k": 0.00125,
      "output_cost_per_1k": 0.005,
      "source": "auto_discovered",
      "enabled": true,
      "notes": null,
      "usages_count": 2
    }
  ]
}
```

#### 4.2.2 `GET /api/v1/settings/llm/providers/{provider_id}/models`

列出特定 Provider 下的 Model（`?provider_id=` 的便捷變體）。回應同 4.2.1。

#### 4.2.3 `POST /api/v1/settings/llm/models`

手動新增 Model（`source=manual`）。

**請求**：

```json
{
  "provider_id": "4b72-uuid",
  "model_code": "custom-fine-tuned:v3",
  "display_name": "My Custom FT v3",
  "capabilities": {
    "tool_calling": false, "vision": false, "json_mode": true,
    "streaming": true, "embeddings": false
  },
  "context_window": 16384,
  "input_cost_per_1k": 0.0,
  "output_cost_per_1k": 0.0,
  "notes": "Fine-tuned on internal data"
}
```

**驗證**：

- `provider_id` 必須存在且 `enabled=true`（禁用的 Provider 不能新增 Model）
- `(provider_id, model_code)` unique

> **相關設計文件**：[多模型多提供商設計](多模型多提供商設計-Multi-Provider-Multi-Model-Design)

**回應 201**：`{"status": "success", "data": { ...建立後... }}`

#### 4.2.4 `POST /api/v1/settings/llm/providers/{id}/discover-models`

自動探索 Provider 的可用 Model 並回傳「候選匯入清單」（**不自動寫入 DB**；由使用者在 UI 勾選後第二次呼叫 `POST /models/batch-import`）。

**請求**（optional）：

```json
{ "force_refresh": true }
```

**流程**：

1. Service 讀 `llm_providers` 取 `base_url` + 解密 api_key → 組出 `LLMConfig`
2. 依 `ProviderSpec.discovery_parser` 選擇解析策略：
   - `parse_openai_models`：`GET /models` → `data[].id` → `DiscoveredModel`
   - `parse_ollama_tags`：`GET /api/tags` → `models[].name` + `details.parameter_size` / `details.context_length`
   - `parse_gemini_models`：`GET /models?key=...` → `models[].name` + `supportedGenerationMethods`
   - `parse_anthropic_static`：硬編碼清單（`claude-sonnet-4.5`, `claude-opus-4`, ...）
3. 比對現有 `llm_models WHERE provider_id=?` 標記 `already_imported`
4. 快取 5 分鐘（Redis），`force_refresh=true` 繞過快取

**回應 200**：

```json
{
  "status": "success",
  "provider_id": "4b72-uuid",
  "discovered_at": "2026-04-18T04:00:00Z",
  "cached": false,
  "data": [
    {
      "model_code": "qwen2.5:7b",
      "display_name": "Qwen 2.5 7B",
      "context_window": 32768,
      "input_cost_per_1k": 0.0,
      "output_cost_per_1k": 0.0,
      "capabilities": {"tool_calling": true, "streaming": true, "vision": false, "json_mode": true, "embeddings": true},
      "already_imported": true,
      "existing_model_id": "ee99-uuid"
    },
    {
      "model_code": "qwen2.5:14b",
      "display_name": "Qwen 2.5 14B",
      "context_window": 32768,
      "input_cost_per_1k": 0.0,
      "output_cost_per_1k": 0.0,
      "capabilities": {"tool_calling": true, "streaming": true, "vision": false, "json_mode": true, "embeddings": true},
      "already_imported": false,
      "existing_model_id": null
    }
  ]
}
```

#### 4.2.5 `POST /api/v1/settings/llm/models/batch-import`

將使用者勾選的 discovered models 一次寫入 `llm_models`（`source=auto_discovered`，保留 `raw_discovery`）。

**請求**：

```json
{
  "provider_id": "4b72-uuid",
  "items": [
    {
      "model_code": "qwen2.5:14b",
      "display_name": "Qwen 2.5 14B",
      "context_window": 32768,
      "input_cost_per_1k": 0.0,
      "output_cost_per_1k": 0.0,
      "capabilities": {"tool_calling": true, "vision": false, "json_mode": true, "streaming": true, "embeddings": true}
    }
  ]
}
```

**行為**：對 `(provider_id, model_code)` 已存在者 → skip（不覆蓋使用者可能已手動調整的欄位）。

**回應 200**：

```json
{ "status": "success", "imported": 1, "skipped": 0, "data": [ { ...新增的 model... } ] }
```

#### 4.2.6 `PATCH /api/v1/settings/llm/models/{id}`

更新 Model 欄位（display_name、capabilities、成本、enabled、notes）。`model_code` 與 `provider_id` **不可變更**（因為會破壞 FK 引用語意）。

**回應 200**：`{"status": "success", "data": { ...更新後... }}`

#### 4.2.7 `DELETE /api/v1/settings/llm/models/{id}`

刪除 Model。

**前置檢查**：呼叫 `usages_service.get(model_id)`，若 `tier_bindings.count + agent_overrides.count > 0` → **409 Conflict**：

```json
{
  "status": "error",
  "error_code": "MODEL_IN_USE",
  "detail": "此 Model 被 2 個 Tier 綁定與 1 個 Agent 覆寫引用，請先解除引用或改用停用 (enabled=false)。",
  "usages": {
    "tier_bindings": [{"tier": "fast", "role": "primary"}],
    "agent_overrides": [{"agent_name": "SkillRouter", "role": "fallback", "index": 1}]
  }
}
```

**回應 204**：無內容。

### 4.3 Tier Bindings CRUD（只管引用）

#### 4.3.1 `GET /api/v1/settings/llm/tiers`

**回應 200**：

```json
{
  "status": "success",
  "data": [
    {
      "tier": "nano",
      "primary_model_id": "ee99-uuid",
      "primary_model": {
        "id": "ee99-uuid", "model_code": "qwen2.5:7b", "display_name": "Qwen 2.5 7B",
        "provider_id": "4b72-uuid", "provider_code": "ollama", "provider_display_name": "Ollama (Local)"
      },
      "fallback_model_ids": ["ff88-uuid"],
      "fallback_models": [
        {"id": "ff88-uuid", "model_code": "gpt-4.1-nano", "display_name": "GPT-4.1 nano", "provider_code": "openai"}
      ],
      "per_candidate_config": {
        "ee99-uuid": {"max_retries": 2, "timeout_seconds": 30, "conditions": null},
        "ff88-uuid": {"max_retries": 2, "timeout_seconds": 30, "conditions": null}
      },
      "budget_aware": true
    }
  ]
}
```

> **設計選擇**：回應同時含 `*_model_ids`（FK）與 `*_models`（展開後物件），節省前端第二次查詢。

#### 4.3.2 `PUT /api/v1/settings/llm/tiers`

全量替換 4 個 Tier 的綁定。

**請求**：

```json
{
  "bindings": [
    {
      "tier": "nano",
      "primary_model_id": "ee99-uuid",
      "fallback_model_ids": ["ff88-uuid"],
      "per_candidate_config": {
        "ee99-uuid": {"max_retries": 2, "timeout_seconds": 30},
        "ff88-uuid": {"max_retries": 2, "timeout_seconds": 30}
      },
      "budget_aware": true
    }
  ]
}
```

**驗證規則**（`TierBindingService.validate_chain`）：

1. 每個 Tier 必有 `primary_model_id` 非空
2. `primary_model_id` 與所有 `fallback_model_ids` 必須：
   - 存在於 `llm_models`
   - `enabled = true`
   - 對應 Provider `enabled = true`
3. Chain 總數（1 + N）≤ 5
4. 同一 chain 中 model_id 不重複
5. `per_candidate_config` 的 key 必須是 chain 中的 model_id

**回應 200**：`{"status": "success", "data": [ ...同 GET... ]}`

### 4.4 Agent Overrides CRUD

#### 4.4.1 `GET /api/v1/settings/llm/agent-overrides`

**回應 200**：

```json
{
  "status": "success",
  "data": [
    {
      "id": "ov01-uuid",
      "agent_name": "CIO",
      "override_tier": "advanced",
      "primary_model_id": null,
      "fallback_model_ids": [],
      "forbid_local": true,
      "forbid_fallback": false,
      "enabled": true,
      "notes": "CIO 決策僅允許雲端頂級模型"
    },
    {
      "id": "ov02-uuid",
      "agent_name": "SkillRouter",
      "override_tier": null,
      "primary_model_id": "ee99-uuid",
      "primary_model": {"model_code": "qwen2.5:7b", "provider_code": "ollama"},
      "fallback_model_ids": ["ff88-uuid"],
      "fallback_models": [{"model_code": "gpt-4.1-nano", "provider_code": "openai"}],
      "forbid_local": false,
      "forbid_fallback": false,
      "enabled": true,
      "notes": "高頻，本地優先"
    }
  ]
}
```

#### 4.4.2 `PUT /api/v1/settings/llm/agent-overrides`

全量替換。驗證規則：

- `override_tier` 與 `primary_model_id` 至少擇一非空
- Model FK 驗證同 4.3.2
- `forbid_local=true` 時，若 chain 中出現 `provider_code=ollama` 或 `capabilities.local=true` → 儲存前警告（仍可儲存）

### 4.5 Usages（查引用）

#### 4.5.1 `GET /api/v1/settings/llm/providers/{id}/usages`

查詢指定 Provider 的所有 Model 被引用情形彙總。

**回應 200**：

```json
{
  "status": "success",
  "provider_id": "8c1a-uuid",
  "total_models": 12,
  "referenced_models": 3,
  "usages": [
    {
      "model_id": "aa11-uuid", "model_code": "google/gemini-2.5-pro",
      "tier_bindings": [{"tier": "smart", "role": "primary"}],
      "agent_overrides": []
    }
  ]
}
```

#### 4.5.2 `GET /api/v1/settings/llm/models/{id}/usages`

查詢指定 Model 的所有引用（Tier + Agent Override）。

**回應 200**：

```json
{
  "status": "success",
  "model_id": "ee99-uuid",
  "model_code": "qwen2.5:7b",
  "provider_code": "ollama",
  "usages": {
    "tier_bindings": [
      {"tier": "nano", "role": "primary", "user_id": "SYSTEM"},
      {"tier": "fast", "role": "fallback", "index": 1, "user_id": "SYSTEM"}
    ],
    "agent_overrides": [
      {"agent_name": "SkillRouter", "role": "primary", "user_id": "SYSTEM"}
    ]
  },
  "total_references": 3,
  "can_delete": false
}
```

> **用途**：Next.js Tab B 刪除 / 停用 Model 前必呼叫此端點顯示影響範圍；Provider 刪除流程也會彙總使用。

### 4.6 端點總覽

| 方法    | 路徑                                                       | 對應服務               | 階段 |
| ------- | ---------------------------------------------------------- | ---------------------- | ---- |
| GET     | `/api/v1/settings/llm/providers`                           | ProviderService.list   | A    |
| POST    | `/api/v1/settings/llm/providers`                           | ProviderService.create | A    |
| PATCH   | `/api/v1/settings/llm/providers/{id}`                      | ProviderService.update | A    |
| DELETE  | `/api/v1/settings/llm/providers/{id}`                      | ProviderService.delete | A    |
| POST    | `/api/v1/settings/llm/providers/{id}/test`                 | ProviderService.test   | A    |
| GET     | `/api/v1/settings/llm/providers/{id}/usages`               | UsagesService          | A    |
| POST    | `/api/v1/settings/llm/providers/{id}/discover-models`      | ModelService.discover  | A    |
| GET     | `/api/v1/settings/llm/providers/{id}/models`               | ModelService.list      | A    |
| GET     | `/api/v1/settings/llm/models`                              | ModelService.list      | A    |
| POST    | `/api/v1/settings/llm/models`                              | ModelService.create    | A    |
| POST    | `/api/v1/settings/llm/models/batch-import`                 | ModelService.batch_import | A |
| PATCH   | `/api/v1/settings/llm/models/{id}`                         | ModelService.update    | A    |
| DELETE  | `/api/v1/settings/llm/models/{id}`                         | ModelService.delete    | A    |
| GET     | `/api/v1/settings/llm/models/{id}/usages`                  | UsagesService          | A    |
| GET     | `/api/v1/settings/llm/tiers`                               | TierBindingService     | B    |
| PUT     | `/api/v1/settings/llm/tiers`                               | TierBindingService     | B    |
| GET     | `/api/v1/settings/llm/agent-overrides`                     | AgentOverrideService   | C    |
| PUT     | `/api/v1/settings/llm/agent-overrides`                     | AgentOverrideService   | C    |

---

## 5. UI 規格（僅 Next.js）

> v2.0 移除 Streamlit AI Config 入口（詳見 [§10](#10-streamlit-ai-config-移除計劃)）。LLM 設定統一由 Next.js `/settings` 頁面的 AI 引擎 Panel 管理，拆為四個 Tab：**Providers / Models / Tier Bindings / Agent Overrides**。Ollama 相關功能整合於 Providers 與 Models Tab（不再有獨立「本地模型 Tab」）。

### 5.1 狀態管理與資料 Hooks

新檔 `frontend/src/features/llm-settings/hooks/`：

- `useLLMProviders()` — SWR key `/api/v1/settings/llm/providers`
- `useLLMModels(providerId?)` — SWR key `/api/v1/settings/llm/models?provider_id=...`
- `useLLMTierBindings()` — SWR key `/api/v1/settings/llm/tiers`
- `useLLMAgentOverrides()` — SWR key `/api/v1/settings/llm/agent-overrides`
- `useLLMModelUsages(modelId)` — 按需呼叫（Tab B 刪除前）

**錯誤處理共通**：

- 422 驗證失敗：欄位紅框 + 顯示 `detail[0].msg`
- 409 Conflict（引用衝突）：彈出影響範圍 Modal，列出 `usages` 細節，提供「改為停用」按鈕
- `ping` 失敗：狀態燈轉紅 + tooltip 顯示 error

### 5.2 Tab A：Providers（Provider 獨立 CRUD）

**職責**：純管 Provider 實體，與 Tier / Model 無耦合。

```
╔═══════════════════════════════════════════════════════════════╗
║  AI Engine  ›  [Providers][Models][Tier Bindings][Agents]   ║
║  ┌─ Providers ──────────────────────────────────────────────┐║
║  │                                              [+ 新增 Provider]║
║  │                                                            │║
║  │  ┌─ 🟢 OpenRouter (Main) ──────────────────┐ [Test][編輯][刪除]│║
║  │  │ provider_code: openrouter                  │            │║
║  │  │ Base URL: https://openrouter.ai/api/v1    │            │║
║  │  │ API Key : sk-or-****f7ba                   │            │║
║  │  │ Enabled : 🟢 ON                            │            │║
║  │  │ Status  : 🟢 OK (143ms) · 2026-04-18 04:00 │            │║
║  │  │ Models  : 12 個 [→ Models Tab 查看]        │            │║
║  │  └────────────────────────────────────────────────────────┘│║
║  │                                                            │║
║  │  ┌─ 🔴 Ollama (Local) ──────────────────────┐ [Test][編輯][刪除]│║
║  │  │ provider_code: ollama                       │            │║
║  │  │ Base URL: http://localhost:11434/v1         │            │║
║  │  │ Status  : 🔴 connection refused              │            │║
║  │  │ Models  : 2 個                              │            │║
║  │  │ 💡 Ollama 提示：需先執行 `ollama serve` 並透過 Models Tab 的 Discover 按鈕匯入已 pull 的模型│║
║  │  └────────────────────────────────────────────────────────┘│║
║  └──────────────────────────────────────────────────────────┘║
╚═══════════════════════════════════════════════════════════════╝
```

**新增 Provider Modal**：

```
╔═══ 新增 Provider ══════════════════════════╗
║ Provider 類型: [openrouter ▼] (from YAML) ║
║ 顯示名稱    : [OpenRouter (Backup)      ] ║
║ Base URL    : [                         ] ║
║ API Key     : [                         ] ║
║ Enabled     : [✓]                          ║
║            [取消] [測試並建立] [建立]     ║
╚════════════════════════════════════════════╝
```

**元件清單**：

- [`<ProviderCard>`](../../frontend/src/features/llm-settings/components/ProviderCard.tsx) — 單一 Provider 卡片（含 Test / Edit / Delete）
- [`<ProviderCreateModal>`](../../frontend/src/features/llm-settings/components/ProviderCreateModal.tsx) — 新增
- [`<ProviderEditModal>`](../../frontend/src/features/llm-settings/components/ProviderEditModal.tsx) — 編輯
- [`<ProviderDeleteConfirm>`](../../frontend/src/features/llm-settings/components/ProviderDeleteConfirm.tsx) — 刪除（409 時展開影響範圍）
- [`<OllamaHint>`](../../frontend/src/features/llm-settings/components/OllamaHint.tsx) — 僅當 `provider_code=ollama` 時顯示的提示卡

**互動**：

- 「測試連線」按鈕：呼叫 `POST /providers/{id}/test`，結果即時更新狀態燈
- 「編輯」：僅可改 `display_name` / `base_url` / `api_key` / `enabled`；`provider_code` 不可變更（因會造成 Model FK 的 Provider 類型不一致）
- 「刪除」：先呼叫 `GET /providers/{id}/usages` 預檢，若有 Model 引用則顯示「影響範圍」Modal + 三選一（取消 / 停用 Provider / 先到 Models Tab 刪 Model）

### 5.3 Tab B：Models（Model 獨立 CRUD，含 Discovery）

**職責**：純管 Model 實體，依 Provider 分組列表；提供手動新增與批次匯入（Discovery）。

```
╔══════════════════════════════════════════════════════════════╗
║  [Providers][Models][Tier Bindings][Agents]                  ║
║  篩選: [全部 Provider ▼] [✓ 僅顯示啟用] [🔍 搜尋 model_code] ║
║                              [+ 手動新增 Model] [🔄 Discover]║
║                                                                ║
║  ┌─ Provider: 🟢 OpenRouter (Main) (12 個模型) ─────────────┐║
║  │ ┌─────────────┬──────────────────┬──────┬──────┬────────┐│║
║  │ │ model_code  │ 顯示名稱         │ 能力 │ 成本 │ 引用  │││
║  │ ├─────────────┼──────────────────┼──────┼──────┼────────┤│║
║  │ │ google/...  │ Gemini 2.5 Pro   │⚡🖼📋│$1.25 │tier 2  │✏️ 🗑││║
║  │ │ anthropic/..│ Claude Sonnet4.5 │⚡🖼📋│$3.00 │tier 1  │✏️ 🗑││║
║  │ └─────────────┴──────────────────┴──────┴──────┴────────┘│║
║  │  [🔄 Discover from this Provider]                         │║
║  └────────────────────────────────────────────────────────────┘║
║                                                                ║
║  ┌─ Provider: 🔴 Ollama (Local) (2 個模型) ──────────────────┐║
║  │ ┌─────────────┬──────────────────┬──────┬──────┬────────┐│║
║  │ │ qwen2.5:7b  │ Qwen 2.5 7B      │⚡📋  │$0.00 │tier 2  │✏️ 🗑││║
║  │ │ qwen2.5:14b │ Qwen 2.5 14B     │⚡📋  │$0.00 │tier 1  │✏️ 🗑││║
║  │ └─────────────┴──────────────────┴──────┴──────┴────────┘│║
║  │  💡 Ollama: 先 `ollama pull <model>` 再用 Discover 匯入   │║
║  │  [🔄 Discover from this Provider]                         │║
║  └────────────────────────────────────────────────────────────┘║
╚══════════════════════════════════════════════════════════════╝
```

**Discover Modal**（點「Discover from this Provider」）：

```
╔═══ Discover Models ═══════════════════════════════════╗
║ Provider: Ollama (Local)                               ║
║ 來源: GET http://localhost:11434/api/tags              ║
║                                         [🔄 Refresh]   ║
║ ☐ 全選                                                  ║
║ ┌────┬─────────────┬──────────┬──────┬──────────────┐║
║ │ ✓  │ model_code  │ 顯示     │ ctx  │ 狀態          │║
║ ├────┼─────────────┼──────────┼──────┼──────────────┤║
║ │ ✓  │ qwen2.5:7b  │ Qwen7B   │ 32k  │ 已匯入        │║
║ │ ✓  │ qwen2.5:14b │ Qwen14B  │ 32k  │ 新             │║
║ │ ✓  │ nomic-embed │ Embed    │  2k  │ 新 (embed)    │║
║ └────┴─────────────┴──────────┴──────┴──────────────┘║
║ 💡 勾選要匯入的模型；已匯入者預設略過不覆蓋              ║
║                         [取消] [批次匯入所選]          ║
╚════════════════════════════════════════════════════════╝
```

**手動新增 Model Modal**：

```
╔═══ 新增 Model ═════════════════════════════════════════╗
║ Provider   : [Ollama (Local) ▼] (from 4.1.1)          ║
║ model_code : [custom-ft:v3                           ] ║
║ 顯示名稱   : [My Custom FT v3                        ] ║
║ 能力       :                                            ║
║   ☑ tool_calling  ☐ vision  ☑ json_mode               ║
║   ☑ streaming     ☐ embeddings                         ║
║ Context Window: [16384     ] tokens                     ║
║ Input  Cost: [0.000000] USD/1K tokens                  ║
║ Output Cost: [0.000000] USD/1K tokens                  ║
║ Notes     : [..............................]          ║
║                         [取消] [建立]                  ║
╚══════════════════════════════════════════════════════════╝
```

**元件清單**：

- [`<ModelsByProviderTable>`](../../frontend/src/features/llm-settings/components/ModelsByProviderTable.tsx)
- [`<ModelDiscoverModal>`](../../frontend/src/features/llm-settings/components/ModelDiscoverModal.tsx)
- [`<ModelCreateModal>`](../../frontend/src/features/llm-settings/components/ModelCreateModal.tsx)
- [`<ModelEditModal>`](../../frontend/src/features/llm-settings/components/ModelEditModal.tsx)
- [`<ModelDeleteConfirm>`](../../frontend/src/features/llm-settings/components/ModelDeleteConfirm.tsx) — 409 時展開 usages
- [`<CapabilityChips>`](../../frontend/src/features/llm-settings/components/CapabilityChips.tsx)

**互動**：

- 「引用」欄顯示被 Tier / Agent Override 引用的數量（click 跳 Tab C 並 highlight）
- 「🗑」刪除前呼叫 `GET /models/{id}/usages`，若 `can_delete=false` 顯示影響範圍 + 「改為停用」選項
- `provider_code` 不能跨類型調整（保障 Gateway 相容性）

### 5.4 Tab C：Tier Bindings（只管引用）

**職責**：為 4 個 Tier 選主 Model + Fallback 鏈。**下拉選單只能從既有 `llm_models` 挑，不能新建 Model**（引導使用者「先到 Tab B 新增」）。

```
╔══════════════════════════════════════════════════════════════╗
║  [Providers][Models][Tier Bindings][Agents]                  ║
║                                                                ║
║  ┌─ Tier: Nano ── 預估日成本: $0.00 ── [Reset to SYSTEM] ──┐║
║  │  Primary Model:                                           │║
║  │  [Ollama / qwen2.5:7b ▼]           retries:2  to:30s  ☑ │║
║  │                                                           │║
║  │  Fallback 鏈（拖曳排序，最多 4 個）：                      │║
║  │  ① [OpenAI / gpt-4.1-nano ▼]      retries:2  to:30s ☑ ✕│║
║  │  ② [OpenRouter / openai/gpt-4.1-nano ▼] retries:2 ✕      │║
║  │  [+ 新增 Fallback]                                         │║
║  │  ☑ 受 Budget 降級影響                                      │║
║  └──────────────────────────────────────────────────────────┘║
║                                                                ║
║  ┌─ Tier: Fast ── 預估日成本: $0.12 ── [Reset] ───────────┐║
║  │  Primary: [Gemini / gemini-2.5-flash ▼]                  │║
║  │  Fallback:                                                │║
║  │  ① [Ollama / qwen2.5:7b ▼]                                │║
║  │  ② [Ollama / qwen2.5:14b ▼]                               │║
║  └──────────────────────────────────────────────────────────┘║
║  ┌─ Tier: Smart ── $1.85 ─────────────────────────────────┐║
║  │ ...                                                        │║
║  └──────────────────────────────────────────────────────────┘║
║  ┌─ Tier: Advanced ── $3.20 ─────────────────────────────┐║
║  │ ...                                                        │║
║  └──────────────────────────────────────────────────────────┘║
║  ────────────────────────────── [取消] [儲存 Tier 綁定] ─────║
║                                                                ║
║  💡 找不到想要的模型？請先到 [Models Tab] 新增或 Discover    ║
╚══════════════════════════════════════════════════════════════╝
```

**Model 下拉選單結構**：

```
[── Provider: OpenRouter ──]
  google/gemini-2.5-pro (⚡🖼📋 · $1.25/1K)
  anthropic/claude-sonnet-4.5 (⚡🖼📋 · $3.00/1K)
[── Provider: Gemini ──]
  gemini-2.5-pro (⚡🖼📋 · $1.25/1K)
  gemini-2.5-flash (⚡🖼 · $0.075/1K)
[── Provider: Ollama ──]
  qwen2.5:7b (⚡📋 · FREE · local)
  qwen2.5:14b (⚡📋 · FREE · local)
[🔗 前往 Models Tab 新增/探索模型]
```

**元件清單**：

- [`<TierBindingCard>`](../../frontend/src/features/llm-settings/components/TierBindingCard.tsx)（4 份）
- [`<ModelSelect>`](../../frontend/src/features/llm-settings/components/ModelSelect.tsx)（依 Provider 分組、顯示能力 chips 與成本）
- [`<FallbackChainEditor>`](../../frontend/src/features/llm-settings/components/FallbackChainEditor.tsx)（拖曳用 `@dnd-kit/core`）
- [`<DailyCostEstimate>`](../../frontend/src/features/llm-settings/components/DailyCostEstimate.tsx)

**互動與驗證**：

- Primary 不可為空；鏈總數 ≤ 5
- 同 chain 不允許重複 model_id（前端 disable 已選過的選項）
- 若所選 Model `enabled=false` → 紅框警告
- 「Reset to SYSTEM」→ 呼叫 `GET /tiers`（with special `user_id=SYSTEM` flag 後端支援）覆蓋本地 state
- 預估日成本 = `primary.input_cost × 預估 input tokens + primary.output_cost × 預估 output tokens`，參考現有 [`TierConfig`](../../src/infrastructure/llm/tier_config.py:1) 估算

### 5.5 Tab D：Agent Overrides（可選，表格）

**職責**：為特定 Agent 覆寫 Tier 綁定。Model 選擇邏輯同 Tab C。

```
╔═══════════════════════════════════════════════════════════════╗
║  [Providers][Models][Tier Bindings][Agents]                   ║
║  搜尋 Agent: [__________]                     [+ 新增覆寫]    ║
║  ┌───────────────┬──────┬─────────────────────────┬─────┬────┐║
║  │ Agent         │ Tier │ 主 Model → Fallback      │Local│操作║
║  ├───────────────┼──────┼─────────────────────────┼─────┼────┤║
║  │ CIO           │advanc│ (繼承 tier 鏈)           │ 🚫  │✏️🗑│║
║  │ SkillRouter   │ —    │ ollama/qwen7b → gpt-nano │ ✓   │✏️🗑│║
║  │ MemoryDistill │ —    │ ollama/qwen14b → flash   │ ✓   │✏️🗑│║
║  └───────────────┴──────┴─────────────────────────┴─────┴────┘║
║  💡 未列出的 Agent 使用 Tier 預設鏈（Tab C）                  ║
║                        [取消] [儲存 Agent 覆寫] ───────────────║
╚═══════════════════════════════════════════════════════════════╝
```

**編輯 Modal**（點 ✏️ 或 ＋）：

```
╔═══ 編輯 Agent 覆寫 ═══════════════════════╗
║ Agent 名稱: [CIO___________] (autocomplete)║
║ ⊙ 繼承 Tier 鏈: [advanced ▼]              ║
║ ⊙ 自訂候選鏈（沿用 Tab C 的 ModelSelect）  ║
║   Primary: [Provider / Model ▼]            ║
║   Fallback:                                 ║
║     ① [Provider / Model ▼] ✕               ║
║     [+ 新增 Fallback]                      ║
║ ☑ 禁止 fallback 到本地模型 (forbid_local) ║
║ ☐ 禁止任何 fallback (forbid_fallback)      ║
║ 備註: [_____________________________]      ║
║                   [取消] [儲存]             ║
╚════════════════════════════════════════════╝
```

### 5.6 Next.js 檔案結構

```
frontend/src/features/llm-settings/
├── hooks/
│   ├── useLLMProviders.ts
│   ├── useLLMModels.ts
│   ├── useLLMTierBindings.ts
│   ├── useLLMAgentOverrides.ts
│   └── useLLMModelUsages.ts
├── components/
│   ├── tabs/
│   │   ├── ProvidersTab.tsx
│   │   ├── ModelsTab.tsx
│   │   ├── TierBindingsTab.tsx
│   │   └── AgentOverridesTab.tsx
│   ├── ProviderCard.tsx
│   ├── ProviderCreateModal.tsx
│   ├── ProviderEditModal.tsx
│   ├── ProviderDeleteConfirm.tsx
│   ├── OllamaHint.tsx
│   ├── ModelsByProviderTable.tsx
│   ├── ModelDiscoverModal.tsx
│   ├── ModelCreateModal.tsx
│   ├── ModelEditModal.tsx
│   ├── ModelDeleteConfirm.tsx
│   ├── TierBindingCard.tsx
│   ├── ModelSelect.tsx
│   ├── FallbackChainEditor.tsx
│   ├── DailyCostEstimate.tsx
│   ├── AgentOverrideTable.tsx
│   ├── AgentOverrideModal.tsx
│   ├── CapabilityChips.tsx
│   └── StatusBadge.tsx
└── types.ts            # LLMProvider, LLMModel, TierBinding, AgentOverride schemas
```

[`frontend/src/app/settings/page.tsx`](../../frontend/src/app/settings/page.tsx:1) 的 `AIEnginePanel` 只留最外層 inner Tabs 切換，把實際內容委派給 `<ProvidersTab>` / `<ModelsTab>` / `<TierBindingsTab>` / `<AgentOverridesTab>`。

---

## 6. Pydantic Schema 規格

新增於 `src/api/v1/schemas/llm_settings_schemas.py`（階段 4）。節錄：

```text
# ----- Provider -----
class CapabilitiesSchema(BaseModel):
    tool_calling: bool = False
    streaming: bool = True
    vision: bool = False
    json_mode: bool = False
    embeddings: bool = False
    local: bool = False

class ProviderCreateRequest(BaseModel):
    provider_code: str
    display_name: str
    base_url: Optional[str] = None
    api_key: Optional[str] = None          # 明文；落地前加密
    enabled: bool = True
    extra_config: dict = {}

class ProviderUpdateRequest(BaseModel):
    display_name: Optional[str] = None
    base_url: Optional[str] = None
    api_key: Optional[str] = None          # null=不變；""=清空
    enabled: Optional[bool] = None
    extra_config: Optional[dict] = None

class ProviderResponse(BaseModel):
    id: UUID
    provider_code: str
    display_name: str
    base_url: Optional[str]
    api_key_masked: Optional[str]
    enabled: bool
    extra_config: dict
    default_capabilities: CapabilitiesSchema
    health_status: Optional[str]
    health_detail: Optional[dict]
    last_checked_at: Optional[datetime]
    model_count: int

# ----- Model -----
class ModelCapabilitiesSchema(BaseModel):
    tool_calling: bool = False
    vision: bool = False
    json_mode: bool = False
    streaming: bool = True
    embeddings: bool = False

class ModelCreateRequest(BaseModel):
    provider_id: UUID
    model_code: str
    display_name: str
    capabilities: ModelCapabilitiesSchema
    context_window: Optional[int] = None
    input_cost_per_1k: Optional[Decimal] = None
    output_cost_per_1k: Optional[Decimal] = None
    notes: Optional[str] = None
    # source 固定為 "manual"

class ModelUpdateRequest(BaseModel):
    display_name: Optional[str] = None
    capabilities: Optional[ModelCapabilitiesSchema] = None
    context_window: Optional[int] = None
    input_cost_per_1k: Optional[Decimal] = None
    output_cost_per_1k: Optional[Decimal] = None
    enabled: Optional[bool] = None
    notes: Optional[str] = None

class ModelResponse(BaseModel):
    id: UUID
    provider_id: UUID
    provider_code: str
    provider_display_name: str
    model_code: str
    display_name: str
    capabilities: ModelCapabilitiesSchema
    context_window: Optional[int]
    input_cost_per_1k: Optional[Decimal]
    output_cost_per_1k: Optional[Decimal]
    source: Literal["manual", "auto_discovered", "seed"]
    enabled: bool
    notes: Optional[str]
    usages_count: int

class DiscoveredModelSchema(BaseModel):
    model_code: str
    display_name: str
    context_window: Optional[int] = None
    input_cost_per_1k: Optional[Decimal] = None
    output_cost_per_1k: Optional[Decimal] = None
    capabilities: Optional[ModelCapabilitiesSchema] = None
    already_imported: bool = False
    existing_model_id: Optional[UUID] = None

class BatchImportRequest(BaseModel):
    provider_id: UUID
    items: List[DiscoveredModelSchema] = Field(..., min_items=1, max_items=50)

# ----- Tier Binding -----
class PerCandidateConfig(BaseModel):
    max_retries: int = Field(default=2, ge=0, le=5)
    timeout_seconds: float = Field(default=30.0, gt=0, le=300)
    conditions: Optional[dict] = None

class TierBindingSchema(BaseModel):
    tier: Literal["nano", "fast", "smart", "advanced"]
    primary_model_id: UUID
    fallback_model_ids: List[UUID] = Field(default_factory=list, max_items=4)
    per_candidate_config: Dict[UUID, PerCandidateConfig] = {}
    budget_aware: bool = True

class TierBindingsUpdateRequest(BaseModel):
    bindings: List[TierBindingSchema] = Field(..., min_items=1, max_items=4)

# ----- Agent Override -----
class AgentOverrideSchema(BaseModel):
    agent_name: str
    override_tier: Optional[Literal["nano", "fast", "smart", "advanced"]] = None
    primary_model_id: Optional[UUID] = None
    fallback_model_ids: List[UUID] = Field(default_factory=list, max_items=4)
    forbid_local: bool = False
    forbid_fallback: bool = False
    enabled: bool = True
    notes: Optional[str] = None

# ----- Usages -----
class TierUsageItem(BaseModel):
    tier: str
    role: Literal["primary", "fallback"]
    index: Optional[int] = None
    user_id: str

class AgentOverrideUsageItem(BaseModel):
    agent_name: str
    role: Literal["primary", "fallback"]
    index: Optional[int] = None
    user_id: str

class ModelUsagesResponse(BaseModel):
    model_id: UUID
    model_code: str
    provider_code: str
    usages: Dict[str, List]
    total_references: int
    can_delete: bool
```

---

## 7. 遷移與向後相容策略

### 7.1 舊環境變數與設定對照

| 舊 key / env                          | 新位置                                                             | 遷移邏輯                                                                     |
| ------------------------------------- | ------------------------------------------------------------------ | ---------------------------------------------------------------------------- |
| `AI_MODEL_NANO`                       | 對應的 `llm_models` 記錄 + `llm_tier_bindings.primary_model_id`    | 見 7.3                                                                       |
| `AI_MODEL_FAST/SMART/ADVANCED`        | 同上（對應各 tier）                                                | 同上                                                                         |
| `AI_PROVIDER` (settings legacy)       | 推斷 provider_code；建立 `llm_providers` 記錄                      | 若為 `OpenRouter`/`OpenAI`/`Google Gemini` → 對映到 `openrouter`/`openai`/`gemini` |
| `API_KEY` / `source_*_api_key`        | 對應 `llm_providers.encrypted_api_key`                             | 一次性加密寫入                                                               |
| `BASE_URL`                            | `llm_providers.base_url`                                           | 對應當前 `AI_PROVIDER`                                                       |

### 7.2 Provider 推斷規則（model 字串 → provider_code）

當舊 `AI_MODEL_*` 只有 model 字串時，依以下規則反推應建立在哪個 Provider 下：

| Pattern                                                    | provider_code |
| ---------------------------------------------------------- | ------------- |
| `openai/*`, `anthropic/*`, `google/*`, `meta/*`, `mistral/*` | `openrouter`  |
| `gemini-*`, `models/gemini-*`                              | `gemini`      |
| `gpt-*`, `text-embedding-*`                                | `openai`      |
| `qwen*`, `llama*`, `deepseek*` + 無前綴                    | `ollama`      |
| `claude-*`（無 `/` 前綴）                                  | `anthropic`   |
| 其他                                                       | fallback 到 `AI_PROVIDER` 設定值 |

### 7.3 遷移執行流程（非破壞性）

階段 4 會實作 `scripts/migrate_llm_settings.py`：

1. 對每個 `users.id`：
   1. 讀 `AI_MODEL_{NANO,FAST,SMART,ADVANCED}`、`AI_PROVIDER`、`API_KEY`、`source_*_api_key`、`BASE_URL`
   2. 依 7.2 推斷需要的 Provider 集合（去重）
   3. **Step 1 建 Providers**：對每個 provider_code，若 `llm_providers` 無紀錄 → insert（display_name = spec.display_name，api_key 從對應 `source_*_api_key` 取並加密）
   4. **Step 2 建 Models**：對每個 `AI_MODEL_*` 值，查詢 `llm_models WHERE provider_id=? AND model_code=?`；若無 → insert（`source='seed'`，成本從 static pricing 表填）
   5. **Step 3 建 Tier Bindings**：對 4 個 tier，若 `llm_tier_bindings` 無紀錄 → insert（`primary_model_id` 指向 step 2 建的 model，`fallback_model_ids` 先空）
2. 在遷移日誌寫入 `migration_version=llm_mp_v2, completed_at=NOW()`
3. **保留舊 setting key** 不刪除；`SettingsAwareModelRouter.get_model` 保留能讀舊 key 作為最底層 fallback

### 7.4 DB 初始化 seed（SYSTEM 用戶）

Seed 腳本 `scripts/seed_llm_defaults.py`（階段 4）步驟：

1. 從 `config/llm_providers.yaml` 讀 6 個 provider spec → upsert 到 `llm_providers` where `user_id='SYSTEM'`
2. 從 `config/llm_models_seed.yaml`（新檔）讀預設 Model 清單 → upsert 到 `llm_models`（`source='seed'`）
3. 依 [3.7](#37-預設-tier-鏈seed-資料) 的對應關係 upsert `llm_tier_bindings` where `user_id='SYSTEM'`
4. 依既定 Agent 覆寫範例 upsert `llm_agent_overrides` where `user_id='SYSTEM'`

`config/llm_models_seed.yaml`（節錄）：

```yaml
models:
  - provider_code: openai
    model_code: gpt-4.1-nano
    display_name: "GPT-4.1 nano"
    capabilities: { tool_calling: true, vision: false, json_mode: true, streaming: true, embeddings: false }
    context_window: 128000
    input_cost_per_1k: 0.0001
    output_cost_per_1k: 0.0004

  - provider_code: ollama
    model_code: qwen2.5:7b
    display_name: "Qwen 2.5 7B (Local)"
    capabilities: { tool_calling: true, vision: false, json_mode: true, streaming: true, embeddings: true }
    context_window: 32768
    input_cost_per_1k: 0.0
    output_cost_per_1k: 0.0

  # ... (其餘 seed 見 3.7 table)
```

新用戶 [`initialize_user_settings`](../../src/services/settings_service.py:1) 被呼叫時，複製 SYSTEM 的：

- `llm_providers`（保留 enabled / base_url；**不複製 api_key**，由用戶自行填入）
- `llm_models`（**注意**：需重新指向新建立的 user Provider 的 id；seed 腳本提供 `copy_system_to_user(user_id)` 函式處理）
- `llm_tier_bindings`（FK 指向 step 2 新建的 user model）
- `llm_agent_overrides`（only where `user_id='SYSTEM'` and `enabled=true`）

### 7.5 向後相容保證

| 情境                                                           | 行為                                                                                   |
| -------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| 程式碼仍呼叫舊 `tier_cfg.resolve("smart", db_settings)`        | 保留；回傳鏈中 primary candidate 的 model 字串                                         |
| Agent 傳 `LLMConfig` 給 Gateway 直接調用（不走 router）        | 不受影響；新 Gateway 只要在 `ProviderFactory` 註冊即可使用                             |
| 用戶未遷移，`llm_tier_bindings` 空                             | `BudgetAwareModelRouter.get_config_chain` fallback 到 YAML seed + 舊 `AI_MODEL_*` setting |
| 舊測試斷言 `RetryLLMGateway` 存在                              | 保留類別，僅在 `ResilientLLMPipeline` 內部包裝它                                        |

---

## 8. 實作計劃（Phase A / B / C）

> v2.0 將 v1.0 的 23 項任務重組為 19 項，以「Provider + Model 先獨立建制、Tier 後綁、Agent 覆寫 + Streamlit 清理收尾」為主線。

### 8.1 任務流程圖

```mermaid
flowchart LR
    subgraph PA[Phase A 基礎設施<br/>Provider + Model 獨立 CRUD]
        A1[A1 DB migration 4 表]
        A2[A2 OllamaGateway]
        A3[A3 ProviderCatalog + YAML seed]
        A4[A4 Repository 層]
        A5[A5 Service 層 含 discovery]
        A6[A6 API Providers Models Discover]
        A7[A7 Next.js Tab A + Tab B]
    end
    subgraph PB[Phase B Tier 綁定層]
        B1[B1 TierBinding repo + service]
        B2[B2 API Tiers CRUD]
        B3[B3 ResilientLLMPipeline + ErrorClassifier]
        B4[B4 整合 router]
        B5[B5 Next.js Tab C]
        B6[B6 Seed SYSTEM 預設綁定]
    end
    subgraph PC[Phase C Agent 覆寫 + 清理]
        C1[C1 agent_overrides DB+API+UI Tab D]
        C2[C2 移除 Streamlit AI Config]
        C3[C3 整合測試]
        C4[C4 文件更新 + Ollama runbook]
    end

    A1 --> A2
    A1 --> A3
    A3 --> A4
    A4 --> A5
    A5 --> A6
    A6 --> A7
    A5 --> B1
    B1 --> B2
    B2 --> B5
    B1 --> B3
    B3 --> B4
    B4 --> B6
    B6 --> C1
    C1 --> C2
    C1 --> C3
    C3 --> C4
```

### 8.2 Phase A：基礎設施（Provider + Model 獨立 CRUD）

#### A1. DB migration（3 表：providers / models / tier_bindings；agent_overrides 延後到 C1）

- 新檔：`alembic/versions/YYYYMMDD_add_llm_providers_and_models.py`
- 依 [§3.1–§3.3](#3-資料模型三層脫鉤-db-設計) 建立：
  - `llm_providers`（取代 legacy `llm_provider_configs`）
  - `llm_models`
  - `llm_tier_bindings`（新結構）
- `downgrade` 反向 drop
- **注意**：`llm_agent_overrides` 移至 C1 處理（避免 Phase A 膨脹）

#### A2. OllamaGateway 類別

- 修改：`src/infrastructure/llm/llm_gateway.py`
- 工作：
  - 新增 `OllamaGateway(OpenAIGateway)`
  - 覆寫 `list_models()` 打 `/api/tags`，解析 `models[].name` → `DiscoveredModel`
  - 覆寫 `ping()` 打 `/api/tags`（無需 auth）
  - `LLMGatewayFactory._REGISTRY` 新增 `"ollama": OllamaGateway`

#### A3. Provider Catalog + YAML seed + plugin 載入

- 新檔：`src/infrastructure/llm/provider_spec.py`（`ProviderSpec`, `ProviderCapabilities`, `DiscoveredModel`, `PingResult`）
- 新檔：`src/infrastructure/llm/provider_catalog.py`（`ProviderCatalog.load_from_yaml`, `.get(code)`, `.list()`, `.register(spec)`）
- 新檔：`config/llm_providers.yaml`（依 [§2.2](#22-註冊機制yaml-seed--db--plugin) 寫入 6 provider seed）
- 新檔：`config/llm_models_seed.yaml`（依 [§7.4](#74-db-初始化-seedsystem-用戶)）
- 新檔：`src/infrastructure/llm/discovery_parsers.py`（`parse_openai_models`, `parse_ollama_tags`, `parse_gemini_models`, `parse_anthropic_static`）

#### A4. Repository 層（providers_repo、models_repo）

- 新檔：`src/repositories/llm_provider_repository.py`
  - `list(user_id) -> List[LLMProviderRow]`
  - `get(provider_id) -> LLMProviderRow`
  - `create(user_id, payload) -> UUID`
  - `update(provider_id, patch) -> None`
  - `delete(provider_id) -> None`
  - `count_models(provider_id) -> int`
- 新檔：`src/repositories/llm_model_repository.py`
  - `list(provider_id=None, enabled=None, capability=None) -> List[LLMModelRow]`
  - `get(model_id) -> LLMModelRow`
  - `create(payload) -> UUID`
  - `batch_create(items) -> List[UUID]`（for discovery import）
  - `update(model_id, patch) -> None`
  - `delete(model_id) -> None`
- 新檔：`src/repositories/llm_tier_binding_repository.py`
  - `get_all(user_id) -> List[LLMTierBindingRow]`
  - `upsert_all(user_id, bindings) -> None`
  - `get_usages_for_model(model_id) -> List[TierUsageItem]`

#### A5. Service 層（provider_service、model_service 含 discovery）

- 新檔：`src/services/llm_provider_service.py`
  - `list(user_id)`
  - `create(user_id, req)` — 驗證 provider_code 存在於 Catalog、加密 api_key
  - `update(provider_id, patch)` — 處理 `""`/`null` 的 api_key 語意
  - `delete(provider_id)` — 先 `models_repo.count_by_provider`，>0 拋 `ProviderHasModelsError`
  - `test(provider_id, override?)` — 解密 → 組 LLMConfig → `Gateway.ping()` → 寫 `health_status`
- 新檔：`src/services/llm_model_service.py`
  - `list(...)`
  - `create(req)` — 驗證 provider enabled、unique (provider_id, model_code)
  - `discover(provider_id, force_refresh)` — 呼叫 `Gateway.list_models()`（透過 `discovery_parsers`），比對 DB 標記 `already_imported`，Redis 快取 5 min
  - `batch_import(provider_id, items)` — 對每個 item upsert（`source='auto_discovered'`）；skip 已存在
  - `update(model_id, patch)` — 禁止更動 provider_id / model_code
  - `delete(model_id)` — 先查 usages，有引用則拋 `ModelInUseError`
- 新檔：`src/services/llm_usages_service.py`
  - `get_model_usages(model_id) -> ModelUsagesResponse`
  - `get_provider_usages(provider_id) -> ProviderUsagesResponse`

#### A6. API：providers CRUD + models CRUD + discover + usages

- 新檔：`src/api/v1/schemas/llm_settings_schemas.py`（依 [§6](#6-pydantic-schema-規格)）
- 新檔：`src/api/v1/endpoints/llm_settings.py`（注意：Tier 相關路徑空殼先放，B2 再填）
  - Providers CRUD：5 支
  - Provider test：1 支
  - Provider usages：1 支
  - Provider discover-models：1 支
  - Models CRUD + batch-import + usages：6 支
- 修改：`src/api/v1/router.py` 註冊 `/settings/llm` sub-router

#### A7. Next.js：Tab A Providers + Tab B Models（含 Discovery）

- 新檔：`frontend/src/features/llm-settings/types.ts`
- 新檔：`frontend/src/features/llm-settings/hooks/`（`useLLMProviders`, `useLLMModels`, `useLLMModelUsages`）
- 新檔：`frontend/src/features/llm-settings/components/tabs/ProvidersTab.tsx`
- 新檔：`frontend/src/features/llm-settings/components/tabs/ModelsTab.tsx`
- 新檔：其餘依 [§5.6](#56-nextjs-檔案結構) 清單（Provider / Model 相關）
- 修改：[`frontend/src/app/settings/page.tsx`](../../frontend/src/app/settings/page.tsx:1) 的 `AIEnginePanel` 切換為 inner Tabs（A/B 先填；C/D 先放 placeholder）

### 8.3 Phase B：Tier 綁定層

#### B1. Tier bindings repo + service

- 擴充 `src/repositories/llm_tier_binding_repository.py`（A4 已起）
- 新檔：`src/services/llm_tier_binding_service.py`
  - `get_bindings(user_id)` — joined fetch model + provider info
  - `update_all(user_id, bindings)` — 先呼叫 `validate_chain` 驗證 FK 有效性、無重複、≤5
  - `validate_chain(binding)` — 回傳 `List[ValidationError]`

#### B2. API：tiers CRUD

- 擴充 `src/api/v1/endpoints/llm_settings.py`
  - `GET /settings/llm/tiers`
  - `PUT /settings/llm/tiers`

#### B3. ResilientLLMPipeline + ErrorClassifier

- 新檔：`src/infrastructure/llm/error_classifier.py`（依 [§3.6 from v1.0 — 沿用](#3-資料模型三層脫鉤-db-設計) 分類規則；HTTP code table 不變，見原 §3.6 於本文前版對照）
- 新檔：`src/infrastructure/llm/resilient_pipeline.py`
  - `ResilientLLMPipeline.chat(messages, chain, agent_name)` → 依序嘗試，遇可 fallback 錯誤切下一候選；紀錄 `AttemptRecord[]`
  - 遇 `cand.ref.capability.local=true` 且 `chain.forbid_local=true` → skip

#### B4. 整合 budget_aware_router / council_tier_router

- 修改：`src/infrastructure/llm/budget_aware_model_router.py`
  - 新增 `get_config_chain(tier, user_id, agent_name=None) -> LLMConfigChain`
  - 既有 `get_config` 改為回傳 chain 中 primary
  - 流程：Agent override → tier binding → budget 降級（smart/advanced 的鏈替換為 fast）
- 修改：`src/infrastructure/llm/council_tier_router.py` — **不改邏輯**，僅確認下游能接 `LLMConfigChain`
- 新檔：`src/infrastructure/llm/provider_factory.py`
  - `ProviderFactory.create(provider_code, user_id) -> ILLMGateway`（讀 `llm_providers` 取 base_url/api_key）
  - 舊 `LLMGatewayFactory` 保留為 adapter

#### B5. Next.js：Tab C Tier Bindings

- 新檔：`frontend/src/features/llm-settings/hooks/useLLMTierBindings.ts`
- 新檔：`frontend/src/features/llm-settings/components/tabs/TierBindingsTab.tsx`
- 新檔：`frontend/src/features/llm-settings/components/TierBindingCard.tsx`、`ModelSelect.tsx`、`FallbackChainEditor.tsx`、`DailyCostEstimate.tsx`
- 拖曳使用 `@dnd-kit/core`（新依賴）

#### B6. Seed：寫入預設綁定對應到現有模型

- 新檔：`scripts/seed_llm_defaults.py`
  - Step 1：Providers upsert（`user_id=SYSTEM`）
  - Step 2：Models upsert（`source='seed'`，讀 `config/llm_models_seed.yaml`）
  - Step 3：Tier Bindings upsert（依 [§3.7](#37-預設-tier-鏈seed-資料)）
- 新檔：`scripts/migrate_llm_settings.py`
  - 對每個 user 依 [§7.3](#73-遷移執行流程非破壞性) 處理
  - 冪等

### 8.4 Phase C：Agent 覆寫 + Streamlit 清理

#### C1. agent_overrides DB + API + UI Tab D

- 新檔：`alembic/versions/YYYYMMDD_add_llm_agent_overrides.py`（依 [§3.4](#34-llm_agent_overrides改寫)）
- 新檔：`src/repositories/llm_agent_override_repository.py`
- 新檔：`src/services/llm_agent_override_service.py`
  - `resolve(user_id, agent_name) -> Optional[LLMConfigChain]`（先查 user 自己的，再 fallback SYSTEM）
- 擴充：`src/api/v1/endpoints/llm_settings.py`（GET/PUT `/agent-overrides`）
- 修改：`src/infrastructure/llm/budget_aware_model_router.py` 串接 `AgentOverrideService.resolve`
- 修改：`src/infrastructure/agent_llm_provider.py`（若存在）— 透傳 agent_name 至 router
- 新檔：`frontend/src/features/llm-settings/components/tabs/AgentOverridesTab.tsx`, `AgentOverrideTable.tsx`, `AgentOverrideModal.tsx`
- 擴充 `scripts/seed_llm_defaults.py` Step 4：寫入 CIO / SkillRouter / MemoryDistiller 等覆寫

#### C2. 移除 Streamlit AI Config 入口

詳見 [§10](#10-streamlit-ai-config-移除計劃)。

#### C3. 整合測試

- 新檔：`tests/integration/test_multi_provider_fallback.py`
  - 測 Gemini 429 → 切 Claude
  - 測 Ollama connection refused → 切 OpenAI
  - 測 CIO `forbid_local=true` + 雲端全 down → 拋 `AllCandidatesFailedError`
- 新檔：`tests/integration/test_llm_settings_api.py`
  - Provider CRUD 完整流程
  - Model CRUD + discovery + batch-import
  - Tier Bindings 含 FK 驗證（刪 Model 衝突 409）
  - Agent Overrides

#### C4. 文件更新 + Ollama runbook

- 新檔：`docs/runbook/ollama_setup.md` — 安裝 Ollama、pull `qwen2.5:7b` / `qwen2.5:14b`、驗證 `/api/tags`、在 Next.js 新增 Provider 與 Discover Models
- 修改：`wiki/04_架構觀點-Architect_Views/LLM成本追蹤與模型分層-LLM-Cost-Tracking.md` — 更新為三層脫鉤
- 修改：`wiki/01_使用手冊-User_Manual/腳本操作手冊-Scripts-Operations-Guide.md` — 新增 `seed_llm_defaults.py` / `migrate_llm_settings.py`
- 新檔：`docs/runbook/llm_settings_user_guide.md` — 三個 Tab 的操作流程截圖

### 8.5 任務依賴矩陣

| 任務 | 前置             | 輸出                                     |
| ---- | ---------------- | ---------------------------------------- |
| A1   | —                | 3 張表可用                               |
| A2   | A1 (optional)    | OllamaGateway 可被 Factory 創建          |
| A3   | —                | ProviderCatalog 可用                     |
| A4   | A1               | Repo CRUD                                |
| A5   | A2, A3, A4       | Service 可用                             |
| A6   | A5               | Providers/Models API 可用                |
| A7   | A6               | Tab A + Tab B 可用                       |
| B1   | A4               | Tier Binding repo/service                |
| B2   | B1               | Tiers API                                |
| B3   | A5               | Pipeline + Classifier                    |
| B4   | B1, B3           | Router 走新鏈                            |
| B5   | B2               | Tab C 可用                               |
| B6   | A5, B1           | SYSTEM 預設與遷移腳本                    |
| C1   | B4               | Agent Overrides 完整                     |
| C2   | B5 (UI 已可替代) | Streamlit 清理                           |
| C3   | C1               | 整合測試                                 |
| C4   | C3               | 文件與 runbook                           |

---

## 9. 驗收準則（階段 4 完工）

### Phase A 驗收

- [ ] `llm_providers`、`llm_models`、`llm_tier_bindings` 三表建立（agent_overrides 延後）
- [ ] YAML seed 腳本可 populate SYSTEM Provider 與 Model
- [ ] 4 個 Provider API + 5 個 Model API + 2 個 Usages API + 2 個 Discovery API 符合 [§4](#4-api-端點規格) schema（OpenAPI docs 驗證）
- [ ] Next.js Tab A：可新增/編輯/停用/測試/刪除 Provider（含 409 影響範圍顯示）
- [ ] Next.js Tab B：依 Provider 分組列表；Discover from Provider 可列出 Ollama `/api/tags` 結果並批次匯入；手動新增 Model 可用；刪除 Model 時顯示 usages
- [ ] 單元測試：`ProviderService.delete` 在 Model 存在時拋 `ProviderHasModelsError`；`ModelService.delete` 在 Tier 引用時拋 `ModelInUseError`

### Phase B 驗收

- [ ] `PUT /tiers` 能驗證 `primary_model_id` 與 `fallback_model_ids` FK 有效；拒絕未啟用 Model
- [ ] Next.js Tab C：Model 下拉只列 `enabled=true` Model；拖曳排序 OK；預估日成本顯示
- [ ] 斷開 Gemini 網路 → `smart` tier 自動切到 Claude；log 顯示 `attempted=[gemini:error, anthropic:ok]`
- [ ] Ollama 未啟動 → `nano` tier 自動切到 `gpt-4.1-nano`
- [ ] 遷移腳本對現有用戶冪等執行成功
- [ ] unit test：`ErrorClassifier` ≥ 90%、`ResilientLLMPipeline` ≥ 80%、`TierBindingService.validate_chain` ≥ 85%

### Phase C 驗收

- [ ] `llm_agent_overrides` 表建立 + API + Tab D 可用
- [ ] CIO 強制走雲端測試通過（`forbid_local=true` + 雲端全 down → `AllCandidatesFailedError`）
- [ ] SkillRouter 本地優先測試通過（primary=qwen2.5:7b，Ollama 正常時永遠不進入雲端 fallback）
- [ ] Streamlit `services/dashboard/src/pages/settings_tabs/ai_config_tab.py` 已刪除
- [ ] `services/dashboard/src/pages/06_Settings.py` 的「AI 模型」導覽項改為 info 訊息導引至 Next.js
- [ ] 所有舊 test 不 import `ai_config_tab`（避免 ImportError）
- [ ] `docs/runbook/ollama_setup.md` 與 `docs/runbook/llm_settings_user_guide.md` 齊備

---

## 10. Streamlit AI Config 移除計劃

### 10.1 背景

v1.0 設計同時維護 Next.js 與 Streamlit 兩套 AI 設定 UI，造成資料來源一致性風險與雙倍維護成本。v2.0 決定 **LLM 設定統一由 Next.js 管理**，徹底移除 Streamlit 側入口。

### 10.2 受影響檔案

| 檔案                                                                                                                                     | 處理策略                                 | 說明                                                                      |
| ---------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------- | ------------------------------------------------------------------------- |
| [`services/dashboard/src/pages/settings_tabs/ai_config_tab.py`](../../services/dashboard/src/pages/settings_tabs/ai_config_tab.py:1)     | **刪除整個檔案**                         | 所有邏輯（`render_api_settings`、`fetch_openrouter_models`）已由 Next.js 取代 |
| [`services/dashboard/src/pages/06_Settings.py`](../../services/dashboard/src/pages/06_Settings.py:1)                                     | **修改**：移除 `ai_config_tab` import 與導覽路由；新增導引訊息 | 見 [§10.4](#104-streamlit-側導引訊息)                                     |
| `src/services/settings_service.py` 中 `fetch_openrouter_models` 方法                                                                     | **保留**（Next.js 不直接呼叫此方法，但 Python 後端仍可能用於 discovery） | 若確認無引用可延伸移除                                                    |
| 其他 Streamlit settings tabs（channel/trading/data_sources 等）                                                                          | **不動**                                 | 本次移除範圍僅 AI Config                                                  |

### 10.3 是否徹底刪除 vs 僅隱藏？

**決策：徹底刪除 `ai_config_tab.py`**。理由：

- 檔案內含 model 字串硬編碼 default（例如 `"claude-3-5-sonnet-20240620"`），若留著不隱藏會造成誤用
- 沒有共用邏輯（`fetch_openrouter_models` 在 `SettingsService`，不在 tab 檔內）
- 降低未來有人誤把它重新掛回 `06_Settings.py` 的風險

**前置檢查**（C2 執行前）：

- `grep -rn "ai_config_tab" services/ src/ tests/` — 確認除了 `06_Settings.py` 外無其他引用
- `grep -rn "render_api_settings" services/ src/ tests/` — 同上

若發現其他引用 → 先抽出共用邏輯（例如把 `fetch_openrouter_models` 的 UI 部分拆到 `SettingsService`，純後端方法由 Python 其他地方繼續使用），再刪檔案。

### 10.4 Streamlit 側導引訊息

修改 [`services/dashboard/src/pages/06_Settings.py`](../../services/dashboard/src/pages/06_Settings.py:1)：

**Before**（line 9）：

```python
from services.dashboard.src.pages.settings_tabs.ai_config_tab import render_api_settings
```

**After**：移除 import。

**Before**（line 81–83）：

```python
elif selected_nav == nav_options[3]: # AI Model
    settings = settings_service.get_all_settings()
    render_api_settings(st, settings_service, settings)
```

**After**：

```python
elif selected_nav == nav_options[3]: # AI Model
    st.info(
        "🔧 **AI 模型設定已移至全新的 Next.js 介面。**\n\n"
        "請前往 Next.js 前端 `/settings` 頁面的「AI 引擎」Tab 管理：\n"
        "- **Providers**：新增/編輯 LLM 供應商（OpenRouter / OpenAI / Gemini / Ollama / Anthropic / Groq）\n"
        "- **Models**：管理各 Provider 底下的模型（手動新增或 Discover from Provider）\n"
        "- **Tier Bindings**：綁定 4 個 Tier（nano / fast / smart / advanced）的主模型與 fallback 鏈\n"
        "- **Agent Overrides**：為特定 Agent（CIO、SkillRouter 等）覆寫 Tier 綁定\n\n"
        "📄 操作手冊：`docs/runbook/llm_settings_user_guide.md`"
    )
    st.caption("若您無法存取 Next.js 前端，請聯絡管理員。")
```

**可選優化**：若 Next.js URL 已知，可加 `st.link_button("前往 AI 設定", url="<next_js_base>/settings")`（需從環境變數讀 `NEXTJS_BASE_URL`）。

### 10.5 執行順序（在 Phase C2 內）

1. 執行前置 grep 檢查
2. 修改 `06_Settings.py`：移除 import + 替換導覽路由為 info 訊息
3. 刪除 `services/dashboard/src/pages/settings_tabs/ai_config_tab.py`
4. 跑 `pytest tests/` 確認無 ImportError
5. 跑 Streamlit app 驗證「AI 模型」導覽項顯示 info 訊息
6. Commit：`chore(dashboard): remove streamlit ai_config_tab, redirect to Next.js`

### 10.6 文件更新

- [`README.md`](../../README.md:1)（若提到 Streamlit AI 設定）→ 改為指向 Next.js
- `wiki/01_使用手冊-User_Manual/`（若有 Streamlit AI 設定說明）→ 標記 deprecated 並指向 Next.js 說明

---

## 11. 摘要

### 11.1 三層脫鉤 DB 設計要點

- **`llm_providers`**（Provider 獨立實體）：`id`（UUID PK）、`user_id`、`provider_code`、`display_name`、`base_url`、`encrypted_api_key`、`enabled`、`health_status`
- **`llm_models`**（Model 獨立實體）：`id`（UUID PK）、`provider_id` FK → `llm_providers.id` **ON DELETE RESTRICT**、`model_code`、能力平鋪欄位、`context_window`、成本、`source`（manual/auto_discovered/seed）、`enabled`
- **`llm_tier_bindings`**（只引用）：`primary_model_id` FK → `llm_models.id` **ON DELETE RESTRICT**、`fallback_model_ids` JSONB（邏輯 FK UUID 陣列）
- **`llm_agent_overrides`**（只引用）：同上結構
- 所有 FK `ON DELETE RESTRICT`；刪除前由 API 呼叫 `/usages` 顯示影響範圍

### 11.2 Next.js 四 Tab

- **Tab A Providers**：列表 / 新增 / 編輯 / 停用 / 刪除 / 測試連線；不涉及 Tier
- **Tab B Models**：依 Provider 分組；Discover from Provider 批次匯入；手動新增客製模型；顯示被引用狀態
- **Tab C Tier Bindings**：4 Tier 綁定主 Model + Fallback 鏈；下拉選單只能從既有 Models 挑
- **Tab D Agent Overrides**（可選）：表格列出 per-Agent 覆寫

### 11.3 API 新增端點清單

18 個端點（詳見 [§4.6](#46-端點總覽)），分三組：Providers (6)、Models (7)、Tiers+Overrides (4)、Usages (2)。

### 11.4 Streamlit 移除檔案

- **刪除**：[`services/dashboard/src/pages/settings_tabs/ai_config_tab.py`](../../services/dashboard/src/pages/settings_tabs/ai_config_tab.py:1)
- **修改**：[`services/dashboard/src/pages/06_Settings.py`](../../services/dashboard/src/pages/06_Settings.py:1)（移除 import + 路由改為 info 訊息）

### 11.5 Phase A / B / C 任務清單

- **Phase A（基礎設施）**：A1 DB migration / A2 OllamaGateway / A3 ProviderCatalog + YAML / A4 Repository / A5 Service + discovery / A6 API Providers+Models+Discover / A7 Next.js Tab A+B
- **Phase B（Tier 綁定）**：B1 TierBinding repo+service / B2 API Tiers / B3 ResilientPipeline+ErrorClassifier / B4 整合 router / B5 Next.js Tab C / B6 Seed + migration
- **Phase C（Agent 覆寫 + 清理）**：C1 agent_overrides DB+API+UI Tab D / C2 移除 Streamlit AI Config / C3 整合測試 / C4 文件更新 + Ollama runbook

---

**文件結束（v2.0 / 階段 3b 設計精修）**
