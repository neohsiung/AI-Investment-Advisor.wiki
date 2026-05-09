# P2.3 Decision Agents — 決策層智能體

## Overview 概述

> **Version**: 1.0.0 | **Date**: 2026-05-04 | **Category**: Agent Layer (P2.3)

Decision Agents 構成 PAD 的指揮控制層。它們綜合下層 Agent 的分析結果，透過委員會辯論協商共識，產出最終投資建議，執行合規護欄檢查，並透過 Prompt 工程反饋循環實現自我優化。

Decision Agents form the **command-and-control layer** of PAD. They synthesize analysis from lower-tier agents, negotiate consensus via Council debate, produce final investment recommendations, enforce compliance guardrails, and self-optimize through prompt engineering feedback loops.

---

## Architecture 架構

```mermaid
flowchart TD
    subgraph "Decision Agents Layer (P2.3)"
        C[CIOAgent]
        E[SystemEngineerAgent]
        V[EvaluatorAgent]
        A[CouncilAdapter]
    end
    
    subgraph "Council Orchestration"
        S[CouncilService]
        D[Debate / Map-Reduce]
    end
    
    subgraph "External Inputs"
        AN[Analysis Agents]
        UF[UserFocusService]
        CP[CompetitorService]
        ER[ExperienceReplay]
    end
    
    AN -->|reports| D
    S --> D
    A -->|delegates to| S
    
    D -->|aggregated context| C
    C -->|report| V
    V -->|pass/fail| C
    
    C -->|feedback| E
    E -->|optimized prompts| AN
    E -->|schedule| S
```

---

## Core Agents 核心智能體

### 1. CIOAgent — Chief Investment Officer 投資長

| Attribute | Value |
|---|---|
| File | `src/agents/cio.py` (390 lines) |
| Tier | `smart` (24h TTL) |
| Factory Key | `cio`, `create_cio_agent()` |
| Workspace | `workspace/captain/` |

**Two Execution Modes** 兩種執行模式:

| Mode | Purpose | Output |
|---|---|---|
| `report` (default) | Final investment report synthesis | Markdown report |
| `strategy`/`sector_analysis` | Sector strategy + candidate screening | JSON |

**Report Mode Pipeline** 報告模式管道:
1. **Portfolio Context**: Load holdings + leverage from `AlchemyTransactionRepository`
2. **Swarm Input**: Consume `council_transcript` (Map-Reduce) or legacy `ticker_data`
3. **Thematic Data**: Physical AI, AI Energy, Supply Chain (from `AlchemySettingsRepository`)
4. **Narrative Drift**: Call `ExperienceReplayService.analyze_narrative_drift()`
5. **Cash Deployment**: Calculate cash ratio via `AlchemyBrokerAccountRepository`
6. **LLM Tool Loop**: Max 3 turns, thought_chain enabled
7. **Compliance Check**: Delegates to `EvaluatorAgent`
8. **Position Limits**: `enforce_position_limits(max_weight=0.2)` from `portfolio_guard`

**Strategy Mode** 策略模式:
```python
# Renders workspace/captain/IDENTITY_strategy.md (Jinja2 template)
# Calls LLM with response_format={"type": "json_object"}
# Returns {"sector_strategy": {...}, "candidates": [...]}
```

> [!IMPORTANT]
> CIO supports **two report polish paths**: `polish_report()` via workspace editor identity, and raw output fallback if the editor file is missing.
> CIO 支援兩條報告潤飾路徑：透過 workspace editor identity 的 polish_report()，以及檔案缺失時的原始輸出降級。

---

### 2. SystemEngineerAgent — Agent Optimization 系統工程師

| Attribute | Value |
|---|---|
| File | `src/agents/engineer.py` (259 lines) |
| Tier | `smart` (no cache) |
| Factory Key | `engineer` |
| Prompt | `prompts/engineer_agent.txt` |

**Workflow** 工作流程:

1. Parse CIO report for `System Optimization Feedback` section
2. Identify target agent via keyword matching (Momentum/Fundamental/Macro/CIO/Risk/Sentiment/Thematic)
3. Map to workspace path (e.g., `workspace/market-scanner/IDENTITY.md`) or legacy prompt path
4. Load current prompt → LLM generates optimized version
5. Save to disk + log change via `AlchemyPromptRepository`
6. Track via unified diff

```python
# Example feedback parsing:
# "[HR_REQUEST] Replace Agent: Momentum (Reason: Low accuracy on tech stocks)"
# → Triggers agent replacement workflow
```

**Additional Role** — Schedule Config Management:
- `get_schedule_config()`: Reads schedule via `SettingsService`
- `set_schedule_config()`: Writes daily/weekly report timing

---

### 3. CouncilService + CouncilAdapter — Multi-Agent Debate 委員會辯論

| Attribute | Value |
|---|---|
| Service File | `src/services/council_service.py` (369 lines) |
| Adapter File | `src/agents/council_adapter.py` (31 lines) |
| Adapter Name | "Council Agent (Map-Reduce)" |

**Two Session Types** 兩種會議類型:

#### Standard Debate (scope="single")
1. **Experience Replay**: Vector search for past similar council minutes
2. **10-Agent Debate**: Macro, Momentum, Fundamental, Sentiment, Thematic, Risk, Sentinel + 3 Scout agents
3. **Context Injection**: UserFocusService + CompetitorService
4. **CIO Consensus**: Aggregates debate → final decision
5. **Archive**: Save to `AlchemyVectorRepository`

> [!NOTE]
> Fractal Debate Rule: If MacroAgent detects "Structural Cooling", a weight-rebalancing rule for cyclical stocks is applied.
> 分化辯論規則：若 MacroAgent 檢測到結構性降溫，將應用于週期股的權重再平衡規則。

#### Map-Reduce (scope="portfolio")
1. **Map**: Parallel `asyncio.gather` on each holding (Momentum + Fundamental) via `LaneManager` (batch_size=5)
2. **Scout**: Parallel `Momentum Scout` + `Fundamental Scout` + `Macro Scout` for buy opportunities
3. **Reduce**: CIO synthesizes all results

```mermaid
sequenceDiagram
    participant U as User
    participant CA as CouncilAdapter
    participant CS as CouncilService
    participant A1 as Momentum
    participant A2 as Fundamental
    participant CIO as CIOAgent
    
    U->>CA: run(context)
    CA->>CS: start_session(topic, scope)
    
    alt Standard Debate
        CS->>A1: Debate Round 1
        CS->>A2: Debate Round 1
        A1-->>CS: stance
        A2-->>CS: stance
        CS->>CIO: Aggregated debate → Consensus
        CIO-->>CS: final decision
    else Map-Reduce
        par Map Phase (per ticker)
            CS->>A1: Analyze(ticker)
            CS->>A2: Analyze(ticker)
        end
        CS->>CIO: Aggregated analysis → Synthesis
        CIO-->>CS: final report
    end
    
    CS-->>CA: {session_id, consensus, transcript}
    CA-->>U: consensus
```

---

### 4. EvaluatorAgent — Compliance Guardrail 合規護欄

| Attribute | Value |
|---|---|
| File | `src/agents/evaluator_agent.py` (64 lines) |
| Tier | `fast` (no cache) |
| Temperature | 0.1 |
| Output | JSON |

Compliance rules enforced 合規規則:
- ❌ **No short selling** 禁止做空
- ❌ **No crypto recommendations** 禁止加密貨幣推薦
- ❌ **No extreme leverage** 禁止極端槓桿

```python
# Failure mode: defaults to compliant to avoid blocking legitimate orders
# 失敗模式：預設為合規，避免阻擋正常交易
```

---

### 5. AlphaEngineer — Alpha Discovery Engine (Mock) Alpha 發現引擎

| Attribute | Value |
|---|---|
| File | `src/agents/system_engineer_agent.py` (102 lines) |
| Tier | `adv` |
| Status | ⚠️ **Mock/Stub** |

Currently uses `random.uniform` for backtest metrics. Intended for Milestone 5.3 genetic algorithm optimization.

目前使用 random.uniform 進行回測。規劃為 Milestone 5.3 的遺傳演算法優化。

---

## Data Flow 數據流

```mermaid
flowchart LR
    subgraph Input
        A[Analysis Agents Reports]
        P[Portfolio Data]
        M[Macro Data]
    end
    
    subgraph Decision
        CS[CouncilService]
        CIO[CIOAgent]
        E[EvaluatorAgent]
        PG[Portfolio Guard]
    end
    
    subgraph Output
        R[Final Report]
    end
    
    subgraph Feedback
        SE[SystemEngineerAgent]
        PR[Prompt Repository]
    end
    
    A --> CS
    P --> CIO
    M --> CIO
    CS --> CIO
    CIO --> E
    E --> PG
    PG --> R
    CIO -.->|feedback| SE
    SE -.->|optimized prompt| PR
    PR -.->|update| A
```

---

## Dependency Map 依賴關係

| Component | Depends On |
|---|---|
| CIOAgent | AlchemyTransactionRepository, AlchemySettingsRepository, AlchemyBrokerAccountRepository, ExperienceReplayService, EvaluatorAgent, portfolio_guard |
| SystemEngineerAgent | AlchemyPromptRepository, SettingsService |
| CouncilService | CouncilTierRouter, SettingsAwareModelRouter, OpenRouterGateway, ResilientLLMPipeline, AlchemyVectorRepository, LaneManager, UserFocusService, CompetitorService |
| EvaluatorAgent | BaseAgent (tier=fast) |
| AlphaEngineer | AlchemySettingsRepository, CodeGenerator (mock), BacktestRunner (mock) |

---

## 🔗 Links 連結

- [Agent 骨架](Agent骨架-Agent-Skeleton) — All agents extend BaseAgent
- [分析型 Agent](分析型Agent-Analysis-Agents) — Analysis agents consumed by Council/CIO
- [Repositories](01_System_Architecture/Repositories) — Data access layer
- [全局知識圖譜](01_System_Architecture/全局知識圖譜-Knowledge-Graph) — PAD knowledge graph

---

## ❓ 待釐清事項

1. **AlphaEngineer mock**: `system_engineer_agent.py` 的 CodeGenerator 和 BacktestRunner 為 `random.uniform` stub — 是否應標記為 Milestone 5.3 待實現功能？
2. **dual engineer**: `engineer.py` (prompt 優化) vs `system_engineer_agent.py` (alpha 發現) 同名類別不同職責，後者無 Factory 入口
3. **CouncilService vs SwarmOrchestrator**: 兩者都負責多 Agent 協調，職責邊界為何？
4. **CIO ticker_data legacy**: CIO 支援 `council_transcript` 和 `ticker_data` 兩種輸入格式 — ticker_data 是否已棄用？
5. **portfolio_guard.enforce_position_limits**: `src/domain/portfolio_guard.py` 中的倉位限制函數是否已實現？
6. **SystemEngineerAgent `_redact_secrets` dead code**: `engineer.py` 第 65 行 `return redacted` 在 return 之後不可達