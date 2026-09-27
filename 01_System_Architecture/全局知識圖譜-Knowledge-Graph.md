---
type: knowledge-graph-index
tags: [pad, knowledge-graph, architecture]
version: 1.1.0
created: 2026-05-03
updated: 2026-05-05
---

# 全局知識圖譜 (Knowledge Graph)

> PAD 專案源碼理解的全局地圖，由 Hermes Agent 動態維護
> 最後推進: P5.2 KG Health Check + 待釐清事項統整 ✅

---

## 🌐 圖譜概覽 (Graph Overview)

```mermaid
graph TB
    subgraph "P0: 專案輪廓"
        PO["專案概覽<br/>pad-project-overview]]"]
    end
    
    subgraph "P1: 資料層"
        DL["資料層<br/>pad-data-layer]]"]
        ORM["ORM Models<br/>x34]]"]
        REPO["Repositories<br/>x21]]"]
        PROV["Data Providers<br/>x9 + Ingestors]]"]
    end
    
    subgraph "P2: Agent 層"
        AL["Agent 層<br/>pad-agent-layer]]"]
        BA["Base Agent<br/>+ Factory]]"]
        AA["分析 Agents<br/>x7]]"]
        DA["決策 Agents<br/>CIO/Engineer/Council]]"]
        SW["Scout+Swarm<br/>pad-scout-swarm-system]]"]
        SK["20 Skills<br/>pad-agent-skills]]"]
    end
    
    subgraph "P3: 服務層"
        SL["服務層<br/>pad-service-layer]]"]
        TS["Trading<br/>Services]]"]
        RS["Risk +<br/>Sentinel]]"]
        SCH["Scheduler +<br/>Notification]]"]
        CIS["Other ~30<br/>Services]]"]
    end
    
    subgraph "P4: 基礎設施層"
        IL["基礎設施層<br/>pad-infrastructure-layer]]"]
        LLM["LLM 路由<br/>18 files]]"]
        MEM["三層記憶系統<br/>pad-memory-system]]"]
        MCP["MCP Server<br/>+ SSE]]"]
        CH["通知通道<br/>x9]]"]
        APIEP["API Endpoints<br/>+ Dashboard]]"]
    end
    
    subgraph "P5: 部署層"
        DEPL["部署層<br/>pad-deployment-layer]]"]
        DOCKER["Docker<br/>10+ containers]]"]
    end
    
    subgraph "P5: 全局圖"
        DF["全局資料流圖<br/>pad-data-flow-map]]"]
    end
    
    PO --> DL
    PO --> AL
    PO --> SL
    PO --> IL
    PO --> DEPL
    
    DL --> ORM
    DL --> REPO
    DL --> PROV
    
    AL --> BA
    AL --> AA
    AL --> DA
    AL --> SW
    AL --> SK
    
    SL --> TS
    SL --> RS
    SL --> SCH
    SL --> CIS
    
    IL --> LLM
    IL --> MEM
    IL --> MCP
    IL --> CH
    IL --> APIEP
    
    PROV --> AA
    REPO --> TS
    ORM --> REPO
    BA --> AA
    BA --> DA
    BA --> SW
    BA --> SK
    DA --> TS
    AA --> DA
    SCH --> RS
    SCH --> TS
    SW --> AA
    SK --> AA
    TS --> APIEP
    RS --> APIEP
    LLM --> AA
    LLM --> DA
    MCP --> APIEP
    MEM --> AA
    MEM --> DA
    PO -.-> DF
    DF -.-> SL
    DF -.-> AL
```

---

## 📋 已建立的 KG 頁面 (Established Pages)

| 頁面 | 類型 | 狀態 | 說明 |
|:---|:---|:---:|:---|
| [pad-project-overview] | project | ✅ | 專案總覽 |
| [pad-data-layer] | architecture-layer | ✅ | 資料層 (ORM + Repos + Providers) |
| [pad-orm-models] | data-model | ✅ | ORM Models (34 tables) |
| [pad-repositories] | repository | ✅ | Repository 層 (21 repos) |
| [pad-data-providers-ingestors] | data-provider | ✅ | 9 個 MarketData Provider + Ingestor 策略 |
| [pad-agent-layer] | architecture-layer | ✅ | Agent 層 (12 core agents + 20 skills + swarm) |
| [pad-agent-skeleton] | pad-agent-subpage | ✅ | BaseAgent + Factory + AgentLoop + ContextAssembler + WAL |
| [pad-analysis-agents] | pad-agent-subpage | ✅ | 7 個分析型 Agent + 3 Swarms + Strategies + SkillRouter |
| [pad-decision-agents] | pad-agent-subpage | ✅ | CIO/Engineer/Council/Evaluator/AlphaEngineer |
| [pad-scout-swarm-system] | pad-agent-subpage | ✅ | Scout (SensoryAgent) + Swarm (3 swarms, 2 orchestrators) |
| [pad-agent-skills] | pad-agent-subpage | ✅ | 20 Skills + 3 meta-modules (8 categories) |
| [pad-service-layer] | architecture-layer | ✅ | 服務層 (~50 services, 5 categories) |
| [pad-trading-services] | concept | ✅ | EtoroService + ATS + IBKR + BrokerFactory |
| [pad-sentinel-risk-services] | pad-service-subpage | ✅ | SentinelService + RiskKeyword + PortfolioGuard |
| [pad-service-llm-infrastructure] | concept | ✅ | LLM 4-Tier Router + Gateway + Provider |
| [pad-scheduler-notification-system] | pad-module | ✅ | Scheduler + Notification (7 channels) |
| [pad-other-key-services] | service | ✅ | ~30 services — Workflow, Council, Analytics, etc. |
| [pad-infrastructure-layer] | architecture-layer | ✅ | LLM/Memory/MCP/Celery/通知通道 |
| [pad-mcp-sse-infrastructure] | infrastructure | ✅ | MCP Server + SSE (P4.1) |
| [pad-memory-system] | subsystem | ✅ | 三層認知記憶系統 (P4.2) |
| [pad-api-endpoints-dashboard] | subsystem | ✅ | API Endpoints & Dashboard Router (P4.3) |
| [pad-deployment-layer] | architecture-layer | ✅ | Docker Compose + 微服務部署 |
| [pad-data-flow-map] | architecture-diagram | ✅ | 全局資料流圖 (P5.1) |

---

## 🔗 跨頁面連結狀態 (Cross-Page Links)

| 來源頁面 | 連結到 | 類型 |
|:---|:---|:---|
| pad-infrastructure-layer | pad-mcp-sse-infrastructure | contains |
| pad-infrastructure-layer | pad-memory-system | contains |
| pad-infrastructure-layer | pad-api-endpoints-dashboard | contains |
| pad-infrastructure-layer | pad-data-flow-map | refers_to |
| pad-deployment-layer | pad-mcp-sse-infrastructure | deploys |
| pad-project-overview | pad-api-endpoints-dashboard | contains |
| pad-project-overview | pad-mcp-sse-infrastructure | contains |
| pad-project-overview | pad-memory-system | contains |
| pad-project-overview | pad-data-flow-map | contains |
| pad-data-flow-map | pad-project-overview | part_of |
| pad-data-flow-map | pad-service-layer | refers_to |
| pad-data-flow-map | pad-agent-layer | refers_to |

---

## 推進狀態 (Progress)

| Phase | Tasks | ✅ Done | ⏳ Pending |
|:---|:---:|:---:|:---:|
| P0: 專案輪廓 | 2 | 2 | 0 |
| P1: 資料層 | 3 | 3 | 0 |
| P2: Agent 層 | 5 | 5 | 0 |
| P3: 服務層 | 5 | 5 | 0 |
| P4: 基礎設施層 | 3 | 3 | 0 |
| P5: 全局整合 | 3 | 2 | 1 |
| **Total** | **21** | **20** | **1** |

---

> 最後更新: 2026-05-05 | ✅ P5.2 KG Health Check + 待釐清事項統整 done | 下一輪: P5.3 Final Report 全局知識圖譜產出

## Health Check Summary

| Metric | Value | Status |
|:---|:---:|:---:|
| Brain Score | 82/100 | ✅ |
| Page Count | 25 (21 PAD) | ✅ |
| PAD Orphans | 0 (fixed) | ✅ |
| Dead Links | 0 | ✅ |
| Embed Coverage | ~89% (job submitted) | 🔄 |
| Cross-Page Links | 12 (newly added) | ✅ |