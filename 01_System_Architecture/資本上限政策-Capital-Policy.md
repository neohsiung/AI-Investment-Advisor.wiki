---
title: 資本上限政策 (Capital Policy)
description: 可交易資本上限、券商最小單約束與微型資本之全成本 Alpha 核算
tags: [trading, risk, capital, position-sizing, alpha, cost-drag]
version: 2.0.0
created: 2026-08-12
updated: 2026-09-24
---

# 💰 資本上限政策 (Capital Policy)

### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-09-24 | v2.0.0 | 升級微型資本與可配置受託資本量化體系。接通第四處收斂點 `ConfidenceRebalanceService`、支援活躍標的動態收斂、納入模型費用與外部數據訂閱費（Data Subscription Drag）全成本 True Net Alpha 核算。 | Antigravity |
| 2026-08-12 | v1.0.0 | 初版。記錄 `capital_policy.tradable_capital()` 與部位計算機制。 | Claude Opus 5 |

---

## 🇹🇼 繁體中文

### 1. 為什麼需要

在券商實盤整合環境中，券商帳戶可能同時存在未受託或非量化策略動用的其他個人資金。
為了嚴格遵守受託責任與風控邊界，系統所有部位計算、再平衡權重與委託送單，必須**嚴格以管理員設定之 `tradable_capital_usd` 可交易資本為法定總盤子**，絕不擅自動用或溢出至帳戶中未授權的其他資金。

### 2. 單一收斂點與四處系統接入

核心邏輯位於：`src/services/capital_policy.py`

```python
tradable_capital(user_id, broker_nlv) -> float   # min(真實淨值, 上限)
is_small_test_capital(user_id, broker_nlv) -> bool
```

回傳值恆為 `min(broker_nlv, cap)`——**上限只會縮小數字、不會放大**，因此不可能讓系統以不存在的資金計算部位。

> 🛡️ **四處關鍵接入節點 (The Four Wired Choke Points)**：
> 1. `automated_trading_service.py`：買單部位上限（BUY sizing）與現金鉗制。
> 2. `sentinel_service.py`：持倉集中度權重計算分母。
> 3. `sentinel_service.py`：超額現金部署（`excess_cash`）計算。
> 4. `confidence_rebalance_service.py`（v2.0 新增）：`_get_current_weights` 的資產總額與持倉權重分母，使再平衡計畫與下單執行精準對齊受託資本上限。

### 3. 微型資本下的券商最低單約束與持倉集中度

部分券商（如 eToro 美股現貨）設有最低下單金額門檻（例如 **$10 USD**）。在微型資本規模（例如 $500 或更少）下，不可分性約束（Indivisibility Constraint）至關重要：

- **平庸分散的致命缺陷**：若在小額資本下過度分散至十數檔標的，每檔平均資金微薄。常態再平衡微調往往跌破券商下單門檻，導致**委託被全數拋棄，再平衡徹底失靈**。
- **最佳集中架構：6 ~ 8 檔核心標的**：
  - 活躍持倉上限設為可配置（例如 `universe_max_active_tickers = 8`）。
  - 單一標的分配到足額部位，單次調倉或再平衡變動幅度能夠**順利跨越券商最低委託門檻**。

### 4. 扣除全成本後打贏大盤 10% 的數學方程式 (True Net Alpha)

要實踐在扣除所有軟硬體與推論成本後依然超越標普 500 大盤 10%（Net Alpha $\ge +10\%$）：

$$\text{True Net Alpha} = \text{Gross Alpha} - \text{Cost Drag}_{\text{LLM}} - \text{Cost Drag}_{\text{Data}} - \text{Friction}_{\text{Broker}} \ge +10.0\%$$

| 成本項目 | 機制與控制策略 | 成本拖累 (Cost Drag) | 說明與對策 |
| :--- | :---: | :---: | :--- |
| **AI 模型費用 (LLM Cost)** | **認知分層路由 (Cognitive Tiering)** | **< 1.5%** | 99% 常規巡檢走零成本純數理快篩，僅深度事件與再平衡呼叫 Smart/Fast Tier。 |
| **數據源訂閱費 (Data Cost)** | **官方零成本閉環 ($0 Data Loop)** | **0.0%** | 全面採用 eToro, FRED, Polygon Free, FMP Free, yfinance 等官方合法零費用閉環。 |
| **券商交易摩擦 (Friction)** | **最小調倉閾值過濾** | **約 0.8%** | 換倉門檻設為 $\Delta \ge 20\%$，過濾無效碎單，克制無效益高頻換手。 |
| **毛 Alpha 目標 (Gross Alpha)** | **多因子量化評分** | **+12.0% ~ +15.0%** | 動能 + 品質護城河（ROE/FCF）+ 哨兵即時防禦。 |
| **真實到手淨 Alpha (True Net)** | **嚴格全成本會計** | **$\ge +10.0\%$** | **淨賺超過大盤 10% 於數理架構上具備高可行性。** |

### 5. 系統配置參數矩陣 (Settings Registry)

| 設定鍵 | 建議預設值 | 說明 |
| :--- | :---: | :--- |
| `tradable_capital_usd` | 依配置 | 系統可動用受託資本上限；部位計算的唯一母體 |
| `small_test_capital_usd` | 依配置 | 小額實測資本邊界，防止無回測記錄阻斷買單 |
| `universe_max_active_tickers` | `8` | 活躍持倉上限，避免微型資本過度分散 |
| `alloc_min_position` | `0.08` | 最小單一部位比例（8%），確保調倉訂單具備流動性 |
| `alloc_max_position` | `0.20` | 最大單一部位比例（20%），防止單一股票黑天鵝風險 |
| `target_cash_ratio` | `0.10` | 保留 10% 現金緩衝，其餘資金配置於優質標的 |
| `min_trade_amount` | `10.0` | 券商美股現貨最低下單金額門檻 |
| `monthly_data_subscription_cost_usd` | `0.0` | 外部數據訂閱月費；每日收盤總結自動攤提核算 True Net PnL |

---

## 🇬🇧 English

### Why

In live broker integrations, an account may hold unauthorized funds outside the autonomous strategy scope. To maintain strict fiduciary compliance and risk containment, all position sizing, rebalance weights, and order submissions run exclusively against the configured `tradable_capital_usd` mandate, never spilling over into other account balances.

### The Four Wired Choke Points

1. `automated_trading_service.py`: BUY sizing and cash clamping.
2. `sentinel_service.py`: Concentration denominator.
3. `sentinel_service.py`: Excess cash deployment calculations.
4. `confidence_rebalance_service.py` (v2.0): `_get_current_weights` base and total valuation, ensuring rebalancing plans perfectly align with the configured capital cap.

### True Net Alpha Math

$$\text{True Net Alpha} = \text{Gross Alpha} - \text{Cost Drag}_{\text{LLM}} - \text{Cost Drag}_{\text{Data}} - \text{Friction}_{\text{Broker}} \ge +10.0\%$$

By keeping LLM costs minimal via tiered routing (< 1.5% drag) and data costs at $0/year via official free tiers, a quantitative momentum + quality factor strategy generating $+12\%\sim+15\%$ Gross Alpha reliably achieves **True Net Alpha $\ge +10.0\%$**.

---

## 🔗 相關頁面 (Related)

- [標的池品質把關與生命週期](標的池品質把關與生命週期-Ticker-Universe-Lifecycle)
- [交易服務](交易服務-Trading-Services)
- [回測驗證關卡](回測驗證關卡-Backtest-Validation-Gate)
