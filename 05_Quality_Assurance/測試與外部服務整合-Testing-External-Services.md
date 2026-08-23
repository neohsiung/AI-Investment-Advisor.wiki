# 測試與外部服務整合 (Testing & External Services)

> **[繁體中文 (Traditional Chinese)](#zh) | [English](#en)**

### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-08-23 | v7.0 | **新增 §1.0 CI 契約**：記錄 CI 曾長期掛在 collection error（exit 2，測試一個都沒跑，log 裡的覆蓋率是中斷後的假數字），根因是 CI 用 `uv pip install -r pyproject.toml` 重新 resolve、忽略 `uv.lock`；以及 coverage gate 訂在 66% 的理由。 | Claude Opus 5 |
| 2026-04-06 | v6.0 | **v8.x 全非同步化里程碑**：964 tests / 0 failures；`@pytest.mark.asyncio` 全面採用；`AsyncMock` 標準化；`AI_PROVIDER` env-leak 修復；`google_auth_oauthlib` lazy-load；`AsyncBaseRepository` health-check mock；Python 3.11 only CI matrix；Ubuntu 24.04 Playwright 修復；新增 FinancialData.Net、Groq Whisper 外部服務。 | Antigravity |
| 2026-03-22 | v5.5 | **CI 優化**：增量測試 + Bandit scoping，pre-commit < 30s。 | Antigravity |
| 2026-03-20 | v5.3 | **eToro Reverse Resolution**：新增 unknown ID 探索測試。 | Antigravity |
| 2026-03-01 | v5.0 | **Tech Stack Modernization**：升級 OTel 1.39.1；移除 `futu-api`。 | Antigravity |
| 2026-02-21 | v3.7 | 遷移至原生 `pytest-asyncio` 標準，消除 coroutine warnings。 | Neo |
| 2024-01-04 | v1.0 | Initial Release. | Neo |

---

<a id="zh"></a>

## 🇹🇼 測試與外部服務整合指南 (v6.0 — Async-First)

### 1.0 CI 契約 (What CI Actually Guarantees)

> [!CAUTION]
> **綠色的 CI log 不等於測試跑過。**
> 到 2026-08-20 為止，CI 長期掛在 **collection error**（缺 `httpx_sse`）—— pytest 以 **exit 2**
> 結束，**一個測試都沒有執行**，而 log 裡印出的 22.69% 是中斷後的假數字。

根因：CI 用 `uv pip install -r pyproject.toml` **重新 resolve 依賴、忽略 `uv.lock`**，
而 `httpx-sse` 只是 `mcp` 的傳遞依賴，resolve 出來的組合裡沒有它。

修法與現行契約：

| 項目 | 現況 |
| :--- | :--- |
| 傳遞依賴 | `httpx-sse` 與 `alembic` 改為**明確宣告**（後者原本只靠 `dspy → optuna` 傳進來） |
| Coverage gate | `--cov-fail-under=65`，實測 **68%**。目標訂 66% 而非 65% 是因為 **CI 跑 3.11 而本機是 3.10**，兩者覆蓋率會有幾個百分點的差 |
| CI 的 PostgreSQL | 改用 `pgvector/pgvector:pg16` —— baseline migration 第一件事就是 `CREATE EXTENSION "vector"` |
| Migration | CI 會對空資料庫實跑 `alembic upgrade head` 再 `alembic check`（見 [資料庫設計與代碼規範 §1.2](資料庫設計與代碼規範-Database-Git-Standards)） |

**選測試的標準是「什麼會無聲壞掉」**，不是追覆蓋率數字：webhook parser（每個入站整合的必經之路）、
telegram webhook（未認證的公開端點，`/pause` 操作真實帳戶的交易總開關）、
dedup/lock 閘門（兩者都刻意 fail-open）、dashboard 認證、回測引擎（升級閘門拿它的結果當依據）。

> 寫這批測試時挖出兩個真 bug：`/api/dashboard/health` 因為 import 了不存在的名稱
> （`tasks.py` 匯出的是 `app`），ImportError 被 except 接住而**無條件回 503**；
> 另有四行無法到達的複製貼上死碼。這正是「無聲壞掉」的樣子。

---

### 1. 測試策略 (Testing Strategy)

#### 1.1 測試金字塔 (Testing Pyramid)

遵循 **Unit > Integration > E2E** 原則，確保反饋迴圈效率：

- **Unit Tests (70%)**: 單一函數/類別，**嚴格 Mock** 所有依賴 (DB/Network)。速度 < 0.1s。
- **Integration Tests (20%)**: 模組間交互 (Service + Repository)，使用 SQLite 記憶體或受控 Mock。
- **E2E Tests (10%)**: 關鍵路徑 Smoke Tests，模擬完整流程。

#### 1.2 非同步測試標準 (Async Testing Standard — v8.x)

> [!IMPORTANT]
> **v8.x 全面遷移至 `asyncio` 模式**，所有涉及 async 元件的測試必須遵守以下規範。

**基本模式**:

```python
import pytest
from unittest.mock import AsyncMock, patch

@pytest.mark.asyncio
async def test_agent_run():
    """標準 async test 模式"""
    agent = MyAgent(user_id="test_user")
    agent.run = AsyncMock(return_value="report content")
    
    result = await agent.run(context)
    
    agent.run.assert_called_once()
    assert result == "report content"
```

**關鍵規則**:

| 規則 | 正確 | 錯誤 |
| :--- | :--- | :--- |
| async 函數 mock | `AsyncMock` | `MagicMock`（會回傳 coroutine 而非結果）|
| async test wrapper | `@pytest.mark.asyncio` | 忘記標記，導致 coroutine 未 await |
| 並行 dispatch | `asyncio.gather(...)` | `mock.call_count` 手動計數 |
| 清理 tasks | `task.cancel() + await task` | 僅 cancel 未 await，留下孤兒 loop |

**已修復的重大 async 問題 (v8.x)**:

```python
# ❌ 舊模式（v7.x 前）— WorkflowService 類似問題
result = translator._call_real_llm(messages)  # 忘記 await

# ✅ 新模式（v8.x）
result = await translator._call_real_llm(messages)

# ❌ 舊模式 — CouncilAgentAdapter
class CouncilAgentAdapter:
    def run(self):  # sync def
        ...

# ✅ 新模式
class CouncilAgentAdapter:
    async def run(self):  # async def
        ...
```

#### 1.3 Mock 最佳實踐 (Mocking Best Practices)

**環境變數隔離**（AI_PROVIDER env leak 修復）:

```python
# conftest.py — 清除可能影響路由器測試的 env vars
@pytest.fixture(autouse=True)
def env_reset(monkeypatch):
    """重設可能影響測試的環境變數"""
    monkeypatch.delenv("AI_PROVIDER", raising=False)
    monkeypatch.delenv("OPENROUTER_API_KEY", raising=False)
    yield
```

**Database Health Check Mock**（`google_auth_oauthlib` lazy-load 修復）:

```python
# ❌ 問題：MCP 測試 collection 時 top-level import 導致失敗
import google_auth_oauthlib  # 頂層 import

# ✅ 修復：lazy-load
def _get_flow(self):
    from google_auth_oauthlib.flow import Flow  # 懶載入
    return Flow.from_client_config(...)
```

**AsyncBaseRepository Health Check Mock**:

```python
# 確保 health check 端點可在無真實 DB 的 CI 環境執行
@pytest.fixture
def mock_db_health():
    with patch("src.infrastructure.database.check_db_connection") as m:
        m.return_value = True
        yield m
```

#### 1.4 CI 版本矩陣 (CI Matrix — v9.0)

> [!WARNING]
> **v9.0 移除 Python 3.10 CI matrix**，僅保留 Python 3.11。Ubuntu 24.04 Playwright 安裝問題已修復。

```yaml
# .github/workflows/ci.yml
strategy:
  matrix:
    python-version: ["3.11"]  # 3.10 已移除
    os: [ubuntu-24.04]        # Ubuntu 24.04 修復後使用
```

#### 1.5 預提交檢查 (Pre-Commit Check — ci-test Skill)

```bash
# 一鍵執行（增量模式，<30s）
python .agent/skills/ci-test/scripts/ci_test.py

# 完整模式
python .agent/skills/ci-test/scripts/ci_test.py --full
```

**檢查項目**: 單元測試、Bandit 安全掃描、Wiki 連結驗證、授權合規、覆蓋率報告。

#### 1.6 覆蓋率狀態

| 版本 | 測試數量 | 覆蓋率 | CI 狀態 |
| :--- | :--- | :--- | :--- |
| v8.x (現狀) | 964 tests | ≥ 65% | ✅ 0 failures |
| CI 門檻 | — | ≥ 65% | 強制 |
| 內部目標 | — | ≥ 70% | 努力達成 |

---

### 2. 外部服務清單 (External Services Registry — v6.0)

| 服務 | 類型 | 性能約束 | 用途 | v6.0 狀態 |
| :--- | :--- | :--- | :--- | :--- |
| **Polygon** | REST | 5 req/sec (Free) | 即時/歷史行情 | ✅ Active |
| **FMP** | REST | 250 req/day (Free) | 財報、估值 | ✅ Active |
| **FRED** | REST | 120 req/min | 總經指標 (CPI/GDP/利率) | ✅ Active |
| **Tavily** | REST | 10s timeout | AI 搜尋引擎（主要），enabled 讀自 DB | ✅ Active |
| **DuckDuckGo** | REST | 無限制 | 搜尋 Fallback | ✅ Active |
| **FinancialData.Net** | REST | — | 內線交易警報、Insider Transactions | ✅ **NEW v5.x** |
| **Groq (Whisper)** | REST | — | 語音轉文字（語音指令） | ✅ **NEW v5.x** |
| **OpenRouter** | Gateway | 依模型 | LLM 推論（Gemini/Claude/Llama）| ✅ Active |
| **Etoro Bridge** | REST | Session-based | 帳戶/持倉/下單/歷史同步 | ✅ Active |
| **IBKR (ib_insync)** | TWS API | 50 req/sec | 多資產交易 | 🔧 Skeleton |
| **LINE Messaging** | REST | 500 msg/min | 日報/週報/警報推送 | ✅ Active (async fixed) |
| **Telegram Bot** | REST | — | 雙向互動、警報推送 | ✅ Active (async fixed) |
| **Redis** | TCP | N/A | 快取記憶後端（生產）| ✅ Active |
| **Google OAuth** | OAuth 2.0 | N/A | 使用者認證（lazy-load 修復）| ✅ Active |
| **n8n** | Automation | N/A | RSS/Webhook 橋接 (OTel Enabled) | ✅ Active |
| **SigNoz** | Monitoring | N/A | 分散式追蹤（OTLP gRPC）| ✅ Active |

> ⚠️ **已移除**: `futu-api` / `FutuOpenD` (v5.0 移除)；`DSPy` 功能整合至 `litellm`。

---

### 3. 非功能性：可觀測性 (Observability)

- **日誌追蹤**: 每個 Agent 調用附帶 `request_id`。
- **SigNoz (OTel 1.39.1)**: 核心服務透過 OTLP gRPC 匯出至 `otel-collector:4317`。
- **Secret Redaction**: 所有日誌輸出前通過 `redact_secrets()` 脫敏，確保 API Key 不出現在追蹤紀錄。
- **效能監控**: `reports/` 目錄生成時間定期稽核。

### 4. 測試失敗調試路徑 (Debugging Mindset)

1. **診斷單元化程度**: 「是否程式碼不夠 Unit？若 Setup 太複雜，應重構源碼。」
2. **async 檢查**: 是否使用 `AsyncMock`？是否標記 `@pytest.mark.asyncio`？是否有未 await 的 coroutine？
3. **契約驗證**: Mock 是否符合最新介面契約？
4. **隔離性排除**: 是否全局狀態 (`sys.modules`, singleton) 污染？參考 `env_reset` fixture。

---

<a id="en"></a>

## 🇺🇸 Testing & External Services (v6.0)

### v8.x Async Migration — Key Test Fixes

| Component | Fix |
|:---|:---|
| `CouncilAgentAdapter.run()` | Rewritten as `async def`; tests use `@pytest.mark.asyncio` + `AsyncMock` |
| `WorkflowService` | Fixed missing `await` on `translator._call_real_llm` |
| `AgentFactory` tests | `AsyncMock` used for `agent.run`, `check_contradictions`, `summarize` |
| `AI_PROVIDER` env leak | `monkeypatch.delenv("AI_PROVIDER")` in `env_reset` fixture |
| `google_auth_oauthlib` | Lazy-load prevents MCP collection failure |
| `AsyncBaseRepository` | Health check mock ensures testability without real DB |
| CI matrix | Python 3.11 only; Ubuntu 24.04 Playwright fixed |

### Core Principles

- **Testing Pyramid**: Unit 70% / Integration 20% / E2E 10%.
- **Async-First**: All async functions mocked with `AsyncMock`; tests marked `@pytest.mark.asyncio`.
- **CI Gate**: 964 tests / 0 failures; coverage ≥ 65% enforced.
- **Security Scan**: Bandit (B608 SQL Injection) + pip-audit in every CI run.

### External Services (16 active)

Polygon, FMP, FRED, Tavily, DuckDuckGo, **FinancialData.Net** (NEW), **Groq Whisper** (NEW), OpenRouter, Etoro Bridge, IBKR (skeleton), LINE Messaging (async fixed), Telegram (async fixed), Redis, Google OAuth (lazy-load), n8n, SigNoz.

## 🔗 Bidirectional Links

- **Architecture**: [System Landscape](系統全景圖-System-Landscape)
- **Agent Swarm**: [Agent Swarm Protocol](代理人戰略協定-Agent-Swarm-Protocol)
- **Security**: [Security and Base Image Standard](資安管理與基礎映像檔規範-Security-and-Base-Image-Standard)
- **Dev Guide**: [Local Dev Setup](環境設定與本地開發-Environment-Local-Dev)
- **PM Specs**: [Core System Specs](核心系統規格-Core-System-Specs)
- **Broker Guide**: [Broker Integration](交易服務-Trading-Services)
