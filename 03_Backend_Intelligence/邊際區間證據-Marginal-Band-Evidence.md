---
title: 邊際區間證據 (Marginal-Band Evidence)
description: G5 邊際區間評估器：唯讀，把 G1/G1b 觀察與已結算反事實列整理成扣成本、帶方向的淨報酬序列，供變更引擎與週報使用；不寫任何表、不需遷移
tags: [evidence, charter, evaluator, counterfactual, verification]
version: 1.0.0
created: 2026-10-19
updated: 2026-10-19
---

# 邊際區間證據 (Marginal-Band Evidence)

### 版本紀錄 (Version History)

| Date | Version | 這一版換掉了哪個想法 | Author |
| :--- | :--- | :--- | :--- |
| 2026-10-23 | v1.1 | 新增 `universe_research_max_age_days` 研究年齡帶紀錄（僅記錄，PR #237） | Claude |
| 2026-10-19 | v1.0.0 | 初版。以前沒有任何程式把記錄器的資料變成可檢定的序列；這一版新增唯讀評估器，扣成本並做 2 倍壓力測試，不另建結算器。 | Claude Sonnet 5.5 |

> **English summary.** `src/services/marginal_band_evaluator.py` (G5) is a read-only evaluator. For a registry key and a challenger value it selects the settled counterfactual decisions that fall in the half-open band between the current and challenger threshold, orients alpha by trade direction, subtracts round-trip cost at 1x and 2x, and returns per-decision and zero-filled daily series for the change engine (G6) and weekly digest. It writes nothing, needs no migration and adds no settler.

## 1. 目的

ADR-003 的放寬條件以「若門檻改為挑戰值，新納入（放寬）或新排除（收緊）的那批決策，事後淨報酬如何」為輸入。評估器只負責把這批決策整理成序列，不做決策、不寫入任何表。

## 2. 資料流

```mermaid
flowchart LR
    A[batch_cash_deployment / proposal_shadow] -->|G1 記錄| B[(threshold_band_observations)]
    C[capital rotation] -->|G1b 記錄| D[(rotation_pair_observations)]
    B -->|每筆 2 列 horizon 5/63| E[(decision_outcomes\nis_counterfactual=true)]
    D -->|每筆 4 列 BUY+SELL 兩腿| E
    F[outcome_reflection_service\n每 5 分鐘結算] -->|填 alpha_pct / realized_return_pct| E
    B --> G[marginal_band_evaluator]
    D --> G
    E --> G
    H[config/evaluation.yaml\ncost_bps_per_side, cost_multipliers] --> G
    G --> I[BandSeries\nnet_returns / daily_returns / n]
    I --> J[G6 變更引擎 / 週報]
```

## 3. 規則

| 項目 | 規則 |
| :--- | :--- |
| 邊際區間 | `lo <= score < hi`，`lo/hi = min/max(current, challenger)`；通過規則皆為 `score >= threshold` |
| 方向 | 資料庫 `alpha_pct` 為多方視角；評估器以 `signed_alpha(alpha, direction_of_signal(signal))` 校正 |
| 成本 | threshold_band：`2 × cost_bps_per_side / 100 × 倍數`（%）；rotation：列上的 `friction_pct × 倍數` |
| 缺摩擦資料 | rotation 列 `friction_pct IS NULL` → 排除並計入 `excluded_missing_friction`，不補預設 |
| rotation 毛報酬 | `buy.realized_return_pct - sell.realized_return_pct`，兩腿皆須已結算 |
| rotation 交叉條件 | `min_score_delta` 的證據只取 `holding_age_days >= min_holding_days` 的列；`min_holding_days` 的證據只取 `score_delta >= min_score_delta` 的列 |
| 無記錄器的鍵 | 每個 (horizon, 倍數) 都回 `unavailable_reason='no_recorder_for_key'`，引擎應判 hold |
| DB 失敗 | raise，不回假序列 |
| 交易日 | 以工作日近似（無美股假日）；5 日 horizon 為日曆日 |
| sigma 上估 | `max(2%, 1.25 × winsorised 樣本標準差)`，為設計常數 |

## 4. 驗證 (Verification)

單元測試：

```bash
.venv/bin/python -m pytest tests/unit/services/test_marginal_band_evaluator.py -q
```

正式環境有多少帶內觀察與已結算反事實列（唯讀）：

```sql
SELECT o.threshold_key, count(*) AS obs, count(d.resolved_at) AS settled
FROM threshold_band_observations o
LEFT JOIN decision_outcomes d ON d.proposal_id = o.id AND d.is_counterfactual = TRUE
GROUP BY 1;

SELECT decision, count(*) AS n,
       count(*) FILTER (WHERE data_marker IS NULL) AS ok,
       count(*) FILTER (WHERE friction_pct IS NULL) AS no_friction
FROM rotation_pair_observations GROUP BY 1;

SELECT horizon_days,
       count(*) FILTER (WHERE resolved_at IS NULL) AS pending,
       count(*) FILTER (WHERE resolved_at IS NOT NULL) AS done
FROM decision_outcomes WHERE is_counterfactual GROUP BY 1;
```

撰寫當日（2026-10-19）的結果：threshold_band 0 筆；rotation 3 筆（皆 `blocked_min_holding`、皆有摩擦值）；反事實列 horizon 5 與 63 各 6 筆，全部尚未結算。因此目前所有序列 `n=0`，證據要等結算後才會累積。

## 5. 相關 (See Also)

- [靜默失敗防治](./靜默失敗防治-Fail-Silent-Prevention.md)：模組已列入 `DECISION_PATH_MODULES`。
- [門檻帶紀錄器](../03_Backend_Intelligence/門檻帶紀錄器-Threshold-Band-Recorder.md)、[序列證據統計與放寬條件](./序列證據統計與放寬條件-Sequential-Evidence-Tests.md)

## 研究年齡帶 (Research-age band, 2026-10-23)

<!-- TW -->
`proposal_shadow_service` 對每個 BUY 訊號另記一列：`threshold_key = universe_research_max_age_days`、`source_service = event_shadow_research_age`。年齡取負值（`score = -年齡`、`threshold = -上限`），沿用 `passed = score >= threshold`，讀作「年齡 <= 上限」；紀錄帶半寬 7 天；缺研究列以 `_insufficient_data:score` 標記，不補預設年齡；另有 5 日與 63 日反事實列。**僅記錄**：參數仍是 `tighten_only`，升回 adaptive 需要評估器設定與 ADR（R3），要等資料累積。查詢：

```bash
docker exec advisor_prod_db psql -U postgres -d advisor_prod -At -c "select passed, count(*) from threshold_band_observations where threshold_key='universe_research_max_age_days' group by 1"
```

<!-- EN -->
Each BUY signal now also writes a band row for `universe_research_max_age_days` (age stored negated so `passed` means age <= max; ±7-day band; missing research is marked, not defaulted; 5d/63d counterfactual rows). Recording only; promotion back to adaptive is a separate R3 change.
