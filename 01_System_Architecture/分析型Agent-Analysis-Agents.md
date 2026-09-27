---
title: 分析型 Agent — Analysis Agents
description: PAD 系統中所有執行市場分析任務的 Agent 介紹 — 包含 Macroeconomy、Momentum、Sentiment、Fundamental、Thematic、Risk、Sensory 及對應的 Swarm 系統
tags: [pad, agents, analysis, architecture]
created: 2026-05-04
updated: 2026-05-04
---

# 分析型 Agent (Analysis Agents)

> 本文件說明 PAD 系統中 7 種核心分析型 Agent 及其對應的 Swarm 群集系統。

---

## Analysis Agent Architecture

```mermaid
graph BT
    subgraph "Agent Layer"
        BA[BaseAgent]
        FA[AgentFactory]
    end

    subgraph "Analysis Agents (7)"
        MA["MacroAgent<br/>smart/24h]]"]
        MO["MomentumAgent<br/>fast/4h]]"]
        SA["SentimentAgent<br/>fast/4h]]"]
        FA2["FundamentalAgent<br/>smart/24h]]"]
        TA["ThematicAgent<br/>smart/24h]]"]
        RA["RiskAgent<br/>fast/4h]]"]
        SEA["SensoryAgent<br/>fast/no-cache]]"]
    end

    subgraph "Swarm Layer"
        MSW[MomentumSwarm]
        FSW[FundamentalSwarm]
        SSW[SentimentSwarm]
    end

    subgraph "Aggregation"
        SOR[SwarmOrchestrator]
        CON[ConcatStrategy]
        MV[MajorityVoteStrategy]
        WV[WeightedVoteStrategy]
        DC[DegradationChain]
    end

    BA -->|繼承| MA & MO & SA & FA2 & TA & RA & SEA
    FA -->|create_agent()| MA & MO & SA & FA2 & TA & RA & SEA
    MO --> MSW
    SA --> SSW
    FA2 --> FSW
    MSW & FSW & SSW --> SOR
    SOR --> CON & MV & WV & DC
```

---

## MacroAgent (總體經濟分析師)

- **檔案**: `src/agents/macro.py`
- **Tier**: `smart` | **TTL**: 24h | **Prompt**: `prompts/macro_scout_agent.txt`

MacroAgent 分析總體經濟指標並產生配置建議。

### 支援的指標

| 指標 | 數據源 |
|:---|:---|
| ISM Mfg PMI | `macro_data.ISM_Mfg_PMI.value` |
| ISM Svc PMI | `macro_data.ISM_Svc_PMI.value` |
| CPI (通膨) | `macro_data.CPI.value` |
| NFP (非農就業) | `macro_data.NFP.value` |
| Fed Funds Rate | `macro_data.FedFunds.value` |

### 核心邏輯

1. **Structural Cooling 偵測** (Rule #8) — 根據歷史數據計算動態閾值：
   - 若 Mfg PMI < 歷史均線 && Svc PMI > 歷史均線 → 結構性降溫
   - 偏好軟體/服務/生產力資產
2. **Labor Cooling 偵測** — 就業成長放緩但正向，Fed 具彈性
3. **CPI/FOMC 摘要注入** — 提供通膨與利率環境上下文

### 使用方式

```python
agent = AgentFactory.create_agent("macro", user_id="user-123")
result = await agent.run({"macro_data": {...}})
```

---

## MomentumAgent (技術動能分析師)

- **檔案**: `src/agents/momentum.py`
- **Tier**: `fast` | **TTL**: 4h | **Prompt**: `prompts/momentum_agent.txt`

### 雙路徑設計

```
[Input] → DSPy Available?
  ├─ Yes → dspy.ChainOfThought(MomentumSignature) → 結構化輸出
  └─ No  → Legacy Jinja2 Template → ReAct Loop → 標記式輸出
```

### 使用方式

```python
agent = AgentFactory.create_agent("momentum", user_id="user-123")
result = await agent.run({
    "ticker": "AAPL",
    "price_data": {...},
    "indicators": {...}
})
```

---

## SentimentAgent (情緒分析師)

- **檔案**: `src/agents/sentiment.py`
- **Tier**: `fast` (強制) | **TTL**: 4h | **Prompt**: `prompts/sentiment_agent.txt`

### 輸出格式

```json
{
  "sentiment": "bullish",
  "narrative": "分析摘要...",
  "score": 0.75
}
```

### 使用方式

```python
agent = AgentFactory.create_agent("sentiment", user_id="user-123")
result = await agent.run({
    "ticker": "AAPL",
    "news": ["Apple reports strong earnings - Reuters (link)"],
    "price_change_percent": 2.5
})
```

---

## FundamentalAgent (基本面分析師)

- **檔案**: `src/agents/fundamental.py`
- **Tier**: `smart` | **TTL**: 24h | **Prompt**: `prompts/fundamental_agent.txt`

### 雙模式

1. **單一標的模式**: 提供 `ticker` + `financials` + `news` + 供應鏈短缺溢價
2. **批量模式**: 提供 `tickers[]` + `market_data`，使用 `asyncio.gather` 平行分析

### 依賴

- `SupplyChainService` — 供應鏈短缺溢價分析
- Workspace `IDENTITY_research.md` — 研究委任書模板

### 使用方式

```python
agent = AgentFactory.create_agent("fundamental", user_id="user-123")
# Single
result = await agent.run({"ticker": "AAPL", "financials": {...}})
# Batch
result = await agent.run({"tickers": ["AAPL", "GOOG"], "market_data": {...}})
```

---

## ThematicAgent (主題優化分析師)

- **檔案**: `src/agents/thematic.py`
- **Tier**: `smart` | **TTL**: 24h | **Prompt**: `prompts/thematic_agent.txt`

根據市場事件動態更新主題持股列表與供應鏈 KG。支援的主題 Key：

- `physical_ai_tickers` — 實體 AI 標的
- `ai_energy_tickers` — AI 能源標的
- `supply_chain_knowledge_graph` — 供應鏈 KG

### 使用方式

```python
agent = AgentFactory.create_agent("thematic", user_id="user-123")
result = await agent.run({
    "event_text": "NVIDIA announces new AI chip",
    "theme_key": "physical_ai_tickers",
    "current_state": {...}
})
```

---

## RiskAgent (風險分析師)

- **檔案**: `src/agents/risk.py`
- **Tier**: `fast` | **TTL**: 4h | **Prompt**: `prompts/risk_agent.txt`

專注於投資組合風險、波動率與資本保全。為 Agent Council 成員。

### 使用方式

```python
agent = AgentFactory.create_agent("risk", user_id="user-123")
result = await agent.run({
    "ticker": "SPY",
    "market_data": {"vix": 25.5},
    "portfolio": {"beta": 1.2}
})
```

---

## SensoryAgent (感測員)

- **檔案**: `src/agents/sensory_agent.py`
- **Tier**: `fast` (強制, 無快取)

全天候掃描市場異動，輸出 JSON 格式預警訊號。

### 設計特點

- `use_cache=False` — 每次即時掃描
- `temperature=0.0` — 輸出可預測
- 無外部 prompt 檔案 (`prompt_path=""`)

### 輸出格式

```json
{
  "alert_needed": true,
  "reason": "AAPL dropped 3% in 5 minutes on high volume",
  "urgency": "high"
}
```

---

## Swarm 系統

### Swarm 架構

| 特性 | v6 RoleSwarm | v7 RoleSwarmBase |
|:---|:---|:---|
| 基底類別 | `swarm/role_swarm.py` | `swarm/role_swarm_base.py` |
| 編排器 | `swarm/swarm_orchestrator.py` | `orchestration/swarm_orchestrator.py` |
| Tier 命名 | `col_fast`/`col_smart`/`col_adv` | `fast`/`smart`/`advanced` |
| 聚合策略 | concat (預設) | weighted_vote (預設) |
| 降級機制 | DegradationChain | 無 |
| 使用 | MomentumSwarm, SentimentSwarm | FundamentalSwarm |

### MomentumSwarm

- 對每個 ticker 動態建立 MomentumScanner
- 預設 Pool: 3 個 `col_fast` Scanner
- 使用 `orchestrator.batch_run` 平行執行

### SentimentSwarm

- NewsScanner (fast tier) — 分析新聞情緒
- SocialPulse (adv tier) — 評估整體市場脈動

### FundamentalSwarm

- RevenueExtractor (smart) — 營收利潤趨勢
- RiskFactorScanner (fast) — 風險因子掃描
- ValuationModeler (adv) — 估值模型

### 聚合策略 (`swarm/strategies.py`)

| 策略 | 說明 |
|:---|:---|
| ConcatStrategy | 簡單串接所有結果 |
| MajorityVoteStrategy | 透過關鍵字檢測 bullish/bearish/neutral，多數決 |
| WeightedVoteStrategy | 使用 AlchemyAgentRepository 動態權重加權投票 |
| DegradationChain | 偵測 CRITICAL DANGER 等緊急訊號時短路高層分析 |

### SkillRouter (`src/agents/skill_router.py`)

直接路由意圖至技能，跳過 Swarm：
- `price` → `get_market_data`
- `portfolio`/`holdings` → `get_user_holdings`
- `macro`/`vix` → `get_macro_summary`
- `momentum` → `run_momentum_analysis`

支援 ReflectionManager 自我修復機制 (錯誤反思 → 自動重試)。

---

## 資料流 (Data Flow)

```
User Request / Scheduled Trigger
    ↓
SkillRouter (fast path) ──匹配──→ Execute Skill
    ↓ (no match)
AgentFactory.create_agent(type)
    ↓
Analysis Agent.run(context)
    ├─ MacroAgent → ReAct Loop → Macro Summary
    ├─ MomentumAgent → DSPy/Legacy → Momentum Report
    ├─ SentimentAgent → JSON output → Sentiment Score
    ├─ FundamentalAgent → Single/Batch → Research Report
    ├─ ThematicAgent → SettingsService → Theme Update
    ├─ RiskAgent → ReAct Loop → Risk Assessment
    └─ SensoryAgent → JSON output → Alert
    SwarmOrchestrator.broadcast / batch_run / run_parallel_tiers
        ↓
    AggregationStrategy.aggregate → Final Synthesis
```

---

## MetaPromptAgent (提示詞優化元智能體)

- **檔案**: `src/agents/meta_prompt_agent.py`
- **說明**: MetaPromptAgent 負責對其他 Agent 的 System Prompt 進行元優化。它基於 LLM 的自我反思與優化邏輯，接收 Agent 的當前 Prompt 與測試集表現，自動生成經過結構化修剪與增強的新 Prompt。

---

## 依賴關係

- [Agent 骨架](Agent骨架-Agent-Skeleton) — 所有 Agent 繼承 BaseAgent
- [ORM Models](P1.1-ORM-Models) — 使用 AgentState 等資料表
- [Repositories](P1.2-Repositories) — 使用 AlchemyAgentRepository
- [數據提供者與攝取器](數據提供者與攝取器-Data-Providers-Ingestors) — 透過 MarketDataProvider 取得數據

---

## ❓ 待釐清事項

1. **DSPy 配置狀態**: MomentumAgent 的 DSPy 路徑是否真實可用？
2. **v6 vs v7 Swarm 共存**: 兩套 SwarmOrchestrator 是否處於遷移過渡期？
3. **SensoryAgent 無外部 prompt**: `prompt_path=""` 完全依賴 ContextAssembler
4. **ThematicAgent 無 retry 裝飾鏈**: 直接使用 `self.call_llm`，可能缺乏容錯
5. **SkillRouter 自我修復**: `_run_skill_via_loader` 中的 `self._agent` 引用未初始化