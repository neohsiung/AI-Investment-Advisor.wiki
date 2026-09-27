# 設計模式全集 (Design Patterns Compendium)

> **[繁體中文 (Traditional Chinese)](#zh) | [English](#en)**

### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-04-06 | v2.0 | **重整合併**：將 7 個獨立設計模式文件（Factory、Repository、DI、Template Method、Adapter、Strategy、Swarm）與導讀合併為單一完整文件。更新至 v9.0 Async 架構標準。 | Antigravity |
| 2026-04-06 | v1.5 | v8.x async 更新：Template Method 全 async、Rule #10 SQL 合規確認 | Antigravity |
| 2026-02-20 | v4.5 | Document audit and history alignment | Neo |

---

<a id="zh"></a>

## 🇹🇼 架構願景與模式導讀 (Intro & ADR Overview)

本手冊記錄我們選用各設計模式的核心動機（Architecture Decision Records，ADR），以及在 v9.0 非同步架構下的正確實作方式。

### 核心架構決策總表 (ADR Index)

| ADR | 模式 | 問題 | 決策 | 代價 |
| :--- | :--- | :--- | :--- | :--- |
| **ADR-001** | Repository | SQL 散落各處，難以單元測試 | 抽象介面隔離 DB 方言 | 增加介面代碼量 |
| **ADR-002** | Dependency Injection | 強耦合，無法 Mock | 建構子注入 | 捨棄單例換靈活性 |
| **ADR-003** | Template Method | Daily/Weekly Workflow 重複 >60% | `BaseWorkflow` 定義非同步骨架 | 子類別必須遵守骨架 |
| **ADR-004** | Factory | Agent/Broker 初始化分散複雜 | 統一 AgentFactory/BrokerFactory | 新增 Factory 類型管理 |
| **ADR-005** | Adapter | 異質 API（LINE、Email、券商）難以替換 | IChannelAdapter / IBroker 介面 | 為每個外部 API 寫 Adapter |
| **ADR-006** | Strategy | CSV/PDF/URL 解析邏輯迥異 | 可插拔 Strategy 類別 | 需管理多個 Strategy |
| **ADR-007** | Tiered Compute (Swarm) | 不同任務對模型速度/深度需求不同 | Fast/Smart/Advanced 3 層路由 | Orchestrator 複雜度 |
| **ADR-008** | Dynamic Heuristics | 硬編碼門檻無法自適應市場 | DB 驅動動態閾值（SettingsService） | — |

---

## 📐 Pattern 1 — 工廠模式 (Factory Pattern / ADR-004)

> **問題**: Agent/Broker/Memory 建構邏輯複雜且分散，難以維護。

### 設計動機

每個 Agent（Momentum、Macro、CIO）都有複雜且重疊的初始化邏輯（Prompt 路徑、Cache 設定、DB 連線）。`AgentFactory` 將這些瑣事封裝在單一位置。

### Good vs. Bad

```python
# ❌ Before: 手動分散創建 (散落在 WorkflowService)
agent = MomentumAgent(
    name="Momentum",
    prompt_path="prompts/momentum.txt",
    user_id=uid,
    repo=SqliteRepo()
)

# ✅ After: 透過工廠統一生產 (src/agents/factory.py)
agent = AgentFactory.create_momentum_agent(user_id=uid, account_id=account_id)
broker = BrokerFactory.get_broker(broker_name)
```

> [!TIP]
> **DB 配置注入**：Factory 自動將 `user_id` + `account_id` 注入 Agent，確保正確讀取 `SettingsService`，**禁止** fallback 到 `os.environ`。

### NFR

- **並行安全**：`AgentFactory` 必須執行緒安全，高並發下不重複加載 Prompt 文件。
- **實例化延遲**：Sub-10ms instantiation。

---

## 🗄️ Pattern 2 — 存儲庫模式 (Repository Pattern / ADR-001)

> **問題**: 業務邏輯夾雜 SQL，無法單元測試，也無法切換 DB。

### 設計動機

建立 `AsyncBaseRepository` 抽象介面，定義 `fetch/execute` 行為，讓 Agent 視資料庫為記憶體集合。

### Good vs. Bad

```python
# ❌ Before: 直接耦合 SQL (v7.x)
def get_config(self):
    return self.db.execute("SELECT * FROM settings").fetchone()

# ✅ After: asyncpg Raw SQL (Rule #10 合規)
class SettingsRepository(AsyncBaseRepository):
    async def get_setting(self, user_id: str, key: str, account_id: str) -> str | None:
        return await self.fetchrow(
            "SELECT value FROM settings WHERE user_id = $1 AND key = $2 AND account_id = $3",
            user_id, key, account_id
        )
```

> [!IMPORTANT]
> **v9.0 強制規定**
> - **Rule #10 (Safe-SQL-Only)**：所有 Raw SQL 強制使用 `$1, $2` 占位符。嚴禁 f-string 拼接。CI `bandit B608` 掃描零容忍。
> - **SettingsService 唯一入口**：禁止直接注入 `SettingsRepository`（歷史根因：繞過快取導致 MCP Server ImportError）。
> - **PostgreSQL Only**：SQLite 已在 v4.2 移除。本地開發使用 Docker Compose PostgreSQL。

### NFR

- **ACID**：複雜批次操作必須透過 Repository 封裝事務，失敗即 Full Rollback。
- **Mock 隔離**：CI 中使用 `mocker.patch("src.infrastructure.database.check_db_connection", return_value=True)` 取代真實 DB。

---

## 💉 Pattern 3 — 依賴注入 (Dependency Injection / ADR-002)

> **問題**: Agent 內部手動 `new` Repository → 強耦合，無法單元測試。

### Good vs. Bad

```python
# ❌ Before: Hardcoded 相依
class SentinelAgent:
    def __init__(self):
        self.repo = PostgresRepo()  # 無法在測試時替換

# ✅ After: 建構子注入 (src/agents/base_agent.py)
class SentinelAgent(BaseAgent):
    def __init__(self, repo: IRepository | None = None):
        self.repo = repo or PostgresRepo()
```

```python
# 測試時注入 Mock
agent = SentinelAgent(repo=AsyncMock(spec=IRepository))
```

### UML

```mermaid
classDiagram
    class BaseAgent {
        +repo: IRepository
        +__init__("repo: IRepository)))")
    }
    class IRepository {
        <<interface>>
        +fetchrow()
        +execute()
    }
    class PostgresRepo {
        +fetchrow()
        +execute()
    }
    class AsyncMockRepo {
        +fetchrow()
        +execute()
    }
    BaseAgent --> IRepository : 依賴
    PostgresRepo ..|> IRepository : 實作
    AsyncMockRepo ..|> IRepository : 模擬(測試)
```

### NFR

- **測試隔離**：核心業務測試嚴禁任何 I/O 行為。
- **覆蓋率目標**：DI 正確後，核心決策模組測試覆蓋率 > 85%。
- **CI 速度**：100+ 單元測試在 3 秒內完成。

---

## 🦴 Pattern 4 — 樣板方法 (Template Method / ADR-003)

> **問題**: DailyWorkflow 與 WeeklyWorkflow 重複代碼率 > 60%。

### Good vs. Bad

```python
# ❌ Before: 邏輯複製 + 同步阻塞
class DailyWorkflow:
    def run(self):
        # 初始化、資料抓取、報告發送（與 Weekly 完全重複）
        pass

# ✅ After: 非同步樣板繼承 (src/services/workflow_service.py)
class BaseWorkflow:
    async def run(self, user_id: str, account_id: str) -> dict:
        """Async template: prepare → execute → synthesize → report"""
        ctx = await self.prepare(user_id, account_id)
        raw = await self.execute_specific(ctx)      # 子類別實作
        synthesis = await self.synthesize_results(ctx, raw)  # Progressive Debate
        return await self.report(ctx, synthesis)
```

> [!IMPORTANT]
> **v9.0 強制要求**：
> 1. 所有工作流的 `run()` **必須為 `async def`**
> 2. `user_id` + `account_id` 從入口邊界傳入；禁止在內部讀取 `os.environ` 或 global state
> 3. `SettingsService` 管理所有排程頻率、模型選擇設定

### NFR

- **Resilience**：核心樣板包含 Retry 機制（`@trace_external_call`）。
- **可觀測性**：每個樣板步驟自動產生結構化日誌（Trace ID 流轉）。
- **多租戶**：`user_id` + `account_id` 必須是所有子類別 `run()` 的必填參數。

---

## 🔌 Pattern 5 — 適配器模式 (Adapter Pattern / ADR-005)

> **問題**: 系統需對接多個異質管道（LINE、Email、Web）與券商（eToro、Futu、IBKR），每個 API 格式迥異。

### Good vs. Bad

```python
# ❌ Before: 核心邏輯感知具體管道 (Hardcoded)
if channel == "line":
    line_bot.send_flex(msg)
elif channel == "email":
    smtp_client.send(msg)

# ✅ After: 透過介面調用 (src/services/notification_service.py)
await notification_service.notify_all(title, content, account_id=account_id)
# 內部自動分發至 LineAdapter / EmailAdapter / WebhookAdapter
```

### 主要實作案例

| 介面 | 實作 | 用途 |
| :--- | :--- | :--- |
| `IChannelAdapter` | `LineBotAdapter`, `EmailAdapter`, `WebhookAdapter` | 全通路通知 |
| `IBroker` | `EtoroAdapter`, `FutuAdapter`, `IBKRAdapter` | 券商整合 |
| `CouncilAgentAdapter` | 包裝多人辯論為單一 Agent 介面 | Council 統一介面 |

> [!TIP]
> 新增 Slack 管道時，只需新增 `SlackAdapter` 並實作 `send_alert` 介面，**完全無須修改 `SentinelService`**。

---

## 🔀 Pattern 6 — 策略模式 (Strategy Pattern / ADR-006)

> **問題**: CSV/PDF/URL 多種資料來源解析邏輯迥異，難以在單一函數中維護。

### Good vs. Bad

```python
# ❌ Before: 巨大 If-Else (Mega-function)
def ingest(file):
    if file.endswith(".csv"):
        # 30 lines of CSV logic
    elif file.endswith(".pdf"):
        # 50 lines of PDF/OCR logic

# ✅ After: 策略分發 (src/data/ingestors/factory.py)
strategy = IngestorFactory.get_strategy(file_type)
await strategy.process(file, account_id=account_id)
```

### 主要案例：LLM Tier Router

```python
# 介面
class ITierRouter:
    def select_tier(self, context: RoutingContext) -> str: ...

# 策略實作
class CouncilTierRouter(ITierRouter):   # 情境感知：自動選擇 Fast/Smart/Advanced
class FixedTierRouter(ITierRouter):     # 固定模式：測試用途

# 注入
council_service = CouncilService(tier_router=CouncilTierRouter())
```

---

## 🤖 Pattern 7 — 智能體集群 (Swarm Patterns / ADR-007)

> **問題**: 單一 Agent 存在幻覺風險；串行分析太慢且無法應對黑天鵝事件。

### 三階層並發架構 (3-Tier Concurrency Engine)

```python
# src/agents/orchestrators/swarm_orchestrator.py
async def orchestrate(tickers: list[str], account_id: str) -> dict:
    # 三層並行
    fast_task = asyncio.create_task(sentinel_agent.scan(tickers, account_id))
    smart_task = asyncio.create_task(council_service.analyze(tickers, account_id))
    advanced_task = asyncio.create_task(deep_agent.reason(tickers, account_id))

    fast_result, smart_result, advanced_result = await asyncio.gather(
        fast_task, smart_task, advanced_task, return_exceptions=True
    )

    # Fast Tier CRITICAL → 立即 preempt
    if fast_result.get("level") == "CRITICAL DANGER":
        return await emergency_handler.handle(fast_result, account_id)

    return synthesize(fast_result, smart_result, advanced_result)
```

| Tier | 回應時間 | 負責 Agent | 觸發 |
| :--- | :---: | :--- | :--- |
| **Fast ⚡** | 1~2 秒 | `SentinelAgent` | 永遠觸發，CRITICAL 可 preempt |
| **Smart 🧠** | 3~4 秒 | `CouncilService` | 常規決策分析 |
| **Advanced 🚀** | 5+ 秒 | `DeepReasoningAgent` | 複雜估值、長篇推論 |

### 評議會共識機制 (Council Consensus)

```
Step 1: Parallel Analysis → 多專家 Agent 同步執行（Macro、Momentum、Value）
Step 2: Debate           → 專家互相審核觀點，交叉辯論
Step 3: Consensus        → CIO Agent 匯整證據鏈，產生最終決策
```

### Map-Reduce 持倉分析

```python
# 50+ 持倉並行分析
chunks = [tickers[i:i+10] for i in range(0, len(tickers), 10)]
results = await asyncio.gather(*[
    analyze_chunk(chunk, account_id) for chunk in chunks
], return_exceptions=True)
final_report = reduce_reports([r for r in results if not isinstance(r, Exception)])
```

---

<a id="en"></a>

## 🇺🇸 Design Patterns Compendium (Summary)

| Pattern | Problem | Solution | Key File |
| :--- | :--- | :--- | :--- |
| Factory | Complex scattered init logic | `AgentFactory`, `BrokerFactory` | `src/agents/factory.py` |
| Repository | SQL mixed with business logic | `AsyncBaseRepository` + Raw SQL | `src/repositories/` |
| DI | Hardcoded dependencies | Constructor injection | `src/agents/base_agent.py` |
| Template Method | >60% duplicated workflow code | `BaseWorkflow.async run()` | `src/services/workflow_service.py` |
| Adapter | Heterogeneous APIs (LINE/Email/Broker) | `IChannelAdapter`, `IBroker` | `src/adapters/` |
| Strategy | Multiple ingest formats + LLM routing | Pluggable `ITierRouter` / `BaseIngestor` | `src/data/ingestors/` |
| Swarm | Single LLM hallucination + serial bottleneck | 3-Tier async + Council debate | `src/agents/orchestrators/` |

### v9.0 Universal Rules

1. All methods in Service/Agent/Repository layers **must be `async def`**
2. All SQL uses **`$1, $2` parameterized queries** (Rule #10 — CI enforced)
3. All sensitive configs via **`SettingsService.get(user_id, key)`** (no `os.environ`)
4. All cross-tenant queries **must include `account_id`**

## 🔗 Bidirectional Links

- **Standards**: [資料庫設計與代碼規範](資料庫設計與代碼規範-Database-Git-Standards)
- **Architecture**: [系統全景圖](系統全景圖-System-Landscape)
- **Sentinel**: [哨兵與評議會架構](哨兵與評議會架構-Sentinel-Council-Architecture)
- **Security**: [安全強化指南](安全強化指南-Security-Hardening-Guide)
- **Async**: [非同步遷移筆記](非同步遷移筆記-Async-Migration-Guide)
- **Testing**: [測試與外部服務整合](測試與外部服務整合-Testing-External-Services)
- **Service Layer**: [服務層開發指南](服務層開發指南-Service-Layer-Blueprints)
