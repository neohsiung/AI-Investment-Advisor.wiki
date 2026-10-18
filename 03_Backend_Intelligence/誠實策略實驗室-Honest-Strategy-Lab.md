# 誠實策略實驗室 (Honest Strategy Lab, M-A1)

> **English summary.** The offline strategy lab (`StrategyLabService`) used to promote variants on today's large-cap
> winners at a hardcoded 10 bps cost, which biased the evidence gate toward passing. M-A1 moves cost and universe into
> `config/evaluation.yaml`, evaluates on a fixed ex-ante ETF universe, and makes a variant promotable only if DSR and
> t-stat pass at **both 1x and 2x cost**. Every (variant, cost level) is a trial in the multiple-testing ledger N.
> No live-trading behaviour changes (risk R2; lab only produces `shadow_candidate`, never capital).

## 這一版換掉的想法

舊想法：「變體在今天的大型股池、單一成本 10 bps 下通過 DSR 與 t 值，就算有證據。」
新想法：證據必須在**事前固定的 ETF 宇宙**上、**成本放大一倍仍成立**才算，且每多測一個成本水準，N 就多一筆。
舊帳本的列（大型股池、單一成本）保留不動，仍計入 N，所以 N 只會變嚴，不會被重置。

## 讀者與下一步

讀者是維護者與之後依賴實驗室結果的里程碑（G5 邊際區間評估器、M-A2 以後的策略目錄）。
你要知道的只有三件事：成本與宇宙改去哪裡改、什麼條件才算 promotable、成本數字目前是未驗證的保守預設。

## 總覽圖

```mermaid
flowchart LR
  CFG[(config/evaluation.yaml<br/>cost_bps_per_side<br/>cost_multipliers 1x,2x<br/>etf_universe)] --> LD[load_evaluation<br/>pydantic 驗證]
  LD --> LAB[StrategyLabService]
  MIS[(config/mission.yaml<br/>DSR t 門檻 季試驗上限)] --> LAB
  LAB -->|每個變體 x 每個成本水準| REG{{登記 strategy_trials<br/>季額度不足則整個變體延後}}
  REG --> N[N = 全部試驗列數]
  N --> EV1[評估 1x 成本<br/>DSR 以 N 折減]
  N --> EV2[評估 2x 成本<br/>DSR 以 N 折減]
  EV1 --> AND{{兩者皆 promotable?}}
  EV2 --> AND
  AND -->|是| SC[shadow_candidate<br/>仍無資金]
  AND -->|否| RJ[rejected]
```

讀圖重點：N 在任何判定之前就把 1x 與 2x 兩列都算進去，所以 1x 的 DSR 也比舊版嚴；
變體要嘛在所有成本水準都登記並評估，要嘛整個延後，不會用殘缺的成本水準下結論。

## 行為表

| 情境 | 結果 | 驗證 |
|---|---|---|
| 變體只在 1x 通過、2x 失敗 | `rejected` | `.venv/bin/python -m pytest tests/unit/services/test_strategy_lab_service.py -k requires_both_cost_levels -q` |
| 變體只在 2x 通過 | `rejected`（不可能靠壓力水準晉升） | 同檔 `-k stress_only` |
| 成本來源 | 取自 `cost_bps_per_side` × 每個倍數，程式內無字面值 | 同檔 `-k cost_comes_from_config` |
| ETF 宇宙 | 由 `lab.universe` 讀自設定；排程不再使用大型股候選池 | 同檔 `-k etf_universe_loaded_from_config`、`-k task_loads_prices` |
| 試驗計數 | 每個（變體, 成本水準, 宇宙）一列；改宇宙或新增成本水準產生新試驗 | 同檔 `-k trials_counted_per_cost_level`、`-k universe_change` |
| 季試驗上限 | 沿用 `mission.budgets.max_hypothesis_trials_per_quarter`；一個變體需要的新列數超過剩餘額度則整個延後 | 同檔 `-k quarterly_cap` |
| 設定檔被弱化（拿掉 2x、宇宙為空、重複代號） | 載入失敗，CI 與部署前檢查擋下 | `.venv/bin/python -m pytest tests/unit/config/test_evaluation_config.py -q` |

整批驗收：

```bash
.venv/bin/python -m pytest tests/invariants tests/unit/config tests/unit/services -k strategy_lab -q
scripts/ci_local.sh
```

## 成本數字：目前是未驗證的保守預設（UNVERIFIED）

`cost_bps_per_side: 10` 是改版前就在用的數字，沿用為保守預設，`cost_basis_status` 標為
`unverified_conservative_default`。eToro 單筆手續費與滑價尚未實測，這裡沒有編造新數字。

**TODO（改變下一步動作的那件事）：** 用券商帳本唯讀估計實際單邊成本，把 `cost_bps_per_side` 換成實測值，
`cost_basis_status` 改 `measured` 並在 `cost_basis_note` 寫來源；載入器要求 `measured` 必須有說明。
估計時只讀 `transactions` 的 fees 欄與成交價對中價的偏離，不寫入、不碰正式環境設定。
換數字會改變成本水準，因此會產生新的試驗列（N 變大），這是預期行為。

## 失效模式與回滾

- ETF 價格歷史不足：`load_price_panel` 會剔除覆蓋率低於 90% 的代號並記警告；基準缺失則整個排程失敗並寫 error 日誌，不回傳假結果。
- 回滾：還原 `config/evaluation.yaml` 與 `strategy_lab_service.py` 即可；新增的試驗列留在帳本內，不刪（刪了會讓 N 偏小）。
- 宇宙僅是 ETF，仍非完整無存活者偏誤資料集（ETF 本身也會下市）；它降低而非消除偏誤。

## 相關頁面

- [單機轉型路線圖 (Roadmap M1-M8)](../00_Product_Strategy/單機轉型路線圖-Transformation-Roadmap-M1-M8.md)
- [影子交易畢業提拔與實盤輪轉閉環](./影子交易畢業提拔與實盤輪轉閉環-Shadow-Promotion-Loop.md)
