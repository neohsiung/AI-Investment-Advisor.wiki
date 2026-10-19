# 登錄鍵寫入棘輪 (Registered-Key Writer Ratchet, G3)

### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-10-19 | v1.0 | 初版：遺傳演化引擎改為只寫提案（`parameter_proposals`），新增「登錄鍵只能由 UI 設定路徑或參數引擎寫入」的 AST 棘輪。 | Claude |

## 🇹🇼 繁體中文

### 為什麼
`factor_genetic_evolution_engine` 在演化閘門開啟且晉級時，會直接把 `tactical_*` 寫進實盤設定，這是 AGENTS.md 規則 3（演化程式不得直接寫實盤設定）一直靠閘門才沒發作的例外。G3 把例外拿掉：引擎只登記提案，是否生效交給核可路徑。閘門 `enable_autonomous_evolution_beat`（預設關）不動，閘門關閉時什麼都不跑，所以實盤行為沒有改變。

### 怎麼運作
```mermaid
flowchart LR
  GA[遺傳演化引擎] -- 晉級通過 --> P[(parameter_proposals<br/>status=proposed)]
  P -. 核可後 .-> UI[UI 設定路徑 / 未來參數引擎]
  UI --> S[(settings)]
  GA -. 不再直接寫入 .-x S
  R[AST 棘輪] -- 掃描 src/ services/ --> GA
  R -- 基準檔只減不增 --> B[registered_key_writers_baseline.json]
```

- 受保護的鍵 = `config/parameter_registry.yaml` 中 `store: settings` 的鍵，加上補充清單（`tactical_*`、`factor_liquidity_premium_weight`，登錄檔尚未列入）。
- 棘輪辨識三種寫入：字串常值鍵（`literal`）、鍵為變數而可能命中（`dynamic`）、對 `settings` 表的原生 SQL（`raw_sql`）。
- 允許清單：設定服務與倉儲、`src/api/v1/endpoints/settings.py`、未來的 `src/services/parameter_engine.py`。其餘模組超出基準即失敗；基準比現況寬鬆也失敗（只准縮小）。
- 目前基準仍有遺留違規（如 `strategy_auto_evolution_service.py`），列在基準檔，待後續清除。
- 規則 1 與 3 日後由 ADR-003 修訂；本批不寫 ADR。

### 驗證指令
```bash
.venv/bin/python -m pytest tests/invariants tests/unit/config -q
.venv/bin/python -m pytest tests/unit/services/test_factor_genetic_evolution_proposals.py -q
# 清理遺留違規後收緊基準（拒絕調高任何數字）
.venv/bin/python -m tests.invariants.test_registered_key_writers --update
```
