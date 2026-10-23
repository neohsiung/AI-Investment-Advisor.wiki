---
title: 章程啟用條件 (Charter Enablement)
description: 自治章程 G11：六個 ADR-003 條件齊備時，啟用檢查器自動把 charter_state 由 dry_run 切到 apply（只切一次、不需操作者按鈕）；含停機演練、每日檢查與週報整合；最早 2027-01-18
tags: [charter, enablement, drill, governance, r3, g11]
version: 1.0.0
created: 2026-10-20
updated: 2026-10-20
---

# 章程啟用條件 (Charter Enablement, G11)

> **狀態（2026-10-20）：已合併，尚未部署。** 部署後每日 07:20 只做檢查與記錄；最早可能啟用日是第一筆 verdict 之後 90 天，即 **2027-01-18**。

### 版本紀錄 (Version History)

| Date | Version | 這一版換掉了哪個想法 | Author |
| :--- | :--- | :--- | :--- |
| 2026-10-23 | v1.1 | 停機演練記下原模式（PR #229） | Claude |
| 2026-10-20 | v1.0.0 | 初版。以前「何時讓引擎開始寫值」要靠操作者手動切換；這一版改為六個條件由程式判定，齊備就自動切一次，否決手段是人工停止。 | Claude |

> **English summary.** `src/services/enablement_checker.py` evaluates the six ADR-003 (6) conditions by code and, when all hold and `charter_state.mode` is `dry_run` with no human stop, switches it to `apply` exactly once through a conditional UPDATE, then writes an `enable` event and notifies. A daily 07:20 task `run_enablement_check` evaluates and enables when allowed, the weekly digest lists the missing criteria, and `POST /charter/drill` runs an operator-triggered halt drill (never scheduled). The human stop is the veto. Nothing can switch before 2027-01-18.

## 1. 六個條件到啟用的流程

```mermaid
flowchart TD
    A["每日 07:20 run_enablement_check"] --> S{"charter_state 是 dry_run<br/>且沒有人工停止？"}
    S -- 否 --> X["不動，只記錄"]
    S -- 是 --> C1["1 ADR-003 在 mission.yaml"]
    C1 --> C2["2 dry_run 滿 90 天（自最早 verdict）<br/>且每個 adaptive 參數都有 verdict"]
    C2 --> C3["3 零效應誤放寬率（實測）≤ α"]
    C3 --> C4["4 停機演練通過（操作者呼叫）"]
    C4 --> C5["5 連續 8 週週報"]
    C5 --> C6["6 近 30 天無 K 違規凍結"]
    C6 -- 全部成立 --> E["條件式 UPDATE：dry_run → apply（只一次）<br/>寫 enable 事件並通知"]
    C1 & C2 & C3 & C4 & C5 & C6 -- 任一不成立或不可量測 --> X
    H(("操作者 POST /charter/stop")) -.否決.-> S
```

## 2. 各條件與資料來源

| # | 條件 | 判定方式 | 預計何時可能成立 |
| :--- | :--- | :--- | :--- |
| 1 | ADR-003 已合併 | `config/mission.yaml` 有 ADR-003 | 已成立 |
| 2 | dry_run 滿 90 天 | 自最早的有 key 的 `verdict` 列起算（忽略引擎錯誤列），且每個 adaptive 參數至少一筆 verdict | 2027-01-18 |
| 3 | 零效應誤放寬率 ≤ α | 實際模擬 2000 條路徑、固定種子 20261019；α 取 `loosening_alpha(N_cum)` | 隨時（程式量測） |
| 4 | 停機演練通過 | `charter_events` 有 `kind='drill'` 且 `ok=true`；**必須由操作者呼叫** | 操作者執行後 |
| 5 | 連續 8 週週報 | 連續 8 個 ISO 週各有一筆 `digest`，最近一週是本週或上週 | 約 2026-12-12 |
| 6 | 近 30 天無 K 違規 | 無 `freeze` 事件（人工停止不算）；讀不到歷史就是 `not_measurable`，視為未滿足 | 取決於 K1、K3、K4 何時解除 |

任何一個讀不到就是 `not_measurable`，**視為未滿足**（fail-closed）。

## 3. 切換的安全規則

- 只對 `mode == 'dry_run'` 且 `human_stop` 為 false 動手；對 `frozen`、`human_stop`、`apply`、`tighten_only` 一律不動。
- 切換是條件式 UPDATE，並發的人工停止或凍結會贏，且不會發出事件；只切一次。
- 狀態讀不到就不啟用。
- 啟用後引擎才可能寫入 `parameter_values`，而且仍須通過五條件加預算。

## 4. 停機演練（操作者手動）

```bash
curl -s -X POST http://127.0.0.1:8088/api/v1/mission/charter/drill
```

做什麼：把狀態短暫設為 `frozen`，驗證**非安全新買單被拒、停損賣單放行**，在 `finally` 還原原狀態，寫一筆 `drill` 事件（`ok` 為 true 或 false）。
- 從不排程；若狀態本來就是 `frozen` 或 `human_stop`，不會執行並記為失敗。
- 演練期間會**短暫**擋住真實的非安全新買單；建議在美股休市時執行。若程序中途死掉，狀態會留在 `frozen`（安全方向），需手動還原。
- 條件 4 目前接受任何 `ok=true` 的演練，沒有時間窗。

## 5. 驗證指令

```bash
# 目前缺少哪些條件（週報也會列出）
curl -s http://127.0.0.1:8088/api/v1/mission/charter/state

# 單元與端到端
.venv/bin/python -m pytest tests/unit/services/test_enablement_checker.py -q
scripts/ci_local.sh   # charter_e2e 含 test_g11_enablement_pg.py；最後一行 ci_local: all gates passed

# 排程確認（部署後）
docker exec advisor_prod_worker celery -A src.infrastructure.celery_app inspect registered | grep enablement
```

## 6. 相關頁面

[自治章程 ADR-003](./自治章程-ADR-003-Autonomy-Charter.md)、[章程停機](./章程停機-Charter-Halt.md)、[章程週報](./章程週報-Charter-Weekly-Digest.md)、[章程變更引擎](./章程變更引擎-Charter-Change-Engine.md)。

## 停機演練崩潰後的還原 (Drill crash recovery, 2026-10-23)

<!-- TW -->
演練凍結狀態時一併寫 `resume_mode = 原模式`。若程序在 `finally` 還原前死掉，狀態停在 `frozen / reason=drill`；下一次看門狗沒有違規時會自動解除，**回到原模式**（修正前因為 `resume_mode` 空白，一律退回 `dry_run`，`apply` 會靜默遺失）。測試：`test_crashed_drill_resumes_to_prior_mode_not_dry_run`。目前正式環境為 `frozen`（K1、K3、K4 違規），演練會拒絕執行，啟用條件 4 最早要等違規解除（預計 11 月中旬以後）。

<!-- EN -->
The drill now records the prior mode as `resume_mode` when it freezes the state. If the process dies before the `finally` restore, the next watchdog pass with no breach resumes to that mode instead of silently falling back to `dry_run`. The drill refuses to run while the state is already `frozen`, so criterion 4 waits for the K breaches to clear.
