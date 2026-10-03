# 極端黑天鵝壓力測試與 CVaR 尾部防禦 (Real-Time Stress Testing & CVaR Tail Risk Defense)

> **版本支援**：v8.9+  
> **核心模組**：`StressTestingService` (`src/services/stress_testing_service.py`)  
> **關聯配置**：`stress_test_cvar_budget`, `stress_test_loss_threshold`, `stress_test_mc_simulations`, `stress_test_max_mdd_prob`, `stress_test_emergency_cash_pct`

---

## 1. 架構背景與風險痛點 (Context & Problem Statement)

常規量化金融模型（如馬可維茲均異數優化、一般常態分佈假設）在多數平靜市場中運作良好，但存在致命的**「厚尾盲區 (Fat-Tail Blindspot)」**：
1. **常態分佈嚴重低估黑天鵝尾部損失**：
   - 99% 的市場交易日，資產回報率接近對稱分佈；但剩餘 1% 的極端流動性踩踏（如 2008 年雷曼倒閉、2020 年新冠疫情熔斷、2022 年暴力升息）往往在 3~5 個交易日內造成超過 15%~30% 的非對稱毀滅性回撤。
2. **缺乏事態爆發前的「預防性降險 (Pre-emptive De-risking)」**：
   - 傳統風控僅在均線跌破或觸發移動停損時被動砍倉，此時往往已承受嚴重跳空與滑價。
   - 系統需要一套在日常盯市與再平衡前，前瞻性量化評估「若歷史極端危機明日爆發，現有投組是否會突破 12% MDD 紅線」的主動防禦機制。

為守住系統核心投資目標 **「最大回撤 (MDD) $\le 12\%$」**，本模組實裝 **M5 極端黑天鵝壓力測試與 CVaR 尾部防禦服務**，以歷史情境重演、條件在險價值 (Expected Shortfall) 與 1,000 次蒙地卡羅路徑模擬，在危機引爆前主動拉升防守現金並削峰高風險資產。

---

## 2. 核心數學原理與演算法 (Mathematical Formulation)

```mermaid
flowchart TD
    A["當前投組持倉與權重 (Weights)"] --> B["歷史黑天鵝情境重演 (Historical Replay)"]
    A --> C["條件在險價值精算 (CVaR @ 99%)"]
    A --> D["蒙地卡羅路徑模擬 (1000 Paths, T=60d)"]
    
    B --> E{"最劣情境衝擊 > 10% ?"}
    C --> F{"99% CVaR > 8% ?"}
    D --> G{"P(MDD > 12%) > 15% ?"}
    
    E -- "任一超標" --> H["觸發預防性降險 (Pre-emptive De-risking)"]
    F -- "任一超標" --> H
    G -- "任一超標" --> H
    
    H --> I["強制拉升緊急現金水位 (35% ~ 50%)"]
    H --> J["高 Beta / 高 Vol 標的施加阻尼壓縮 (0.60x ~ 0.75x)"]
    
    E -- "全部安全" --> K["維持常態配置與常態現金防線 (M1~M4)"]
    F -- "全部安全" --> K
    G -- "全部安全" --> K
```

### A. 極端歷史情境重演 (Historical Stress Scenarios)
系統內建四大標準歷史極端黑天鵝情境庫：
1. **2008 次貸海嘯 (Global Financial Crisis - GFC)**：
   - 標普基準跌幅：$\Delta \text{SPY} = -22.0\%$，波動率倍數 $\times 3.0$。
   - 板塊非對稱衝擊：金融 $-14\%$、科技 $-8\%$、可選消費 $-10\%$、能源 $-15\%$。
2. **2020 疫情流動性熔斷 (COVID-19 Flash Crash)**：
   - 標普基準跌幅：$\Delta \text{SPY} = -16.0\%$，跨資產相關性激增，波動率倍數 $\times 3.5$。
   - 板塊非對稱衝擊：科技 $-5\%$、工業 $-12\%$、能源 $-22\%$、房地產 $-18\%$。
3. **2022 激進升息通膨衝擊 (Aggressive Rate Hike Shock)**：
   - 標普基準跌幅：$\Delta \text{SPY} = -12.0\%$，估值倍數大幅壓縮。
   - 板塊非對稱衝擊：高本益比科技 $-16\%$、通訊服務 $-14\%$、公用事業 $+2\%$、能源 $+8\%$。
4. **2024 科技巨頭高檔踩踏 (AI / Tech Unwind)**：
   - 標普基準跌幅：$\Delta \text{SPY} = -8.0\%$，擁擠部位獲利了結踩踏。
   - 板塊非對稱衝擊：半導體 $-18\%$、科技 $-13\%$、通訊服務 $-8\%$。

個別資產在情境中的瞬時衝擊模型：
$$\text{Shock}_i = \beta_i \cdot \Delta \text{Market} + \Delta \text{Sector}_i$$
投資組合瞬時淨值損失：
$$\text{Loss}_{\text{scenario}} = \sum_{i} w_i \cdot \text{Shock}_i$$

### B. 條件在險價值 (Conditional Value-at-Risk / CVaR / Expected Shortfall)
在置信度 $\alpha$（$95\%, 99\%$）下，傳統 VaR 僅代表門檻點，而 CVaR 衡量**超出門檻後極端尾部的平均損失**：
$$\text{CVaR}_\alpha = E\left[ L \mid L \ge \text{VaR}_\alpha \right]$$
- 參數化常態 CVaR（針對無足夠樣本時的解析解）：
$$\text{CVaR}_{\text{param}} = \sigma_{\text{daily}} \cdot \frac{\phi(z_\alpha)}{1 - \alpha} - \mu_{\text{daily}}$$
其中 $\phi(z)$ 為標準常態機率密度函數，$z_{0.99} \approx 2.3263$。

### C. 蒙地卡羅 1,000 次路徑與回撤穿透率 (Monte Carlo MDD Breach Probability)
基於投組合併年化波動率 $\sigma_p$ 與幾何布朗運動，向前模擬未來 $T = 60$ 個交易日之 1,000 條淨值演化路徑：
$$S_{t+1} = S_t \cdot \exp\left( (\mu - 0.5 \sigma_p^2) \Delta t + \sigma_p \sqrt{\Delta t} Z \right)$$
統計所有模擬路徑中最大回撤超過 $12\%$ 的經驗機率：
$$P(\text{MDD} > 12\%) = \frac{1}{1000} \sum_{m=1}^{1000} \mathbb{I}\left( \max_{t \in [0, 60]} \frac{\max_{\tau \le t} S_\tau - S_t}{\max_{\tau \le t} S_\tau} > 0.12 \right)$$

---

## 3. 預防性降險機制 (Pre-emptive De-Risking Policy)

當 `StressTestingService` 評估投組滿足下列任一觸發條件時，立即判定進入**預防性防衛狀態 (`is_defense_triggered = True`)**：
1. **$99\%$ CVaR 超標**：單日尾部預期損失 $> 8.0\%$ (`stress_test_cvar_budget`)。
2. **最劣情境衝擊超標**：任一歷史黑天鵝重演損失 $> 10.0\%$ (`stress_test_loss_threshold`)。
3. **MDD 突破機率超標**：蒙地卡羅未來 60 天跌破 12% MDD 機率 $> 15.0\%$ (`stress_test_max_mdd_prob`)。

### 降險執行動作：
- **緊急現金防線**：強制將投組目標現金比例拉升至 `stress_test_emergency_cash_pct`（預設 $35.0\%$，極端情況可調至 $50\%$）。
- **脆弱資產精準阻尼**：
  - 市場 Beta $\beta_i > 1.20$ 的高敏標的施加 $0.70$ 縮放係數。
  - 年化波動率 $\sigma_i > 30.0\%$ 的劇烈震盪標的施加 $0.75$ 縮放係數。
  - 剩餘權重平滑歸一化，確保總持倉嚴格收斂至現金防線以外的 $65\%$ 安全額度。

---

## 4. 配置註冊表規範 (`config/settings_schema.yaml`)

| 配置鍵名 (Key) | 型態 | 預設值 | 範圍 | 說明 |
| :--- | :--- | :--- | :--- | :--- |
| `stress_test_cvar_budget` | float | `0.08` | 0.03 ~ 0.20 | 99% 條件在險價值 (CVaR) 風險預算；超標時自動啟動預防性降險。 |
| `stress_test_loss_threshold` | float | `0.10` | 0.05 ~ 0.30 | 歷史極端情境最劣瞬間損失容許門檻；超標時強制調升現金水位。 |
| `stress_test_mc_simulations` | int | `1000` | 100 ~ 10000 | 蒙地卡羅隨機路徑模擬次數（預設 1,000 次）。 |
| `stress_test_max_mdd_prob` | float | `0.15` | 0.01 ~ 0.50 | 未來 60 天內跌破 12% 最大回撤之最高容許機率（預設 15.0%）。 |
| `stress_test_emergency_cash_pct` | float | `0.35` | 0.15 ~ 0.70 | 觸發防禦時強制設定之預防性防守現金比例（預設 35.0%）。 |

---

## 5. 品質保證與回歸測試 (Testing & Verification)

- **專屬測試**：`tests/unit/services/test_stress_testing_and_cvar.py`
  - `test_replay_historical_stress_scenarios`：驗證四大情境與板塊非對稱衝擊精算。
  - `test_var_and_cvar_historical`：驗證經驗損益厚尾之 VaR < CVaR 數學單調性。
  - `test_var_and_cvar_parametric`：驗證解析解在不同波動率下的比例縮放。
  - `test_monte_carlo_drawdown_simulation`：驗證 1,000 次幾何布朗運動路徑與回撤穿透機率。
  - `test_evaluate_portfolio_defense_triggered`：驗證高 Beta/高 Vol 投組觸發預防性現金拉升與權重阻尼。
  - `test_evaluate_portfolio_safe_no_defense`：驗證防禦型投組安全放行與原權重保持。
  - `test_custom_scenario_injection`：驗證動態注入自訂地緣政治/原油衝擊情境。
- **本地預檢守衛**：`scripts/pre_push_check.sh`
  - Ruff 靜態檢查 0 警報。
  - Bandit SAST 0 安全漏洞。
  - Wiki 扁平鏈結 0 斷鏈。
  - 核心量化風控回歸測試 253/253 100% 全數通過。
