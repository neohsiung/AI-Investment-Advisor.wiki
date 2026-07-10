# 非同步遷移筆記 (Async Migration Guide)

> **[繁體中文 (Traditional Chinese)](#zh) | [English](#en)**

### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-04-06 | v1.0 | 初始版本：v7.x → v8.x → v9.0 非同步化遷移完整指南；AsyncMock 測試規範；常見錯誤診斷。 | Antigravity |

---

<a id="zh"></a>

## 🇹🇼 非同步遷移指南 (v7.x → v9.0)

本文件記錄系統從同步架構逐步遷移至 **全非同步 (Async-First) v9.0** 架構的過程中，所有關鍵模式轉換、常見錯誤與對應解法。

---

### 1. 遷移總覽 (Migration Overview)

```mermaid
timeline
    title 非同步化遷移時間軸
    section v7.x (舊版)
        同步 Service Layer : requests.get()
        同步 Repository    : sqlalchemy.Session
        同步 Agent         : schedule.every()
    section v8.x (過渡)
        非同步 Service     : httpx.AsyncClient
        非同步 Repository  : asyncpg + AsyncBaseRepository
        AsyncIO Event Loop : asyncio.run()
    section v9.0 (當前)
        全非同步架構       : async def 全覆蓋
        並行 Swarm        : asyncio.gather()
        AsyncMock 測試    : pytest-asyncio
```

---

### 2. 模式轉換對照表 (Pattern Migration Reference)

#### 2.1 Service Layer 遷移

| v7.x (同步) | v9.0 (非同步) | 說明 |
| :--- | :--- | :--- |
| `def process_tick(self)` | `async def process_tick(self)` | 所有 Service 方法強制 async |
| `requests.get(url)` | `await client.get(url)` with `httpx.AsyncClient` | HTTP 客戶端替換 |
| `time.sleep(5)` | `await asyncio.sleep(5)` | 禁止阻塞式 sleep |
| `schedule.every().do(fn)` | `asyncio.create_task(fn())` | 任務排程替換 |
| `smtplib.SMTP()` | `aiosmtplib.send()` | 郵件客戶端替換 |

**遷移範例：**

```python
# ❌ v7.x 同步版本
class SentinelService:
    def process_tick(self) -> dict:
        data = requests.get("https://api.example.com/market").json()
        time.sleep(1)
        return self._analyze(data)

# ✅ v9.0 非同步版本
class SentinelService:
    async def process_tick(self, account_id: str) -> dict:
        async with httpx.AsyncClient() as client:
            response = await client.get("https://api.example.com/market")
            data = response.json()
        await asyncio.sleep(1)
        return await self._analyze(data, account_id)
```

#### 2.2 Repository Layer 遷移

| v7.x (同步 SQLAlchemy) | v9.0 (非同步 asyncpg) | 說明 |
| :--- | :--- | :--- |
| `session.query(Model).filter_by(...)` | `await conn.fetchrow("SELECT ... WHERE $1", ...)` | ORM → Raw SQL |
| `session.add(obj)` | `await conn.execute("INSERT ... VALUES ($1, $2)", ...)` | 禁止 ORM |
| `session.commit()` | Transaction 顯式管理 | 顯式事務管理 |
| `asyncio.run(repo.method())` | `await repo.method()` | 直接 await |

**遷移範例：**

```python
# ❌ v7.x SQLAlchemy ORM
class UserRepository:
    def get_by_id(self, user_id: str) -> User:
        return self.session.query(User).filter_by(id=user_id).first()

# ✅ v9.0 asyncpg Raw SQL (Rule #10 合規)
class UserRepository(AsyncBaseRepository):
    async def get_by_id(self, user_id: str, account_id: str) -> dict | None:
        return await self.fetchrow(
            "SELECT * FROM users WHERE id = $1 AND account_id = $2",
            user_id, account_id
        )
```

#### 2.3 Agent Layer 遷移

| v7.x | v9.0 | 說明 |
| :--- | :--- | :--- |
| 串行 for 循環分析 | `asyncio.gather()` 並行 | SwarmOrchestrator 模式 |
| `loop.run_until_complete()` | `async def main()` + `asyncio.run()` | 事件循環管理 |
| `ThreadPoolExecutor` | `asyncio.gather()` | 純 asyncio 取代多執行緒 |

**SwarmOrchestrator 遷移範例：**

```python
# ❌ v7.x 串行分析
def analyze_portfolio(tickers: list[str]) -> list[dict]:
    results = []
    for ticker in tickers:
        results.append(analyze_ticker(ticker))  # 串行，慢
    return results

# ✅ v9.0 並行分析 (SwarmOrchestrator 模式)
async def analyze_portfolio(
    tickers: list[str],
    account_id: str
) -> list[dict]:
    tasks = [
        asyncio.create_task(analyze_ticker(ticker, account_id))
        for ticker in tickers
    ]
    results = await asyncio.gather(*tasks, return_exceptions=True)
    return [r for r in results if not isinstance(r, Exception)]
```

---

### 3. 測試層遷移：AsyncMock 規範 (Test Migration)

#### 3.1 pytest-asyncio 強制配置

```python
# tests/conftest.py
import pytest

@pytest.fixture(scope="session")
def event_loop():
    """重用事件循環（避免每個測試重建）"""
    import asyncio
    loop = asyncio.new_event_loop()
    yield loop
    loop.close()
```

#### 3.2 AsyncMock 取代 MagicMock

```python
# ❌ v7.x 同步 Mock（在 async 測試中會導致 coroutine never awaited）
@patch("src.services.broker_service.BrokerService.get_portfolio")
def test_sentinel(mock_get):
    mock_get.return_value = {"positions": []}
    ...

# ✅ v9.0 AsyncMock（正確方式）
from unittest.mock import AsyncMock, patch
import pytest

@pytest.mark.asyncio
@patch("src.services.broker_service.BrokerService.get_portfolio", new_callable=AsyncMock)
async def test_sentinel(mock_get):
    mock_get.return_value = {"positions": [], "account_id": "acc_123"}
    result = await sentinel_service.process_tick(account_id="acc_123")
    assert result is not None
    mock_get.assert_awaited_once()
```

#### 3.3 常見錯誤 → 解法對照

| 錯誤類型 | 錯誤訊息 | 解法 |
| :--- | :--- | :--- |
| Coroutine 未 await | `RuntimeWarning: coroutine was never awaited` | 函數 + `async`；加 `@pytest.mark.asyncio` |
| MagicMock 返回 Coroutine | `TypeError: object MagicMock is not awaitable` | 將 `MagicMock` 替換為 `AsyncMock` |
| 事件循環已關閉 | `RuntimeError: Event loop is closed` | 使用 `scope="session"` 的 `event_loop` fixture |
| asyncio.run() 嵌套 | `RuntimeError: This event loop is already running` | 使用 `pytest.mark.asyncio` 取代手動 `asyncio.run()` |
| asyncpg 連線池洩漏 | `TimeoutError: pool exhausted` | 測試使用 `AsyncMock` 替代真實 DB 連線 |

---

### 4. 遷移驗證清單 (Migration Verification Checklist)

```bash
# 1. 掃描殘餘同步模式
grep -rn "requests\." src/ --include="*.py" | grep -v "test_"
grep -rn "time\.sleep" src/ --include="*.py"
grep -rn "session\.query" src/ --include="*.py"

# 2. 執行全套異步測試
pytest tests/ -v --asyncio-mode=auto -k "async"

# 3. 確認無 coroutine never awaited 警告
pytest tests/ -W error::RuntimeWarning 2>&1 | grep "coroutine"

# 4. 驗證 AsyncMock 覆蓋率
grep -rn "MagicMock" tests/ --include="*.py" | grep -v "AsyncMock"
# 輸出應為空（全部替換為 AsyncMock）
```

---

### 5. `asyncio.to_thread` Python 版本相容問題

> [!WARNING]
> `asyncio.to_thread()` 僅在 **Python 3.9+** 可用。若系統需要支援 Python 3.8，必須使用以下 backport：

```python
# src/infrastructure/utils/async_compat.py
import asyncio
import sys
from typing import Callable, TypeVar

T = TypeVar("T")

async def run_in_thread(func: Callable[..., T], *args) -> T:
    """Python 3.8 相容的 asyncio.to_thread backport"""
    if sys.version_info >= (3, 9):
        return await asyncio.to_thread(func, *args)
    else:
        loop = asyncio.get_event_loop()
        return await loop.run_in_executor(None, func, *args)
```

---

### 6. 已知 Breaking Changes (v7.x → v9.0)

| 元件 | v7.x | v9.0 | 影響 |
| :--- | :--- | :--- | :--- |
| `SentinelService.process_tick` | `def` | `async def` | 呼叫端需 `await` |
| `BrokerService.get_positions` | `def` | `async def` | 同上 |
| `IntelligenceService.analyze` | `def` | `async def` | 同上 |
| `NotificationService.send` | `def` | `async def` | 同上 |
| `BaseRepository.fetch` | SQLAlchemy Session | asyncpg + Raw SQL | ORM 全面廢棄 |
| `SettingsRepository` | 獨立 Class | 整合至 `SettingsService` | Import 路徑變更 |
| 測試 mock | `MagicMock` | `AsyncMock` | 測試失敗 |
| `asyncio.run()` 位置 | 分散各處 | 統一在 `main.py` 頂層 | 架構調整 |

---

<a id="en"></a>

## 🇺🇸 Async Migration Guide (v7.x → v9.0)

### 1. Quick Reference

| Pattern | Before (v7.x) | After (v9.0) |
| :--- | :--- | :--- |
| HTTP calls | `requests.get()` | `await httpx.AsyncClient().get()` |
| DB queries | `session.query(Model)` | `await conn.fetchrow("SELECT ... WHERE $1", ...)` |
| Sleep | `time.sleep()` | `await asyncio.sleep()` |
| Parallel | `for loop` | `asyncio.gather()` |
| Test mocks | `MagicMock` | `AsyncMock` |
| Test decorator | `def test_` | `async def test_` + `@pytest.mark.asyncio` |

### 2. Breaking Changes Summary

- **All Service methods**: `def` → `async def`, callers must `await`
- **All Repository methods**: SQLAlchemy ORM → asyncpg Raw SQL (`$1, $2`)
- **`SettingsRepository`** → merged into `SettingsService`
- **Test mocks**: All `MagicMock` → `AsyncMock` for async targets

### 3. Verification Commands

```bash
# Check for sync remnants
grep -rn "requests\." src/ --include="*.py"
grep -rn "time\.sleep" src/ --include="*.py"

# Run async test suite
pytest tests/ --asyncio-mode=auto

# Check for unawaited coroutines
pytest tests/ -W error::RuntimeWarning
```

## 🔗 Bidirectional Links

- **Architecture**: [哨兵與評議會架構](哨兵與評議會架構-Sentinel-Council-Architecture)
- **Testing**: [CI 測試策略](測試與外部服務整合-Testing-External-Services)
- **Async Libraries**: [非同步開發庫指南](非同步開發庫指南-Async-Libraries-Guide)
- **Swarm Pattern**: [智能體調度與通訊規範](智能體調度與通訊規範-Agentic-Orchestration-Specs)
- **Tech Debt**: [技術債與待辦清單](技術債與待辦清單-Technical-Debt-And-Todos)
