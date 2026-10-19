---
title: 門檻帶紀錄器 (Threshold Band Recorder)
description: 自治章程 G1：對每個靠近門檻的訊號（通過或被拒）記下分數與當時門檻，讓日後能量測「邊際帶」的淨 alpha；只記錄，不改任何決策或下單
tags: [design, charter, thresholds, evidence, counterfactual, g1]
version: 0.1.0
created: 2026-10-19
updated: 2026-10-19
---

# 門檻帶紀錄器 (Threshold Band Recorder)

> **狀態（2026-10-19）：G1 已實作於 PR 分支，尚未部署。** 只多寫資料庫，不改變任何決策、下單或實盤行為（風險等級 R2）。

### 版本紀錄 (Version History)

| Date | Version | 這一版換掉了哪個想法 | Author |
| :--- | :--- | :--- | :--- |
| 2026-10-19 | v0.1 | 初版。以前只有「被拒的提案」會寫反事實列，而且那一列沒有分數、沒有當時的門檻，放寬門檻時找不到證據來源。這一版改為：門檻附近的每個訊號，不論通過或被拒，都寫一列觀察（分數、門檻、差距、價格）加兩筆反事實 outcome。 | Claude |

> **English summary.** Loosening a threshold (e.g. `batch_deploy_min_confidence`, `auto_trade_threshold_sell`) needs evidence about signals just above *and* just below it. The recorder writes one `threshold_band_observations` row per in-band signal (score, threshold in force, margin, passed, price) plus 5d/63d counterfactual `decision_outcomes` rows, so the existing resolver fills in return and alpha. A missing score or price is never defaulted: the row carries `data_marker` (`_insufficient_data:price|score`) and is counted in a WARNING line. Recording only; it never changes a decision.

## 讀者與缺口

給 G2 以後的評估器作者與審查者。他缺的是：證據放在哪張表、哪些列不可信、怎麼取出邊際帶。

## 總覽

```mermaid
flowchart LR
  B["batch_cash_deployment<br/>rank_candidates(observer)"] --> R
  S["proposal_shadow_service<br/>_record_one"] --> R
  R["threshold_band_recorder<br/>build_observation → record_band_observations"] --> O[("threshold_band_observations")]
  R --> D[("decision_outcomes<br/>agent_name=threshold_band<br/>is_counterfactual")]
  D --> RES["既有 outcome resolver<br/>補 return / alpha"]
  O --> EV["G2+ 評估器（未實作）"]
  RES --> EV
```

讀圖重點：兩個呼叫端只把「看到的分數與門檻」交給紀錄器；`rank_candidates` 的回傳值與有無 observer 無關。評估器要 join 兩張表：觀察表給分數與門檻，`decision_outcomes` 給事後報酬。

## 行為表

| 情境 | 結果 | 驗證指令 |
| :--- | :--- | :--- |
| 訊號分數在門檻 ±`BAND_HALFWIDTH`（2.0 分）內，通過 | 一列觀察（`passed=true`）＋ 5d/63d 兩筆反事實 outcome | `.venv/bin/python -m pytest tests/unit/services/test_threshold_band_recorder.py::test_passing_signal_also_gets_counterfactual_row -q` |
| 同上，但被拒 | 同樣寫入，`passed=false`、`margin<0` | `…::test_rejected_signal_also_recorded_with_its_threshold` |
| 分數離門檻太遠 | 不寫（只計入 `outside_band`） | `…::test_out_of_band_observation_is_not_recorded` |
| 查不到價格或價格查詢丟例外 | 照寫觀察列，`data_marker=_insufficient_data:price`、`price` 為 NULL、不寫 outcome，WARNING 帶 `missing_price=N` | `…::test_missing_price_row_is_marked_and_counted` |
| 訊號沒有分數 | `data_marker=_insufficient_data:score`、`score/passed` 為 NULL、不寫 outcome | `…::test_missing_score_row_is_marked_counted_and_has_no_outcome` |
| 同一天同一訊號重複 | 以唯一鍵去重，outcome 不重複 | `…::test_same_day_repeat_is_idempotent_no_duplicate_outcomes` |
| 紀錄器自己壞掉 | 呼叫端記 WARNING 並繼續；提案列與其反事實照寫 | `.venv/bin/python -m pytest tests/unit/services/test_proposal_shadow_service.py::test_recorder_never_changes_decision_of_shadow_path -q` |
| 有無 observer，`rank_candidates` 輸出 | 完全相同 | `.venv/bin/python -m pytest tests/unit/services/test_threshold_band_recorder.py::test_recorder_never_changes_decision -q` |

事件路徑（`proposal_shadow_service`）對 BUY 用 `auto_trade_threshold`、對 SELL 用 `auto_trade_threshold_sell`，分數與門檻都換算到 0–10（超過 10 視為 0–100 刻度），規則與 `automated_trading_service` 一致。批次建倉用 `batch_deploy_min_confidence`，只計入「資金缺口夠大」的候選，所以邊際帶不會混進根本無法被資助的標的。

## 取出邊際帶（給評估器）

```sql
SELECT o.threshold_key, o.passed, o.margin, d.horizon_days, d.realized_return_pct, d.alpha_pct
FROM threshold_band_observations o
JOIN decision_outcomes d ON d.proposal_id = o.id AND d.source = 'threshold_band'
WHERE o.data_marker IS NULL AND d.resolved_at IS NOT NULL;
```

`decision_outcomes.proposal_id` 在這類列裡放的是觀察列 id，不是 `trade_proposals.id`；`source='threshold_band'` 用來區分。其他讀 `decision_outcomes` 的服務本來就排除 `is_counterfactual`。

查帶有標記的列數（驗證「缺資料有被數到」）：

```sql
SELECT threshold_key, data_marker, COUNT(*) FROM threshold_band_observations
WHERE data_marker IS NOT NULL GROUP BY 1, 2;
```

## 失效模式與回滾

- **紀錄器寫入失敗：** 呼叫端 WARNING `threshold_band: recording … failed`，決策不受影響；缺的是證據，不是行為。
- **帶寬不夠：** `BAND_HALFWIDTH` 必須蓋住登錄檔裡使用這個紀錄器的門檻的 bounds；放寬 bounds 前先檢查。
- **回滾：** `alembic downgrade 027_trade_proposals` 會 `DROP TABLE threshold_band_observations`；已寫入的 `decision_outcomes` 反事實列可用 `DELETE … WHERE agent_name='threshold_band'` 移除。
- **範圍：** G1 只接了批次建倉與事件路徑；輪動門檻（`rotation_min_score_delta`、`rotation_min_holding_days`）與 `auto_trade_threshold_sell` 的登錄項尚待後續接線／登記。

## 相關頁面

- [參數登錄檔](./參數登錄檔-Parameter-Registry.md)（G0；`counterfactual_source: threshold_band_recorder` 指向這裡）
- [自適應閘門與證據迴圈](./自適應閘門與證據迴圈-Adaptive-Gate-Policy.md)
