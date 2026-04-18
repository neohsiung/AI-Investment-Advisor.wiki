# 本地開源模型備援可行性研究報告

> **文件版本**：v1.0（Phase 1 — 調研階段）
> **撰寫日期**：2026-04-18
> **範圍**：為 `investment-advisor` 本地單一用戶部署場景，評估導入開源本地模型作為 LLM 備援的可行性。
> **本文件僅為調研，不涉及任何程式碼異動。**

---

## 1. 現有 LLM 架構摘要

### 1.1 支援的提供商（Provider）

目前 [`LLMGatewayFactory`](../../src/infrastructure/llm/llm_gateway.py:347) 的 `_REGISTRY` 中註冊了 **3 個提供商類別**：

| 提供商（Registry Key） | Gateway 類別 | 預設端點 | 備註 |
| --- | --- | --- | --- |
| `OpenRouter` / `openrouter` | [`OpenRouterGateway`](../../src/infrastructure/llm/llm_gateway.py:29) | `https://openrouter.ai/api/v1/chat/completions` | 主要路由層，可再轉接至 OpenAI、Anthropic、Google、Meta 等上游模型 |
| `Google Gemini` / `google_gemini` / `gemini` | [`GeminiGateway`](../../src/infrastructure/llm/llm_gateway.py:170) | `https://generativelanguage.googleapis.com/v1beta` | Google 官方原生 API |
| `OpenAI` / `openai` | [`OpenAIGateway`](../../src/infrastructure/llm/llm_gateway.py:261) | `https://api.openai.com/v1/chat/completions` | OpenAI 及其相容 API（`base_url` 可覆寫） |

**可擴充性**：[`LLMGatewayFactory.register`](../../src/infrastructure/llm/llm_gateway.py:374) 提供類別註冊機制，新增本地提供商在基礎設施層只需增加一個 Gateway 類別。

前端 [`AIEnginePanel`](../../frontend/src/app/settings/page.tsx:195) 在下拉選單中額外列出 `Groq`，但實際後端並未註冊對應的 Gateway 類別 — 目前會走 OpenAI 相容路徑，**屬於已存在但未完全落地的擴充點**。

### 1.2 分層（Tier）設計

定義於 [`DEFAULT_TIERS`](../../src/infrastructure/llm/tier_config.py:75)，採 4 層認知層級：

| Tier | Cognitive Mapping | 預設模型 | 輸入 $/MTok | 輸出 $/MTok | 用途 |
| --- | --- | --- | --- | --- | --- |
| `nano` | System 0 — 反射 | `openai/gpt-4.1-nano` | 0.10 | 0.40 | 意圖分類、路由、yes/no |
| `fast` | System 1 — 快思 | `google/gemini-2.5-flash` | 0.30 | 2.50 | 摘要、萃取、情緒 |
| `smart` | System 2 — 慢想 | `google/gemini-2.5-pro` | 1.25 | 10.00 | 推理、多步驟決策 |
| `advanced` | System 2+ — 深思 | `anthropic/claude-sonnet-4.5` | 3.00 | 15.00 | CIO 最終決策、戰略 |

模型解析優先序（[`TierSpec.resolve_model`](../../src/infrastructure/llm/tier_config.py:53)）：**DB Setting > Env Var > Default**。

### 1.3 路由與預算控制

| 機制 | 位置 | 功能 |
| --- | --- | --- |
| **情境感知 Tier 路由** | [`CouncilTierRouter`](../../src/infrastructure/llm/council_tier_router.py:17) | 根據 VIX、辯論輪次、關鍵字升降 Tier |
| **預算感知降級** | [`BudgetAwareModelRouter`](../../src/infrastructure/llm/budget_aware_model_router.py:16) | Soft Limit $16 → smart/advanced 降至 fast；Hard Limit $20 → 全部降至 fast |
| **週預算** | 常數 `$20/週 ≈ $2.86/日`（[`tier_config.py:12`](../../src/infrastructure/llm/tier_config.py:12)） | 來自 Artificial Analysis 成本/智慧曲線 |
| **訂閱配額** | [`BillingService.check_quota`](../../src/infrastructure/llm/llm_gateway.py:461) | 按 Plan 限制 `allowed_tiers` |
| **Rate Limit Fallback** | [`LoggingLLMGateway.chat`](../../src/infrastructure/llm/llm_gateway.py:519) | 429/quota exceeded 時自動 smart/advanced → fast |
| **Tier Denial Fallback** | [`LoggingLLMGateway.chat`](../../src/infrastructure/llm/llm_gateway.py:462) | 無權限時 smart/advanced → fast |
| **語意快取** | [`VectorCacheRepository`](../../src/repositories/vector_cache_repository.py) | 僅對 smart/advanced 啟用 |
| **PII Redaction** | [`_redact_pii`](../../src/utils/security.py) | 呼叫前處理訊息 |
| **使用量/成本記錄** | [`UsageRepository.log_usage`](../../src/repositories/usage_repository.py) | 背景寫入 |
| **Mock Gateway** | [`MockLLMGateway`](../../src/infrastructure/llm/llm_gateway.py:608) | 缺 API Key 時的模擬回應 |

### 1.4 前端與 Settings API 現況

- **前端設定介面** [`frontend/src/app/settings/page.tsx`](../../frontend/src/app/settings/page.tsx:195)：
  - 允許用戶填寫 4 個 Tier 的模型字串（`AI_MODEL`、`AI_MODEL_ADVANCED`、`AI_MODEL_SMART`、`AI_MODEL_FAST`）。
  - `AI_PROVIDER` 下拉已列出 `OpenRouter / Groq / Google / OpenAI` 四個選項（注意：Groq、Google、OpenAI 皆為雲端）。
  - 提供 `API_KEY` 與 `BASE_URL` 單一欄位（非按 Provider 分開）。
- **Settings API** [`src/api/v1/endpoints/settings.py`](../../src/api/v1/endpoints/settings.py:54)：
  - `GET /settings/models` **目前僅支援 OpenRouter 模型列表**（[`fetch_openrouter_models`](../../src/services/settings_service.py:132)）。
  - 尚無「本地模型掃描」、「Ollama server ping」等端點。
- **結論**：UI 已具備「自填模型名稱 + 可覆寫 BASE_URL」能力，**無需大幅改寫**即可支援本地 OpenAI 相容端點（例如 Ollama 的 `http://localhost:11434/v1`）。但缺少：
  1. 本地 Provider 選項（例如 `Ollama`、`LM Studio`、`Local-OpenAI`）。
  2. 本地服務健康檢查與模型自動列表。
  3. 對應的 Gateway 註冊。

---

## 2. 開源本地模型評估

### 2.1 候選模型橫向比較（以截至 2026-04 可本地部署之指令模型為準）

| 模型家族 | 推薦版本 | 授權 | 參數量（本地可行） | 最大 Context | 優勢 | 劣勢 |
| --- | --- | --- | --- | --- | --- | --- |
| **Qwen**（Alibaba） | Qwen2.5-14B-Instruct / Qwen2.5-32B / Qwen3-14B / Qwen2.5-Math-7B | Apache-2.0（Qwen2.5-72B 除外，需商用授權） | 7B / 14B / 32B | 128K | 中文能力業界第一梯隊；函數呼叫原生支援；數學/推理強；有專業金融變體（Qwen-Finance 社群微調） | 14B+ 對 32GB 以下記憶體壓力大 |
| **Gemma**（Google） | Gemma 2-9B / Gemma 2-27B / Gemma 3-12B | Gemma License（允許商用，有使用限制） | 2B / 9B / 12B / 27B | 8K（Gemma2）/ 128K（Gemma3） | Google 官方；指令微調品質穩定；MLX 原生支援好 | 中文能力弱於 Qwen；Gemma2 context 僅 8K 不利長報告 |
| **Llama 3.x**（Meta） | Llama 3.1-8B / Llama 3.3-70B | Llama 3 Community License（>7 億 MAU 需申請） | 8B / 70B（量化） | 128K | 生態最成熟，衍生模型最多；推理穩定 | 中文需要社群版（Chinese-LLaMA）；70B 在 M 系列晶片需要 48GB+ 統一記憶體 |
| **DeepSeek** | DeepSeek-R1-Distill-Qwen-14B / DeepSeek-V3（671B, 不可本地）/ DeepSeek-Coder-V2-Lite-16B | MIT / 自有授權 | 7B / 14B / 16B（蒸餾版） | 64K–128K | 推理（R1）能力接近 GPT-4 水準；程式碼能力強；成本效益極高 | 大模型本地不可行；蒸餾版才能跑；工具呼叫穩定度略遜 Qwen |
| **Mistral** | Mistral-Nemo-12B / Mistral-Small-3（24B）/ Mixtral 8x7B | Apache-2.0（部分版本需 Mistral License） | 7B / 12B / 24B | 128K | 歐系、隱私友善；指令遵循穩定 | 中文普通；金融領域無特別強化 |
| **Phi**（Microsoft，補充對照） | Phi-4（14B） | MIT | 14B | 16K | 小體積高推理力；適合 nano / fast | context 短；中文偏弱 |

### 2.2 依「投資分析 / 金融推理 / 中文理解」三面向主觀評分（10 分制）

評分依據：

- **投資分析**：對財報摘要、指標解讀、情境模擬、投資邏輯組織的能力（參考 MMLU-Finance、FinanceBench 社群結果）。
- **金融推理**：多步驟因果鏈、風險情境建構（GSM8K、MATH、BBH 推理基準延伸推估）。
- **中文理解**：繁體/簡體中文生成品質、金融術語準確度（C-Eval、CMMLU）。

| 模型 | 投資分析 | 金融推理 | 中文理解 | 綜合 | 建議定位 |
| --- | :---: | :---: | :---: | :---: | --- |
| **Qwen2.5-14B-Instruct** | 8 | 7 | 9 | **8.0** | ⭐ 主要推薦（fast/smart 備援） |
| **Qwen3-14B** | 8 | 8 | 9 | **8.3** | ⭐ 首選（若已發佈穩定量化版） |
| **DeepSeek-R1-Distill-Qwen-14B** | 8 | 9 | 8 | **8.3** | ⭐ 推理密集任務首選（smart 備援） |
| **Gemma 3-12B** | 7 | 7 | 6 | 6.7 | 英文任務備援 |
| **Llama 3.1-8B** | 6 | 6 | 5 | 5.7 | 通用備援（生態考量） |
| **Mistral-Small-3-24B** | 7 | 7 | 5 | 6.3 | 英文長文本處理 |
| **Qwen2.5-7B-Instruct** | 6 | 6 | 8 | 6.7 | nano/fast 層備援 |
| **Phi-4-14B** | 6 | 8 | 4 | 6.0 | 英文推理密集但中文不建議 |

> ⚠️ 免責：以上評分綜合公開基準測試與社群評測，實際效能取決於量化方案、prompt 工程與金融語料微調程度，建議以實測驗證。

### 2.3 Top 3 推薦

1. **🥇 Qwen2.5-14B-Instruct（或 Qwen3-14B 若已 release）**
   - 中文理解最強，能直接處理繁中財經文本。
   - 原生函數呼叫 / JSON Schema 支援佳 — 與系統現有 `check_contradictions` 等結構化輸出相容度高。
   - 4-bit 量化下 Apple Silicon M 系列 32GB 可流暢運行。
   - Apache-2.0 授權對本地單用戶無任何限制。

2. **🥈 DeepSeek-R1-Distill-Qwen-14B**
   - 推理鏈（Chain-of-Thought）能力接近 Claude Sonnet / GPT-4 mini 等級，特別適合 **smart tier** 的多步驟投資決策。
   - 基於 Qwen 蒸餾，中文能力保留良好。
   - 特別推薦作為 **風險分析、深度辯論的本地備援**。

3. **🥉 Qwen2.5-7B-Instruct**
   - 作為 **nano / fast 層的本地預設**，4–8GB 量化體積極小。
   - 可 24/7 常駐，節省雲端 `nano` 的 `gpt-4.1-nano` 成本。
   - 延遲低，適合頻繁的路由 / 意圖分類調用。

> 備註：`advanced` 深思層仍建議保留雲端 Claude / Gemini Pro — 本地 14B 難以完全取代 advanced 的 CIO 決策品質。

---

## 3. 本地推論框架比較

### 3.1 框架橫向對比（聚焦 macOS Apple Silicon）

| 框架 | 架構底層 | macOS / Apple Silicon 支援 | OpenAI 相容 API | 模型管理 UX | 多模型並發 | 量化支援 | 生產穩定性 | 推薦度 |
| --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Ollama** | llama.cpp + Go Wrapper | ✅ 原生支援（Metal） | ✅ `/v1/chat/completions` | ✅ 極佳（`ollama pull`） | ✅ 多模型熱切換 | GGUF Q4/Q5/Q8 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **LM Studio** | llama.cpp + Electron GUI | ✅ 原生支援 | ✅ 內建 OpenAI Server | ⭐ GUI 極佳 | ⚠️ 單次單模型 | GGUF | ⭐⭐⭐⭐ | ⭐⭐⭐⭐（桌面使用） |
| **llama.cpp** | 純 C++（底層） | ✅ 原生（Metal） | ⚠️ `llama-server` 有基本支援 | ❌ 需手動編譯 | ⚠️ 需多 instance | GGUF（最全） | ⭐⭐⭐⭐ | ⭐⭐⭐（開發者向） |
| **vLLM** | PagedAttention + CUDA | ❌ 主要為 NVIDIA GPU；Apple Silicon 僅實驗性 CPU | ✅ 標準 | — | ✅ 吞吐最強 | AWQ/GPTQ | ⭐⭐⭐⭐⭐（Linux/CUDA） | ⭐⭐（macOS 不適用） |
| **MLX / mlx-lm** | Apple MLX（Unified Memory） | ✅✅ 原生最佳化 | ⚠️ 需搭配 `mlx-omni-server` 或自製包裝 | ⚠️ 開發中 | ⚠️ 單 instance | MLX 專用量化（4bit, 8bit） | ⭐⭐⭐ | ⭐⭐⭐⭐（M 系列效能最佳） |
| **Text-Generation-Inference (TGI)** | HuggingFace / Rust | ⚠️ macOS 支援有限 | ✅ | — | ✅ | AWQ/GPTQ | ⭐⭐⭐⭐ | ⭐⭐（Linux 佳） |

### 3.2 推薦組合

- **預設推薦（主線）**：**Ollama**
  - 一條指令即可部署；內建 OpenAI 相容 API 讓現有 [`OpenAIGateway`](../../src/infrastructure/llm/llm_gateway.py:261) 透過覆寫 `base_url` 就能直接使用，**程式碼改動近乎為零**。
  - 模型切換（pull/run）體驗最佳，適合單用戶日常維運。
  - 社群最活躍、文件最齊全。
- **效能敏感副線**：**MLX**（針對 Apple Silicon 極致效能）
  - 若日後需要 24/7 常駐且壓榨 M2/M3/M4 Pro/Max 效能，可改以 `mlx-lm` + `mlx-omni-server` 作為 nano/fast 常駐服務。
  - 對相同模型、相同量化位元，MLX 在 M 系列可比 llama.cpp 快 15-30%。
- **桌面實驗**：**LM Studio**（非伺服端，但方便本地實驗與基準測試）

---

## 4. 本地硬體（macOS Apple Silicon）可行性

### 4.1 參考記憶體需求（Q4 量化，context 8K）

| 模型大小 | 模型載入 | Context (8K) | 總記憶體建議 | 最小可行機型 |
| --- | --- | --- | --- | --- |
| 7B | ~4.5 GB | ~1.5 GB | **≥ 8 GB** 可用 RAM | M1/M2 8GB |
| 8B | ~5 GB | ~1.5 GB | ≥ 10 GB | M1/M2 16GB |
| 14B | ~9 GB | ~2 GB | **≥ 16 GB** 可用 RAM | M2 Pro 16GB / M2 Max 32GB |
| 32B | ~19 GB | ~3 GB | ≥ 32 GB | M2 Max 32GB / M3 Max 48GB |
| 70B（Q4） | ~40 GB | ~4 GB | ≥ 64 GB | M3 Max 64GB / M2 Ultra |

### 4.2 預期延遲（Apple M2 Pro 32GB，Ollama）

| 模型 | 量化 | Tokens/s（生成） | 首 Token 延遲 | 適合層 |
| --- | --- | --- | --- | --- |
| Qwen2.5-7B | Q4_K_M | 35–50 t/s | ~200 ms | nano / fast |
| Qwen2.5-14B | Q4_K_M | 18–25 t/s | ~400 ms | fast / smart |
| DeepSeek-R1-Distill-14B | Q4_K_M | 18–25 t/s | ~400 ms | smart |
| Gemma 3-12B | Q4_0 | 22–30 t/s | ~350 ms | fast / smart |

> 參考值：假設 macOS 閒置、無其他 GPU 工作負載。實際需用 `ollama run --verbose` 或 `mlx_lm.benchmark` 實測。

### 4.3 可行性結論

- **單用戶本地部署** 對 14B 級模型（約 9-10GB 量化模型 + 2GB context）在 **32GB 統一記憶體** 的 M 系列上完全可行。
- **24/7 常駐** 若用 7B 模型（約 5GB）則機器仍可同時執行開發、瀏覽器等日常作業。
- **advanced 深思層**（需對標 Claude Sonnet / Gemini Pro）要求達 70B 量化以上，對 32GB 機型不實際，**不建議完全本地化**。

---

## 5. 建議的本地備援策略

### 5.1 策略分層（漸進式導入）

#### 🎯 情境 A：離線模式 / API Key 失效兜底

- **觸發條件**：雲端 API 連線失敗、所有 Key invalid、或用戶主動切換。
- **目標**：確保系統 **不完全中斷**，而非追求效能對等。
- **使用模型**：
  - `nano` / `fast` → Qwen2.5-7B-Instruct（Ollama）
  - `smart` → Qwen2.5-14B-Instruct 或 DeepSeek-R1-Distill-Qwen-14B
  - `advanced` → 不備援，直接報錯或降級為 smart 並加註警語
- **實作位置參考**：在 [`LoggingLLMGateway.chat`](../../src/infrastructure/llm/llm_gateway.py:519) 現有的 rate-limit fallback 之後，**再加第三級 local fallback**。

#### 🎯 情境 B：成本敏感任務（nano 常駐本地化）

- **觸發條件**：常態任務，如意圖分類、情緒分析、yes/no 決策、摘要。
- **預期節省**：當前 `nano` 層 `gpt-4.1-nano` 約 $0.10–$0.40/MTok。若每日 nano 調用 1000 次 × 1500 tokens ≈ **省下 $0.10–$0.20 / 日 ≈ $3–$6 / 月**。
- **使用模型**：Qwen2.5-7B-Instruct（4-bit），常駐於 Ollama。
- **觸發邏輯**：新增 `PREFER_LOCAL_NANO` 設定，True 時 nano 層優先使用本地。

#### 🎯 情境 C：隱私/合規敏感內容

- **觸發條件**：內容包含 PII（SSN、帳戶號、持倉細節）未完全脫敏前的預處理。
- **使用模型**：本地 Qwen2.5-14B。
- **實作位置參考**：PII redaction（[`_redact_pii`](../../src/infrastructure/llm/llm_gateway.py:508)）前的「先由本地模型判斷是否需要外送雲端」守門層。

#### 🎯 情境 D：預算熔斷後的升級替代

- **觸發條件**：達 `BUDGET_HARD_LIMIT`（$20/週）後，目前會全部降為 `fast`。
- **改進**：**在降至 fast 之前，smart 先嘗試本地 DeepSeek-R1-Distill-14B**，避免投資分析品質直接掉兩級。
- **實作位置參考**：[`BudgetAwareModelRouter._resolve_tier`](../../src/infrastructure/llm/budget_aware_model_router.py:80)。

### 5.2 備援優先級矩陣

| 原始 Tier | 雲端首選 | 雲端 Rate Limit | 預算熔斷 | **建議本地備援** | 最後降級 |
| --- | --- | --- | --- | --- | --- |
| `nano` | `gpt-4.1-nano` | — | — | **Qwen2.5-7B**（可常駐首選） | MockGateway |
| `fast` | `gemini-2.5-flash` | retry | （維持） | **Qwen2.5-7B** → 失敗則本地 14B | MockGateway |
| `smart` | `gemini-2.5-pro` | → fast | → fast | **Qwen2.5-14B** 或 **DeepSeek-R1-Distill-14B** | → fast 雲端 |
| `advanced` | `claude-sonnet-4.5` | → fast | → fast | （不備援；直接降 smart 本地） | → smart 雲端/本地 |

### 5.3 最小可行導入（MVP）步驟建議（下一階段執行，非本報告範圍）

1. 本機安裝 Ollama + pull `qwen2.5:7b-instruct-q4_K_M`、`qwen2.5:14b-instruct-q4_K_M`。
2. 新增 `OllamaGateway`（繼承/重用 `OpenAIGateway` 模式，`base_url=http://localhost:11434/v1`）註冊至 Factory。
3. 在 `AI_PROVIDER` 下拉新增 `Ollama (Local)`；`settings` 新增 `LOCAL_MODEL_*` keys 與 `PREFER_LOCAL_FOR_NANO` 開關。
4. 在 `LoggingLLMGateway` 擴充 fallback chain：**cloud → cloud rate-limit fallback → local fallback → MockGateway**。
5. 擴充 `GET /settings/models`：當 `AI_PROVIDER=Ollama` 時，改呼叫 `http://localhost:11434/api/tags` 列出本機已下載模型。
6. 新增 `GET /settings/local-health` 端點檢查 Ollama server 存活。

---

## 6. 風險與限制

| 類別 | 風險 | 影響 | 緩解策略 |
| --- | --- | --- | --- |
| **效能品質** | 本地 14B 在複雜投資推理仍低於雲端旗艦 | smart 層分析品質下降 | 僅作備援使用；關鍵決策仍由雲端主導；加註「本地模型生成」提示 |
| **函數呼叫穩定性** | 開源模型的 tool-calling JSON Schema 遵循度不如 GPT-4 / Claude | 結構化輸出解析失敗率升高 | 使用 Qwen 系列（tool-call 最成熟）；在 Gateway 加重試 + JSON 修復層 |
| **硬體共用** | 本地模型常駐吃 RAM/GPU，影響日常 macOS 作業 | M1/M2 16GB 機型卡頓 | 預設不常駐，on-demand 啟動；提供 `LOCAL_MODEL_ALWAYS_ON` 開關 |
| **冷啟動延遲** | 首次載入模型需 5-15 秒 | 使用者體感延遲 | Ollama keep-alive 機制（`OLLAMA_KEEP_ALIVE=30m`） |
| **Context 視窗** | 7B/14B 量化在長 context（>32K）下品質衰減明顯 | 長篇報告分析失真 | 限制本地模型處理輸入長度；超過則強制回雲端 |
| **量化損失** | Q4 相比 FP16 有 ~2-4% 基準下降 | 推理品質微降 | smart 層使用 Q5_K_M 或 Q8_0；nano 層可接受 Q4 |
| **安全更新** | 開源模型的 Prompt Injection 防護弱於商用模型 | 惡意輸入風險 | 保持現有 PII redaction；本地模型輸入輸出加 content filter |
| **授權合規** | Llama 3、Gemma 有商用限制；Qwen2.5-72B 需授權 | 未來若轉 SaaS 可能違規 | 目前本地單用戶合規；商用前需重新審視（優先選 Apache-2.0 / MIT） |
| **版本維護** | 開源模型每 2-3 個月迭代一次，追版成本高 | 需要運維投入 | 使用 Ollama 的 tag 鎖定版本；每季度評估升級 |
| **資料漂移** | 開源模型訓練截止日通常早於雲端 | 金融時事不熟悉 | 本地模型僅處理工具/結構化任務；新聞解讀回雲端 |
| **macOS 獨占** | MLX 優化僅限 Apple；若未來遷移至 Linux 伺服器需改用 vLLM | 切換成本 | 抽象成 Gateway 層；Ollama 本身跨平台相容 |

---

## 7. 結論與建議

1. **現有架構擴充成本極低**：`LLMGatewayFactory.register` 與 `BASE_URL` 覆寫機制已為本地備援預留空間，**UI 層也已支援自填模型字串**。
2. **首選方案**：以 **Ollama + Qwen2.5-7B/14B + DeepSeek-R1-Distill-14B** 作為本地備援標配，Apache-2.0 授權對本地用戶無任何約束。
3. **定位清楚**：本地模型**不是取代**雲端 LLM，而是作為 **第三層 fallback**（雲端主 → 雲端 rate-limit 降級 → 本地備援 → Mock）與 **nano 層成本替代**。
4. **advanced 深思層不建議本地化**：70B 以上模型對 32GB Apple Silicon 不友善，且品質差距過大。
5. **實作順序建議（不屬本報告範圍，僅供後續規劃）**：
   - Phase 2：Ollama 安裝 + `OllamaGateway` 實作 + 手動切換驗證。
   - Phase 3：整合至 `LoggingLLMGateway` fallback chain 與 `BudgetAwareModelRouter`。
   - Phase 4：前端 Provider 下拉擴充 + 本地模型列表 API + 健康檢查。
   - Phase 5：觀察實際使用、調整路由策略、考慮 nano 常駐本地化。

---

## 附錄 A — 現有系統關鍵檔案索引

| 檔案 | 角色 |
| --- | --- |
| [`src/infrastructure/llm/llm_gateway.py`](../../src/infrastructure/llm/llm_gateway.py) | 所有 LLM Gateway 實作與 Factory |
| [`src/infrastructure/llm/tier_config.py`](../../src/infrastructure/llm/tier_config.py) | Tier 規格與模型解析 |
| [`src/infrastructure/llm/budget_aware_model_router.py`](../../src/infrastructure/llm/budget_aware_model_router.py) | 預算感知降級 |
| [`src/infrastructure/llm/council_tier_router.py`](../../src/infrastructure/llm/council_tier_router.py) | 情境感知 Tier 路由 |
| [`src/infrastructure/llm_router.py`](../../src/infrastructure/llm_router.py) | **[已棄用]** 向後相容別名 |
| [`src/infrastructure/agent_llm_provider.py`](../../src/infrastructure/agent_llm_provider.py) | Agent → LLM Service 適配 |
| [`src/api/v1/endpoints/settings.py`](../../src/api/v1/endpoints/settings.py) | Settings API |
| [`frontend/src/app/settings/page.tsx`](../../frontend/src/app/settings/page.tsx) | 前端 AI 設定介面 |
| [`scripts/check_llm_usage.py`](../../scripts/check_llm_usage.py) | LLM 使用量檢查工具 |

## 附錄 B — 參考資料

- Artificial Analysis：<https://artificialanalysis.ai/>（模型成本/智慧對照）
- Ollama：<https://ollama.com>
- MLX：<https://github.com/ml-explore/mlx>
- Qwen2.5：<https://github.com/QwenLM/Qwen2.5>
- DeepSeek-R1：<https://github.com/deepseek-ai/DeepSeek-R1>
- Gemma：<https://ai.google.dev/gemma>

---

*本報告為 Phase 1 調研產物。進入實作階段前應由架構師/開發者審閱本文件第 5、6 節之策略與風險，並建立正式的 Phase 2 實施計畫。*
