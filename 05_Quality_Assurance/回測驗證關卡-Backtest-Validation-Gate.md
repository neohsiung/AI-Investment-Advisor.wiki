---
title: 回測驗證關卡 (Backtest Validation Gate)
description: 實盤自動執行前的策略驗證門檻、小額實測豁免與自動恢復
tags: [backtest, validation, risk, trading]
version: 1.1.0
created: 2026-08-12
updated: 2026-08-23
---

# 🚦 回測驗證關卡 (Backtest Validation Gate)

### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-08-23 | v1.1.0 | **新增 §6.1 兩份回測實作的分工**：技術債清單上的「三份回測實作並存」已過期 —— 實際只剩兩份，且做的是不同的事，不該合併。 | Claude Opus 5 |
| 2026-08-12 | v1.0.0 | 初版。記錄 `strategy_validation_service.py` 與小額實測豁免。 | Claude Opus 5 |

---

## 🇹🇼 繁體中文

### 1. 為什麼需要

2026-08-10 的實況：系統設定為對**實盤 eToro 帳戶**交易（`etoro_mode="real"`、
`ai_trading_enabled=true`、無 `TRADING_MODE` 覆寫），分數 ≥ 7.5 即**無人工核准
自動成交**。而同時：

- `backtest_runs` **0 筆**——沒有任何策略被量測過
- `transactions` 中 `entry_category='trade'` **0 筆**——訂單路徑從未成交
- 驅動自動賣出的根本不是 alpha 策略，而是 `_check_allocation_drift`：
  「任何部位超過 25% 就砍到 22.5%」。那是**集中度風控啟發式**，期望報酬從未被建立。

換句話說，系統距離「以未經驗證的規則動用真錢」只差一次 Redis 重啟。

### 2. 關卡行為

`src/services/strategy_validation_service.py`

| 情境 | 行為 |
| :--- | :--- |
| demo / paper 模式 | **不設限**（刻意）——紙上交易正是策略取得實盤資格的途徑 |
| 實盤 + 已通過回測 | 正常執行 |
| 實盤 + 未通過 + **BUY** | **直接擋下** |
| 實盤 + 未通過 + **SELL** | **降級為需人工核准**，不封鎖 |
| 未帶 `strategy_name` | 不受關卡影響（逐呼叫點 opt-in） |

> **SELL 為何是降級而非封鎖**：拒絕賣出會把使用者困在部位裡，那是另一種傷害。
> 本檔既有立場亦同（部位鉗制失敗時 BUY fail-closed、SELL 另行處理）。

### 3. 門檻

`ValidationThresholds` — 這些是**政策**而非實測常數，應該被辯論，而不是調到某個
策略剛好通過為止。

| 門檻 | 值 | 理由 |
| :--- | :--- | :--- |
| `MIN_SHARPE` | 0.8 | 低於此，優勢與雜訊在數年日線的樣本數下無法區分 |
| `MAX_DRAWDOWN_PCT` | 20.0 | 超過此，多數人會在最不該停的時候停用系統，使回測失去意義 |
| `MIN_NET_RETURN_PCT` | 0.0 | 扣除手續費與滑價後必須真的賺錢（引擎已收取兩者） |
| `MUST_BEAT_BUY_AND_HOLD` | True | 整年交易卻輸給單純持有，那是成本來源而非優勢 |
| `MIN_TRADES` | 10 | 低於此，再漂亮的 Sharpe 都是過擬合的雜訊 |

`is_validated()` **重新評估既存指標**而非信任存檔時寫下的旗標——因此門檻一調嚴，
不再合格的紀錄會**立即失效**，無需重跑。

### 4. 小額實測豁免（2026-08-11）

可交易資本 ≤ `small_test_capital_usd`（預設 100）時**跳過關卡**，並以 **warning**
記錄「豁免生效中」。

理由：$100 實測的目的正是確認迴圈是否會下出合理委託（它至今從未成交過一筆），
若先要求通過回測，等於擋掉這次實測要產生的證據。**豁免期間的全部下檔風險就是 $100。**

豁免以「**實際生效資本**」為條件，因此把 `tradable_capital_usd` 調高超過門檻，
關卡**自動恢復把關**——不需要有人記得把旗標關回去。

### 5. ⚠️ 誠實的說明

**沒有任何回測能保證正報酬，本關卡也不宣稱如此。** 它只確保策略在動用資金前，
曾以歷史資料量測並通過既定標準。

實測結果值得記錄：以合成趨勢資料回測集中度規則，**它沒有通過自己的門檻**——
淨報酬 13.3% vs 買進持有 87.2%，且只有 2 筆交易。這正是「漲 25% 就獲利了結」
在趨勢行情中的必然結果：它是風控啟發式，不是 alpha。

> **「不要自動交易」也是有效的交付結果。** 未達標的策略就不該碰真錢。

### 6. 相關模組

- `src/services/concentration_strategy.py` — 把集中度規則表達成可回測的 `signal_fn`
- `src/services/portfolio_backtest_engine.py` — 既有的事件驅動引擎（含手續費、滑價、停損）
- `backtest_runs` / `backtest_equity_points` — 早已建表但在 2026-08-12 前從未寫入

### 6.1 兩份回測實作的分工（2026-08-23 核對）

技術債清單長期記著一條「**三份回測實作並存，需先決定哪份是正統**」。
2026-08-23 直接讀原始碼核對後：**這條已經過期**。實際只剩兩份，而且它們做的是**不同的事**，
合併是錯的動作。

| 檔案 | 它是什麼 | 誰在用 |
| :--- | :--- | :--- |
| `src/services/portfolio_backtest_engine.py` | **正統的策略回測器**。事件驅動、逐 bar 模擬：現金、單一部位、手續費、滑價、停損、固定比例部位大小、權益曲線。策略是可插拔的決定性 `signal_fn(bar_index, ohlcv)`，**不是**逐 bar 呼叫 LLM | `api/v1/endpoints/backtest.py`、`webhook_service.py`、`concentration_strategy.py`、本頁的 `strategy_validation_service.py`（經 `backtest_repository` 讀 `backtest_runs`）、前端 `frontend/src/app/backtest` |
| `src/services/backtest_service.py` | **不是回測器**。逐日呼叫 LLM 的 agent 準確度／回饋樣本產生器，產出餵給 `EvaluationService` | 只有 `infrastructure/tasks.py` 的 `weekly_validation` task |
| ~~`src/services/backtesting_engine.py`~~ | **檔案早已不存在**，`tests/unit/core/test_memory_module_boundaries.py` 的 `DELETED_MODULES` 會確保它不會被復活 | — |

`portfolio_backtest_engine.py` 的模組 docstring 本身就寫明了這個分工。
**本頁的驗證關卡讀的是前者的產出**（`backtest_runs`），與後者無關。

> 這條技術債剩下的唯一真實成本是**命名**：`backtest_service.py` 這個名字會讓人以為它是回測器。
> 若日後要處理，正確的動作是更名（例如 `agent_accuracy_service.py`），不是合併。

---

---

## 🇬🇧 English

### Why

As of 2026-08-10 the system was configured to trade a **live** eToro account
and auto-execute anything scoring ≥ 7.5 with no human in the loop — while
`backtest_runs` held **zero** rows and no order had ever filled. The rule
driving automated sells was a concentration heuristic ("trim anything over
25%"), whose expected return had never been established. The system was one
Redis restart away from trading real money on an unvalidated rule.

### Behaviour

Live automated execution requires a stored backtest that cleared explicit
thresholds. Demo/paper is deliberately exempt — paper trading is how a strategy
earns its way to a live allocation, and gating it would block the very evidence
the gate asks for. An unvalidated BUY is blocked; an unvalidated SELL is
downgraded to human approval rather than blocked, because refusing to sell can
trap a user in a position.

`is_validated()` re-evaluates stored metrics rather than trusting a flag
written at save time, so tightening the thresholds immediately revokes approval
for runs that no longer qualify.

### Small-test waiver

Below `small_test_capital_usd` the gate is waived and says so at warning level.
The waiver keys off *effective* capital, so raising `tradable_capital_usd` past
it re-arms the gate automatically — nobody has to remember to switch it back.
$100 is the entire downside during the waiver.

### Honest note

**No backtest can promise a positive return, and this gate does not claim to.**
It enforces that a strategy was measured against history and cleared a stated
bar before risking capital.

Worth recording: run against synthetic trending data, the concentration rule
**failed its own gate** — 13.3% net return versus 87.2% buy-and-hold, on only
2 trades. That is what "take profit at +25%" does in a trend. It is risk
management, not alpha. **"Do not trade this" is a valid, useful outcome.**

---

## 🔗 相關頁面 (Related)

- [資本上限政策](../01_System_Architecture/資本上限政策-Capital-Policy.md)
- [交易服務](../01_System_Architecture/交易服務-Trading-Services.md)
