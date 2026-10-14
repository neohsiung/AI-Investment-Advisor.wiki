# 做市商淨伽馬暴露與卡爾曼濾波動態協整統計套利 (Option GEX & Kalman Pairs Stat-Arb)

## 1. 架構概述與金融工程動機 (Overview & Rationale)

在量化高階實盤演進體系中，系統已具備**動態隱含波動率曲面偏度 (IV Skew)** 與 **微觀訂單流失衡流動性真空防禦 (Microstructure OFI)**（Phase 61）。然而，為了進一步提升勝率與夏普比率，並在宏觀震盪與個股極端分歧中萃取純淨超額報酬（Alpha），系統在期權微觀做市商結構與跨標的統計套利維度引入兩大核心引擎：

1. **做市商淨伽馬暴露與波動率釘盤預測引擎 (`OptionGammaExposureGEXService` - Phase 62A)**：
   選擇權做市商（Option Market Makers）作為流動性核心提供者，在盤中維持 Delta 中性避險（Delta-Neutral Hedging）。當做市商淨伽馬暴露為正（$\text{Net GEX} > 0$）時，做市商遵循「逢漲賣現貨、逢跌買現貨」的逆向被動避險機制，對標的價格形成強力均值回歸與波動抑制（**正伽馬黏性體制**）；當標的價格跌破零伽馬翻轉點（$S < S^*$）使 $\text{Net GEX} < 0$ 時，做市商被迫轉為「追漲殺跌」（逢跌狂拋現貨、逢漲追買現貨），導致市場波動率被動指數級放大（**負伽馬加速體制**）。此外，在每月中下旬期權交割日（OpEx）前夕，做市商避險平倉引力會將價格強烈吸引並錨定於最大未平倉量履約價（**Max OI Pin Strike**）。本模組精算 Black-Scholes-Merton 伽馬、Dollar GEX、二分網格零翻轉點 $S^*$ 與釘盤引力評分，為現貨掛單與風控提供微觀指引。

2. **卡爾曼濾波動態協整與統計套利配對引擎 (`KalmanPairsCointegrationService` - Phase 62B)**：
   傳統統計套利（如 OLS 靜態回歸配對）假設標的間存在恆定對沖比率（Hedge Ratio），但在實盤動態環境下，基本面、資金流向與板塊漂移使得資產間價格關係隨時間劇烈演化，靜態回歸極易因「非平穩結構破裂」導致巨大虧損。本模組建立 **二維在線遞迴狀態空間模型 (2D Online State-Space Model)**，利用**卡爾曼濾波 (Kalman Filter)** 逐筆更新動態對沖比率 $\beta_t$ 與動態截距 $\alpha_t$，精算純淨殘差價差 $e_t$；結合 **Ornstein-Uhlenbeck (OU)** 均值回歸擴散過程精算半衰期 $t_{1/2}$ 與滾動動態 Z-Score，並建立 4 級統計套利狀態機，在價差收斂時獲利平倉，並在協整關係破裂時（$|Z| \ge 3.0\sigma$）強制觸發單一真理閘門緊急停損熔斷。

---

## 2. 核心數學模型與狀態機 (Mathematical Formulation & State Machines)

```mermaid
flowchart TD
    subgraph Phase62A["Phase 62A: 做市商淨伽馬暴露與釘盤預測 (OptionGammaExposureGEXService)"]
        A1["選擇權鏈資料 (Strike, OI, IV, T, Type)"] --> A2["BSM 伽馬: Γ = n(d1) / (S · σ · √T)<br/>Dollar GEX = ±OI · 100 · S · Γ · S"]
        A2 --> A3["全盤彙總 Net GEX = ∑ Call_GEX - ∑ Put_GEX"]
        A3 --> A4["網格二分搜尋零伽馬翻轉點 S*<br/>與 OpEx Pin Strike (Max OI)"]
        A4 --> A5{"4 級 GEX 體制評定"}
        A5 -->|Net GEX > 0 且 S > S*| A6["POSITIVE_GAMMA_STICKY<br/>(做市商抑制波動, 適合階梯限價吸籌)"]
        A5 -->|S < S* 且 GEX < 0| A7["NEGATIVE_GAMMA_VOLATILITY_ACCELERATOR<br/>(做市商助跌助漲, 嚴禁市價追單)"]
        A5 -->|距離 S* 差距 <= 1.2%| A8["ZERO_GAMMA_FLIP_WARNING<br/>(翻轉邊界脆弱, 警惕向下急跌)"]
        A5 -->|DTE <= 3 天 且 逼近 Max OI| A9["OPEX_PIN_CONVERGENCE<br/>(結算引力極強, 價格向履約價錨定)"]
    end

    subgraph Phase62B["Phase 62B: 卡爾曼濾波動態協整統計套利 (KalmanPairsCointegrationService)"]
        B1["雙標的價格序列 P_y,t 與 P_x,t"] --> B2["卡爾曼濾波 2D 狀態空間在線更新:<br/>θ_t = [α_t, β_t]^T<br/>y_t = x_t · θ_t + v_t"]
        B2 --> B3["精算殘差價差 e_t = y_t - (α_t + β_t · x_t)<br/>與動態滾動 Z-Score"]
        B3 --> B4["Ornstein-Uhlenbeck AR(1) 均值回歸半衰期:<br/>t_1/2 = -ln(2) / κ"]
        B4 --> B5{"4 級統計套利體制"}
        B5 -->|Z >= +1.5σ 且 t_1/2 <= 18d| B6["DIVERGENCE_ARBITRAGE_ENTRY<br/>(做空 Y / 做多 β·X 無 Beta 對沖)"]
        B5 -->||Z| <= 0.35σ| B7["MEAN_REVERSION_EXIT<br/>(均值回歸平倉鎖利)"]
        B5 -->||Z| >= 3.0σ| B8["STRUCTURAL_BREAK_STOP_LOSS<br/>(協整破裂, 觸發風控熔斷停損)"]
        B5 -->|常態平穩區間| B9["EQUILIBRIUM_COINTEGRATED<br/>(平衡觀察)"]
    end
```

### 2.1 Part A: 做市商淨伽馬暴露 (GEX) 數理公式

1. **Black-Scholes-Merton 選擇權伽馬 (Option Gamma, $\Gamma$)**：
   $$d_1 = \frac{\ln(S/K) + (r + \frac{1}{2}\sigma^2)T}{\sigma \sqrt{T}}, \quad n(d_1) = \frac{1}{\sqrt{2\pi}} e^{-\frac{1}{2} d_1^2}$$
   $$\Gamma = \frac{n(d_1)}{S \cdot \sigma \sqrt{T}}$$
2. **單一合約做市商 Dollar GEX (USD)**：
   $$\text{Contract Dollar Gamma} = \text{OI} \times 100 \times S \times \Gamma \times S$$
   $$\text{Call GEX} = +\text{Contract Dollar Gamma}, \quad \text{Put GEX} = -\text{Contract Dollar Gamma}$$
3. **全盤淨伽馬暴露 (Net Dollar GEX)**：
   $$\text{Net GEX} = \sum_{i \in \text{Calls}} \text{Call GEX}_i + \sum_{j \in \text{Puts}} \text{Put GEX}_j$$
4. **零伽馬翻轉點 ($S^*$) 二分網格搜尋**：
   在 $[0.75 S, 1.25 S]$ 區間劃分 51 個價格步長節點，求解滿足 $\text{Net GEX}(S^*) = 0$ 之零交點。
5. **OpEx 釘盤引力指數 (Pinning Gravity Score)**：
   $$\text{Gravity} = \min\left(1.0, \max\left(0.0, \frac{\text{OI}_{\text{pin}}}{\text{OI}_{\text{total}}} \times \exp\left(-\frac{|\ln(S/K_{\text{pin}})|}{0.04}\right) \times \left(1.0 - \frac{\text{DTE}}{7.0}\right)\right)\right)$$

---

### 2.2 Part B: 卡爾曼濾波與 Ornstein-Uhlenbeck 統計套利數理

1. **在線狀態空間模型 (State-Space Model)**：
   - **狀態轉移方程式**：
     $$\theta_t = \theta_{t-1} + w_t, \quad w_t \sim \mathcal{N}(0, W_t), \quad \theta_t = \begin{bmatrix} \alpha_t \\ \beta_t \end{bmatrix}, \quad W_t = \frac{\delta}{1 - \delta} P_{t-1}$$
   - **觀測方程式**：
     $$y_t = H_t \theta_t + v_t, \quad H_t = \begin{bmatrix} 1 & x_t \end{bmatrix}, \quad v_t \sim \mathcal{N}(0, V)$$
2. **卡爾曼濾波在線遞迴預測與更新步驟**：
   - 預測：
     $$\hat{\theta}_{t|t-1} = \hat{\theta}_{t-1|t-1}, \quad R_{t|t-1} = P_{t-1|t-1} + W_t$$
   - 觀測更新：
     $$e_t = y_t - H_t \hat{\theta}_{t|t-1}, \quad Q_t = H_t R_{t|t-1} H_t^T + V$$
     $$K_t = R_{t|t-1} H_t^T Q_t^{-1}, \quad \hat{\theta}_{t|t} = \hat{\theta}_{t|t-1} + K_t e_t$$
     $$P_{t|t} = (I - K_t H_t) R_{t|t-1}$$
3. **Ornstein-Uhlenbeck 均值回歸 AR(1) 半衰期估計**：
   $$\Delta e_t = \mu + \kappa \cdot e_{t-1} + \epsilon_t, \quad t_{1/2} = -\frac{\ln(2)}{\ln(1 + \kappa)}$$
   要求 $t_{1/2} \le 18.0\text{ 天}$ 確保回歸週期短，非結構性漂移。
4. **動態滾動 Z-Score**：
   $$Z_t = \frac{e_t - \text{mean}(e_{t-30:t})}{\text{std}(e_{t-30:t})}$$

---

## 3. 系統單一真理閘門整合 (`UnifiedRiskGatewayService`)

本階段雙引擎全面接入風控單一真理閘門（SSOT）：

- **Step 8 (Option GEX 波動率加速檢查)**：
  - 檢驗標的 Net GEX 體制。若標的處於 `NEGATIVE_GAMMA_VOLATILITY_ACCELERATOR` 且跌破翻轉點超過 $5\%$（$\text{dist} < -0.05$），啟動保護性降級，阻斷激進市價買單，防止在做市商踩踏助跌中接飛刀。
- **Step 9 (Kalman Pairs 協整破裂停損熔斷)**：
  - 若訂單屬於配對或統計套利策略（`pair` 或 `arbitrage`），在線核驗配對協整度。若殘差價差偏離 $|Z| \ge 3.0\sigma$，判定協整結構永久破裂，立即觸發 `KalmanPairsStructuralBreak` 一票否決熔斷，並指示強制緊急停損平倉。

---

## 4. 動態配置參數 (Configuration Settings)

於 `config/settings_schema.yaml` 註冊 8 項動態配置鍵：

| 配置鍵名 (`key`) | 類型 | 預設值 | 說明 |
| :--- | :--- | :--- | :--- |
| `enable_option_gamma_exposure_gex` | `bool` | `true` | 是否啟用做市商淨伽馬暴露與波動率釘盤預測引擎 |
| `gex_flip_point_warning_threshold_pct` | `float` | `0.012` | 現貨價格逼近零伽馬翻轉點 S* 之警戒距離比例（預設 1.2%） |
| `gex_opex_pinning_days_threshold` | `int` | `3` | 期權到期日釘盤引力生效天數門檻（預設 3 天） |
| `gex_negative_volatility_damping_cap` | `float` | `1.50` | 負伽馬波動率放大乘數上限（預設 1.50x） |
| `enable_kalman_pairs_cointegration` | `bool` | `true` | 是否啟用卡爾曼濾波動態協整與統計套利配對引擎 |
| `kalman_pairs_divergence_entry_zscore` | `float` | `1.50` | 卡爾曼配對統計套利發散進場 Z-Score 門檻（預設 1.50σ） |
| `kalman_pairs_structural_break_zscore` | `float` | `3.00` | 卡爾曼配對結構破裂停損熔斷 Z-Score 門檻（預設 3.00σ） |
| `kalman_pairs_ou_halflife_max_days` | `float` | `18.0` | 統計套利進場最大容許 OU 均值回歸半衰期天數（預設 18 天） |

---

## 5. 對話路由器直通指令 (0-LLM Conversation Router)

系統註冊兩大免消耗 Token 之快速對帳與診斷指令：

1. `/gex [TICKER]`：
   - 查詢標的做市商淨伽馬暴露、Net GEX、Call/Put GEX、零翻轉點 $S^*$、OpEx 釘盤履約價與當前波動率抑制/加速體制。
   - 範例：`/gex NVDA` 或 `/gex SPY`。
2. `/pair [TICKER_Y] [TICKER_X]`：
   - 查詢兩檔標的在線動態卡爾曼對沖比率 $\beta_t$、殘差價差、Z-Score、Ornstein-Uhlenbeck 半衰期與套利進出場評估。
   - 範例：`/pair NVDA AMD` 或 `/pair AAPL MSFT`。
