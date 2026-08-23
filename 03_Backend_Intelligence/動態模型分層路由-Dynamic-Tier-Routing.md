# 動態模型分層路由 (Dynamic Model Tier Routing)

### 版本紀錄 (Version History)
| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-08-12 | v8.0 | **更正**：v7.0 舉的型號已過時兩個世代（`gpt-4o-mini`、`claude-3.5-sonnet`、`gemini-1.5-pro`、`qwen2.5:0.5b`）；代理人數量由「10 個 Debate」更正為實際的 4 個評分代理人。**新增第 2.1 節：LiteLLM alias 間接層**——這是本專案最容易踩的陷阱。| Claude Opus 5 |
| 2026-07-19 | v7.0 | 新增動態模型分層路由說明文件 (Added Dynamic Model Tier Routing doc) | Antigravity |

---

## 🇹🇼 繁體中文

### 1. 系統概觀
為達到每週 $30 的硬性費用上限 (Hard Limit)，系統引入了動態模型分層路由機制（Dynamic Model Tier Routing）。此機制基於市場波動度（Market Volatility）、任務複雜度與用戶偏好設定，動態分流至不同的 LLM Model Tiers，確保算力花在刀口上。

### 2. 模型分層 (Model Tiers)

系統定義四種標準分層。**下表為 2026-08-12 實測後的實際配置**，成本排序為「免費優先、付費僅作安全網」；智商分數取自 [Artificial Analysis](https://artificialanalysis.ai/) Intelligence Index v4.1.1，延遲為本機實測。

| Tier | 首選（皆免費） | 智商 | 實測延遲 | 付費安全網 |
| :--- | :--- | :--- | :--- | :--- |
| **nano** | 本地 Ollama `qwen3:8b` | — | 8.4s | OR `gemma-4-26b:free`（亦免費） |
| **fast** | NIM `openai/gpt-oss-120b` | 24 | **1.25s** | OR `gemini-3.6-flash` |
| **smart** | NIM `z-ai/glm-5.2` | **53** | 24s | OR `claude-sonnet-5` |
| **advanced** | NIM `z-ai/glm-5.2` | 53 | 24s | OR `claude-opus-4.8` |

- **nano**：本地模型優先，零成本且不消耗 NIM 免費額度（上層 tier 需要）。
- **fast**：**呼叫量最大的 tier**——評分用的 Momentum、Sentiment、Risk 三個代理人都走這裡（4 個中的 3 個），是成本槓桿最大處。`gpt-oss-120b` 免費且比原本付費的 Gemini 更快（1.25s vs 3.4s），屬純粹改善。
- **smart**：Fundamental 代理人使用。GLM-5.2 智商 53（Claude Opus 5 為 63）且免費，代價是每次 24 秒——這是刻意的取捨。
- **advanced**：最高階推理，仍為免費優先，但付費前沿模型只差一跳。

> ⚠️ **v7.0 的錯誤**：原文舉例為 `gpt-4o-mini` / `claude-3.5-sonnet` / `gemini-1.5-pro` / `o1`，皆為兩個世代前的型號。
>
> 🔁 **2026-08-23 再更正**：v8.0 在此把「10 個 Debate 代理人」改寫成「實際上是 4 個代理人」，這個更正**改過頭了**。
> 兩個數字指的是不同子系統，都存在於程式碼中：Council 辯論陣容確實是 **10 個**
> （`SingleTickerAnalysisDAG.AGENT_ROSTER`，含三個 Scout），而 **4 個**是買進信心的加權評分集成
> （`confidence_compositor_service.py` 的 `agent_weights`：Fundamental 0.35 / Momentum 0.25 /
> Sentiment 0.20 / Risk 0.20）。fast tier 服務的是前者。完整對照見
> [代理人戰略協定 §2.1](代理人戰略協定-Agent-Swarm-Protocol)。

### 2.1 ⚠️ LiteLLM alias 間接層（最容易踩的陷阱）

`llm_providers` 中名為 `openrouter` 的那一列**並不是 OpenRouter**，它指向一個 LiteLLM proxy（`shared_litellm:4000`，設定檔 `~/Work/Infrastructure/Litellm_Shared/litellm-config.yaml`，同時服務 Hermes stack）。

**該 proxy 只服務 16 個 tier alias**：`nano` / `fast` / `smart` / `advanced` 各自加上 `-fb1`、`-fb2`、`-fb3`。它**不接受原始廠商模型名稱**。

因此 `llm_models.model_code` 必須填 alias。填原始名稱會得到：

```
Invalid model name passed in model=google/gemini-3.6-flash
```

而後果**不是明顯的錯誤，而是假分數**：候選鏈耗盡後，`CompositorService._score_via_llm` 退回 `_fallback_score()`——一個 **ticker 名稱的雜湊值**。分數看起來完全正常。2026-08-12 修復前，約 65% 的買進綜合分數是這樣來的。

另有三個獨立成因會各自重現假分數，都已修復但值得記住：

1. **gateway 名稱不符**：DB 的 `provider_code` 是 `nvidia_nim`，而 `_GATEWAY_REGISTRY` 只註冊了 `nvidia`，導致所有 NIM 候選被靜默剔除（僅留下一行 WARNING）。
2. **`max_tokens` 太小**：fast tier 原本上限 300，而免費 NIM 首選全是**推理模型**，會先花 token 推理再作答，JSON 因此從中截斷。已提高至 1200。
3. **推理前言破壞 JSON 解析**：推理模型會先複述提示，而提示本身含 JSON 模板；舊的「第一個 `{` 到最後一個 `}`」會同時涵蓋模板與答案，而 `<0-10>` 不是合法 JSON。已改為取最後一個含數值 `score` 的成對物件（`_extract_score_object`）。

**驗證方式**：
```python
build_config_chain(uid, tier)          # 不應有任何候選被跳過
CompositorService._score_via_llm(...)  # factors 不應含 _fallback_reason
```
或直接看 Telegram 決策卡——假分數會顯示為 `Fallback (hash-based)`。

設定腳本：`scripts/configure_llm_tiers.py`（冪等、預設 dry-run）。

### 3. 動態路由組件
- **`CouncilTierRouter`**：
  - 根據 input parameters（如 `market_volatility`、議會議程輪次、標的敏感度）動態決定當前議程的 `consensus_tier`。
  - 當市場波動度低於臨界點時，將 CIO 的路由自動由 `advanced` 降級為 `smart`，甚至在常規回測中降至 `fast`。
- **`SettingsAwareModelRouter`**：
  - 讀取資料庫中 `AlchemySettingsRepository` 的多租戶設定。
  - 尊重用戶自行配置的 LLM Providers (OpenRouter, DeepSeek, local Ollama) 與費率限制，覆寫預設路由。
- **`AgentNode` 整合**：
  - DAG 執行期間，`AgentNode` 可讀取 `context.get("consensus_tier")`。如果 context 中存在對應的 override，則會自動替換原定靜態 tier，實現動態升降級。

---

## 🇺🇸 English

### 1. System Overview
To adhere to the strict $30/week cost cap, the system implements a Dynamic Model Tier Routing mechanism. Based on market volatility, task complexity, and user settings, tasks are dynamically routed to different LLM model tiers to maximize efficiency and cost-effectiveness.

### 2. Model Tiers

Four standardized tiers. The table below is the **actual configuration as
measured on 2026-08-12**, ordered free-first with paid models as a safety net.
Intelligence scores are the [Artificial Analysis](https://artificialanalysis.ai/)
Intelligence Index v4.1.1; latencies were measured on this host.

| Tier | Primary (all free) | Intelligence | Measured latency | Paid safety net |
| :--- | :--- | :--- | :--- | :--- |
| **nano** | local Ollama `qwen3:8b` | — | 8.4s | OR `gemma-4-26b:free` (also free) |
| **fast** | NIM `openai/gpt-oss-120b` | 24 | **1.25s** | OR `gemini-3.6-flash` |
| **smart** | NIM `z-ai/glm-5.2` | **53** | 24s | OR `claude-sonnet-5` |
| **advanced** | NIM `z-ai/glm-5.2` | 53 | 24s | OR `claude-opus-4.8` |

- **nano**: local first — zero cost and it does not consume the NIM free-tier
  quota that the higher tiers depend on.
- **fast**: the highest-volume tier. Three of the four scoring agents
  (Momentum, Sentiment, Risk) run here, so it is the largest cost lever.
  `gpt-oss-120b` is free *and* faster than the paid Gemini it replaced
  (1.25s vs 3.4s) — a strict improvement with no trade-off.
- **smart**: used by the Fundamental agent. GLM-5.2 scores 53 (Claude Opus 5
  is 63) and costs nothing; the price is 24s per call, a deliberate trade.
- **advanced**: still free-first, but the paid frontier models are one hop away.

> ⚠️ **What v7.0 got wrong**: it cited `gpt-4o-mini` / `claude-3.5-sonnet` /
> `gemini-1.5-pro` / `o1`, all two generations out of date, and described the
> fast tier as serving "10 parallel debate agents". The scoring ensemble is
> **4 agents** (Fundamental 0.35 / Momentum 0.25 / Sentiment 0.20 / Risk 0.20,
> see `confidence_compositor_service.py`).

### 2.1 ⚠️ The LiteLLM alias layer (the trap to know about)

The `llm_providers` row named `openrouter` **is not OpenRouter**. It points at
a LiteLLM proxy (`shared_litellm:4000`) that serves **only 16 tier aliases**:
`nano` / `fast` / `smart` / `advanced`, each plus `-fb1`, `-fb2`, `-fb3`. It
does not accept raw vendor model names.

So `llm_models.model_code` must hold an alias. A raw name returns
`Invalid model name passed in model=...`, and the consequence is **not a
visible error but a fake score**: the candidate chain exhausts and
`CompositorService._score_via_llm` falls back to `_fallback_score()` — a
deterministic **hash of the ticker symbol**. Before the 2026-08-12 fix, roughly
65% of a BUY composite came from this path and looked entirely normal.

Three further defects each reproduce fake scores on their own (all fixed, all
worth remembering): a `nvidia_nim` vs `nvidia` gateway-registry name mismatch
that silently dropped every NIM candidate; a `max_tokens` cap of 300 that cut
reasoning models' JSON mid-string; and a JSON extractor that grabbed the
restated prompt template instead of the answer.

Verify with `build_config_chain(uid, tier)` (no candidate skipped) and by
checking that scoring factors carry no `_fallback_reason`. On the Telegram
card, a fake score shows as `Fallback (hash-based)`.

### 3. Dynamic Routing Components
- **`CouncilTierRouter`**:
  - Dynamically determines the `consensus_tier` based on inputs such as `market_volatility`, debate rounds, and ticker sensitivity.
  - Automatically downgrades the CIO's tier from `advanced` to `smart` when volatility is low, or even to `fast` for routine testing.
- **`SettingsAwareModelRouter`**:
  - Interacts with tenant settings from the `AlchemySettingsRepository`.
  - Respects tenant-configured API keys, providers (OpenRouter, DeepSeek, local Ollama), and custom budget boundaries, overriding default paths.
- **`AgentNode` Integration**:
  - During DAG execution, `AgentNode` reads overrides like `context.get("consensus_tier")`. If present, it swaps the static default tier with the dynamic runtime selection.
