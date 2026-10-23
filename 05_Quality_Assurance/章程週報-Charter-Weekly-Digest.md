---
title: 章程週報 (Charter Weekly Digest)
description: 自治章程 G8：每週六 10:35 的 0-LLM 章程週報，列出每個 adaptive 參數的證據進度、額度、K 狀態與引擎命中率；另有即時通知，只限 apply／rollback／freeze／resume／degrade。只讀與通知，不寫任何參數值
tags: [design, charter, digest, notification, governance, weekly-report]
version: 1.0.0
created: 2026-10-19
updated: 2026-10-19
---

# 章程週報 (Charter Weekly Digest, G8)

### 版本紀錄 (Version History)

| Date | Version | 這一版換掉了哪個想法 | Author |
| :--- | :--- | :--- | :--- |
| 2026-10-23 | v1.1 | 新增「夜間備份」與「議會與停機略過」兩段，未滿足條件改為中文說明（PR #226、#236） | Claude |
| 2026-10-19 | v1.0.0 | 初版。以前變更要逐筆人工確認；這一版改為你每週六只讀一份週報，並只在套用、回滾、停機、恢復、降級時收到即時通知。 | Claude |

> **English summary.** A Saturday 10:35 Celery task (`charter-weekly-digest`) builds one Traditional Chinese Markdown report from the charter tables and sends it through `NotificationService`. It answers, per adaptive parameter: current value, seed, evidence progress against `min_n`, estimated days to `min_n` (printed `unknown` with a reason when no rate exists), latest verdict and reasons, plus quarterly trial and loosening quota, K1–K7 watchdog status, `charter_state` mode and the engine hit rate. Immediate notices are limited to `apply`, `rollback`, `freeze`, `resume` and `degrade`. The digest is read-and-notify only: it writes no parameter value and changes no live behaviour. One `charter_events` row of kind `digest` is written per ISO week.

## 1. 資料來源到通知的流向

```mermaid
flowchart LR
    TB[threshold_band_observations] --> E[marginal_band_evaluator.evaluate_key]
    RP[rotation_pair_observations] --> E
    E --> B[build_digest]
    PC[parameter_changes] --> B
    CE[charter_events] --> B
    CS[charter_state] --> B
    PV[param_policy.get_param] --> B
    WD[MissionWatchdogService.evaluate K1-K7] --> B
    B --> R[render_digest 繁中 Markdown]
    R --> N[NotificationService.notify_all]
    R --> W[(charter_events kind=digest)]
    CE -. "apply / rollback / freeze / resume / degrade" .-> RT[notify_event 即時通知]
    RT --> N
```

## 2. 週報的內容與缺資料的寫法

- **第一行**：本月在帶訊號的門檻筆數與 rotation 筆數。這是唯一不靠判決的計數。
- **參數表**：每個 `policy: adaptive` 參數的目前值與 seed（`param_policy.get_param`、`seed_value`）、`n` 在 5 日與 63 日的 horizon、`min_n`、預估達標天數，以及最近一次判決與理由。
- **預估達標天數**：`ceil((min_n − n63) / 近 30 日觀察率)`。觀察率為 30 日內的觀察數除以 30。分母為 0 時寫 `unknown（no_settlement_rate）`，不估。
- **不可試驗參數**：列出 `untestable_reason`，不給 n 與天數。
- **額度、K 狀態、引擎**：本季試驗數對上限、本季已套用放寬對季額度、K1–K7 的 status 與 note、`charter_state` 模式、最近四次放寬中回滾幾次。
- **缺資料**：一律印 `unknown` 加原因。看門狗失敗印「看門狗不可用：<原因>」，`charter_state` 缺列印 `unknown`。不替代預設值。

## 3. 寄送與失敗處理

- 週六 10:35 呼叫 `run_charter_weekly_digest`，先查本 ISO 週是否已寫過 `digest` 列，有就跳過。
- 寄送失敗記 WARNING，列仍會寫入，`payload_json.error` 帶原因。
- 即時通知 `notify_event` 先寫 `charter_events` 列，再寄送；只接受五種 kind，其他 kind 拋 `ValueError`。

## 4. 範例（來自黃金檔 `charter_digest_full.txt`，測試資料，非正式環境）

```markdown
本月在帶訊號：門檻 0 筆、rotation 0 筆（2026-10）
產生時間：2026-10-19T12:00:00+00:00

## 章程狀態
- 模式：apply（自 2026-09-09；原因 charter_e2e）；人工停止：False

## 參數（adaptive）
| 參數 | 類別 | 目前值 | seed | n 5d | n 63d | min_n | 預估達 min_n 天數 | 最近判決 | 理由 |
|---|---|---|---|---|---|---|---|---|---|
| event_analysis_daily_cap | A | 8 | 8 | 0 | 0 | 30 | unknown（no_settlement_rate） | unknown | no_verdict_row |
| universe_research_max_age_days | B | 14 | 14 | 0 | 0 | 30 | unknown（no_settlement_rate） | unknown | no_verdict_row |
| batch_deploy_max_order_usd | B | 100.0 | 100.0 | 0 | 0 | 30 | unknown（no_settlement_rate） | unknown | no_verdict_row |
| batch_deploy_min_confidence | B | 5.5 | 5.5 | 140 | 140 | 30 | 0 | hold | at_grid_edge |
| rotation_min_score_delta | B | 2.0 | 2.0 | 0 | 0 | 30 | unknown（no_settlement_rate） | unknown | no_verdict_row |
| rotation_min_holding_days | B | 5 | 5 | 0 | 0 | 30 | unknown（no_settlement_rate） | unknown | no_verdict_row |

## 不可試驗參數
- benchmark_parking_max_order_usd（A 類，policy tighten_only）：不可試驗：Parking buys the benchmark only; the cap bounds deployment speed, not selectivity, so no outcome metric separates values.
- tradable_capital_pct（C 類，policy tighten_only）：不可試驗：Net alpha of the active sleeve is not demonstrated at this account size (years_to_significance is in decades); keep the default and only tighten on risk evidence.
- stop_loss_pct（C 類，policy tighten_only）：不可試驗：Too few stop events to validate a value; exits are safety controls and may only be tightened.
- promotion.min_deflated_sharpe（D 類，policy tighten_only）：不可試驗：Judges other changes; a judge that loosens itself certifies itself. Only ADR-003 or an auditable tightening may move it.
- budgets.max_hypothesis_trials_per_quarter（D 類，policy tighten_only）：不可試驗：The multiple-testing budget is the denominator of every other test; the engine may only lower it.

## 額度
- 本季試驗：1 / 40
- 本季已套用放寬：0 / 1

## K 狀態（看門狗）
- 總結：PARTIAL
- K1 cost ratio：ok（值 0.4 / 門檻 5.0 %）
- K3 drawdown：breach（值 22.0 / 門檻 20.0 %）trailing 63d
- K5 alpha：unknown（值 unknown / 門檻 0.0 %）history shorter than 252 days

## 引擎
- 已套用放寬 0 次；最近 0 次中回滾 0 次

## 近 7 日事件
- 2026-10-17T12:00:00 rollback batch_deploy_min_confidence
```

## 5. 驗證指令

```bash
.venv/bin/python -m pytest tests/unit/services/test_weekly_charter_digest.py tests/unit/services/test_charter_digest_snapshot.py -q
.venv/bin/python -m pytest -m charter_e2e tests/e2e/charter/test_g8_digest_pg.py -q
.venv/bin/python -c "from src.infrastructure.celery_app import app; print(app.conf.beat_schedule['charter-weekly-digest'])"
```

## 6. 我不確定的地方

- 「觀察率」以觀察日計，不是結算日；對 63 日 horizon 的結算會略晚於此估計。
- `freeze`／`resume` 目前沒有發出者，等 G7 停機接線後才會出現在週報裡。
- 即時通知的 `notify_event` 尚未接進引擎的 `_notifier`；目前引擎仍用既有的 apply／rollback／degrade 通知路徑。
<!-- /TW -->

## 新增的段落 (Added sections, 2026-10-23)

<!-- TW -->
- **夜間備份**：讀 `config/.backup_status.json`，顯示最近一次成功的檔名、大小、幾天前；超過 2 天標記；失敗顯示原因；讀不到狀態檔印 `unknown`，不當成正常。
- **議會與停機略過（近 7 日）**：開了幾場議會、停機閘門（[[停機期間議會閘門-Council-Halt-Gate]]）略過幾次；讀不到印 `unknown`，不是 0。
- **啟用條件**：未滿足項目改成中文說明（例如「已 3 天／需 90 天」），`not_measurable` 標為「無法量測」。

<!-- EN -->
Three additions: a nightly-backup line (file, size, age; failure reason; `unknown` when the status file is missing), a 7-day council section (councils run vs skipped by the halt gate; `unknown` when unreadable, never zero), and plain-language missing enablement criteria.
