# 底層通信協議 (Agent Mesh Protocols)

> **[繁體中文 (Traditional Chinese)](#zh) | [English](#en)**

### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-04-06 | v5.0 | **v8.x 全 async 落地**：ReAct 迴圈改為 `async def run()`；Tool Call Lifecycle diagram 更新為 async；`ActionExtractorAgent` 新增（取代 Regex Parser）；`X-API-Key` 標準化認證；`ThreadPoolExecutor` bridge 說明；`asyncio.gather` 並行工具執行；`SecretRedactor` 日誌安全規範；`SettingsService` 唯一配置入口；MCP Server 容器化。 | Antigravity |
| 2026-02-18 | v4.1 | **Async & Identity Mesh**: Standardized on non-blocking notification adapters and multi-identity resolution. | Neo |
| 2026-02-07 | v1.1 | Enhanced "Tools & Skills" architecture (Local Skills + Remote MCP) | Neo |

---

<a id="zh"></a>

## 🇹🇼 底層通信協議與 Agent Mesh (v5.0 Full Async)

### 1. 通訊框架 (Communication Framework — v5.0)

| 層級 | 協定 | 說明 |
| :--- | :--- | :--- |
| **Agent 內部通訊** | `asyncio.gather` + direct call | Agent Swarm 並行執行（11 Roles）|
| **跨 Pod 通訊** | HTTP/1.1 REST（FastAPI）| MCP Server ↔ Notification 微服務 |
| **前端↔後端** | WebSocket + SSE | Next.js → FastAPI 即時串流 |
| **外部 Webhook** | HTTP + `X-API-Key` | TradingView / LINE / Telegram 回調 |
| **訊息格式** | JSON | 統一使用 Pydantic 核驗 |

### 2. 混合工具架構 (Hybrid Tool Architecture)

1. **本地技能 (Local Skills — "The Brain")**:
   - 透過 `SkillLoader` 讀取 `SKILL.md` + 自動掃描 `impl.py` 更新 Registry。
   - Agent 行程內本地執行，零網路延遲。
   - 17+ Runtime Skills（`ticker_discovery`, `position_sizing`, `evaluate_trade` 等）。

2. **MCP 微服務 (Remote MCP — "The Interface")**:
   - FastAPI 容器（`:8000`），`X-API-Key` header 認證。
   - 跨 Pod 調用；K8s 環境中與主應用分離部署。

### 3. ReAct 執行模型 (Execution Model — v5.0 Async)

Agent 透過 **async Think-Act-Observe** 迴圈自主探索：

1. **Think**: LLM 根據 Prompt 判斷是否需要工具（輸出 `CALL: tool_name({...})`）。
2. **Act**: `ActionExtractorAgent` 解析 LLM 輸出→結構化 JSON（取代 Regex Parser）。
3. **Observe**: 優先本地 Skills；若無則 Remote MCP；`asyncio.gather` 並行執行。

```mermaid
sequenceDiagram
    participant Swarm as "Agent Swarm (asyncio.gather)"
    participant AEA as "ActionExtractorAgent"
    participant Local as "Local Skills (Registry)"
    participant Remote as "MCP Server :8000"
    participant Logic as "Business Service (async)"

    Swarm->>AEA: LLM output with CALL: directives
    AEA-->>Swarm: structured JSON actions
    par Local Skill
        Swarm->>Local: execute(tool_name, args)
        Local->>Logic: await direct_call()
    and Remote MCP
        Swarm->>Remote: POST /tools/call/ (X-API-Key)
        Remote->>Logic: await service_call()
    end
    Logic-->>Swarm: JSON Result → Observations
```

### 4. 訊息結構定義 (Protocol Schemas)

#### Agent 間通訊

```json
{
  "sender": "StockAnalystAgent",
  "receiver": "CIOAgent",
  "content": "**AAPL**: Strong BUY signal (confidence: 8.5/10)...",
  "context": {
    "ticker": "AAPL",
    "user_id": "uuid-here",
    "account_id": "etoro"
  }
}
```

#### ActionExtractorAgent 輸出格式

```json
{
  "action": "BUY",
  "ticker": "AAPL",
  "confidence": 8.5,
  "reasoning": "Strong fundamentals + bullish momentum",
  "requires_approval": false
}
```

### 5. 通知協定 (Notification — Async)

`NotificationService` 是通知的唯一出口：

- **禁止**: `WorkflowService`/`SentinelService` 直接調用 LINE/SMTP API。
- **規範**: 透過 `POST http://notification:8001/api/v1/notify`（`X-API-Key` 認證），`FastAPI BackgroundTasks` 非同步執行。
- **並行**: `asyncio.gather(*send_tasks)` 同時發送至所有啟用管道。
- **格式化規則**:
  - `LineAdapter`: 去除 `**` / `__`（Flex Message 不支援 Markdown）。
  - `TelegramAdapter`: `**text**` → `<b>text</b>`（HTML parse mode）。

### 6. 安全與品質要求 (Security & Quality NFR — v5.0)

| 規範 | 說明 |
| :--- | :--- |
| **X-API-Key 認證** | MCP Server + 通知微服務所有端點標準化使用 `X-API-Key` header |
| **SecretRedactor** | 所有日誌輸出前通過 `src/utils/secret_redactor.py` 脫敏，API key pattern 匹配 → `[REDACTED]` |
| **Safe-SQL-Only** | 嚴禁 f-string SQL；所有 Raw SQL 使用 `text()` + 命名參數 |
| **SettingsService 唯一入口** | 禁止直接讀 env var 取設定（`AI_PROVIDER` env leak bug 的根源）|
| **ThreadPoolExecutor Bridge** | 在 sync context 調用 async LLM 時使用 `ThreadPoolExecutor.submit(asyncio.run, ...)`（非 `asyncio.to_thread`）|
| **HR 回饋協議** | Agent 互評（1-5 分），存入 `agent_reviews`；平均 < 3.0 觸發 Engineer Agent Prompt 重調 |

### 7. 工具集定義 (Toolset — v5.0)

| 工具名稱 | 輸入 | 執行模式 |
| :--- | :--- | :--- |
| `get_current_price` | `ticker: str` | Local/Remote |
| `get_ohlcv` | `ticker: str, days: int` | Local/Remote |
| `get_valuation` | `ticker: str` | Local/Remote |
| `web_search` | `query: str` | Local/Remote (Tavily) |
| `get_macro_indicators` | — | Local/Remote (FRED) |
| `get_portfolio` | `user_id: str, account_id: str` | Local |
| `execute_order` | `Order (obj)` | Remote (BrokerFactory, async) |
| `evaluate_trade` | `ticker, action, confidence` | Local (Runtime Skill) |
| `position_sizing` | `ticker, portfolio_nlv` | Local (Runtime Skill) |
| `ticker_discovery` | `query: str` | Local (Runtime Skill) |

### 8. 成功指標 (Success Metrics)

- **工具調用成功率**: > 99.5%
- **注入漏洞**: 0（`bandit` SAST 保證）
- **CI 通過率**: 964 tests / 0 failures（v9.0）
- **async 覆蓋率**: 100%（所有服務 `async def run()`）

---

<a id="en"></a>

## 🇺🇸 Agent Mesh Protocols (v5.0)

### Key v5.0 Changes

| Change | Detail |
|:---|:---|
| Full async ReAct | All agent `run()` methods are `async def`; `asyncio.gather` parallel swarm |
| `ActionExtractorAgent` | Replaces Regex parser; outputs structured JSON trade actions |
| `X-API-Key` | All MCP + notification endpoints required this header |
| `SecretRedactor` | All logs scrubbed before output |
| `ThreadPoolExecutor` bridge | Safe sync→async bridge for `MemoryDistillationService` |
| MCP containerized | Separate K8s pod (`:8000`) from main app |

## 🔗 Bidirectional Links

- **Architecture**: [System Landscape](系統全景圖-System-Landscape)
- **Agent Protocol**: [Agent Swarm Protocol](代理人戰略協定-Agent-Swarm-Protocol)
- **DB Design**: [Database Standards](資料庫設計與代碼規範-Database-Git-Standards)
- **Security**: [Security & Base Image Standard](資安管理與基礎映像檔規範-Security-and-Base-Image-Standard)
- **Notification**: [Omni-Channel Adapter Standards](全通路適配器規範-Omni-Channel-Adapter-Standards)
