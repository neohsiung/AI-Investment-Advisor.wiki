---
title: 決策卡與核准流程 (Decision Card & Approval)
description: Telegram 決策卡格式、為何沒自動執行的計算方式、核准名額預算
tags: [telegram, approval, ux, trading]
version: 1.0.0
created: 2026-08-12
updated: 2026-08-12
---

# 🛎️ 決策卡與核准流程 (Decision Card & Approval)

### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-08-12 | v1.0.0 | 初版。記錄 `decision_card.py` 改寫與 `_ApprovalSlot` 名額預算。 | Claude Opus 5 |

---

## 🇹🇼 繁體中文

### 1. 為什麼改寫

舊卡片列出各代理人分數，卻沒說**門檻是多少**、也沒說**是哪一項沒達標**。使用者在
按下核准前的十秒內，唯一能做的就是「相信那個數字」——那就失去了詢問的意義。

### 2. 卡片格式

卡片本身會送出一段 ``` 圍欄（下方以四個反引號包住，才能正確顯示內層圍欄）：

````
🛎️ 需要核准：SELL NVDA

分數 5.4/10 ｜ 自動門檻 6.0 ｜ 差 0.6

為何沒自動執行：
未實現損益 4.0/10 拉低總分（權重 30%） — +12.4%，仍在持有區間

分數組成：
```
未實現損益   4.0 ×0.30 =  1.20   +12.4%，仍在持有區間
集中度       9.0 ×0.25 =  2.25   佔 26.0% > 上限 25%
動能反轉     3.2 ×0.25 =  0.80   高於 20MA 4.1%
風險/新聞    5.5 ×0.20 =  1.10   無重大事件
────────────────────────────────
加權合計                  5.35
```

賣出數量：0.15 股

⏱ 5 分鐘內未回覆即失效
````

### 3. 「為何沒自動執行」是算出來的，不是再問一次 LLM

指出的是**加權貢獻缺口最大**的因子，即 `(10 - 分數) × 權重` 最大者——也就是
「要越過門檻，最該改善的那一項」。

**這與「分數最低的那一項」不同**，上例即為證明：

| 因子 | 分數 | 權重 | 讓出的貢獻 |
| :--- | :--- | :--- | :--- |
| 未實現損益 | 4.0 | 0.30 | **1.80** ← 指出這項 |
| 動能反轉 | **3.2**（最低） | 0.25 | 1.70 |

若照「最低原始分」指向動能反轉，會讓使用者去查錯的地方。

### 4. 三個實作細節

- **等寬渲染**：Telegram 內文是比例字型，任何對齊表格都會跑版。`decision_card`
  以 ``` 圍欄輸出，`telegram_adapter` 在 `html.escape()` **之後**轉為 `<pre>`
  （順序很重要：轉換在轉義之後，因此無法藉此注入標記）。
- **CJK 寬度對齊**：`str.ljust` 依字元數補齊，但「集中度」3 字元佔 6 格，會導致
  欄位錯位。改用 East Asian Width 計算顯示寬度。
- **已達標但仍需確認**：策略驗證關卡可能對 10/10 的 SELL 撤銷自動執行資格。
  此時卡片顯示「已達標，但仍需你確認」而非「差 -4.0」——後者會讓使用者誤以為
  分數不足，但真正原因是政策而非分數。

### 5. 自動執行也會發卡

自動成交同樣發送含完整分數組成的通知（標題為「已自動執行」）。理由：**那是使用者
對一個從未被徵詢過的決策，唯一的紀錄**。舊版只顯示前三項因子，已改為完整。

### 6. 核准名額預算 (`_ApprovalSlot`)

`InteractionService.request_approval` 會在**呼叫它的 Celery task 內**輪詢最多
**300 秒**。Production 為 2 個 worker 容器 × concurrency 2 = **4 個並行槽**，
而 `sentinel_tick` 每分鐘觸發。四筆同時待核准就會讓整個哨兵停擺五分鐘，
**連它本來要跑的停損檢查一起停掉**。

`_ApprovalSlot` 以 Redis 計數限制同時等待數（`max_pending_approvals`，預設 2），
超額時將該筆寫入 `event_queue` 而非默默丟棄。TTL 420 秒，讓中途被砍的 worker
歸還名額而非永久縮減預算。Redis 不可用時 **fail-open**——此預算是公平性保護而非
安全控制，全面拒絕核准比短暫的 worker 競用更糟。

> **已評估並否決**：把等待移到專用 Celery 佇列。那需要把 `Order` 序列化為獨立任務，
> 且該佇列的消費者一旦停擺，核准會在**無人阻塞、無跡象**的情況下停止發生——形成
> 無聲黑洞。名額預算把同樣的損害鎖住，且不新增故障模式。

### 7. 核准往返鏈路

`request_approval` → `_send_approval_request`（帶 Approve/Reject inline button）
→ `telegram_adapter.send_alert` → 使用者按鈕 → `webhook_service` 的
`callback_query` → `interaction_svc.handle_response`。

`callback_data` 為 `action=approve&id={uuid}` = 54 字元，未超過 Telegram 的 64 上限。

---

## 🇬🇧 English

### Why it was rewritten

The old card listed sub-agent scores but never stated the bar or which input
missed it, so the only available response in the ten seconds before tapping
Approve was to trust the number — which defeats the point of asking.

### The "why" line is computed

It names the factor with the largest **weighted** shortfall,
`(10 - confidence) × weight` — the quantity that would have to improve to clear
the threshold. This is deliberately *not* the lowest raw score. In the worked
example, unrealized P&L at 4.0×0.30 gives up 1.80 while momentum at 3.2×0.25
gives up only 1.70: the lower raw score is not what held the trade back, and
reporting it would send the user to investigate the wrong input.

### Rendering details

Telegram renders body text proportionally, so column alignment needs `<pre>`;
the adapter converts fenced blocks *after* `html.escape()`, so a caller cannot
inject markup through it. CJK labels are padded by East Asian Width, not
character count. A card that cleared the bar but is still withheld (validation
gate) says "已達標，但仍需你確認" rather than a nonsensical negative gap.

### Approval slot budget

`request_approval` polls for up to 300s inside the calling Celery task, and
production has only 4 worker slots against a minutely sentinel — four
concurrent approvals stall everything, stop-loss checks included. A Redis slot
budget caps concurrent waiters; over budget the trade is recorded to
`event_queue` rather than dropped. Fails open, because the budget is a fairness
guard, not a safety control.

A dedicated Celery queue was considered and rejected: it needs the Order
serialized into a separate task, and if that consumer dies approvals stop with
nothing blocked and nothing to notice — a silent black hole.

---

## 🔗 相關頁面 (Related)

- [賣出信心評分](賣出信心評分-Exit-Confidence-Scoring.md)
- [交易服務](../01_System_Architecture/交易服務-Trading-Services.md)
