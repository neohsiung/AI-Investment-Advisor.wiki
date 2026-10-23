# 標的池影子驗證 (Universe Shadow Validation)

### 版本紀錄 (Version History)
| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-10-23 | v1.0 | 新增：入場與輪替在要求影子驗證時 fail-closed（PR #231、#233） | Claude |

**誰該看 (Persona)**：維運者想知道新標的怎麼進實盤池、為什麼輪替停了；開發者要改 `UniverseLifecycleService`。
**Who should read**: operators asking how a new ticker reaches the live pool and why rotation stopped; developers touching `UniverseLifecycleService`.

---

<!-- TW -->
## 原則

新增一檔可交易標的是放寬，沒有證據不能做（[[無證據不放寬-No-Evidence-Free-Loosening]]）。「證據」是影子驗證：候選標的先進影子軌道，虛擬跟單 7 至 14 天，達成損益與回撤門檻才晉升（`ShadowPromotionOrchestrator`）。

## 設定與預設

`universe_require_shadow_validation`（schema 預設 `true`）。`UniverseLifecycleService._shadow_validation_required()` 的規則：

| 讀到的值 | 結果 |
| :--- | :--- |
| 缺漏（None） | 要求驗證 |
| 讀取例外 | 要求驗證，記 WARNING |
| `true` | 要求驗證 |
| 明確 `false`／`0`／`no` | 不要求（操作者明確關閉） |

## 兩條路徑的行為

| 路徑 | 要求影子驗證時 | 不要求時（明確 false） |
| :--- | :--- | :--- |
| 入場 `screen_and_admit_candidates`（PR #231） | 候選標的進 `shadow` 並開影子部位 | 直接進 `active`（過板塊漂移防護） |
| 輪替 `evolve_active_pool`（PR #233） | **略過**：不評估、不降級、不晉升，回傳 `rotation_count: 0` | 品質分數贏過弱標的達門檻（預設 1.5 分）即換 |

修正前的缺口：設定讀不到時，入場的後備值是 `False`（直接進實盤池），與 schema 預設 `true` 矛盾；輪替則完全不看這個設定，連 `true` 時也會讓候選標的不經影子證據直接成為 `active`。歷史上輪替只發生過一次（2026-10-16）。

## 驗證指令

```bash
.venv/bin/python -m pytest tests/unit/services/test_shadow_ledger_service.py tests/unit/services/test_candidate_pool_lifecycle.py -q
docker exec advisor_prod_db psql -U postgres -d advisor_prod -At -c "select action, count(*) from ticker_universe_logs group by 1 order by 2 desc"
docker exec advisor_prod_db psql -U postgres -d advisor_prod -At -c "select * from settings where key='universe_require_shadow_validation'"   # 無列＝用 schema 預設 true
```

## 已知限制

- 影子晉升路徑（`ShadowPromotionOrchestrator`）在正式環境是否有人使用、候選標的會不會真的進影子軌道，未逐一驗證。若實盤池長期不換血，要另外檢視。
- 操作者明確把設定關成 `false` 時仍會直接進實盤池；是否把它納入章程受管參數，是另一個決定。

<!-- EN -->
## Principle

Adding a tradeable ticker is a loosening and needs evidence. The evidence is shadow validation: a candidate tracks virtually for 7–14 days and is promoted only if it clears the PnL and drawdown hurdles (`ShadowPromotionOrchestrator`).

## Setting and defaults

`universe_require_shadow_validation` (schema default `true`). Missing or unreadable means "require validation" (unreadable also logs a WARNING). Only a readable explicit `false` skips it.

## Behaviour

Admission (`screen_and_admit_candidates`, #231) sends candidates to `shadow` when validation is required, otherwise straight to `active` (through the sector drift guard). Rotation (`evolve_active_pool`, #233) is skipped entirely when validation is required (`rotation_count: 0`); with an explicit `false` it swaps a weak active for a stronger candidate as before. Before the fix the admission fallback was `False`, contradicting the schema default, and rotation ignored the setting altogether. Rotation had happened once (2026-10-16).

## Known limits

Whether the shadow promotion path is in use on production was not verified; an explicit operator `false` still admits directly.

---

### 參考資源 (References)
- `src/services/universe_lifecycle_service.py`、`src/services/shadow_promotion_orchestrator.py`、`src/services/shadow_ledger_service.py`
