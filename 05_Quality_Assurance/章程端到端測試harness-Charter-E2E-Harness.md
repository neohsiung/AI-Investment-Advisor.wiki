---
title: 章程端到端測試 harness (Charter E2E Harness)
description: 章程里程碑在一次性 Postgres 上做端到端測試的底座：每測試 TRUNCATE、凍結時鐘、經真實記錄器造資料，並以 AST 強制測試時鐘契約；只動測試，不改正式行為
tags: [testing, e2e, charter, clock, postgres]
version: 1.0.0
created: 2026-10-19
updated: 2026-10-19
---

# 章程端到端測試 harness (Charter E2E Harness)

### 版本紀錄 (Version History)

| Date | Version | 這一版換掉了哪個想法 | Author |
| :--- | :--- | :--- | :--- |
| 2026-10-19 | v1.0.0 | 初版。以前章程程式只有 sqlite 單元測試，抓不到 psycopg2 型別與 `NOW()` 差異；這一版新增一次性 Postgres 的端到端底座、AST 時鐘契約與 `ci_local.sh` 第 2 步。 | Claude Sonnet 5.5 |

---

> **English summary.** `tests/e2e/charter/` runs charter milestones against a throwaway Postgres at alembic head:
> per-test TRUNCATE, a freezegun clock, factories that write through the real recorders and settle by direct
> UPDATE (the real resolver uses SQL `NOW()` and the network), injected notifier and price sources. The harness refuses
> any host except localhost/127.0.0.1 and any database except `portfolio` or `charter_e2e*`.
> `tests/invariants/test_charter_clock_contract.py` checks by AST that charter modules never use `NOW()`,
> `func.now()` or `server_default`. `scripts/ci_local.sh` step 2/5 fails if any charter E2E test is skipped.

## 為什麼需要

章程的每個里程碑（G5 之後的 L1–L8）都要在真實 Postgres 上驗證：SQLite 的單元測試抓不到 psycopg2 的參數型別、
`NOW()`、`TRUNCATE ... CASCADE` 這類差異。E0 先把底座做好，後續里程碑只寫測試、不重造輪子。E0 只動測試，
不改任何正式程式行為，也沒有遷移。

## 結構與資料流

```mermaid
flowchart LR
    ENV["CHARTER_E2E_PG_URL<br/>或 GitHub Actions DB_*"] --> V{"validate_pg_url<br/>localhost 且 portfolio / charter_e2e*"}
    V -- 否 --> X["pytest.exit"]
    V -- 是 --> M["_migrated_engine<br/>alembic upgrade head（已在 head 則略過）"]
    M --> P["pg_engine<br/>每測試 TRUNCATE + 重種 charter_state(1, dry_run)"]
    C["frozen_clock<br/>freezegun + advance(days=)"] --> F
    P --> F["factories<br/>seed_band_obs / seed_rotation_pair<br/>→ 真實記錄器"]
    F --> S["settle()<br/>直接 UPDATE resolved_at / alpha_pct /<br/>realized_return_pct / decided_at"]
    S --> T["里程碑 E2E 測試<br/>notify_sink · closes_provider 注入"]
```

| Fixture / 工廠 | 作用 |
| :--- | :--- |
| `pg_url` | 解析並驗證資料庫位址；找不到時 skip 並寫明原因（`CHARTER_E2E_REQUIRE_PG`／`CI` 設定時改為 fail） |
| `pg_engine` | 升到 head 後的引擎；每個測試前 TRUNCATE 六張章程相關表並重種 `charter_state` |
| `frozen_clock` | `FrozenClock`，供呼叫 `datetime.now` 的程式；`advance(days=)` 往前推 |
| `seed_band_obs` / `seed_rotation_pair` | 在凍結時鐘下呼叫真實記錄器，寫入觀察列與 5／63 日反事實列 |
| `settle` | 直接 UPDATE 結算欄位；絕不跑真實 resolver |
| `set_charter_state` | 明確指定 `since` 的 upsert，不依賴 `server_default` |
| `notify_sink`、`closes_provider` | 以注入取代通知與行情；未設定的 ticker 會 `KeyError`，不虛構價格 |

`tests/conftest.py` 會把 `DB_URL` 強制設成 sqlite，所以遷移 fixture 只在 `alembic upgrade` 期間用
`MonkeyPatch.setenv("DB_URL", pg_url)` 改指 Postgres，結束即還原。

## 測試時鐘契約

新章程函式收 `now`／`today` 參數；寫入列的時間欄位顯式指定；SQL 只用 `:now` 綁定。只有
`src/workflow/charter_tasks.py` 的任務外殼可呼叫 `datetime.now(timezone.utc)`。
`test_charter_clock_contract.py` 以 AST 掃 `CHARTER_MODULES`（起始為 `marginal_band_evaluator.py`、
`param_policy.py`；後續里程碑把新模組加進去），抓四種違規：SQL 字串中的 `NOW()`、`func.now()`、
`server_default=`、以及在沒有 `now`／`today` 參數的函式內呼叫 `datetime.now/utcnow`、`date.today`。

## 驗證指令

```bash
# 單獨跑（需本機一次性 Postgres，資料庫名 portfolio 或 charter_e2e*）
CHARTER_E2E_PG_URL=postgresql+psycopg2://postgres:postgres@localhost:55433/portfolio \
  .venv/bin/python -m pytest -m charter_e2e tests/e2e/charter -q -rs

# 時鐘契約與其他不變量
.venv/bin/python -m pytest tests/invariants tests/unit/config -q

# 全部關卡（第 2 步印 N passed；出現 skipped 即 FAIL；最後一行 ci_local: all gates passed）
scripts/ci_local.sh
```

## 邊界

- 不進 pre-push；只在 `scripts/ci_local.sh` 第 2/5 步執行，目標 2 分鐘內。
- 不跑真實結算器、不連網路；行情與通知一律注入。
- 禁止連線到 localhost／127.0.0.1 以外的主機，或 `portfolio`／`charter_e2e*` 以外的資料庫。
