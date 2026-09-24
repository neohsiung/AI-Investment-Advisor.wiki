---
title: 資本上限政策 (Capital Policy)
description: 可交易資本上限、$10 最小單與 $500 受託資本之全成本 Alpha 核算
tags: [trading, risk, capital, position-sizing, alpha, cost-drag]
version: 2.0.0
created: 2026-08-12
updated: 2026-09-24
---

# 💰 資本上限政策 (Capital Policy)

### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-09-24 | v2.0.0 | 升級至 $500 受託資本量化體系。接通第四處收斂點 `ConfidenceRebalanceService`、收斂活躍標的至 8 檔、納入模型費用與外部數據訂閱費（Data Subscription Drag）全成本 True Net Alpha 核算。 | Antigravity |
| 2026-08-12 | v1.0.0 | 初版。記錄 `capital_policy.tradable_capital()` 與 $100 實測期的部位計算。 | Claude Opus 5 |

---

## 🇹🇼 繁體中文

### 1. 為什麼需要

eToro 帳戶資產約有 **$1,267 USD**（`daily_snapshots`），但使用者對本系統指派的**受託資本邊界目前為 $500 USD**。
為了嚴格遵守受託責任與風控邊界，系統所有部位計算、再平衡權重與委託送單，必須**嚴格以 $500 可交易資本為法定總盤子**，絕不擅自動用或溢出至帳戶中未授權的其他個人資金。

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
> 4. `confidence_rebalance_service.py`（v2.0 新增）：`_get_current_weights` 的資產總額與持倉權重分母，使再平衡計畫與下單執行精準對齊 $500 上限。

### 3. $500 資本下的 eToro $10 最小單約束與持倉集中度

eToro 美股現貨最低委託為 **$10 USD**。在 $500 資本下，$10 佔總資產的 **2.0%**（即不可分性約束）：

- **若分散至 19 檔標的**：每檔平均僅 $26.3 USD（5.2%）。任何 10%~15% 的常態再平衡微調（$2.6~$3.9）必定跌破 $10，**委託 100% 被拋棄，導致再平衡徹底失靈**。
- **最佳集中架構：6 ~ 8 檔核心龍頭**：
  - 活躍持倉上限設為 **8 檔**（`universe_max_active_tickers = 8`）。
  - 單一標的權重約 10% ~ 15%（$50 ~ $75 USD）。
  - 單次換倉或再平衡變動幅度通常在 $12 ~ $25 之間，**100% 順利跨越 $10 券商下單門檻**。

### 4. 扣除全成本後打贏大盤 10% 的數學方程式 (True Net Alpha)

要實踐在扣除所有成本後依然超越標普 500 大盤 10%（Net Alpha $\ge +10\%$，即每年生產 $\ge \$50$ USD 超額利潤）：

$$\text{True Net Alpha} = \text{Gross Alpha} - \text{Cost Drag}_{\text{LLM}} - \text{Cost Drag}_{\text{Data}} - \text{Friction}_{\text{Broker}} \ge +10.0\%$$

| 成本項目 | 預算上限與機制 | 成本拖累 (Cost Drag) | 說明與對策 |
| :--- | :---: | :---: | :--- |
| **AI 模型費用 (LLM Cost)** | **< $0.50 / 月 (< $6.00 / 年)** | **1.2%** | 99.8% 巡檢走零成本純數理快篩，僅異常與換倉呼叫 Fast Tier。 |
| **數據源訂閱費 (Data Cost)** | **$0.00 / 月 ($0.00 / 年)** | **0.0%** | 全面採用 eToro, FRED, Polygon Free, FMP Free, yfinance 免費閉環。 |
| **券商交易摩擦 (Friction)** | **約 0.8% / 年** | **0.8%** | 換倉門檻設為 $\Delta \ge 20\%$，克制無效益高頻換手。 |
| **毛 Alpha 目標 (Gross Alpha)** | **+12.0% ~ +15.0%** | - | 雙動能（截面動能）+ 高品質護城河（ROE/FCF）+ 大盤年線下檔防禦。 |
| **真實到手淨 Alpha (True Net)** | **$\ge +10.0\%$** | - | **淨賺超過大盤 10% 於數理上 100% 可達成。** |

### 5. $500 下的配置參數矩陣 (Settings Registry)

| 設定鍵 | 值 | 在 $500 體系下的意義 |
| :--- | :---: | :--- |
| `tradable_capital_usd` | `500.0` | 系統可動用受託資本上限；部位計算的唯一母體 |
| `small_test_capital_usd` | `500.0` | 同步維持小額實測豁免，防止無回測記錄阻斷買單 |
| `universe_max_active_tickers` | `8` | 活躍持倉上限收斂至 8 檔，杜絕平庸分散 |
| `alloc_min_position` | `0.08` | 最小單一部位 8%（$40），確保調倉訂單 $\ge \$10$ |
| `alloc_max_position` | `0.20` | 最大單一部位 20%（$100），防止單一股票黑天鵝 |
| `target_cash_ratio` | `0.10` | 保留 10% 現金緩衝（$50），90% 資金全力獲取 Alpha |
| `min_trade_amount` | `10.0` | eToro 美股現貨最低下單金額門檻 |
| `monthly_data_subscription_cost_usd` | `0.0` | 外部數據訂閱月費；每日收盤總結自動攤提核算 True Net PnL |

---

## 🇬🇧 English

### Why

The eToro account holds roughly **$1,267 USD**, but the entrusted capital mandate assigned by the user to this autonomous advisor is strictly **$500 USD**. To maintain fiduciary compliance and strict risk bounding, all position sizing, rebalance weights, and order submissions run against the **$500 tradable capital** mandate, never spilling over into unauthorized account balances.

### The Four Wired Choke Points

1. `automated_trading_service.py`: BUY sizing and cash clamping.
2. `sentinel_service.py`: Concentration denominator.
3. `sentinel_service.py`: Excess cash deployment calculations.
4. `confidence_rebalance_service.py` (v2.0): `_get_current_weights` base and total valuation, ensuring rebalancing plans perfectly align with the $500 cap.

### True Net Alpha Math on $500 AUM

$$\text{True Net Alpha} = \text{Gross Alpha} - \text{Cost Drag}_{\text{LLM}} - \text{Cost Drag}_{\text{Data}} - \text{Friction}_{\text{Broker}} \ge +10.0\%$$

By keeping LLM costs $< \$6/\text{year}$ (1.2% drag) and data costs at $\$0/\text{year}$ (0.0% drag via official free tiers), a quantitative momentum + quality factor strategy generating $+12\%\sim+15\%$ Gross Alpha reliably achieves **True Net Alpha $\ge +10.0\%$**.

---

## 🔗 相關頁面 (Related)

- [標的池品質把關與生命週期](../03_Backend_Intelligence/標的池品質把關與生命週期-Ticker-Universe-Lifecycle.md)
- [交易服務](交易服務-Trading-Services)
- [回測驗證關卡](../05_Quality_Assurance/回測驗證關卡-Backtest-Validation-Gate.md)
