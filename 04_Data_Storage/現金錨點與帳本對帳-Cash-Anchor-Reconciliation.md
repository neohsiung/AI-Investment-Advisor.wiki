---
title: 現金錨點與帳本對帳 (Cash Anchor & Ledger Reconciliation)
description: 本地帳本現金如何收斂到券商現金；為何舊的逐日同步列永遠對不齊；買單回補的競態防護
tags: [ledger, reconciliation, cash, transactions, data-integrity]
version: 1.0.0
created: 2026-10-17
updated: 2026-10-17
---

# 現金錨點與帳本對帳 (Cash Anchor & Ledger Reconciliation)

### 版本紀錄 (Version History)

| Date | Version | 這一版換掉了哪個想法 | Author |
| :--- | :--- | :--- | :--- |
| 2026-10-17 | v1.0 | 初版。以前每天寫（或原地更新）一列 `CASH` 同步調整，想「補差額」；這一版改為**整個帳本只有一列錨點**，每次同步都重算，所以重複執行不會疊加，也不會把差額覆寫成 0。 | Claude |

> **English summary.** The old cash sync updated the same row in place and computed the diff against a balance that already included that row, so the second run of a day rewrote the diff to ~0 and the ledger never converged on the broker (local $3,372 vs broker $1,661). The new design keeps exactly one `LEDGER_ANCHOR` row per user; every sync deletes and recomputes it, so the sync is idempotent. A separate race guard stops the position backfill from duplicating a BUY the order path wrote moments earlier.

## 機制

```mermaid
flowchart TB
  B["券商可用現金 (eToro)"] --> S["_sync_cash_balance"]
  L["本地基底現金<br/>= 資金流 + 交易影響 + 舊同步列"] --> S
  S --> C["set_cash_anchor"]
  C --> D["刪除舊錨點列"]
  D --> E["寫入單一列 LEDGER_ANCHOR<br/>金額 = 券商現金 − 基底"]
  E --> R["get_cash_balance = 基底 + 錨點偏移 = 券商現金"]
  W["看門狗 K2"] -->|比對| R
```

讀這張圖：偏移量永遠由「券商現金 − 不含錨點的基底」重算，所以結果不依賴上一次同步寫了什麼。

## 為什麼舊做法永遠對不齊

| 舊行為 | 後果 |
| :--- | :--- |
| 同日第二次同步時更新同一列，差額卻用「已含該列的餘額」計算 | 差額被覆寫成約 0，缺口永遠補不回來 |
| 差額超過 $5,000 就略過 | 嚴重分岔時反而不修 |
| 每日寫入 DEPOSIT／WITHDRAWAL 同步列（累計數百筆來回對沖） | 帳本充滿雜訊，淨額仍錯 |

## 買單回補的競態防護

對帳會為「券商有、帳本沒有買單紀錄」的持倉補一筆買單。系統自己下單後約 2 秒內對帳就可能讀到舊快照，於是補出重複紀錄（之後再由一筆同數量的賣出調整抵銷）。現在寫回補列前，會用新查詢確認同日是否已有數量相近（±1%）的買單；查詢失敗時跳過本輪，不亂猜。

## 行為與驗證指令

| 行為 | 驗證指令 |
| :--- | :--- |
| 帳本現金等於券商現金 | `curl -s localhost:8088/api/v1/mission/status`，看 K2 備註「local ledger cash … vs broker …」兩者相等（2026-10-17 實跑，K2 = ok） |
| 帳本只有一列錨點 | worker 內 `select count(*) from transactions where source_file='LEDGER_ANCHOR'` 應為 1（2026-10-17 實跑，回 1） |
| 重複同步不疊加、可往上也可往下收斂 | `.venv/bin/python -m pytest tests/unit/repositories/test_cash_anchor.py -q` |
| 對帳不會在系統剛下單後重複回補買單 | `.venv/bin/python -m pytest tests/unit/services/test_etoro_backfill_idempotency.py -q` |

## 失效模式與回滾

- 券商現金讀取失敗：同步直接略過，不寫入；K2 會在下一次看門狗評估時反映。
- 回滾：刪除 `source_file='LEDGER_ANCHOR'` 那一列即回到舊算法（舊的逐日同步列仍保留在歷史中，不受影響）。
- 已知限制：本地基底仍包含歷史上的舊同步列與匯入交易，所以基底與券商仍有約 $1.5k 差距，錨點是補在它上面的偏移；根治需要重建歷史帳本，目前不做。
