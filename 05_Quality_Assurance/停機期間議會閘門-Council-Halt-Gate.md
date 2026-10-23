# 停機期間議會閘門 (Council Halt Gate)

### 版本紀錄 (Version History)
| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-10-23 | v1.0 | 新增：章程停機中，對未持有標的的新聞警報不開議會（PR #235） | Claude |

**誰該看 (Persona)**：維運者想知道為什麼議會場數變少、要怎麼查略過了多少；開發者要改哨兵升級流程。
**Who should read**: operators asking why councils dropped and how to count the skips; developers touching the sentinel escalation path.

---

<!-- TW -->
## 為什麼需要

章程停機（`charter_state` 為 `frozen` 或 `human_stop`）時，風控閘門拒絕新的非安全買單。對**沒有持有的標的**，哨兵的新聞警報只可能得出「買進」，無法執行；開議會只是白花 LLM 成本（議會的 CIO 用 smart 階層，是花費主體）。K1（年化 LLM 成本占淨值比）違規正是停機的原因之一，所以這個閘門同時幫助 K1 解除。

## 行為

`src/services/council_halt_gate.py` 的 `skip_for_halt`，由 `sentinel_service._do_send_alert` 在待處理單防護旁呼叫。**全部成立才略過**：

| 條件 | 說明 |
| :--- | :--- |
| 一般新聞觸發 | id 以 `news_` 開頭，或 type／trigger_type 為新聞；`CRITICAL` 或優先級 0、1 一律不略過 |
| 有明確標的 | `ticker` 欄位，或 id 的第二段（如 `news_AMZN_0.80`） |
| 章程停機中 | `frozen` 或 `human_stop` |
| 沒有持有 | 標的與 `affected_tickers` 都不在持倉（數量 > 0） |

**任何存疑都不略過**（議會照舊）：讀不到章程狀態、讀不到持倉、沒有標的、價格／風險／現金觸發。這個閘門只會減少花費，不新增任何交易；解除停機後自動失效。

## 留痕（不靜默）

每次略過寫一條 `council_skipped:charter_halt` 的 WARNING，並在 `event_logs` 加一列（title 同上，metadata 有 `council_skipped`、`tickers`、`signal_id`、`charter_mode`）。週報（[[章程週報-Charter-Weekly-Digest]]）的「議會與停機略過」段顯示近 7 日議會場數與略過次數；讀不到顯示 `unknown`，不是 0。

## 驗證指令

```bash
.venv/bin/python -m pytest tests/unit/services/test_council_halt_gate.py tests/unit/services/test_sentinel_service.py -q
docker exec advisor_prod_db psql -U postgres -d advisor_prod -At -c "select count(*) from event_logs where title='council_skipped:charter_halt'"
docker exec advisor_prod_db psql -U postgres -d advisor_prod -At -c "select count(*) from council_minutes where created_at > now() - interval '24 hours'"
```

## 已知限制

- 持倉標的（例如 SPY）的新聞議會不受影響；這類議會的價值是否值得，要等證據（議會結果與成本）再判。
- 預估效果來自標的分佈（近 3 天 32 場議會中約 12 場在未持有的 JPM、AMZN），不是實測。

<!-- EN -->
## Why

While the charter halt is on, the risk gateway refuses new non-safety BUYs. A sentinel news alert about a ticker we do not hold can only lead to a BUY, so a council on it spends LLM money on an outcome that cannot be executed. K1 (annualised LLM cost over NAV) is one of the reasons for the halt, so the gate also helps K1 clear.

## Behaviour

`skip_for_halt` in `src/services/council_halt_gate.py`, called from `sentinel_service._do_send_alert`. It skips only when ALL hold: plain news trigger (not CRITICAL, priority not 0/1), a resolvable ticker, halt on (`frozen`/`human_stop`), and neither the ticker nor `affected_tickers` held. Any doubt (unreadable state or holdings, no ticker, price/risk/cash triggers) keeps the council. It can only reduce spend, never adds a trade, and lapses when the halt lifts.

## Trace (never silent)

Each skip logs a `council_skipped:charter_halt` WARNING and writes an `event_logs` row. The weekly digest shows councils run and skipped over 7 days; an unreadable count is `unknown`, not zero.

## Verification

See the commands above. Known limits: councils on held tickers (e.g. SPY) are unchanged; the effect estimate comes from the ticker mix, not a measurement.

---

### 參考資源 (References)
- `src/services/council_halt_gate.py`、`src/services/sentinel_service.py`（`_do_send_alert`）
- [[章程停機-Charter-Halt]]、[[章程週報-Charter-Weekly-Digest]]
