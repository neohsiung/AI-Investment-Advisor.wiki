---
title: 參數登錄檔 (Parameter Registry)
description: 自治章程的第一塊：事先登記「系統日後可以自己調整哪些門檻、可調到哪、憑什麼證據調」；G0 只有登錄檔與驗證，尚未被任何交易路徑讀取
tags: [design, charter, parameters, thresholds, self-governing, registry]
version: 0.1.0
created: 2026-10-18
updated: 2026-10-18
---

# 參數登錄檔 (Parameter Registry)

> **狀態（2026-10-18）：G0 已完成實作，尚未部署；沒有任何交易路徑讀取這份檔案，所以不改變任何實盤行為。** 後續里程碑（G2 讀取點、G6 變更引擎、G11 啟用）見 [自適應閘門與證據迴圈](自適應閘門與證據迴圈-Adaptive-Gate-Policy)。

### 版本紀錄 (Version History)

| Date | Version | 這一版換掉了哪個想法 | Author |
| :--- | :--- | :--- | :--- |
| 2026-10-18 | v0.1 | 初版。以前的設計是「放寬一律由人核准、系統只能收緊」；操作者要求最小化人工介入，且門檻可由系統調整、但須經驗證並形成趨勢。這一版改為：人只簽一次章程（ADR-003），章程把可調範圍事先登記在這份檔案，之後範圍內的變更由引擎自動執行。 | Claude |

> **English summary.** The registry pre-registers, per threshold, the discrete grid of values a future Change Engine may ever choose, the rollback value, the evidence metric and horizons, and whether the parameter may loosen at all. A discrete grid caps the number of trials N for multiple-testing correction; a rollback value equal to the schema default makes every change reversible; class-D parameters (the mechanisms that judge changes) can only tighten. G0 ships only the YAML, a strict pydantic loader and invariant tests. Nothing reads it at runtime yet.

## 為什麼先登記

「驗證過、趨勢成形才調整」只有在驗證標準事先固定時才查得出來。所以每個參數在動第一次之前就要登記：

- **離散格點（grid）：** 引擎只能挑格點上的值。格點數就是試驗次數 N 的上限，多重檢定的校正才算得出來。
- **回滾值：** 等於設定檔的預設值，任何變更都能退回。
- **特殊值：** 例如 `0 = 不設上限`、`0 = 停止交易`。格點不得包含特殊值，一步調整不可能跨進去。
- **證據：** 用哪個指標、看 5 日與 63 日兩個期間、至少 30 筆、反事實資料從哪裡來。
- **政策：** `adaptive`（格點內雙向）、`tighten_only`（只能收緊）、`frozen`。

## 結構

```mermaid
flowchart LR
  ADR["ADR-003<br/>人簽一次"] --> REG[("config/parameter_registry.yaml")]
  REG --> LOAD["src/config/parameter_registry.py<br/>extra=forbid，失敗即拋例外"]
  LOAD --> T["tests/invariants/<br/>test_parameter_registry.py"]
  SCH[("settings_schema.yaml")] --> T
  MIS[("mission.yaml")] --> T
  LOAD -.G2 之後.-> GP["param_policy.get_param<br/>唯一讀取點"]
  classDef later stroke-dasharray: 4 4;
  class GP later
```

讀這張圖：實線是 G0 已有的；虛線的讀取點是 G2 才會做的。

## 參數分類

| 類 | 意義 | 政策 | 例子（目前已登記） |
| :--- | :--- | :--- | :--- |
| A | 可逆、成本低 | adaptive 或 tighten_only | `event_analysis_daily_cap`（tighten_only，見下）、`benchmark_parking_max_order_usd` |
| B | 影響部位大小或選擇性 | adaptive 或 tighten_only | adaptive：`batch_deploy_min_confidence`、`rotation_min_score_delta`、`rotation_min_holding_days`；tighten_only（見下）：`universe_research_max_age_days`、`batch_deploy_max_order_usd` |
| C | 影響安全或資本曝險 | tighten_only | `tradable_capital_pct`、`stop_loss_pct` |
| D | 判斷變更的機制本身 | 只能收緊 | `promotion.min_deflated_sharpe`、`budgets.max_hypothesis_trials_per_quarter`（mission 路徑） |

`batch_deploy_min_confidence`、`rotation_min_score_delta`、`rotation_min_holding_days` 的反事實來源是「門檻附近全訊號記錄器」，它在里程碑 G1 才會有。在那之前，這三個參數就算被登記為 adaptive，也沒有證據可以驗證。

**ADR-004：三個沒有記錄器的參數降為 tighten_only。** `event_analysis_daily_cap`、`universe_research_max_age_days`、`batch_deploy_max_order_usd` 沒有任何東西記錄它們的結果（前者缺「每個有用決策的 LLM 成本」，中者的過期研究分數影子紀錄還沒接到邊際區間評估器，後者只記錄被壓到最小單以下的比例，沒有報酬），因此永遠通不過放寬檢定，卻每天產生空判決。降級後它們只能依證據往低風險移動，各自的 `untestable_reason` 寫明缺什麼；變更引擎每天判 3 個 adaptive 參數而不是 6 個。補上記錄器後，可再走同一條 R3 路徑升回 adaptive。驗證：`grep -c "policy: adaptive" config/parameter_registry.yaml` 應為 3。

mission 的值只登記**路徑**，不複製數字（AGENTS.md 規則 6）；改 mission 本身仍是 R3 加 ADR。

## 目前不變量（測試強制）

1. 設定檔鍵都存在於 `settings_schema.yaml`，且 `rollback_value` 等於 schema 預設值。
2. 格點遞增、落在 bounds 與 schema 的 min／max 內，包含回滾值，且不含特殊值。
3. D 類不得是 `adaptive`。
4. `adaptive` 必須有格點、5 日與 63 日兩個期間、`min_n >= 30`、冷卻期不短於 63 天。
5. 非 `adaptive` 必須寫 `untestable_reason`。
6. mission 參數必須是解析得到的路徑。
7. 載入器拒絕多餘欄位。

## 誠實的限制

- 這份登記**不代表系統一年內會調整這些參數**。以 $1.4k 的帳戶規模，經驗證的放寬一年約 0 到 1 次（估計，每月訊號量尚未量測，UNVERIFIED）。
- 第一批登記的值是我依 schema 預設與合理範圍挑的格點，不是實驗結果；ADR-003 簽核前，操作者應審視每一列的 grid 與 bounds。

## 驗證指令

```bash
.venv/bin/python -m pytest tests/invariants/test_parameter_registry.py -q
.venv/bin/python -m pytest tests/invariants tests/unit/config -q
```

2026-10-18 在 worktree 實跑：前者 12 passed，後者 71 passed。`scripts/ci_local.sh` 尚未跑。

## 下一步

G1 門檻附近全訊號記錄器 → G2 資料表與唯一讀取點 → G4 序列檢定函式庫 → G5 邊際區間評估器 → G6 變更引擎（dry_run）。啟用（G11）由程式判定條件，不需人按鈕。
