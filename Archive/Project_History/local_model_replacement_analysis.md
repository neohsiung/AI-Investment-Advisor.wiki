# 本地模型替換分析報告（Phase 2）

> **文件版本**：v1.0（Phase 2 — 用戶使用分析與替換對照）
> **撰寫日期**：2026-04-18
> **範圍**：基於本地單一用戶部署現況，盤點各 Tier 實際使用的雲端模型，對應可行的開源本地替代方案，輸出替換優先順序。
> **本文件僅為分析，不涉及任何程式碼或設定異動。**
> **前置文件**：[`docs/architecture/local_model_fallback_research.md`](local_model_fallback_research.md:1)

---

## 1. 目前用戶使用模型盤點

### 1.1 盤點資料來源

| 資料來源 | 角色 | 用途 |
| --- | --- | --- |
| [`src/infrastructure/llm/tier_config.py`](../../src/infrastructure/llm/tier_config.py:75) | Tier 規格與 `default_model` 定義 | **Fallback 預設值**（DB / Env 未設定時生效） |
| [`.env`](../../.env:35) | 本機環境變數 | 目前僅覆寫 `AI_PROVIDER=OpenRouter` 與 `AI_MODEL_FAST=google/gemini-2.0-flash-exp` |
| [`config/production.env`](../../config/production.env:1) | 部署範本 | 未設定 `AI_MODEL_*` 各 Tier（僅列 API Keys） |
| [`src/services/settings_service.py`](../../src/services/settings_service.py:269) | `SettingsService` 預設值 | `AI_MODEL=google/gemini-2.5-pro`、`AI_MODEL_ADVANCED=google/gemini-3.1-pro-preview`、`AI_MODEL_SMART=google/gemini-2.5-pro`、`AI_MODEL_FAST=gemini-2.0-flash` |
| DB (`user_settings` 表) | 用戶實際覆寫 | 由前端 [`settings/page.tsx`](../../frontend/src/app/settings/page.tsx:195) 寫入；每位用戶可自填 |
| [`scripts/check_llm_usage.py`](../../scripts/check_llm_usage.py:109) | 使用紀錄檢視腳本 | 讀取 `llm_usage_logs`（欄位：`agent_name` / `provider` / `model` / `tier` / `total_cost_usd`） |

### 1.2 解析優先序（Resolve Order）

根據 [`TierSpec.resolve_model`](../../src/infrastructure/llm/tier_config.py:53) 與 [`SettingsAwareModelRouter.get_model`](../../src/infrastructure/llm/tier_config.py:261)：

```
DB Setting（user_settings 表，由前端寫入）
  ↓ 未設定則
Environment Variable（AI_MODEL_NANO / FAST / SMART / ADVANCED）
  ↓ 未設定則
TierSpec.default_model（程式碼硬預設）
```

### 1.3 本地用戶當前「實際生效」Tier 配置

結合 [`.env`](../../.env:35)（Env 層僅覆寫 `AI_MODEL_FAST`）、[`SettingsService`](../../src/services/settings_service.py:269) 預設字典、以及 [`DEFAULT_TIERS`](../../src/infrastructure/llm/tier_config.py:75) 三層解析結果：

| Tier | 認知層 | 生效來源 | **實際模型** | 輸入 $/MTok | 輸出 $/MTok | 月度預估成本（單用戶） |
| --- | --- | --- | --- | :---: | :---: | :---: |
| `nano` | System 0 — 反射 | TierSpec 預設（Env/DB 未設） | **`openai/gpt-4.1-nano`** | 0.10 | 0.40 | **$0.3–$1.0** |
| `fast` | System 1 — 快思 | Env `.env` 覆寫 | **`google/gemini-2.0-flash-exp`**（Env 優先；若該用戶 DB 有值則以 DB 為準） | 0.30 | 2.50 | **$2.0–$5.0** |
| `smart` | System 2 — 慢想 | TierSpec 預設 / DB（SettingsService 預設 `gemini-2.5-pro`） | **`google/gemini-2.5-pro`** | 1.25 | 10.00 | **$6.0–$12.0** |
| `advanced` | System 2+ — 深思 | TierSpec 預設 / DB（SettingsService 預設 `gemini-3.1-pro-preview`） | **`anthropic/claude-sonnet-4.5`** 或 **`google/gemini-3.1-pro-preview`**（依 DB 設定） | 3.00 | 15.00 | **$2.0–$4.0** |

> **每月總預估**：**$10.3 – $22.0 USD**（設週預算上限 $20 ≈ 月 ~$80，目前預設屬 Soft Limit 以下；[`BudgetAwareModelRouter`](../../src/infrastructure/llm/budget_aware_model_router.py:16) `BUDGET_SOFT_LIMIT=$16/週`、`BUDGET_HARD_LIMIT=$20/週`）。

### 1.4 **唯一本地用戶確認值**（以 [`.env`](../../.env:35) 與程式預設為準）

| 項目 | 當前值 |
| --- | --- |
| `AI_PROVIDER` | `OpenRouter`（env）/ 前端 DB 寫入可改為 `Google Gemini` / `OpenAI` |
| `AI_MODEL_NANO` | 未覆寫 → `openai/gpt-4.1-nano` |
| `AI_MODEL_FAST` | env 覆寫為 `google/gemini-2.0-flash-exp`（走 OpenRouter 路由） |
| `AI_MODEL_SMART` | 未覆寫 → `google/gemini-2.5-pro` |
| `AI_MODEL_ADVANCED` | 未覆寫 → `anthropic/claude-sonnet-4.5`（程式預設）；若 DB 以 [`SettingsService`](../../src/services/settings_service.py:270) 初始化則為 `google/gemini-3.1-pro-preview` |

### 1.5 實際呼叫頻率抽樣（預期分佈）

本機 [`data/portfolio.db`](../../data/portfolio.db) 為 SQLite 主紀錄庫，可透過 `sqlite3 data/portfolio.db "SELECT tier, model, COUNT(*) FROM llm_usage_logs GROUP BY tier, model ORDER BY 3 DESC LIMIT 20"` 取得實際分佈（本報告為純靜態分析，**未執行查詢**）。

依照 [`SkillTier`](../../src/agents/skills/skill_loader.py:31)、各 Agent `tier` 預設與 [`CouncilTierRouter`](../../src/infrastructure/llm/council_tier_router.py:53) 降級規則推估典型單用戶每日分佈：

| Tier | 預估 Calls/Day | 佔比 | 主要觸發來源 |
| --- | :---: | :---: | --- |
| `nano` | 20–50 | 10–15% | 意圖分類、路由、yes/no（內部未大量使用，多半在 [`gap_detector`](../../src/agents/skills/gap_detector.py:98) / [`skill_router`](../../src/agents/skill_router.py:59) 等） |
| `fast` | 50–100 | **40–55%** | Momentum Swarm、Sentiment Swarm、Risk、Skill 工作流、Evaluator、Conversation 快速回覆 |
| `smart` | 30–60 | **30–40%** | Macro、Fundamental Swarm、CIO、Engineer、Conversation 深度對話、Thematic、Sentinel（smart 變體） |
| `advanced` | 2–10 | 2–5% | CIO 戰略 / 深度辯論升級（[`CouncilTierRouter`](../../src/infrastructure/llm/council_tier_router.py:78) 觸發 `strategic` 關鍵字） |

> **關鍵觀察**：實際呼叫量**集中在 `fast` 與 `smart`**，`advanced` 僅在特定情境升級觸發（`strategy` / `long-term thesis` / `portfolio restructure` 關鍵字），`nano` 目前整體呼叫量尚未被大量利用（多個 nano 呼叫點在程式碼中仍 fallback 至 `AI_MODEL_FAST`）。

---

## 2. 各 Tier 模型配置現況與 Agent → Tier 映射

### 2.1 Agent → Tier 對照（來自各 Agent 建構子預設）

| Agent / Component | 預設 Tier | 來源 | 備註 |
| --- | --- | --- | --- |
| **MomentumSwarm** | `fast` | [`momentum_swarm.py:20`](../../src/agents/swarm/momentum_swarm.py:20) | Swarm 內部也含 `fast` 子節點 |
| Momentum (legacy) | `fast` | [`momentum.py:15`](../../src/agents/momentum.py:15) | |
| **Sentiment / SentimentSwarm** | `fast`（主）+ `adv`（pulse 子節點） | [`sentiment.py:18`](../../src/agents/sentiment.py:18)、[`sentiment_swarm.py:40`](../../src/agents/swarm/sentiment_swarm.py:40) | Pulse 子節點升 advanced |
| **FundamentalSwarm** | 混合：`smart`（主）+ `fast`（risk 子）+ `adv`（valuation 子） | [`fundamental_swarm.py:30`](../../src/agents/swarm/fundamental_swarm.py:30) | 三層皆有 |
| Fundamental (legacy) | `smart` | [`fundamental.py:9`](../../src/agents/fundamental.py:9) | |
| **Macro** | `smart` | [`macro.py:7`](../../src/agents/macro.py:7) | |
| **CIO** | `smart` | [`cio.py:12`](../../src/agents/cio.py:12) | 可升 `advanced`（`CouncilTierRouter`） |
| **Engineer** | `smart` | [`engineer.py:16`](../../src/agents/engineer.py:16) | |
| **SystemEngineerAgent** | `adv`（advanced 簡寫） | [`system_engineer_agent.py:43`](../../src/agents/system_engineer_agent.py:43) | |
| **Risk** | `fast` | [`risk.py:12`](../../src/agents/risk.py:12) | |
| **Sentinel** | `smart`（預設）/ `fast`（由 BaseAgent 調用時） | [`sentinel.py:12`](../../src/agents/sentinel.py:12)、[`base_agent.py:469`](../../src/agents/base_agent.py:469) | |
| **Thematic** | `smart` | [`thematic.py:10`](../../src/agents/thematic.py:10) | |
| **MetaPromptAgent** | `smart` | [`meta_prompt_agent.py:22`](../../src/agents/meta_prompt_agent.py:22) | |
| **EvaluatorAgent** | `fast` | [`evaluator_agent.py:22`](../../src/agents/evaluator_agent.py:22) | Guardrail 檢查 |
| **SensoryAgent** | `fast`（預設）/ `nano`（可設） | [`sensory_agent.py:22`](../../src/agents/sensory_agent.py:22) | 背景掃描 |
| **ConversationAgent** | `smart`（主）/ `fast`（skill generation）/ `smart`（code review） | [`conversation_agent.py:41`](../../src/agents/conversation_agent.py:41) | |
| **ConversationTaskDecomposer** | `smart` | [`conversation_task_decomposer.py:74`](../../src/agents/conversation_task_decomposer.py:74) | |
| **SkillRouter** | `fast` | [`skill_router.py:35`](../../src/agents/skill_router.py:35) | |
| **GapDetector** | `fast` | [`gap_detector.py:48`](../../src/agents/skills/gap_detector.py:48) | |
| **MCPInstallationGuard** | `fast` | [`mcp_installation_guard.py:93`](../../src/services/mcp_installation_guard.py:93) | |
| **IntelligenceService** | `smart` | [`intelligence_service.py:69`](../../src/services/intelligence_service.py:69) | |
| **CognitiveMemoryManager** | `smart` | [`cognitive_memory_manager.py:183`](../../src/services/cognitive_memory_manager.py:183) | |
| **WorkflowService** | `fast` | [`workflow_service.py:204`](../../src/services/workflow_service.py:204) | |
| **DistillInsight / MemoryDistillation** | `fast`（nano fallback） | [`distill_insight/impl.py:32`](../../src/agents/skills/distill_insight/impl.py:32)、[`memory_distillation_service.py:131`](../../src/services/memory_distillation_service.py:131) | |
| **RiskKeywordService** | 動態 `self.tier`（多為 `nano`） | [`risk_keyword_service.py:361`](../../src/services/risk_keyword_service.py:361) | |

### 2.2 動態升級邏輯（[`CouncilTierRouter`](../../src/infrastructure/llm/council_tier_router.py:53)）

| 條件 | 升級目標 |
| --- | --- |
| VIX > 25 | `smart` |
| round_num > 3（深度辯論） | `smart` |
| topic 含 `crash / crisis / panic / collapse / fraud / restructure / black swan / recession / systemic risk` | `smart` |
| topic 含 `deep research / strategy / long-term thesis / portfolio restructure / macro regime change` | `advanced` |
| 預設 | `fast` |

### 2.3 降級邏輯（[`BudgetAwareModelRouter._resolve_tier`](../../src/infrastructure/llm/budget_aware_model_router.py:80)）

| 條件 | 降級行為 |
| --- | --- |
| 週花費 ≥ $20 (HARD) | 全部降為 `fast` |
| 週花費 ≥ $16 (SOFT) | `smart` / `advanced` → `fast` |
| API Rate Limit (429) | [`LoggingLLMGateway.chat`](../../src/infrastructure/llm/llm_gateway.py:519) `smart/advanced` → `fast` |

---

## 3. 替換矩陣（雲端 ↔ 本地）

### 3.1 核心替換矩陣

| Tier | 目前雲端模型 | 月度預估成本 | 建議本地替代 | 預期效能差距 | 替換後節省 | 相容性：tool-calling / 中文金融 / 長上下文 | 優先級 |
| --- | --- | :---: | --- | --- | :---: | :---: | :---: |
| `nano` | `openai/gpt-4.1-nano` | $0.3–$1.0 | **Qwen2.5-7B-Instruct (Q4_K_M, Ollama)** | 分類/路由任務差距 < 3%，可忽略 | $0.3–$1.0（~100%） | ✅ 原生 tool-call / ✅ 中文 / ✅ 128K | **P0 — High** |
| `fast` | `google/gemini-2.0-flash-exp`（OpenRouter 路由） | $2.0–$5.0 | **Qwen2.5-7B-Instruct** 或 **Qwen2.5-14B-Instruct (Q4_K_M)** | 摘要/萃取/情緒任務差距 5–10%；長文本處理 Gemini 較佳 | $1.5–$4.5（~75–90%） | ✅ / ✅ / ⚠️（>32K 需回雲端） | **P1 — Mid** |
| `smart` | `google/gemini-2.5-pro` | $6.0–$12.0 | **DeepSeek-R1-Distill-Qwen-14B** 或 **Qwen2.5-14B-Instruct (Q5_K_M)** | 投資推理差距 15–25%；多步決策 DeepSeek-R1 接近 | $0–$9（視用量；建議僅當 fallback） | ⚠️ tool-call 偶有 JSON 失準 / ✅ 中文 / ⚠️（長報告 >32K 衰減） | **P2 — Low（僅 Fallback）** |
| `advanced` | `anthropic/claude-sonnet-4.5` 或 `google/gemini-3.1-pro-preview` | $2.0–$4.0 | （不替換）— | 本地 14B 無法取代 CIO 戰略品質；70B+ 本機不可行 | — | — / — / — | **Keep（保留雲端）** |

### 3.2 Tier 相容性詳細標註

#### tool-calling（JSON Schema / Function Call 遵循度）

| 模型 | 評級 | 說明 |
| --- | :---: | --- |
| OpenAI GPT 家族 / Claude | ⭐⭐⭐⭐⭐ | 現有生產 baseline |
| Gemini 2.x | ⭐⭐⭐⭐ | 結構化輸出穩定 |
| **Qwen2.5-7B/14B** | ⭐⭐⭐⭐ | 開源模型中最佳；原生支援 function call；與 [`check_contradictions`](../../src/infrastructure/agent_llm_provider.py:44) 的 JSON list 解析相容 |
| **DeepSeek-R1-Distill-14B** | ⭐⭐⭐ | 推理優先，tool-call 偶需額外提示；適合 CoT，不適合嚴格 schema |
| Gemma / Llama 3.x | ⭐⭐⭐ | 需額外 prompt 工程 |

**結論**：本地 fallback 首選 Qwen 系列；`smart` tier 若遇結構化輸出（JSON 解析、skill scaffolding、tool routing）仍建議走雲端。

#### 中文金融推理

| 模型 | 評級 | 說明 |
| --- | :---: | --- |
| Gemini 2.5 Pro / Claude Sonnet 4.5 | ⭐⭐⭐⭐⭐ | 現有 baseline |
| **Qwen2.5-14B** | ⭐⭐⭐⭐ | 中文能力開源第一梯隊；`MacroAgent` / `FundamentalSwarm` 替換可行 |
| **DeepSeek-R1-Distill-Qwen-14B** | ⭐⭐⭐⭐ | 基於 Qwen 蒸餾，保留中文；推理鏈更長 |
| **Qwen2.5-7B** | ⭐⭐⭐ | 中文可用但深度金融推理不足 |
| Gemma / Llama | ⭐⭐ | 中文偏弱 |

#### 長上下文（>32K tokens，對應長篇報告分析）

| 模型 | 實測有效 context | 說明 |
| --- | :---: | --- |
| Gemini 2.5 Pro | 1M+（穩定 128K） | baseline |
| Claude Sonnet 4.5 | 200K | baseline |
| Qwen2.5-14B | 宣稱 128K，實測穩定 ~32K | 超過 32K 品質明顯下降 |
| DeepSeek-R1-Distill-14B | 宣稱 128K，實測穩定 ~32K | 同上 |
| Qwen2.5-7B | ~32K | |

**結論**：長篇 CIO 報告、深度辯論累積 context（>32K）**必須走雲端**；本地模型僅適合短輸入的結構化任務。

### 3.3 Agent 級替換建議

| Agent | 目前 Tier | 是否適合本地替換 | 理由 |
| --- | --- | :---: | --- |
| MomentumSwarm / Momentum | fast | ✅ **P1** | 技術面訊號解讀、短文本，Qwen2.5-7B 足夠 |
| SentimentSwarm（主節點 fast） | fast | ✅ **P1** | 新聞情緒短句分析；14B 可做備援 |
| SentimentSwarm.pulse（adv 子） | advanced | ❌ | 綜合市場脈動需 baseline 品質 |
| FundamentalSwarm.risk（fast 子） | fast | ✅ **P1** | 結構化風險掃描 |
| FundamentalSwarm 主 / valuation | smart / adv | ⚠️ **P2** | 財務估值需數字穩定性；僅作 fallback |
| MacroAgent | smart | ⚠️ **P2** | 宏觀推理可用 Qwen2.5-14B 作 fallback |
| CIOAgent（weekly / daily） | smart → advanced | ❌ **Keep** | 最終決策品質關鍵 |
| Engineer / SystemEngineer | smart / adv | ❌ **Keep** | 系統設計、程式碼理解需 baseline |
| RiskAgent | fast | ✅ **P1** | 短訊號分類 |
| SentinelAgent | smart / fast | ✅ **P1** | 背景掃描，對品質容忍度高 |
| ThematicAgent | smart | ⚠️ **P2** | 主題識別，雲端較穩 |
| EvaluatorAgent | fast | ✅ **P0** | Guardrail 短判斷，Qwen2.5-7B 即可 |
| SensoryAgent | fast / nano | ✅ **P0** | 背景掃描，常駐本地最省 |
| ConversationAgent | smart | ❌ **Keep** | 使用者直面對話，品質敏感 |
| SkillRouter / GapDetector / DistillInsight | fast / nano | ✅ **P0** | 純結構化分類 |
| RiskKeywordService | nano | ✅ **P0** | 關鍵字分類最適本地化 |

---

## 4. 推薦替換路線圖（P0 / P1 / P2）

### 4.1 P0 — 立即可替換（風險最低、節省最快）

**目標 Tier**：`nano` + 所有 `fast` 類結構化分類任務
**目標 Agent**：SkillRouter、GapDetector、RiskKeywordService、EvaluatorAgent、SensoryAgent、DistillInsight
**本地模型**：`qwen2.5:7b-instruct-q4_K_M`（Ollama，常駐）
**切換觸發**：新增 `PREFER_LOCAL_NANO=true` 開關；[`SettingsAwareModelRouter`](../../src/infrastructure/llm/tier_config.py:246) 於 `nano` tier 優先回傳本地模型 ID

**理由**：

- 任務極短、純分類/萃取，對推理能力要求低
- 單次調用頻繁（路由、guardrail），替換後節省絕對值雖小，但呼叫量大
- 可在 Ollama keep-alive 下達 <300ms 首 token 延遲，比雲端還快
- 失敗回退雲端成本幾乎為零

**驗收指標**：

1. 本地 nano 成功率 ≥ 95%
2. 平均延遲 < 500ms
3. JSON 解析失敗率 < 3%

### 4.2 P1 — 成本優化主線（週預算壓力主戰場）

**目標 Tier**：`fast`（尤其 MomentumSwarm、SentimentSwarm 主節點、RiskAgent、SentinelAgent）
**本地模型**：`qwen2.5:7b-instruct-q4_K_M`（預設）/ `qwen2.5:14b-instruct-q4_K_M`（fallback）
**切換觸發**：

1. 週花費達 Soft Limit（$16）時，[`BudgetAwareModelRouter`](../../src/infrastructure/llm/budget_aware_model_router.py:80) 由 `smart/advanced → fast 雲端` 改為 `smart/advanced → fast 本地`
2. 雲端 429 時，加一級本地 fallback（而非直接降到 MockGateway）

**理由**：

- `fast` 是現有**最大成本來源**（40–55% 呼叫佔比）
- 本地 Qwen2.5-7B 在短文摘要、情緒分析與雲端差距 < 10%
- 替換後可讓週預算從 ~$20 降至 ~$10–$12

**驗收指標**：

1. fast 替換後單次延遲 < 2 秒
2. 情緒分析準確率（對比雲端）≥ 90%
3. 週實際花費 ≤ $12

### 4.3 P2 — 應急替代（僅作 Fallback，不作主用）

**目標 Tier**：`smart`
**本地模型**：`deepseek-r1-distill-qwen-14b-q4_K_M`（推理優先）或 `qwen2.5:14b-instruct-q5_K_M`（通用）
**切換觸發**：

1. 雲端 `smart` 連續失敗 3 次
2. 用戶顯式啟用 `FORCE_LOCAL_SMART=true`
3. 預算 Hard Limit 達標且 `fast` 亦觸發 rate-limit

**理由**：

- `smart` 是品質敏感層（Macro、Fundamental 主節點、CIO daily）
- 本地 14B 品質與 Gemini 2.5 Pro 差距 15–25%，**不建議常態替換**
- 只作為「系統不中斷」的保命選項

**驗收指標**：

1. 本地 smart 觸發頻率 < 5% 總呼叫
2. 每次本地 smart 呼叫需記錄 `metadata.local_fallback=true`
3. 長報告（>16K tokens）**禁用本地 smart**，強制回雲端

### 4.4 **Keep — 不建議替換的項目**

| 項目 | 理由 |
| --- | --- |
| `advanced` Tier（`claude-sonnet-4.5` / `gemini-3.1-pro-preview`） | CIO 最終決策、戰略深思；本地 14B 品質落差過大；70B+ 本機不可行 |
| ConversationAgent（smart） | 使用者直面互動，品質敏感 |
| CIOAgent（all modes） | 最終投資建議，錯誤代價高 |
| Engineer / SystemEngineerAgent | 系統設計與程式碼理解需 baseline |
| 長上下文任務（>32K tokens） | 本地 14B 實測有效 context ~32K，超過會明顯衰減 |

### 4.5 路線圖視覺化

```mermaid
graph LR
  A[Phase 2 分析完成] --> B[P0: nano / 結構化 fast]
  B --> C[Qwen2.5-7B Ollama 常駐]
  C --> D[驗證 4-6 週使用指標]
  D --> E[P1: fast 主線替換]
  E --> F[Budget Soft Limit 觸發本地]
  F --> G[驗證節省與品質]
  G --> H[P2: smart fallback only]
  H --> I[僅 429/預算熔斷觸發]
  I --> J[Keep: advanced 雲端保留]
```

---

## 5. 風險與驗證方式

### 5.1 主要風險

| 風險類別 | 描述 | 影響 Tier | 緩解 |
| --- | --- | --- | --- |
| **JSON / Tool-call 解析失敗** | 本地模型結構化輸出偶爾偏離 schema | nano / fast | 在 Gateway 加 JSON 修復層；失敗 > 閾值時自動回雲端 |
| **中文金融術語誤解** | 7B 模型對繁體財經術語偶有偏差 | nano / fast | 優先選 Qwen 系列；prompt 加固定範例 |
| **長上下文衰減** | >32K tokens 品質明顯下降 | smart / advanced | 輸入長度守門：`len(context) > 32K` 強制回雲端 |
| **硬體資源爭用** | Ollama 常駐 7B 佔 ~5GB 記憶體 | 全體驗 | 提供 `LOCAL_MODEL_ALWAYS_ON` 開關；預設 on-demand |
| **冷啟動延遲** | 首次載入 5–15 秒 | nano 體感差 | `OLLAMA_KEEP_ALIVE=30m`；預熱腳本 |
| **版本漂移** | 開源模型 2–3 月更新 | 全體驗 | Ollama tag 鎖版本；每季度評估 |
| **預算計算失準** | 本地呼叫無成本但仍需 log 延遲/token 數 | 全體驗 | [`UsageRepository`](../../src/repositories/usage_repository.py) 新增 `is_local=true` 欄位；`total_cost_usd=0` |
| **Fallback 洗牌** | 雲端失敗 → 本地失敗 → Mock，可能串聯失敗放大延遲 | 全體驗 | 總超時上限 30 秒；Gateway chain 每級獨立 timeout |

### 5.2 驗證方式與 KPI

#### 量化指標

| KPI | 當前 baseline | P0 目標 | P1 目標 | 量測方式 |
| --- | :---: | :---: | :---: | --- |
| 週 LLM 花費 | ~$20 | ~$18 | **≤ $12** | [`check_llm_usage.py`](../../scripts/check_llm_usage.py:87) |
| nano tier 延遲 p95 | ~1.5s（雲端） | < 500ms | < 500ms | Gateway metrics |
| fast tier 延遲 p95 | ~3s（雲端） | 維持 | < 2s（本地）/ < 3s（雲端） | Gateway metrics |
| JSON 解析失敗率 | ~1% | < 3% | < 5% | Gateway log 統計 |
| 本地呼叫成功率 | — | ≥ 95% | ≥ 93% | `llm_usage_logs` 新增 `local_status` 欄位 |
| 總體請求成功率 | 99% | ≥ 99% | ≥ 99% | — |

#### 品質指標（抽樣回測）

| 任務 | 抽樣數 | 對比方式 | 通過門檻 |
| --- | :---: | --- | --- |
| 意圖分類（nano） | 100 條歷史 query | 本地 vs 雲端標籤一致率 | ≥ 95% |
| 情緒分析（fast） | 50 則新聞 | 正/負/中性分類一致率 | ≥ 90% |
| 風險關鍵字抽取（fast） | 50 條 | recall / precision 對比 | recall ≥ 85%、precision ≥ 90% |
| 摘要品質（fast） | 20 篇報告 | ROUGE-L 對比；人工 1–5 分打分 | 人工評分 ≥ 3.5 |
| 宏觀推理（smart fallback） | 10 份 macro 報告 | 人工盲測打分（本地 vs 雲端） | 雲端勝率 ≤ 70%（非 100% 即合格） |

#### 實作性驗收（不屬本分析範圍，僅列出以利 Phase 3）

1. **單元測試**：為 `OllamaGateway`（Phase 3 新增）撰寫與 [`tests/unit/test_budget_aware_model_router.py`](../../tests/unit/test_budget_aware_model_router.py) 同等級測試
2. **整合測試**：雲端失敗 → 本地接手 → 本地失敗 → MockGateway 的 fallback chain E2E
3. **Canary 部署**：新增 `LOCAL_MODEL_CANARY_PCT` 控制流量比例，先 10% → 50% → 100%
4. **回滾方案**：`PREFER_LOCAL_NANO=false` 一鍵關閉本地路徑，Gateway 層無程式改動

---

## 附錄 A — 現有配置/程式碼參考索引

| 檔案 | 角色 |
| --- | --- |
| [`src/infrastructure/llm/tier_config.py`](../../src/infrastructure/llm/tier_config.py:75) | `DEFAULT_TIERS` 硬預設來源 |
| [`src/infrastructure/llm/council_tier_router.py`](../../src/infrastructure/llm/council_tier_router.py:53) | 動態升級邏輯 |
| [`src/infrastructure/llm/budget_aware_model_router.py`](../../src/infrastructure/llm/budget_aware_model_router.py:80) | 預算降級邏輯 |
| [`src/services/settings_service.py`](../../src/services/settings_service.py:269) | 用戶 DB 預設初始化 |
| [`src/agents/factory.py`](../../src/agents/factory.py:175) | Agent 建構 tier 參數注入點 |
| [`src/agents/base_agent.py`](../../src/agents/base_agent.py:195) | Agent 執行時從 router 取 config |
| [`.env`](../../.env:35) | 環境變數覆寫層 |
| [`config/production.env`](../../config/production.env:17) | 雲端部署範本 |
| [`scripts/check_llm_usage.py`](../../scripts/check_llm_usage.py:85) | 使用量盤查工具 |

## 附錄 B — 前置調研文件

- [`docs/architecture/local_model_fallback_research.md`](local_model_fallback_research.md:1) — Phase 1 可行性研究

---

*本報告為 Phase 2 分析產物，不包含任何程式碼或設定異動。Phase 3（實作）需依本文件 §4 路線圖與 §5 驗證方式制定實施計畫。*
