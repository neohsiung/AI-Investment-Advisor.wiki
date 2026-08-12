---
title: Redis 連線池 (Redis Connection Pool)
description: 共用連線池、2026-08-10 連線耗盡事故 postmortem
tags: [redis, infrastructure, incident, postmortem]
version: 1.0.0
created: 2026-08-12
updated: 2026-08-12
---

# 🔌 Redis 連線池 (Redis Connection Pool)

### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-08-12 | v1.0.0 | 初版。記錄 2026-08-10 連線耗盡事故與 `src/infrastructure/cache/redis_client.py` 的共用連線池。 | Claude Opus 5 |

---

## 🇹🇼 繁體中文

### 1. 為什麼需要這個模組

**在 2026-08-10 之前，本專案沒有統一的 Redis 存取層。** 全庫 14 處各自呼叫
`redis.from_url()`，其中只有 1 處（`redis_queue_manager.py`）會關閉。

技術債清單曾把「Redis 標準化」標記為 2026-04-05 已完成 ✅——那只涵蓋**記憶層**
使用 Redis，**連線管理從未標準化**。這個錯誤的「已完成」讓後續的人跳過了檢查。

### 2. 2026-08-10 事故 (Postmortem)

#### 症狀
- 兩個 Celery worker `unhealthy` 達 8 天，錯誤為
  `redis.exceptions.ConnectionError: max number of clients reached`
- **交易迴圈停擺三天**（`sentinel_tick` 最後成功 2026-08-09 22:15）
- 但**所有監控全綠**——因為 `dispatch_sentinel_tick` 仍每分鐘「成功」

#### 根因

`services/mcp_server/src/app/__init__.py` 的 `/health` 端點：

```python
redis_url = os.getenv("REDIS_URL", "redis://localhost:6379/0")
import redis.asyncio as redis
r = redis.from_url(redis_url)   # ← 每次請求建一個
await r.ping()                   # ← 之後從不 aclose()
```

`redis==5.0.1` 的 **async** `Connection` **沒有 `__del__`**（sync 版有），
所以 GC 無法回收 socket。Docker healthcheck `interval: 30s` →
**2 條/分鐘、2880 條/天**，約三天打滿 Redis 預設的 `maxclients=10000`。

實測：事故當下 `advisor_prod_api` 單一容器持有 **10,003 條** ESTABLISHED 連線。

> **最諷刺之處：健康檢查本身壓垮了它所檢查的服務。**

#### 修復後實測

| 指標 | 修復前 | 修復後 |
| :--- | :--- | :--- |
| API 持有連線數 | **10,003** | **2** |
| 連續 30 次 `/health` 後的增量 | +30（永久） | **0** |
| dispatcher : 子任務 執行比 | 95 : 2 | 7 : 6 |

### 3. 共用連線池

`src/infrastructure/cache/redis_client.py`

```python
from src.infrastructure.cache.redis_client import get_redis, get_redis_sync

r = await get_redis()   # async，行程共用，呼叫端不得關閉
r = get_redis_sync()    # sync，同上
```

- 每個行程各一個 async pool 與一個 sync pool，以 `max_connections`（預設 20）設限——
  **即使有人忘記關閉，socket 數也不可能無限增長**。
- 只讀 `REDIS_URL`。`CELERY_BROKER_URL` 在 prod 從未設定，過去有程式讀它而退化成
  無密碼連線，對開了 `--requirepass` 的 Redis 每次 AUTH 失敗且被 debug 吞掉。
- `aclose_redis()` / `close_redis_sync()` 僅供行程結束時呼叫（FastAPI lifespan）。

### 4. 縱深防禦（非解方）

- `docker-compose.prod.yml`：`--maxclients 20000`、`ulimits.nofile 65535`
- `/health` healthcheck 由 30s 放寬為 60s
- `celery_config.py` 補上 `broker_pool_limit` / `redis_max_connections` /
  `health_check_interval`——原本全部缺漏，worker 無法在伺服器拒絕連線後自行恢復

> 提高上限只是爭取發現問題的時間，**不是修復**。真正的修復是關閉洩漏的 client。

### 5. 教訓

1. **async 與 sync 的資源語意不同**。`redis.asyncio` 沒有 `__del__`，不能沿用
   「GC 會處理」的直覺。
2. **健康檢查也是程式碼**，一樣會有 bug，而且它的 bug 會偽裝成「服務健康」。
3. **「已完成 ✅」若只涵蓋原始描述的一部分，比沒寫更危險**——它讓人跳過檢查。
4. 監控只看 dispatcher 而不看子任務，會讓整個系統死亡時仍全綠。
   詳見 [靜默失敗防治](../05_Quality_Assurance/靜默失敗防治-Fail-Silent-Prevention.md)。

---

## 🇬🇧 English

### Why this module exists

Before 2026-08-10 there was no canonical Redis accessor. Fourteen call sites
each built their own client with `redis.from_url()`; exactly one closed it.
The technical-debt list had marked "Redis standardisation" complete on
2026-04-05, but that covered only the *memory layer* — connection management
had never been standardised, and the false ✅ caused people to skip the check.

### The 2026-08-10 incident

The `/health` endpoint built a `redis.asyncio` client per request and never
closed it. `redis==5.0.1`'s async `Connection` has no `__del__` (the sync one
does), so garbage collection could not reclaim the socket. At the 30-second
Docker healthcheck interval that leaked 2,880 connections a day and exhausted
the default `maxclients=10000` in about three days.

Both Celery workers died with `max number of clients reached` and the trading
loop was down for three days — while every monitor stayed green, because the
dispatcher tasks kept reporting success. Measured at the time:
`advisor_prod_api` held **10,003** ESTABLISHED connections.

**The healthcheck was killing the service it was checking.**

After the fix: 2 connections, and 30 consecutive `/health` calls add 0.

### The shared pool

`src/infrastructure/cache/redis_client.py` provides `get_redis()` (async) and
`get_redis_sync()`. One bounded pool per process (`max_connections`, default
20), so a missing `close()` can no longer grow the socket count without limit.
Callers must not close the returned client; only `aclose_redis()` /
`close_redis_sync()` tear the pools down, at process shutdown.

It reads only `REDIS_URL`. Code that previously read the never-set
`CELERY_BROKER_URL` silently fell back to a password-less URL and failed AUTH
against a `--requirepass` server, swallowed at debug level.

### Defence in depth (not the fix)

`--maxclients 20000`, `ulimits.nofile 65535`, and a 60s healthcheck interval.
Celery also gained a connection budget it never had. Raising a ceiling buys
time to notice a future leak; it does not cure one.

### Lessons

Async and sync resources do not share semantics — "GC will handle it" is false
for `redis.asyncio`. Health checks are code and can fail in ways that look like
health. A ✅ that covers only part of its own description is worse than no
entry. And monitoring that watches dispatchers rather than outcomes will stay
green through a total outage.

---

## 🔗 相關頁面 (Related)

- [靜默失敗防治](../05_Quality_Assurance/靜默失敗防治-Fail-Silent-Prevention.md)
- [技術債與待辦清單](../05_Quality_Assurance/技術債與待辦清單-Technical-Debt-And-Todos.md)
