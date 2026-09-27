### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-05-05 | v1.0 | 初始 MCP Server + SSE 基礎設施文檔，基於源碼掃描。 | Hermes |

---

# MCP Server + SSE 基礎設施 (MCP Server & SSE Infrastructure)

> [繁體中文 (Traditional Chinese)](#zh) | [English](#en)

---

<a id="zh"></a>

## MCP Server + SSE 基礎設施

> PAD 的模型上下文協議（MCP）基礎設施，提供標準化工具調用、外部 MCP 伺服器連接、及即時通訊能力。

### 概述

MCP 基礎設施分為三層：

1. **MCP Server 微服務** (`services/mcp_server/`)：獨立 FastAPI 服務，提供 REST API、SSE 標準協議端點、WebSocket、OAuth 認證
2. **MCP 標準協議路由** (`src/tools/`)：FastMCP SSE 路由 + 客戶端適配器 + 本地工具註冊表
3. **外部 MCP 整合層** (`src/infrastructure/mcp/`)：配置加載、安全檢查、工具包裝

```mermaid
graph TB
    subgraph "Service Layer"
        FA["FastAPI App<br/>port 8000]]"]
        WS["WebSocket<br/>Dashboard]]"]
        SSE[MCP SSE /mcp]
    end
    
    subgraph "Agent Core"
        MC["McpServer<br/>Local Tools]]"]
        CL["MCPClientAdapter<br/>Remote Connector]]"]
        LOAD["McpToolLoader<br/>Config Parser]]"]
    end
    
    subgraph "Security"
        GUARD["MCPBackgroundCheckService<br/>AST + LLM]]"]
    end
    
    FA --> MC
    FA --> WS
    FA --> SSE
    LOAD --> CL
    CL --> |SSE| EXT[External MCP]
    CL --> |Stdio| EXT
    LOAD --> GUARD
```

### 核心功能

#### 1. MCP Server (微服務)

**位置**: `services/mcp_server/src/app/__init__.py` — 892 行 FastAPI 應用

| 功能 | 說明 |
|:---|:---|
| **Lifespan 初始化** | 啟動時解析主要用戶、初始化 MarketDataService/SentinelService/NotificationService/ChannelGateway/InteractionService、啟動 Polygon 即時串流 |
| **工具註冊/調用** | REST API: `/tools/register`, `/tools/list`, `/tools/call/{name}` |
| **內建工具** | 5 個工具（股價、估值、公司資料、網路搜尋、總經指標） |
| **Agent 通訊** | `/agents/message` 跨 Agent 訊息傳遞 |
| **WebSocket** | `/api/v1/dashboard/ws` 即時儀表板，支援手動下單、審批回覆、狀態同步 |
| **OAuth 認證** | Google Login (`/api/auth/login`)，JWT Cookie 驗證 |
| **安全防護** | Secret Scrubbing Middleware（正則掃描 API Key/Token）、Rate Limiting |
| **監控** | OpenTelemetry 追蹤、Admin Metrics (`/api/admin/metrics`) |

#### 2. MCP 標準協議 SSE 路由

**位置**: `src/tools/mcp_sse_router.py` — 65 行

- 使用 `mcp.server.fastmcp.FastMCP` 實現 MCP 標準協議
- 導出 Starlette `sse_app()` 掛載於 `/mcp` 路徑
- 目前 `bridge_skills()` 和 `bridge_market_tools()` 為存根 — 工具分發仍透過 REST API

#### 3. MCP 客戶端適配器

**位置**: `src/tools/mcp_client_adapter.py` — 194 行

- **雙協議支援**: SSE (`sse_client`) 和 Stdio (`stdio_client`) 兩種連接方式
- **安全檢查**: 工具發現後經 `MCPBackgroundCheckService.verify_purpose_alignment` 驗證
- **B2C 隔離**: 每個 user_id 獨立 MCP 客戶端快取
- **效能監控**: OpenTelemetry 追蹤每次連接和工具調用的延遲

#### 4. 本地工具管理

**位置**: `src/tools/mcp_server.py` — 112 行

- `McpTool`: 工具抽象，支援 sync/async，自動從型別提示生成 JSON Schema
- `McpServer`: 工具註冊/註銷/分類查詢

#### 5. 外部 MCP 伺服器整合

**位置**: `src/infrastructure/mcp/tool_loader.py` — 78 行

- 解析 `config/mcp.json` 中的 `mcpServers` 配置
- 支援環境變數展開、SSE 或 Stdio 連接、工具包裝

#### 6. 資安背景調查

**位置**: `src/services/mcp_installation_guard.py` — 114 行

- `verify_security_clearance()`: AST 靜態分析，阻擋 eval/exec/subprocess 等危險操作
- `verify_purpose_alignment()`: LLM 驗證工具用途是否符合投資分析意圖

### 關鍵文件

| 文件 | 行數 | 說明 |
|:---|:---:|:---|
| `services/mcp_server/src/app/__init__.py` | 892 | FastAPI 主應用（lifespan、路由、認證） |
| `services/mcp_server/src/app/main.py` | 8 | uvicorn 啟動入口 |
| `services/mcp_server/src/app/state.py` | 5 | 全域服務實例字典 |
| `services/mcp_server/Dockerfile` | 54 | 多階段 Docker 建置 |
| `src/tools/mcp_sse_router.py` | 65 | FastMCP SSE 標準協議路由 |
| `src/tools/mcp_client_adapter.py` | 194 | MCP 客戶端適配器（SSE/Stdio） |
| `src/tools/mcp_server.py` | 112 | 本地工具註冊表 |
| `src/infrastructure/mcp/tool_loader.py` | 78 | 外部 MCP 配置加載 |
| `src/services/mcp_installation_guard.py` | 114 | AST + LLM 資安檢查 |
| `src/services/socket_manager.py` | 169 | WebSocket 連線管理 |

### 架構關係

- [基礎設施層](系統全景圖-System-Landscape) — 所屬層級
- [交易服務](交易服務-Trading-Services) — MCP Server 啟用 PolygonStream + Sentinel
- [哨兵與風控服務](哨兵與風控服務-Sentinel-Risk-Services) — MCP Server 運行背景哨兵評估
- [排程與通知系統](排程與通知系統-Scheduler-Notification) — MCP Server 初始化通知通道
- [其他關鍵服務](其他關鍵服務-Other-Key-Services) — MCP Server 啟動 InteractionService
- [LLM 管理服務](LLM管理服務-LLM-Infrastructure) — BackgroundCheckService 調用 LLM
- [部署層](雲端部署-Deployment-GCP-CloudRun) — Docker 部署配置

---

<a id="en"></a>

## MCP Server & SSE Infrastructure

> PAD's Model Context Protocol (MCP) infrastructure provides standardized tool invocation, external MCP server connectivity, and real-time communication capabilities.

### Overview

The MCP infrastructure is organized in three layers:

1. **MCP Server Microservice** (`services/mcp_server/`): Standalone FastAPI service with REST APIs, SSE standard protocol endpoints, WebSocket, and OAuth authentication
2. **MCP Standard Protocol Layer** (`src/tools/`): FastMCP SSE router + client adapter + local tool registry
3. **External MCP Integration Layer** (`src/infrastructure/mcp/`): Config loading, security checks, tool wrapping

```mermaid
graph TB
    subgraph "MCP Server Service"
        FA["FastAPI App<br/>port 8000]]"]
        WS["WebSocket<br/>Dashboard]]"]
        SSE[MCP SSE /mcp]
    end
    
    subgraph "Agent Core"
        MC["McpServer<br/>Local Tools]]"]
        CL["MCPClientAdapter<br/>Remote Connector]]"]
        LOAD["McpToolLoader<br/>Config Parser]]"]
    end
    
    subgraph "Security Guard"
        GUARD["MCPBackgroundCheckService<br/>AST + LLM]]"]
    end
    
    FA --> MC
    FA --> WS
    FA --> SSE
    LOAD --> CL
    CL --> |SSE| EXT[External MCP Servers]
    CL --> |Stdio| EXT
    LOAD --> GUARD
```

### Core Functions

#### 1. MCP Server (Microservice)

**File**: `services/mcp_server/src/app/__init__.py` — 892 lines FastAPI application

| Feature | Description |
|:---|:---|
| **Lifespan Init** | Resolves primary user, initializes MarketData/Sentinel/Notification/ChannelGateway/InteractionService, starts Polygon stream |
| **Tool Registry** | REST API: `/tools/register`, `/tools/list`, `/tools/call/{name}` |
| **Built-in Tools** | 5 tools (price, valuation, profile, web search, macro) |
| **Agent Comms** | `/agents/message` cross-agent message passing |
| **WebSocket** | `/api/v1/dashboard/ws` real-time dashboard: manual orders, approval replies, state sync |
| **OAuth** | Google Login via `/api/auth/*`, JWT cookie auth |
| **Security** | Secret Scrubbing Middleware, Rate Limiting |
| **Observability** | OpenTelemetry tracing, Admin Metrics |

#### 2. MCP SSE Router

**File**: `src/tools/mcp_sse_router.py` — 65 lines

- Uses `mcp.server.fastmcp.FastMCP` for standard protocol compliance
- Exports Starlette `sse_app()` mounted at `/mcp`
- `bridge_skills()` and `bridge_market_tools()` are stubs — tool dispatch still via REST

#### 3. MCP Client Adapter

**File**: `src/tools/mcp_client_adapter.py` — 194 lines

- **Dual protocol**: SSE (`sse_client`) and Stdio (`stdio_client`) connection
- **Security check**: Verified via `MCPBackgroundCheckService.verify_purpose_alignment`
- **B2C isolation**: Per-user_id MCP client caching
- **Performance**: OpenTelemetry tracing for connection and call latency

#### 4. Local Tool Management

**File**: `src/tools/mcp_server.py` — 112 lines

- `McpTool`: Tool abstraction with auto JSON Schema generation from type hints
- `McpServer`: Tool register/unregister/category filter

#### 5. External MCP Integration

**File**: `src/infrastructure/mcp/tool_loader.py` — 78 lines

- Parses `config/mcp.json` `mcpServers` configuration
- Supports SSE URL or Stdio command connection, env var expansion

#### 6. Security Background Check

**File**: `src/services/mcp_installation_guard.py` — 114 lines

- `verify_security_clearance()`: AST static analysis blocking eval/exec/subprocess
- `verify_purpose_alignment()`: LLM validation of tool purpose against investment analysis intent

### Open Questions

1. **mcp_sse_router.py bridge functions are stubs** — `bridge_skills()` and `bridge_market_tools()` are empty. Tool routing still goes through `/tools/call/{name}` REST endpoint
2. **No reconnection in MCPClientAdapter** — Cached clients never invalidate on disconnect
3. **`verify_purpose_alignment` LLM call lacks timeout** — Slow LLM response blocks tool discovery
4. **`config/mcp.json` not found** — No external MCP servers configured yet
5. **SecretScrubbingMiddleware overhead** — Captures entire response body for regex scanning