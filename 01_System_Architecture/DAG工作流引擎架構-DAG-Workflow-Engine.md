# DAG工作流引擎架構 (DAG Workflow Engine Architecture)

### 版本紀錄 (Version History)
| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-07-19 | v7.0 | 新增 DAG 工作流引擎架構文件 (Added DAG Workflow Engine Architecture doc) | Antigravity |

---

## 🇹🇼 繁體中文

### 1. 系統概觀
本系統的非同步管線核心現已重構為 DAG（有向無環圖）工作流引擎。這套引擎提供節點層級的並行執行、精細的快取機制、以及動態的模型路由，以解決原本程序式分析（如 procedural debate loops）所導致的 LLM 費用高昂、延遲大與容錯率低的問題。

### 2. 核心組件設計
- **`BaseNode`**：所有工作流節點的抽象基底類別。負責快取檢查、遙測（Telemetry）打點、延遲記錄與快取指標更新。
- **`AgentNode`**：封裝 LLM Agent 的呼叫。支援從 context 動態解析 runtime model tier，並整合 `ResilientLLMPipeline`。
- **`CodeNode`**：封裝確定性 Python 函數（同步或非同步）。支援 `**kwargs`（可變關鍵字參數）傳遞，便於多輸入合併。
- **`DAGExecutor`**：負責解析節點依賴關係，進行拓撲排序（Topological Sort），將節點分群為多個獨立的執行層（Layers），並在同一層中並行（`asyncio.gather`）執行節點。
- **`WorkflowCache`**：三層快取抽象（Memory -> Redis -> SQLite），實作節點層級的快取。如果 Redis 連線失敗，會自動降級至 SQLite。快取命中時會將節省的 LLM 費用計入指標。

### 3. 三大 DAG 工作流拓撲

#### A. 組合 Map-Reduce 診斷 (PortfolioAnalysisDAG)
負責全投資組合的 Map-Reduce 分析。
1. **FilterHoldings** (CodeNode) -> 過濾無效持股。
2. **FetchMarketData** (CodeNode) -> 獲取當前市價。
3. **Scout 階段並行** (AgentNodes: MomentumScout, FundamentalScout, MacroScout) 與 **TickerMapAnalysis** (CodeNode: 對個別持股並行分析)。
4. **Reduce 階段** (CodeNode: `reduce_holdings` / `reduce_scouts` 單一輸出鍵)。
5. **CIO 決策鏈** (CIODraft -> RiskChallenge -> CIOFinal -> VerifierCheck)。

#### B. 單一標的對抗辯論 (SingleTickerAnalysisDAG)
用於單一標的或專題的議會辯論，取代原 `_run_debate_logic`：
- **Layer 0**：10 個 Agent 並行執行（Macro, Momentum, Fundamental, Sentiment, Thematic, Risk, Sentinel, 3 名 Scouts）。
- **Layer 1**：`ReduceDebateStances` 將所有立場彙整為單一 Markdown 逐字稿。
- **Layer 2**：`CIODraft` 產生初步決策草案（Smart Tier）。
- **Layer 3**：`RiskChallenge` 進行風險質詢與否決判定（Fast Tier）。
- **Layer 4**：`CIOFinal` 針對風險質詢進行最終決策修訂（Smart Tier）。
- **Layer 5**：`VerifierCheck` 進行事實與數據落地校準（Fast Tier）。

#### C. 輕量機會偵測 (OpportunityDetectionDAG)
供排程或警報使用的輕量級管線：
- 過濾 → 獲取市價 → 3 個 Scout Agent 並行分析 → 彙整為 `scout_summary` 發送通知。

### 4. 設計原則
- **單一職責原則 (SRP)**：每個節點只輸出一個 Key。
- **資料流驅動**：節點執行僅取決於輸入 Key 是否已就緒，無隱式共享狀態。
- **容錯與降級**：當 DAG 執行異常時，會自動回退至 legacy 程序式流程。

---

## 🇺🇸 English

### 1. System Overview
The core asynchronous pipeline of the system has been refactored into a DAG (Directed Acyclic Graph) Workflow Engine. This engine provides node-level parallel execution, granular caching, and dynamic model routing to solve the issues of high LLM costs, high latency, and low fault tolerance caused by the legacy procedural debate loops.

### 2. Core Component Design
- **`BaseNode`**: The abstract base class for all workflow nodes. It manages cache checks, telemetry logging, latency recording, and cache metrics updates.
- **`AgentNode`**: Wraps LLM agent invocations. It supports dynamic resolution of runtime model tiers from the context and integrates with `ResilientLLMPipeline`.
- **`CodeNode`**: Wraps deterministic Python functions (sync or async). It supports passing `**kwargs` for flexible multi-input merging.
- **`DAGExecutor`**: Resolves node dependencies, performs topological sorting, groups nodes into independent execution layers, and runs nodes within the same layer concurrently via `asyncio.gather`.
- **`WorkflowCache`**: A three-tier cache abstraction (Memory -> Redis -> SQLite) implementing node-level caching. It automatically falls back to SQLite if Redis connection fails. It logs saved LLM costs upon cache hits.

### 3. Three DAG Workflow Topologies

#### A. Portfolio Map-Reduce Analysis (PortfolioAnalysisDAG)
Performs Map-Reduce analysis for the entire portfolio.
1. **FilterHoldings** (CodeNode) -> Filters out invalid assets.
2. **FetchMarketData** (CodeNode) -> Programmatically fetches current asset prices.
3. **Scout Parallel Phase** (AgentNodes: MomentumScout, FundamentalScout, MacroScout) running concurrently with **TickerMapAnalysis** (CodeNode: parallel single-ticker analyses).
4. **Reduce Phase** (CodeNodes: `reduce_holdings` / `reduce_scouts` with a single output key).
5. **CIO Adversarial Chain** (CIODraft -> RiskChallenge -> CIOFinal -> VerifierCheck).

#### B. Single-Ticker Adversarial Debate (SingleTickerAnalysisDAG)
Used for single-topic or single-ticker debates, replacing the legacy `_run_debate_logic`:
- **Layer 0**: 10 agents run in parallel (Macro, Momentum, Fundamental, Sentiment, Thematic, Risk, Sentinel, and 3 Scouts).
- **Layer 1**: `ReduceDebateStances` aggregates all stances into a single Markdown transcript.
- **Layer 2**: `CIODraft` generates the initial decision draft (Smart Tier).
- **Layer 3**: `RiskChallenge` issues risk critiques and veto assessments (Fast Tier).
- **Layer 4**: `CIOFinal` revises the decision based on the risk challenge (Smart Tier).
- **Layer 5**: `VerifierCheck` performs factual and numerical grounding (Fast Tier).

#### C. Lightweight Opportunity Detection (OpportunityDetectionDAG)
A lightweight pipeline for cron jobs or alerts:
- Filter -> Fetch Prices -> 3 Scout Agents Parallel Run -> Aggregate into `scout_summary` for notifications.

### 4. Design Principles
- **Single Responsibility Principle (SRP)**: Each node outputs exactly one key.
- **Dataflow-Driven**: Node execution is triggered solely when its input keys become available, avoiding implicit shared state.
- **Graceful Fallback**: If the DAG execution fails, the system automatically falls back to the legacy procedural pipeline.
