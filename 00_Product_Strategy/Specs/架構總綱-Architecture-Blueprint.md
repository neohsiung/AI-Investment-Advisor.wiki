# 架構總綱 (Architecture Blueprint)

> **[繁體中文 (Traditional Chinese)](#zh) | [English](#en)**

### 版本紀錄 (Version History)
| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-04-06 | v5.0 | **v8.x / v9.0 里程碑**：全系統非同步化（964 tests / 0 failures）；Phase 7 認知治理；`ITierRouter` Strategy Pattern；`BudgetAwareModelRouter` infra 遷移；Next.js TypeScript 前端；B2C multi-tenant (`account_id`)；36 項安全警報修復；Python 3.11 Only。 | Antigravity |
| 2026-03-22 | v4.5 | **B2C SaaS Evolution**: UserIsolation, Webhook API Key 管理, 動態路由。 | Antigravity |
| 2026-02-18 | v4.2 | **Refined Architecture Blueprint**: Rule #8, #11, #12 整合。 | Neo |
| 2026-02-15 | v3.6 | **Milestone: 75% Coverage** + Leverage Engine & Channel Adapters。 | Neo |
| 2024-01-04 | v1.0 | Initial Release. | Neo |

---

<a id="zh"></a>

## 🇹🇼 核心架構與設計哲學 (Core Architecture & Philosophies)

本文件定義了 AI Investment Advisor 的核心設計原則、系統全景與技術架構，旨在構建一個高透明度、具備自我演化能力且符合金融安全規範的 AI 代理系統。

### 1. 核心哲學 (Core Philosophies)

#### 1.1 整潔架構 (Clean Architecture)
遵守 **依賴規則 (Dependency Rule)**：源代碼依賴必須僅指向內部（Domain 層）。
- **領域層 (Domain)**: 純業務實體，不依賴框架。
- **應用層 (Service)**: 協調業務案例（Workflow）。
- **基礎設施層 (Infrastructure)**: 資料庫實作、API Providers、LLM Router（`BudgetAwareModelRouter` 在此層）。
- **適配層 (Adapter)**: Next.js Dashboard + FastAPI 入口。

#### 1.2 非同步優先 (Async-First — v8.x+)
所有 Agent 與 Infrastructure 組件均使用 `asyncio`：
- `BaseAgent.run()` 為 `async def`。
- `LoggingLLMGateway.chat()` 為 `async def`。
- sync context 中透過 `ThreadPoolExecutor` bridge。
- 禁止在 async context 中使用 sync blocking 調用。

#### 1.3 領域驅動設計 (Domain-Driven Design)
以「投資領域」為核心建模：
- **實體 (Entities)**: `Position`, `Portfolio` 具備內生計算能力。
- **存儲庫 (Repositories)**: 隔離持久化細節，使用 Raw SQL + 參數化查詢。

#### 1.4 規範驅動設計 (Spec-Driven Design)
「文檔即開發」，Wiki 作為開發藍圖。
1. 定義規格 (Sequence Diagram) → 2. 實作介面 → 3. 邏輯編寫 → 4. 反饋校準。

---

### 2. 系統全景與 C4 模型 (System Landscape & C4)

#### 2.1 系統容器視角 (Container Diagram — v9.0)
```mermaid
graph TD
    UI["Dashboard (Next.js + TypeScript)]]]]"] --> DB["Postgres (pgvector, account_id)]]]]"]
    UI -->|WebSocket| MCP_Serv["MCP Microservice (FastAPI)\nSettingsService refactored]]]]"]
    Sch["Scheduler (Async)]]]]"] --> Agents["Async Agent Swarm\n(11 roles + Council)]]]]"]
    Agents -->|ITierRouter| LLM["LoggingLLMGateway\n(async chat)]]]]"]
    Agents --> Local["Local Skills (Registry)]]]]"]
    Agents --> MCP_Serv
    MCP_Serv --> APIs["Polygon/FMP/FRED\nTavily/FinancialData.Net/Groq]]]]"]
    Local --> APIs

    subgraph "Multi-Broker"
        BF[BrokerFactory] --> ET[Etoro] & IK[IBKR]
    end

    subgraph "B2C Guardrails"
        WHS["WebhookService\nX-API-Key routing]]]]"]
        Billing[BillingService]
    end

    Agents --> BF
    Agents -->|ActionExtractor| ATS[AutomatedTradingService]
    ATS --> BF

    subgraph "Notification Microservice"
        NS[NotificationService] --> LNA[LINE] & TGA[Telegram] & MA[Email]
    end

    Agents --> NS
    WHS --> Agents
```

#### 2.2 六層智能作業系統模型 (6-Layer Agentic OS)
| 層次 | 角色 | 核心組件 | 說明 |
| :--- | :--- | :--- | :--- |
| **L1: 存取層** | I/O 正規化 | `ChannelAdapter` | **[v4.1 Async]** 非同步入口與 User UUID 映射。 |
| **L2: 控制層** | 並行與泳道 | `LaneManager` | Session 隔離與執行隊列管理。 |
| **L3: 認知層** | 執行環境 | `AgentRuntime` | Prompt 動態注入與 **Leverage Engine**。 |
| **L4: 記憶層** | 混合檢索 | `HybridMemory` | 結合 pgvector 與全文檢索。 |
| **L5: 互動層** | 回饋機制 | `A2A Protocol` | Agent 間的評分與衝突解決。 |
| **L6: 策略層** | 實施與交易 | `StrategyEngine` | 決策轉化為 Broker API 執行。 |

---

### 3. 先進機制與權衡 (Selection & Tradeoffs)

- **Async-First (v8.x)**: 全系統採用 `asyncio`；`asyncio.gather` 並行 Swarm；`ThreadPoolExecutor` 作為 sync→async bridge。
- **ITierRouter Strategy Pattern (v9.0)**: LLM 路由採用可插拔介面；`BudgetAwareModelRouter` 遷移至 `src/infrastructure/llm/`。
- **Next.js TypeScript 前端 (v6.0+)**: 取代 Streamlit；移除 `next-pwa` (Turbopack 衝突)；TypeScript strict mode。
- **PostgreSQL 多租戶隔離 (v4.0+)**: 所有查詢含 `account_id` 隔離 (`daily_snapshots` PK 含 account_id)；`pgvector` 向量運算。
- **混合存儲 (Hybrid Strategy)**: 交易數據 Raw SQL；管理類實體可選 ORM。
- **資安加固 (Rule #11 / v9.0)**: 36 CodeQL alerts 修復；`SecretRedactor` 集中化；`X-API-Key` 標準化；Python 3.11 只。
- **SettingsService 唯一入口**: MCP Server 中所有設定讀取須透過 `SettingsService`（非直接 `SettingsRepository`）。

### 4. 版本里程碑 (Version Milestones)

| 版本 | 關鍵演進 |
| :--- | :--- |
| v1.x–v3.x | 初始 Agent Swarm、SQLite→PostgreSQL、Sentinel/Council |
| v4.x | Multi-Broker、Webhook 架構、Async Adapters |
| v5.x | Microservices Monorepo、SigNoz APM、OpenTelemetry |
| v6.0 | B2C SaaS、Next.js PWA、BillingService、UserIsolation |
| v7.x (Phase 7) | Cognitive Governance、Fail-Safe Diagnostics |
| v8.x | 全非同步化（964 tests / 0 failures）；ITierRouter；BudgetAwareModelRouter infra |
| v9.0 | 36 Security Alerts 修復；Python 3.11 Only；Next.js TS 穩定化 |

---

<a id="en"></a>

## 🇺🇸 Architecture Blueprint (v5.0)

### 1. Philosophies
- **Clean Architecture & DDD**: Strict layer decoupling; infrastructure in infra layer (including `BudgetAwareModelRouter`).
- **Async-First (v8.x)**: All agents and infrastructure use `asyncio`; `ThreadPoolExecutor` bridge for sync contexts.
- **Spec-Driven**: Wiki-first development; iterative loops between specs and code.
- **Intelligence Tiering**: `ITierRouter` Strategy Pattern; pluggable routing (Fast/Smart/Advanced).

### 2. Version Milestones
- **v6.0**: B2C SaaS, Next.js PWA, BillingService
- **v7.x (Phase 7)**: Cognitive Governance, Fail-Safe Diagnostics
- **v8.x**: Full async migration (964 tests/0 failures), ITierRouter
- **v9.0**: 36 security alerts fixed, Python 3.11 only

### 3. Infrastructure
- **Agentic OS Model**: 6-layer async stack (Access → Control → Cognitive → Memory → Interactive → Strategic).
- **Deployment**: Cloud-native (K8s/Cloud Run) + Docker Compose local.
- **Security**: `SecretRedactor`, `X-API-Key`, CodeQL allowlist, SSE stream guard.

## 🔗 Bidirectional Links
- **System Landscape**: [System Landscape](系統全景圖-System-Landscape)
- **Agent Swarm**: [Agent Swarm Protocol](代理人戰略協定-Agent-Swarm-Protocol)
- **LLM Tiering**: [LLM Cost Tracking](LLM成本追蹤與模型分層-LLM-Cost-Tracking)
- **Agents**: [Agentic Orchestration Specs](智能體調度與通訊規範-Agentic-Orchestration-Specs)
- **Data**: [Data & Memory Core Specs](三層認知記憶系統-3-Tier-Cognitive-Memory-System)
- **Standard**: [Database & Git Standards](資料庫設計與代碼規範-Database-Git-Standards)
- **Security**: [Security and Base Image Standard](資安管理與基礎映像檔規範-Security-and-Base-Image-Standard)
