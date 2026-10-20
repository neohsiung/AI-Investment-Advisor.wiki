---
title: 參數儲存與讀取點 (Parameter Store)
description: 自治章程 G2：版本化的參數資料表、唯一讀取點 param_policy.get_param，以及人工改設定時如何記錄並重置證據時鐘；尚未被任何消費端使用
tags: [design, charter, parameters, thresholds, fail-silent, store]
version: 0.1.0
created: 2026-10-19
updated: 2026-10-19
---

# 參數儲存與讀取點 (Parameter Store)

> **狀態（2026-10-19）：G2 已完成實作，尚未部署；沒有任何消費端改用 `param_policy`（那是 G10），所以不改變任何實盤行為。** 前置：[參數登錄檔](./參數登錄檔-Parameter-Registry.md)（G0）。

### 版本紀錄 (Version History)

| Date | Version | 這一版換掉了哪個想法 | Author |
| :--- | :--- | :--- | :--- |
| 2026-10-19 | v0.1 | 初版。G0 只有登錄檔，沒有地方存「現在實際用哪個值」。這一版加四張表與唯一讀取點；引擎還不存在，所以讀到的永遠是 seed（schema 預設值）或人工寫入的值。 | Claude |

> **English summary.** G2 adds the versioned parameter tables (`parameter_values`, `parameter_trials`, `parameter_changes`, `charter_state`; alembic 028) and the single read helper `src/services/param_policy.py::get_param`. The helper returns the stored value clamped to the registry bounds; a tighten-only parameter is never returned riskier than the seed; special values such as `0 = unlimited` are unreachable; any read failure returns the registry rollback value with a WARNING and a `fallback_reason` marker. A human edit of a registered key through the settings API is recorded as `source=human` and restarts that parameter's evidence clock. No consumer reads it yet (G10).

## 資料表

| 表 | 用途 |
| :--- | :--- |
| `parameter_values` | 只增不改的版本表（key, version, value_json, effective_from, source, change_id）。`source` 只能是 `seed`／`engine`／`human`／`rollback`。最高版本即目前儲存值。 |
| `parameter_trials` | 每個曾被拿來試驗的格點值，加上登記當下的累計試驗數 N_cum，供多重檢定校正。 |
| `parameter_changes` | 每次變更的稽核軌跡：from／to、方向（tighten／loosen）、檢定統計量、窗口序列、裁決、套用與回滾時間。 |
| `charter_state` | 單列（id = 1）：模式 `dry_run`／`apply`／`tighten_only`／`frozen`／`human_stop`、原因、起算時間、`human_stop` 旗標。遷移時寫入 `dry_run`。 |

## 讀取規則

```mermaid
flowchart TD
  A["get_param(key)"] --> B{"key 已登記？"}
  B -- 否 --> X["value=None + fallback_reason"]
  B -- 是 --> C["讀 parameter_values 最高版本<br/>沒有列 → seed（schema 預設或 mission 路徑）"]
  C -- 任何例外 --> R["回 rollback_value<br/>WARNING + fallback_reason"]
  C --> D["夾進 bounds"]
  D --> E{"policy 為 tighten_only / frozen<br/>且比 seed 更冒險？"}
  E -- 是 --> S["回 seed"]
  E -- 否 --> F{"落在特殊值？"}
  F -- 是 --> S
  F -- 否 --> OUT["回傳值"]
```

- **失敗不靜默：** 讀取失敗回登錄檔的 `rollback_value`（等於 seed），記 WARNING，並帶 `fallback_reason`，符合 [靜默失敗防治](../05_Quality_Assurance/靜默失敗防治-Fail-Silent-Prevention.md)；模組已列入 `DECISION_PATH_MODULES`。
- **不比 seed 更冒險：** `tighten_only` 與 `frozen` 的參數，儲存值若比 seed 更冒險就回 seed（`frozen` 恆為 seed）。`adaptive` 參數在 bounds 內可雙向。
- **特殊值不可達：** `0 = 不設上限`、`0 = 停止交易` 這類值會被夾回邊界內。**G10 注意：** 若消費端需要「人工把 `tradable_capital_pct` 設 0 以停止交易」這種開關，不能經過 `get_param`，要另外讀。
- **mission 類參數** 只走路徑（`resolve_mission_path`），數字不複製進程式或文件。

## 人工改設定

`SettingsService.save_settings_bulk` 在寫入設定之後，對每個已登記的鍵呼叫 `record_human_write`：

- 值與目前有效值不同才記一列 `source=human`，版本加一，`effective_from` 即新的**證據時鐘**起點（`evidence_clock_start(key)` 讀得到）。設定頁會送出整張表單，沒動的欄位不重置時鐘。
- 記錄失敗不吞掉：回傳 `(False, "PARAMETER_RECORD_FAILED")` 並記 ERROR（設定本身已寫入）。
- 未登記的鍵略過。

## 驗證指令

```bash
.venv/bin/python -m pytest tests/unit/services/test_param_policy.py tests/unit/test_fail_silent_policy.py tests/invariants tests/unit/config -q
scripts/ci_local.sh     # 拋棄式 Postgres 上跑 alembic upgrade head + alembic check
```

| 測試 | 驗證的事 |
| :--- | :--- |
| `test_get_param_failure_returns_rollback_with_marker` | 讀取失敗回 rollback、WARNING、有標記 |
| `test_value_clamped_to_bounds` | 超界值被夾回 |
| `test_never_riskier_than_seed` | tighten_only 不比 seed 冒險；失敗路徑回 seed |
| `test_human_write_recorded_and_resets_clock` | 人工寫入記為 human、版本遞增、時鐘重置 |
| `test_unchanged_human_write_does_not_reset_clock` | 整表單送出不重置未動的鍵 |
| `test_special_values_not_reachable` | 特殊值讀不到 |
| `test_settings_service_surfaces_record_failure` | 記錄失敗會回報 |

## 已知限制（2026-10-19 程式審查）

1. **停止交易開關不能走 `get_param`。** 人工把 `tradable_capital_pct` 設為 0（停止所有交易）時，`get_param` 會把它夾回登錄檔的下界 1，回傳值不再是 0。所以 `get_param` 絕不能當「停止交易」開關的來源；消費端（里程碑 G10）必須讀原始設定值來判斷。
2. **tighten_only／frozen 的不冒險替換未標記。** 儲存值若比 seed 更冒險，`get_param` 會回傳 seed，但結果的 `source` 仍可能標示為 `human`，而且沒有設定 `fallback_reason`。這是未標記的代換，違反 [靜默失敗防治](../05_Quality_Assurance/靜默失敗防治-Fail-Silent-Prevention.md)（憲法第 0 條）。修正 PR 進行中：會補上 `fallback_reason` 與 `stored_value` 欄位。

## G10 讀取點（2026-10-20，L6 已合併並部署）

七個讀取點已改為經 `get_param` 讀取；目前 seed 等於預設值、引擎尚未寫過任何值，所以行為不變。部署前已查證正式環境 `settings` 表中這六個鍵沒有覆寫列。

| 讀取點 | 鍵 | 備註 |
| :--- | :--- | :--- |
| `order_cap_policy.single_order_cap_usd` | `batch_deploy_max_order_usd` | 簽章保留 `settings_service`、`user_id` |
| `batch_cash_deployment_service`（約 366 行） | `batch_deploy_min_confidence` | |
| `sentinel_service`（約 4491 行） | `rotation_min_score_delta` | |
| `sentinel_service`（約 4561 行） | `rotation_min_holding_days` | 0＝關閉檢查，仍先讀原始設定 |
| `proposal_shadow_service._build_shared` | `universe_research_max_age_days` | |
| `ticker_universe_service.optimize_allocations` | `universe_research_max_age_days` | 每次呼叫讀一次，不在逐檔迴圈內讀 |
| `workflow_service.EventAnalysisWorkflow` | `event_analysis_daily_cap` | 0＝不設限，仍先讀原始設定 |

`get_param` 只讀 `parameter_values`，不讀 `settings`；日後從設定頁修改會由 `save_settings_bulk` 記為 `source=human`，仍會被讀到。

## 下一步

G4 序列檢定 → G5 邊際區間評估器 → G6 變更引擎（dry_run）；G10 才把消費端切到 `get_param`。
