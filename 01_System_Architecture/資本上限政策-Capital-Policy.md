---
title: 資本上限政策 (Capital Policy)
description: 可交易資本上限、$10 最小單與 $100 資本的交互作用
tags: [trading, risk, capital, position-sizing]
version: 1.0.0
created: 2026-08-12
updated: 2026-08-12
---

# 💰 資本上限政策 (Capital Policy)

### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-08-12 | v1.0.0 | 初版。記錄 `capital_policy.tradable_capital()` 與 $100 實測期的部位計算。 | Claude Opus 5 |

---

## 🇹🇼 繁體中文

### 1. 為什麼需要

eToro 帳戶約有 **$1,048**（`daily_snapshots`），但這個交易迴圈**至今從未成交過
任何一筆**（`transactions` 中 `entry_category='trade'` 為 0 筆）。直接讓它動用
全部餘額來驗證能否運作，代價太高。

因此部位計算改以「**可交易資本**」而非真實淨值為基準。設為 $100，最壞情況就是
賠掉 $100，與帳戶實際持有多少無關。

### 2. 單一收斂點

`src/services/capital_policy.py`

```python
tradable_capital(user_id, broker_nlv) -> float   # min(真實淨值, 上限)
is_small_test_capital(user_id, broker_nlv) -> bool
```

回傳值恆為 `min(broker_nlv, cap)`——**上限只會縮小數字、不會放大**，因此不可能
讓系統以不存在的資金計算部位。

> ⚠️ **這是軟體層的上限，不是券商層的。** 它只有在「每個計算部位的地方都呼叫本模組」
> 時才成立。目前接入三處：
> - `automated_trading_service.py` 的部位計算（BUY sizing）
> - `sentinel_service.py` 的集中度權重分母
> - `sentinel_service.py` 的現金部署 `excess_cash`
>
> 新增下單路徑時**必須**一併接上，否則實際部位可能超過授權。

### 3. $10 最小單 × $100 資本的陷阱

eToro 最小委託為 **$10**，相對於 $100 只有十格解析度，而與預設值的交互作用是個陷阱：

```
max_single_position_pct 預設 0.10
  → 每筆上限 = $100 × 0.10 = $10
  → 剛好等於 min_trade_amount ($10)
  → 任何往下鉗制（現金不足、四捨五入到小數點後兩位）都會 < $10
  → 整筆委託被判為 skipped："Amount $X below minimum"
```

結果是：**系統會評估訊號、通過所有門檻，然後安靜地什麼都不下單。**

因此 `max_single_position_pct` 必須設為 **0.20**（每筆 $20），留兩倍鉗制餘裕。

### 4. $100 下的實際配置

| 設定 | 值 | 在 $100 下的意義 |
| :--- | :--- | :--- |
| `tradable_capital_usd` | 100 | 系統可動用上限；**放大資金只需改這一個值** |
| `max_single_position_pct` | 0.20 | 每筆 $20，留 2 倍鉗制餘裕 |
| `min_trade_amount` | 10 | eToro 最小單，明確寫出而非隱形預設 |
| `target_cash_ratio` | 0.2 | 保留 $20 現金 → 可佈 **4 個 $20 部位** |
| `max_single_position_weight` | 25.0 | $25 觸發減碼；$20 進場需 +25% 才觸及 |
| `small_test_capital_usd` | 100 | 此值以下豁免回測關卡，調高即自動恢復把關 |

設定腳本：`scripts/configure_small_capital_test.py`（冪等、預設 dry-run、附每項理由）。

### 5. 已知限制

- **$100 上限使集中度再平衡幾乎不會觸發**：$20 部位要漲到 $25（+25%）才達 25% 權重。
  實測期主要驗證的是買進與停損路徑，不是再平衡路徑。
- 現金權重的分子與分母必須**同時**換算到授權範圍內，否則真實現金（約 $397）除以
  受限權益（$100）會得到約 397%，每個 tick 都誤觸「現金過高」。
  已於 `_check_allocation_drift` 處理（`capital_cap_applied` 判斷）。

---

## 🇬🇧 English

### Why

The eToro account holds roughly **$1,048**, but this trading loop has **never
filled a single order** — `transactions` holds 0 rows with
`entry_category='trade'`. Turning it loose on the whole balance to find out
whether it works would be an expensive way to learn. Position sizing therefore
runs against a *tradable capital* figure rather than real net liquidation
value. Set it to $100 and the worst case is $100.

### Single choke point

`capital_policy.tradable_capital()` returns `min(broker_nlv, cap)` — capping
can only ever shrink the number, so it cannot cause sizing against money that
is not there.

**This is a software-level cap, not a broker-level one.** It holds only while
every sizing site calls this function. Three are wired today (BUY sizing, the
concentration-weight denominator, and cash-deployment `excess_cash`); any new
order path must be wired too.

### The $10 minimum vs $100 capital trap

eToro's minimum order is $10 — only ten units of resolution against $100 — and
it interacts badly with the default. At `max_single_position_pct = 0.10` the
per-position cap is exactly $10, i.e. exactly the minimum, so any downward
clamp (available cash, rounding to 2dp) lands below it and the order is
skipped. The system would evaluate signals, clear every threshold, and place
nothing at all. Use **0.20** ($20 per position, 2x clamp headroom): four $20
positions sit correctly alongside the 20% cash target.

### Known limits

At $100 the concentration rebalance almost never fires — a $20 position must
gain 25% to reach the 25% weight ceiling. The live test therefore exercises the
buy and stop-loss paths, not the rebalance path.

---

## 🔗 相關頁面 (Related)

- [交易服務](交易服務-Trading-Services.md)
- [回測驗證關卡](../05_Quality_Assurance/回測驗證關卡-Backtest-Validation-Gate.md)
