### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-05-03 | v1.0 | 初始專案輪廓建構，基於原始碼掃描與 Wiki 現有文檔萃取。 | Hermes |

---

# 專案輪廓 (Project Profile)

> [繁體中文 (Traditional Chinese)](#zh) | [English](#en)

---

<a id="zh"></a>

## 🇹🇼 專案定位 (Project Positioning)

**PAD (Portfolio Advisor Dashboard)** — 前身名為 AI Investment Advisor — 是一個模仿頂級對沖基金大腦架構的自動化量化投資平台。系統透過搭載 **9+ Agent Swarm** 與獨家的 **碎形辯論 (Fractal Debate)** 演算法，自主掃描全球市場異質數據，執行多層並發決策，並無縫整合至全通路行自動對沖防禦。

### 核心價值主張

> 生產就緒 (Production-Ready)、企業級 (Enterprise-Grade) 的 SaaS 智能體協作平台
> 具備：多租戶 (Multi-Tenant)、即時防護、自動化交易執行、成本可控的多元模型調度

```mermaid
graph TD
    subgraph "PAD 核心能力"
        A[全球市場掃描] --> B[多 Agent 碎形辯論]
        B --> C[CIO 綜合決策]
        C --> D[自動化交易執行]
        D --> E[全通路通知]
    end
    
    A -.-> F[Polygon/FMP/FRED/Tiingo...]
    B -.-> G[7+ 專業分析 Agent]
    D -.-> H[eToro Bridge]
    E -.-> I[LINE/Telegram/Email]
    
    style A fill:#4a90d9,color:#fff
    style B fill:#7b68ee,color:#fff
    style C fill:#e67e22,color:#fff
    style D fill:#27ae60,color:#fff
    style E fill:#e74c3c,color:#fff
```

### 技術棧 (Technology Stack)

| 層級 | 技術 | 用途 |
|------|------|------|
| **語言** | Python 3.11 / TypeScript | 後端 / Next.js 前端 |
| **後端框架** | FastAPI | MCP Server（統一中樞） |
| **前端** | Streamlit + Next.js | Dashboard + PWA |
| **排程** | Celery + APScheduler | 非同步任務與定時排程 |
| **資料庫** | PostgreSQL 16 (pgvector) | 結構化資料 + 向量檢索 |
| **快取/隊列** | Redis 6.2+ | 語義緩存 + 工作隊列 |
| **可觀測性** | OpenTelemetry + SigNoz | 分散式追蹤與監控 |
| **LLM 供應** | OpenRouter / Ollama / NIM | 4-Tier 多提供商路由 |
| **容器化** | Docker Compose | 開發與生產部署 |
| **券商 API** | eToro (動態發現) / IBKR (規劃中) | 交易執行 |

### 專案亮點 (Key Highlights)

- **微型大腦演化 (OpenClaw)**: 九大 Agent 具備專屬 Workspace 與 WAL 協議，終結高長度財報推論斷片現象
- **智能進化集群 (Swarm Intelligence)**: CIO 領銜多代理人碎形辯論，消除模型幻覺
- **全域自動防禦 (Auto-Defense)**: Sentinel 全維度掃描，觸發結構化 `[CONVINCING_ACTION]` 避險
- **機構級風控 (Institutional Risk)**: 整合通膨與 VIX 的動態現金比例
- **QMD 混合檢索**: BM25 + 時間衰減的 PostgreSQL/Redis 架構

---

<a id="en"></a>

## 🇺🇸 Project Profile

**PAD (Portfolio Advisor Dashboard)** — formerly known as AI Investment Advisor — is an automated quantitative investment platform architected to mirror the central nervous system of a top-tier hedge fund. Powered by a **9+ Agent Swarm** and an exclusive **Fractal Debate** algorithmic framework, the system autonomously ingests heterogeneous global market data, executing multi-tier concurrent decisions, and seamlessly deploys millisecond-precision Auto-Hedging across omni-channel platforms.

### Core Value Proposition

> Production-ready, enterprise-grade SaaS agent collaboration platform
> Multi-tenant, real-time defense, automated trade execution, cost-optimized multi-model orchestration

```mermaid
graph LR
    subgraph "AI Tiers (v9.0)"
        A["Advanced 🚀]]]"] -->|Deep Analysis| LLMA["GPT-4o / Claude 3.5]]]"]
        B["Smart 🧠]]]"] -->|Debate & Logic| LLMB["Gemini 1.5 Pro]]]"]
        C["Fast ⚡]]]"] -->|Formatting| LLMC["GPT-4o-mini]]]"]
    end
    
    subgraph "Data Tiers"
        Hot["Hot 🔥]]]"] --> RD["Redis - Semantic Cache]]]"]
        Warm["Warm ☀️]]]"] --> PG["Postgres - Structured]]]"]
        Cold["Cold ❄️]]]"] --> FS["File System - Reports]]]"]
    end
```

### Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Language** | Python 3.11 / TypeScript | Backend / Next.js Frontend |
| **Framework** | FastAPI | MCP Server (Central Hub) |
| **Frontend** | Streamlit + Next.js | Dashboard + PWA |
| **Scheduling** | Celery + APScheduler | Async tasks & cron jobs |
| **Database** | PostgreSQL 16 (pgvector) | Structured data + Vector search |
| **Cache/Queue** | Redis 6.2+ | Semantic cache + Work queue |
| **Observability** | OpenTelemetry + SigNoz | Distributed tracing & monitoring |
| **LLM** | OpenRouter / Ollama / NIM | 4-Tier multi-provider routing |
| **Container** | Docker Compose | Dev & Production deployment |
| **Broker** | eToro (dynamic) / IBKR (planned) | Trade execution |

### Architecture Overview

```mermaid
graph TD
    User((User)) <-->|Bilingual Chat| DASH["Streamlit Dashboard]]]"]
    DASH <-->|Auth Redirect| HUB["FastAPI Auth Hub]]]"]
    DASH <--> WF["WorkflowService]]]"]
    
    subgraph "Intelligent Core"
        CIO["CIO Agent]]]"] <--> COUNCIL{Council}
        CIO -->|Decompose| SUB["7 Specialized Agents]]]"]
        SUB -->|Feedback| ENG["Engineer Agent<br/>Auto Optimize]]]"]
        S["🦅 Sentinel<br/>5D Radar]]]"] --> SA["Sentinel Agent<br/>Prioritizer]]]"]
        SA --> COUNCIL
    end

    subgraph "Data & Memory"
        PG["PostgreSQL + pgvector]]]"]
        RD["Redis Cache]]]"]
        MEM["Adaptive Memory]]]"]
    end

    WF --> CIO
    CIO <--> PG
    CIO <--> RD
    
    subgraph "Execution"
        ATS["AutomatedTradingService]]]"]
        BF["BrokerFactory]]]"]
        NS["NotificationService]]]"]
    end
    
    COUNCIL --> ATS
    ATS --> BF
    COUNCIL --> NS
```

### Key Links

- [系統全景圖 (詳細 C4 架構)](系統全景圖-System-Landscape)
- [架構哲學](架構哲學-Architectural-Philosophies)
- [五階段非同步管線](五階段非同步管線-5-Stage-Pipeline)
- [Agent Playbook (維運手冊)](../Agent-Playbook)