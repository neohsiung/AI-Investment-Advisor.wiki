---
title: 章程變更引擎 (Charter Change Engine)
description: 自治章程 G6/G9：每日 0-LLM 任務對每個 adaptive 登錄參數判 loosen／tighten／hold，dry_run 只記錄不改任何值；放寬需五條件加預算，已套用的放寬由 CUSUM 監控並可回滾、連續回滾即降級
tags: [design, charter, parameters, change-engine, cusum, rollback, governance]
version: 1.0.0
created: 2026-10-19
updated: 2026-10-19
---

# 章程變更引擎 (Charter Change Engine, G6 + G9)

> **English summary.** A daily 0-LLM Celery task (`charter-parameter-engine`, 07:05) judges every `policy: adaptive` parameter of `config/parameter_registry.yaml` as loosen / tighten / hold from marginal-band evidence, records every verdict in `parameter_changes` and `charter_events` (migration 032), and writes a value only when `charter_state.mode` allows it. It ships in `dry_run`: no `parameter_values` row and no live setting is written. Applied loosenings are watched with CUSUM and rolled back on alarm; 2 rollbacks among the last 4 loosenings degrade the mode to `tighten_only`. Regime condition 5 is a SPY trend × volatility proxy and blocks loosening when it cannot be measured.

### 版本紀錄 (Version History)

| Date | Version | 這一版換掉了哪個想法 | Author |
| :--- | :--- | :--- | :--- |
| 2026-10-19 | 1.0.0 | 初版：引擎只在 dry_run 記錄；體制條件用純函式代理；dry_run 也登記試驗 | Claude |

## 1. 每日判定流程

```mermaid
flowchart TD
    A[07:05 run_parameter_engine] --> B[monitor_rollbacks: 已套用放寬的 CUSUM]
    B --> C[maybe_degrade: 最近 4 次放寬有 2 次回滾?]
    C --> D[讀 charter_state]
    D --> E{每個 adaptive 參數}
    E --> F[get_param 失敗或不在 grid 上 → hold + 原因]
    E --> G{收緊觸發? CUSUM 或負證據}
    G -- 是 --> H[verdict=tighten]
    G -- 否 --> I{class D 或 grid 邊緣?}
    I -- 是 --> J[verdict=hold + 原因]
    I -- 否 --> K[register_trial 並算 alpha=0.05/N_cum]
    K --> L{五條件 + 六道預算全成立?}
    L -- 否 --> J
    L -- 是 --> M[verdict=loosen]
    H --> N[寫 parameter_changes applied_at=NULL + charter_events verdict]
    M --> N
    J --> N
    N --> O{charter_state 允許套用?}
    O -- 否 --> P[停在記錄 dry_run 等]
    O -- 是 --> Q[record_value source=engine, 寫 apply 事件, 通知]
```

## 2. charter_state 轉換

```mermaid
stateDiagram-v2
    [*] --> dry_run
    dry_run --> apply: G11 啟用檢查器（本頁未實作）
    apply --> tighten_only: 最近 4 次放寬有 2 次回滾（G9）
    apply --> frozen: 看門狗違規（L5）
    apply --> human_stop: 操作者
    tighten_only --> apply: 操作者手動
```

套用規則：放寬只在 `apply`；收緊在 `apply`、`tighten_only`、`frozen`；`human_stop`（旗標或模式）一律不套用；找不到 `charter_state` 列時只記錄並標記 `charter_state_missing`。

## 3. 判決表

| 條件 | 判決 | 寫入 |
| :--- | :--- | :--- |
| 收緊觸發（63 日×1 倍成本序列 CUSUM 報警，或 n≥10 且 mean+se<0） | tighten | 記錄；模式允許才寫 `engine` 版本 |
| 五條件與六道預算全成立 | loosen | 記錄；僅 `apply` 才寫 `engine` 版本 |
| 任一條件不成立、不可量測、資料缺漏 | hold（附原因） | 只記錄 |
| class D、grid 邊緣、讀取失敗、不在 grid 上 | hold（附標記） | 只記錄 |

放寬五條件：(1) 信賴序列下界 >0（含 n≥30）；(2) 連續 3 個 21 日窗口皆正、累積單調、無單窗口占比 >50%；(3) 連續 2 個 63 日窗口皆正；(4) n≥登錄檔 `min_n`；(5) 體制條件成立。5 日與 63 日、1× 與 2× 成本各自檢定，2× 成本為負即擋。預算：冷卻、無放寬在途、每季一次、試驗預算（含 `strategy_trials`）、兩季回滾冷卻、引擎未降級。

回滾：已套用放寬以 5 日×1 倍序列對「放寬前均值」做 CUSUM，n≥10 且報警即還原前值（`source='rollback'`，`verdict='rolled_back'`）。體制代理：SPY 對 200 日均線的趨勢乘以 21 日波動相對 252 日滾動中位數；資料缺漏即 `not_measurable`。

## 4. 驗證指令

```bash
.venv/bin/python -m pytest tests/unit/services/test_parameter_engine.py tests/unit/services/test_parameter_engine_behaviour.py tests/unit/evaluation/test_regime.py -q
scripts/ci_local.sh    # charter_e2e 步驟含 tests/e2e/charter/test_g6_engine_pg.py
.venv/bin/celery -A src.infrastructure.celery_app inspect registered | grep run_parameter_engine   # 部署後
docker exec advisor_prod_db psql -U postgres -d advisor_prod -Atc "SELECT kind, count(*) FROM charter_events GROUP BY 1"
```

## 5. 我不確定的地方

- 體制代理是設計選擇，不是從歷史資料校準；週與決策日的對應以 63 日序列的工作日索引近似。
- dry_run 也登記試驗，會墊高 `N_cum` 並消耗季試驗額度。
- 每個 adaptive 參數每天寫一列 `parameter_changes`（含 hold），列數成長約每年 2 千列。
