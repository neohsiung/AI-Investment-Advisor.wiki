# 分層棘輪 (Layering Ratchet)

### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-10-18 | v1.0.0 | 初版（里程碑 M-B0）。以 AST 量測錯向依賴、超大檔、函式內延遲 import 三項，只准縮小不准變大。 | Claude Sonnet 5.5 |
| 2026-10-19 | v1.1.0 | 「基準檔比現況寬鬆」移出 pytest，改為 `--check-tight`（`ci_local.sh` 印警告）；基準檔改為一鍵一行、不存總數。 | Claude Sonnet 5.5 |

---

> **English summary.** `tests/invariants/test_layering.py` is a ratchet over `src/` and `services/`: it counts
> (1) imports that point the wrong way across layers, (2) files over 1500 lines, (3) function-level lazy imports,
> and compares them with `tests/invariants/layering_baseline.json`. Any rise or new offender fails; `--update` can
> only shrink the baseline. No production code was moved or edited.
>
> v1.1.0: a baseline that is merely looser than reality no longer fails pytest (it caused false reds when
> PRs merged out of order); `--check-tight` reports it, and the JSON is one key per line with no stored total
> so concurrent PRs merge cleanly. Regressions still block.

## 這一版換掉的想法

之前「分層」只存在於文件。現在資料夾還沒拆，但**路徑對層級對照表**（測試檔內的 `LAYER_PREFIXES`）先把架構寫成可執行的規則；之後每個重構 PR 只能讓數字變小。

## 為什麼這樣切

重構要分很多個 PR，期間不能有人在另一頭新增同類問題。棘輪不要求一次清零，只鎖住「不再惡化」，所以 R0、不改行為。規則只收**今天已有明確方向**的邊：`application → adapters/infrastructure` 要等 `domain.ports` 建好才有意義，現在加入只會是噪音，所以暫不列入。

```mermaid
flowchart TD
  EP[entrypoints<br/>services/ · src/api · src/workflow · Celery tasks] --> APP
  APP[application<br/>src/services · agents · evaluation · tracking] --> DOM
  AD[adapters<br/>src/repositories · src/data] --> DOM
  INF[infrastructure<br/>src/infrastructure：佇列、快取、LLM 閘道] -.不得依賴.-> APP
  DOM[domain<br/>src/domain：模型、契約、ports]
  SH[shared<br/>src/config · src/utils]
  APP -.不得依賴.-> EP
  AD -.不得依賴.-> APP
  DOM -.不得依賴任何上層.-> APP
```

讀圖重點：實線是允許的方向，虛線是被測試計為違規的反向邊。`shared` 是任何層都能匯入的底層，所以它自己不得匯入其他層。

## 量測與行為

| 量測 | 失敗條件 | 驗證指令 |
| :--- | :--- | :--- |
| 錯向依賴（每檔、每條邊） | 出現基準檔沒有的邊 | `.venv/bin/python -m pytest tests/invariants/test_layering.py -q` |
| 超過 1500 行的檔 | 新檔出現，或既有檔變長 | 同上 |
| 函式內延遲 import 總數 | 總數上升 | 同上 |
| 基準檔比現況寬鬆 | **不阻擋**。只由 `--check-tight` 回報（exit 1）；`scripts/ci_local.sh` 印警告 | `.venv/bin/python -m tests.invariants.test_layering --check-tight` |
| 新頂層套件沒歸層 | 檔案不在 `LAYER_PREFIXES` 內 | 同上 |

## 日常操作

清掉一個違規後，收緊基準檔（只會縮小；若有任何數字上升會拒絕並印出原因）：

```bash
.venv/bin/python -m tests.invariants.test_layering --update
```

功能 PR 不必跑 `--update`：基準檔只會比現況寬鬆，不會讓阻擋測試失敗，也就不會與其他 PR 在 JSON 上衝突；清理類 PR 或排程步驟再收緊即可。檢查是否寬鬆：

```bash
.venv/bin/python -m tests.invariants.test_layering --check-tight
```

基準檔格式：每個檔案一行、按路徑排序，延遲 import 以逐檔 `lazy_imports` 記錄、不存總數（總數是加總），所以兩個 PR 動不同檔案就不會衝突。

**不要手改 JSON 讓測試過。** 要加入新套件，先在 `LAYER_PREFIXES` 歸層。

## 失效模式

- 取捨：基準檔可暫時寬鬆，期間少量「抵銷式」增加（先被他 PR 清掉的額度）不會被擋；由 `--check-tight` 與定期 `--update` 收回，不改變阻擋規則本身。

- 靜態 AST 看不到 `importlib.import_module("...")` 這類動態匯入，那不在量測範圍。
- 路徑對照表歸錯層會讓某些邊被誤判；改對照表會改變基準，需在 PR 說明並重跑 `--update`（若數字上升它會拒絕，此時先修表再修碼）。
- 回滾：刪除 `tests/invariants/test_layering.py` 與 `layering_baseline.json` 即可，無執行期影響。

## 相關頁面

[[靜默失敗防治-Fail-Silent-Prevention|靜默失敗防治]] · [[使命與不變量-Mission-and-Invariants|使命與不變量]] · [[文件規範-Wiki-Standard|文件規範]]
