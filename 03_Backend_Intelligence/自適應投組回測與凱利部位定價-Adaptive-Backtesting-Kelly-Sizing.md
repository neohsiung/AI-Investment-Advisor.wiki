# 自適應投組回測與凱利部位定價 (Adaptive Multi-Asset Backtest & Dynamic Fractional Kelly Sizing)

> **版本支援**：v8.8+  
> **核心模組**：`KellySizingService` (`src/services/kelly_sizing_service.py`), `MultiAssetPortfolioBacktestEngine` (`src/services/multi_asset_backtest_engine.py`)  
> **關聯配置**：`kelly_fraction_multiplier`, `kelly_min_trades`, `kelly_min_position_pct`, `kelly_max_position_pct`, `kelly_lookback_days`

---

## 1. 架構背景與量化痛點 (Context & Problem Statement)

在量化資產管理與多資產投資組合中，靜態配置與單標的孤立回測長期存在兩大核心致命缺陷：

1. **靜態部位比例與資金運用失真**：
   - 傳統系統下單固定依賴靜態比例（如 `max_single_position_pct = 0.10`），完全忽視策略近期的**實測勝率 ($p$)** 與**盈虧賠率 ($b$)**。
   - 順風期（High Edge）未能適度放大注碼享受幾何增長複利；逆風期（Negative / Stalled Edge）卻未能及時壓縮部位，導致帳戶暴露於額外的非對稱回撤。
2. **多資產共振與再平衡回測閉環缺口**：
   - 既有的單資產回測器僅能評估單檔標的的進出場信號，無法模擬多資產之間的資金挪移、跨板塊相關性共振、宏觀體制現金防線與換庫摩擦磨損。
   - 系統缺乏將 **M1（逆波動平價與目標波動率）**、**M2（相關性連通分群與總體 Beta 阻尼）**、**M3（機會成本非線性換庫與 Alpha 衰減）** 及 **M4（動態凱利部位定價）** 完整貫通的逐日事件驅動驗證引擎。

為徹底解決上述問題，本系統實裝 **M4 動態分數凱利部位定價服務** 與 **多標的自適應投組回測引擎**，建構從歷史數據、統計優勢評估、即時風控縮放到實證對照回測的完整量化閉環。

---

## 2. 核心數學原理與演算法 (Mathematical Formulation)

```mermaid
flowchart TD
    A["多標的逐日行情 (OHLCV)"] --> B["宏觀體制判定 (SPY / SMA200 / VIX)"]
    B --> C["體制現金防線 (牛市 5% / 震盪 20% / 熊市 50%)"]
    
    A --> D["M3 持倉 Alpha 衰減考覈"]
    D --> E["贏家保護 (P >= SMA20 且 Alpha > 0) / 鈍化衰減 (exp(-λt))"]
    
    E --> F["M1 逆波動平價分子 (Score / Vol)"]
    F --> G["M2 60日 Pearson 相關性分群 (ρ >= 0.70)"]
    G --> H["複合集群上限約束 (Cluster Cap <= 30%)"]
    
    H --> I["雙重目標風控縮放 (min(TargetVol / σ_p, TargetBeta / β_p))"]
    I --> J["M4 歷史交易統計 (勝率 p, 賠率 b)"]
    J --> K["動態 Quarter-Kelly 注碼約束 (0.25 * f*)"]
    
    K --> L["M3 雙向交易摩擦與機會成本門檻 (Hurdle: 2.5x Friction + 1.0%)"]
    L --> M{"Δw >= Hurdle ?"}
    M -- "否 (利差不足)" --> N["抑制調倉 (摩擦節省 + Friction Saved)"]
    M -- "是 (放行調倉)" --> O["執行撮合、扣除手續費/滑價、更新權益曲線"]
```

### A. 動態分數凱利公式 (Dynamic Fractional Kelly Formula)

全額凱利準則（Full Kelly Criterion）最大化資金幾何增長率對數期望值：
$$f^* = \frac{p \cdot b - (1 - p)}{b} = p - \frac{1 - p}{b}$$

- **$p$**：滾動回顧窗口（預設 90 天或最近 $N$ 筆交易）之已實現勝率（$\text{WinCount} / \text{TotalTrades}$）。
- **$b$**：平均獲利金額 / 平均虧損金額（$\text{AvgWin} / \text{AvgLoss}$）。
- **統計優勢檢查（Edge Condition）**：若 $p \cdot b \le (1 - p)$，即期望值無優勢（Edge $\le 0$），則 $f^* = 0.0$，系統禁止下注並退出部位。

為消除全額凱利在真實市場中可能導致 50% 以上過度槓桿與劇烈回撤之風險，系統採用 **Quarter-Kelly ($k = 0.25$)** 進行阻尼縮放，並設置剛性邊界與樣本數安全平滑機制：
$$f_{\text{kelly}} = \begin{cases} 
f_{\text{prior}} & \text{若 } N < N_{\min} \ (10 \text{ 筆}) \\
0.0 & \text{若 } f^* \le 0 \\
\max\left(f_{\min}, \; \min\left(f_{\max}, \; k \cdot f^*\right)\right) & \text{若 } f^* > 0 \text{ 且 } N \ge N_{\min}
\end{cases}$$

- **預設邊界**：剛性下限 $f_{\min} = 2.0\%$、剛性上限 $f_{\max} = 20.0\%$、縮放倍數 $k = 0.25$、最低交易筆數 $N_{\min} = 10$。

---

## 3. 系統核心組件實作 (System Architecture & Components)

### 3.1 `KellySizingService`
負責監控歷史成交紀錄（或 `decision_outcomes` 資料庫表），計算勝率、盈虧比與分數凱利推薦額度：

- `calculate_from_metrics(win_rate, avg_win, avg_loss, sample_count, default_prior_size)`：依統計數據評估凱利指標。
- `calculate_from_trades(trades, default_prior_size)`：自交易清單提取已實現損益並精算凱利數值。
- `evaluate_from_decision_outcomes(ticker, lookback_days, default_prior_size)`：自資料庫調取真實決策結果進行滾動統計。
- `scale_target_allocations(base_weights, ticker_assessments, max_total_weight)`：動態將多標的基礎權重依凱利額度進行削峰與再平衡。

### 3.2 `MultiAssetPortfolioBacktestEngine`
多標的事件驅動回測引擎，支援以每日為單位的多資產同步盯市與資產再配置：

1. **逐日 Bar 推進 (Bar-by-Bar Simulation)**：
   - 支援任意長度與數量的多資產 OHLCV 歷史數據。
   - 每日計算持倉天數、更新峰值價格、計算未實現與已實現損益。
2. **多維模組貫通 (M1 + M2 + M3 + M4)**：
   - **M1**：逆波動平價分子 $w_i \propto \text{Score}_i / \sigma_i$，體制現金防線（牛市 5%、震盪 20%、熊市 50%），目標年化波動率阻尼 ($\sigma_p \le 14\%$)。
   - **M2**：60 日 Pearson 相關性矩陣、圖連通分量聚類 ($\rho \ge 0.70$)、複合集群上限約束 ($\le 30\%$)、加權市場 Beta 穿透與體制目標 Beta 阻尼 ($\beta_p \le 0.90$)。
   - **M3**：持倉天數考覈、20 日寬限期、贏家複利保護（$P \ge \text{SMA20}$ 且獲利勝過大盤）、動能衰減部位指數壓縮、雙向交易摩擦阻尼與非線性機會成本門檻 ($\Delta w \ge 2.5 \times F_{\text{roundtrip}} + 1.0\%$)。
   - **M4**：動態凱利部位定價，依歷史已實現交易動態調節單筆持倉上限。
3. **基準對照與摩擦成本精算**：
   - 在相同數據與時間窗口下同步執行 **Baseline (靜態等權 Buy & Hold)** 模擬。
   - 精確追蹤換手率 (Turnover Rate)、總交易手續費與滑價損耗 (Total Friction Cost)、以及因 M3 機會成本門檻成功攔截微幅調倉所節省的交易成本 (Friction Saved)。

---

## 4. 績效評估指標與敏感度分析 (Performance Metrics & Sensitivity Analysis)

回測引擎輸出標準化指標字典：

| 指標 (Metric) | 數學公式 / 計算邏輯 | 核心目的 |
| :--- | :--- | :--- |
| **CAGR (%)** | $(V_{\text{final}} / V_0)^{(252 / N)} - 1$ | 複合年化報酬率 |
| **Annualized Volatility (%)** | $\text{Std}(r_{\text{daily}}) \times \sqrt{252}$ | 投組年化波動率 |
| **Sharpe Ratio** | $(\bar{r} - r_f) / \sigma_r \times \sqrt{252}$ | 風險調整後超額回報 |
| **Sortino Ratio** | $(\bar{r} - r_f) / \sigma_{\text{downside}} \times \sqrt{252}$ | 下行風險調整後報酬 |
| **Max Drawdown (MDD %)** | $\min\left((V_t - \max_{\tau \le t} V_\tau) / \max_{\tau \le t} V_\tau\right)$ | 最大累積資產回撤 |
| **Calmar Ratio** | $\text{CAGR} / |\text{MDD}|$ | 每單位極端痛苦的年化收益 |
| **Turnover Rate** | $\sum \text{TradedVolume} / \bar{V}_{\text{equity}}$ | 資金換手率 |
| **Friction Cost & Saved** | 手續費 + 滑價損耗 vs. 抑制無謂交易節省額 | 交易摩擦效率精算 |

### 參數敏感度掃描 (Parametric Sensitivity Grid)
引擎內建 `run_sensitivity_analysis` 方法，支援針對以下維度進行網格掃描：
- **Target Volatility**：$[10\%, 14\%, 18\%]$
- **Cluster Cap**：$[20\%, 30\%, 40\%]$
- **Friction Multiplier**：$[1.5, 2.5, 3.5]$

輸出網格報表協助量化研究員與投資人評估不同風險偏好下的 Sharpe 與 MDD 前緣曲線。

---

## 5. 配置註冊表規範 (`config/settings_schema.yaml`)

| 配置鍵名 (Key) | 型態 | 預設值 | 範圍 | 說明 |
| :--- | :--- | :--- | :--- | :--- |
| `kelly_fraction_multiplier` | float | `0.25` | 0.05 ~ 1.00 | 凱利分數縮放倍數（Quarter-Kelly），防止過度激進注碼並平抑權益波動。 |
| `kelly_min_trades` | int | `10` | 3 ~ 100 | 啟動動態凱利部位定價所需之最低已實現交易樣本數；樣本不足時平滑回退至先驗預設基準。 |
| `kelly_min_position_pct` | float | `0.02` | 0.005 ~ 0.100 | 具正期望值交易在凱利部位定價下的剛性單一部位下限（2.0%）。 |
| `kelly_max_position_pct` | float | `0.20` | 0.05 ~ 0.50 | 凱利部位定價下任何單一部位的剛性最大持倉上限（20.0%），防止單一標的過度集中。 |
| `kelly_lookback_days` | int | `90` | 10 ~ 365 | 用於統計滾動已實現勝率與盈虧賠率之歷史決策回顧天數窗口。 |

---

## 6. 品質保證與回歸測試 (Testing & Verification)

本模組受以下專屬與整合測試套件嚴密守護：
- **專屬測試**：`tests/unit/services/test_portfolio_backtest_and_kelly.py`
  - `TestKellySizingService`：正向統計優勢 Quarter-Kelly 縮放、負期望值部位歸零、小樣本安全回退、上下剛性邊界約束、交易字典解析與投組權重動態削峰。
  - `TestMultiAssetPortfolioBacktestEngine`：多標的同步逐日回測與現金帳戶盯市、M1 逆波動平價、M2 高相關分群與 Beta 阻尼、M3 機會成本換庫與摩擦節省精算、M4 凱利注碼調節、Baseline 直面對比與參數網格敏感度分析。
- **本地預檢守衛**：`scripts/pre_push_check.sh`
  - Ruff 靜態範疇檢查 0 警報。
  - Bandit SAST 0 安全漏洞。
  - Wiki 扁平鏈結驗證 0 斷鏈。
  - 核心量化風控回歸測試 246/246 100% 全數通過。
