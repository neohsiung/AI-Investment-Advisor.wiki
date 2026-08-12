---
title: LiteLLM 分層路由 (LiteLLM Tier Routing)
description: 共用 LiteLLM proxy 的 alias 表、成本排序、以及三個會造成假分數的陷阱
tags: [llm, litellm, cost, routing, sre]
version: 1.0.0
created: 2026-08-12
updated: 2026-08-12
---

# 🔀 LiteLLM 分層路由 (LiteLLM Tier Routing)

### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-08-12 | v1.0.0 | 初版。記錄 alias 間接層、免費優先重排、與三個造成假分數的成因。 | Claude Opus 5 |

---

## 🇹🇼 繁體中文

### 1. 拓撲

```
app (llm_tier_bindings)
  └─ provider_code = "openrouter"   ← 名字騙人，這不是 OpenRouter
       └─ http://shared_litellm:4000/v1
            ├─ Ollama  (host.docker.internal:11434)  本地，$0
            ├─ NVIDIA NIM (integrate.api.nvidia.com) 免費額度
            └─ OpenRouter                             付費
```

設定檔：`~/Work/Infrastructure/Litellm_Shared/litellm-config.yaml`
**（獨立 repo，同時服務 Hermes agent stack——修改前請備份）**

### 2. ⚠️ 只服務 16 個 alias

該 proxy **只認得** `nano` / `fast` / `smart` / `advanced`，各自加 `-fb1`、`-fb2`、
`-fb3`。**不接受原始廠商模型名稱。**

`llm_models.model_code` 必須填 alias。填原始名稱會得到 HTTP 400，而後果**不是明顯
的錯誤，而是假分數**（見第 5 節）。

### 3. 成本排序（2026-08-12 重排為免費優先）

智商分數為 [Artificial Analysis](https://artificialanalysis.ai/) Intelligence
Index v4.1.1；延遲為本機實測（JSON 評分提示）。

| Alias | 後端模型 | 成本 | 智商 | 實測延遲 |
| :--- | :--- | :--- | :--- | :--- |
| `nano` | Ollama `qwen3:8b` | **$0 本地** | — | 8.4s |
| `nano-fb1` | NIM `mistralai/mistral-nemotron` | **$0** | — | 1.1s |
| `nano-fb2` | NIM `openai/gpt-oss-20b` | **$0** | 24 | 1.8s |
| `nano-fb3` | OR `gemma-4-26b:free` | **$0** | — | 1.8s |
| `fast` | NIM `openai/gpt-oss-120b` | **$0** | 24 | **1.25s** |
| `fast-fb1` | NIM `nemotron-3.5-lightning-30b-a3b` | **$0** | 24 | 2.8s |
| `fast-fb2` | NIM `nemotron-3-super-120b-a12b` | **$0** | 26 | 4.3s |
| `fast-fb3` | OR `gemini-3.6-flash` | 付費 | — | 3.4s |
| `smart` | NIM `z-ai/glm-5.2` | **$0** | **53** | 24s |
| `smart-fb1` | NIM `nemotron-3-super-120b-a12b` | **$0** | 26 | 4.3s |
| `smart-fb2` | OR `claude-sonnet-5` | 付費 $$ | — | 3.4s |
| `smart-fb3` | OR `gpt-5.6-luna` | 付費 | — | 5.2s |
| `advanced` | NIM `z-ai/glm-5.2` | **$0** | 53 | 24s |
| `advanced-fb1` | NIM `nemotron-3-ultra-550b-a55b` | **$0** | 38 | 27.9s |
| `advanced-fb2` | OR `claude-opus-4.8` | 付費 $$$ | — | 13.1s |
| `advanced-fb3` | OR `gpt-5.6-sol` | 付費 | — | 6.7s |

**`fast` 是純賺的一步**：它承擔 3/4 的評分呼叫量（Momentum、Sentiment、Risk），
而 `gpt-oss-120b` 免費且比原本付費的 Gemini 更快（1.25s vs 3.4s）——無取捨。

**`smart`/`advanced` 是刻意的取捨**：GLM-5.2 智商 53（Claude Opus 5 為 63）且免費，
代價是延遲 24 秒（`max_tokens=2048` 下實測可達 75~89 秒）。

#### 2026-08-12 移除的項目（實測壞掉，非推測）

| 原 alias | 模型 | 症狀 |
| :--- | :--- | :--- |
| `fast-fb2` | NIM `deepseek-v4-flash` | **HTTP 410**，供應商已下架 |
| `smart-fb2` | NIM `deepseek-v4-pro` | **HTTP 410**，供應商已下架 |
| `smart-fb4` | Ollama `qwen3:14b` | **180 秒逾時**回空內容（8b 同題 8.4s） |

#### router_settings 的兩項調整

- `timeout: 60 → 120`：現在首選的免費 NIM 皆為推理模型，60 秒會讓較長提示逾時並
  直接落到付費模型，**默默抵銷掉省下的成本**。
- `routing_strategy: latency-based-routing → simple-shuffle`：前者會依實測速度重排
  候選，把本設定刻意降級的付費模型再推回前面。**此處成本排序必須優先於速度排序。**

### 4. app 端設定

`scripts/configure_llm_tiers.py`（冪等、預設 dry-run、`--apply` 才寫入）

```bash
docker exec -i advisor_prod_worker_1 python - < scripts/configure_llm_tiers.py
docker exec -i advisor_prod_worker_1 python - --apply < scripts/configure_llm_tiers.py
```

> `scripts/` 未掛載進容器（只有 `src/` 與 `prompts/`），且 DB 主機名 `postgres`
> 僅在 docker 網路內可解析，故以管道方式執行。

### 5. ⚠️ 三個會造成假分數的陷阱

這是本專案最重要的操作知識。四個成因**各自獨立**都能讓信心分數變成
**ticker 名稱的雜湊值**，且介面上完全看不出來。

| # | 成因 | 症狀 |
| :--- | :--- | :--- |
| 1 | `model_code` 填原始廠商名 | HTTP 400 → 鏈路耗盡 → `_fallback_score()` |
| 2 | gateway registry 名稱不符 | DB 為 `nvidia_nim`，registry 只有 `nvidia` → 所有 NIM 候選被靜默剔除（僅一行 WARNING） |
| 3 | `max_tokens` 太小 | fast tier 原本 300，而免費 NIM 全是推理模型，會先花 token 推理，JSON 從中截斷（`Expecting ',' delimiter: line 1 column 200`）。已提高至 1200 |
| 4 | 推理前言破壞 JSON 解析 | 模型先複述提示，而提示含 JSON 模板；「第一個 `{` 到最後一個 `}`」會同時涵蓋兩者，而 `<0-10>` 非合法 JSON。已改用 `_extract_score_object()` 取最後一個含數值 `score` 的成對物件 |

修復前，約 **65%** 的買進綜合分數來自這條路徑（Momentum + Sentiment + Risk 皆走
fast tier，權重合計 0.65）。

### 6. 驗證方式

```python
# 1. 鏈路完整，無候選被跳過
from src.infrastructure.llm.llm_config_chain import build_config_chain
build_config_chain(uid, "fast")   # → ['fast','fast-fb1','fast-fb2','fast-fb3']

# 2. 分數為真
score, factors = await CompositorService(user_id=uid)._score_via_llm(...)
assert "_fallback_reason" not in factors      # 有此鍵即為假值
assert factors["key_factor"] != "Fallback (hash-based)"
```

或直接看 Telegram 決策卡——假分數會顯示為 `Fallback (hash-based)`。

---

## 🇬🇧 English

### Topology

The `llm_providers` row named `openrouter` **is not OpenRouter** — it points at
a shared LiteLLM proxy (`shared_litellm:4000`) which fans out to local Ollama
($0), NVIDIA NIM (free tier) and OpenRouter (paid). Its config lives in a
**separate repo** and also serves the Hermes agent stack; back it up before
editing.

### It serves only 16 aliases

`nano` / `fast` / `smart` / `advanced`, each plus `-fb1..fb3`. Raw vendor model
names are rejected with HTTP 400, and the consequence is a fake score rather
than a visible error.

### Cost ordering

Reordered free-first on 2026-08-12. `fast` is a strict win: it carries three of
every four scoring calls, and NIM `gpt-oss-120b` is free *and* faster than the
paid Gemini it replaced (1.25s vs 3.4s). `smart`/`advanced` are a deliberate
trade: GLM-5.2 scores 53 on the AA index (Opus 5 is 63) and costs nothing, at
24s+ per call.

Removed as verified broken: two DeepSeek models returning HTTP 410 (retired by
the provider) and Ollama `qwen3:14b` (180s timeout, empty content).

`timeout` raised 60→120 because the free NIM primaries are reasoning models,
and `routing_strategy` changed from latency-based to simple-shuffle because
latency routing promotes exactly the paid models this config demotes.

### The four ways to get fake scores

Raw model names (400), a `nvidia_nim` vs `nvidia` registry mismatch that
silently drops every NIM candidate, a `max_tokens` cap that truncates reasoning
models' JSON, and a JSON extractor that grabs the restated prompt template
instead of the answer. Each reproduces `_fallback_score()` — a hash of the
ticker — independently, and none of them look wrong from the outside. Before
the fix roughly 65% of a BUY composite came from this path.

Verify with `build_config_chain()` (no candidate skipped) and by asserting
scoring factors carry no `_fallback_reason`.

---

## 🔗 相關頁面 (Related)

- [動態模型分層路由](../03_Backend_Intelligence/動態模型分層路由-Dynamic-Tier-Routing.md)
- [靜默失敗防治](../05_Quality_Assurance/靜默失敗防治-Fail-Silent-Prevention.md)
