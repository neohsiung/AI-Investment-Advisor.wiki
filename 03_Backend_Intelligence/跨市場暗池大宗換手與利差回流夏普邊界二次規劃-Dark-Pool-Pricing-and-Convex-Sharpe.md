# 跨市場暗池大宗換手與利差回流夏普邊界二次規劃 (Dark Pool Pricing & Convex Sharpe)

## 1. 架構概述與金融工程動機 (Overview & Rationale)

在量化交易體系中，系統已具備**跨板塊動能注入**、**動態利差收割**與**微觀反獵殺嗅探**機制。然而，邁向更高勝率與淨超額（年化超越大盤 $+10\%$，即約 $+\$168\text{ USD}$ 淨利潤），系統在定價精度與資本再配置上面臨兩大深水區挑戰：

1. **隔夜盤前暗池大宗換手與籌碼底價錨定缺失 (Dark Pool Prints & Block VWAP Calibration)**：
   美股盤前（04:00~09:30 EST）與盤後（16:00~20:00 EST），機構主力常透過 FINRA ADF 或暗池（Dark Pools / ATS）撮合巨量大宗交易（Block Trades）。若階梯吸籌引擎（`StaggeredDipBuyingService`）僅以歷史 Volume Profile POC 或昨日收盤價計算掛單點位，常落後於隔夜暗池主力已換手的真實籌碼底價（Block VWAP）。當機構在折價區瘋狂吸籌時，常規掛單過低導致踏空錯失良機；而當機構大舉折價出貨拋售時，常規掛單則淪為接飛刀。為此，建立 **跨市場暗池大宗換手與隔夜掛單動態校準引擎**（`CrossMarketDarkPoolPricingService`），精算 Block VWAP 與買賣失衡比率，自適應校準主力吸籌底價或向下防禦平移。
2. **利差回流資本之邊際夏普最優二次規劃 (Multi-Factor Convex Sharpe Frontier Optimization)**：
   當跨板塊收割引擎（`CrossSectorHarvestRebalanceService`）將防守標的獲利兌現為可支配現金（`portfolio:recirculated_cash`）時，若機械式平均分配或依主觀經驗注回，會大幅犧牲資本效率與夏普比率。為此，建立 **利差回流資本最優夏普邊界動態二次規劃引擎**（`MultiFactorConvexSharpeOptimizerService`），融合 6 大量化因子動能、多資產對角收縮協方差矩陣，運用**有界單體投影梯度上升法（Projected Gradient Ascent on Bounded Simplex）**，在嚴守單一標的最高上限（$25\%$）與券商最低起投額（$\$10.00\text{ USD}$）約束下，精算邊際夏普最優權重，實現資本增長效率最大化。

---

## 2. 核心數學模型與狀態機 (Formulation & State Machines)

```mermaid
flowchart TD
    subgraph PartA["Part A: 跨市場暗池大宗換手校準 (CrossMarketDarkPoolPricingService)"]
        A1["FINRA ADF / 暗池大宗印痕 (Block Trades)"] --> A2["精算 Block VWAP, 暗池買方比 BuyRatio, 偏離度 Discount%"]
        A2 --> A3{"4 級暗池體制狀態機"}
        A3 -->|BuyRatio >= 65%| A4["INSTITUTIONAL_ACCUMULATION<br/>(第一檔吸籌錨定 Block VWAP 底價)"]
        A3 -->|SellRatio >= 65%| A5["BLOCK_DISTRIBUTION_FLUSH<br/>(階梯限價向下平移 50~80 bps 防禦)"]
        A3 -->|35% <= BuyRatio < 65%| A6["BALANCED_DARK_LIQUIDITY<br/>(中性換手, 維持 0 bps 平移)"]
        A3 -->|無大宗數據| A7["INSUFFICIENT_DARK_PRINTS<br/>(安全回退常規籌碼結構錨點)"]
        A4 & A5 --> A8["StaggeredDipBuyingService 階梯目標價自適應校準"]
    end

    subgraph PartB["Part B: 利差回流夏普邊界二次規劃 (MultiFactorConvexSharpeOptimizerService)"]
        B1["回流現金 portfolio:recirculated_cash / 可支配現金"] --> B2["高 Alpha 核心候選池 (NVDA, TSM, AAPL, MSFT, V, COP)"]
        B2 --> B3["構建預期收益向量 μ 與對角正則化協方差矩陣 Σ_shrink"]
        B3 --> B4["投影梯度上升法最大化夏普比率 Maximize SR(w)"]
        B4 --> B5["有界單體投影: 0 <= w_i <= 25%, ∑ w_i = 1.0"]
        B5 --> B6["券商起投門檻檢驗 (每筆 >= $10.00 USD, 精度 2 位)"]
        B6 --> B7["BatchCashDeploymentService 最優邊界資本注入"]
    end
```

### 2.1 Part A: 暗池大宗換手 4 級體制狀態機

1. **大宗交易成交集中均價 (Block VWAP)**：
   $$\text{BlockVWAP} = \frac{\sum_{k} \text{Size}_k \times P_k}{\sum_{k} \text{Size}_k}$$
   度量機構在盤前盤後暗池中的實質換手重心。
2. **暗池買賣失衡比率 (Dark Pool Buy Ratio)**：
   $$\text{BuyRatio} = \frac{\sum_{k \in \text{Buy}} \text{Size}_k}{\sum_{k \in \text{Buy}} \text{Size}_k + \sum_{k \in \text{Sell}} \text{Size}_k}$$
   若未明確標記方向，則依相對於參考價之主動成交方向推算。
3. **4 級體制判斷**：
   - **`INSTITUTIONAL_ACCUMULATION`**（$\text{BuyRatio} \ge 65\%$）：
     偵測到機構折價吸籌，直接將 Tier 1 吸籌限價錨定至 $\text{BlockVWAP}$，搶先截擊主力真實建倉底價。
   - **`BLOCK_DISTRIBUTION_FLUSH`**（$1 - \text{BuyRatio} \ge 65\%$）：
     偵測到機構暗池拋售，階梯限價全面向下平移 $50 \sim 80\text{ bps}$（$\Delta_{\text{shift}} = -\max(0.5\%, \text{MaxShift} \times 0.75)$），防範承接拋售潮。
   - **`BALANCED_DARK_LIQUIDITY`**（$35\% \le \text{BuyRatio} < 65\%$）：
     暗池換手處於中性平衡，維持常規籌碼結構錨點（$0\text{ bps}$ 平移）。
   - **`INSUFFICIENT_DARK_PRINTS`**：
     缺乏顯著大宗換手數據，安全回退至常規基準，不盲目校準。

---

### 2.2 Part B: 凸二次規劃最大切線夏普邊界

1. **目標函數 (Maximum Sharpe Ratio / Tangency Portfolio)**：
   $$\max_{w} \quad \text{SR}(w) = \frac{w^T \mu - r_f}{\sqrt{w^T \Sigma_{\text{shrink}} w}}$$
   約束條件：
   $$\sum_{i=1}^N w_i = 1.0, \quad 0 \le w_i \le w_{\max} \quad (\text{預設 } w_{\max} = 0.25)$$
2. **對角正則化協方差矩陣 (Ledoit-Wolf Shrinkage Proxy)**：
   $$\Sigma_{\text{shrink}} = (1 - \delta) \Sigma + \delta \operatorname{diag}(\Sigma), \quad \delta = 0.15$$
   防止樣本協方差矩陣病態或逆矩陣數值不穩定。
3. **夏普切線歐拉斜率梯度 (Euler Gradient)**：
   $$\nabla \text{SR}(w) = \frac{\mu - r_f}{\sigma_p} - \frac{w^T (\mu - r_f)}{\sigma_p^3} \Sigma_{\text{shrink}} w$$
   其中 $\sigma_p = \sqrt{w^T \Sigma_{\text{shrink}} w}$ 為投組年化波動率。
4. **有界單體投影 (Bounded Simplex Projection)**：
   為滿足 $\sum w_i = 1$ 且 $0 \le w_i \le \text{cap}$，透過二分搜尋求解拉格朗日乘子 $\lambda$：
   $$w_i^* = \operatorname{clip}(v_i - \lambda, 0, \text{cap}), \quad \text{使得 } \sum_{i=1}^N w_i^* = 1.0$$
   當標的數量 $N \le 3$ 且 $\text{cap} < 1/N$ 時，自適應放寬 $\text{cap} = \max(\text{cap}, 1/N)$ 確保嚴格可行解。
5. **券商最低起投約束與小數縮放**：
   每筆分配金額若大於 0，強制滿足 $\ge \$10.00\text{ USD}$ 起投門檻，不足 $\$10.00$ 之零頭等比重分配至核心資產或留存防守現金。

---

## 3. 系統整合架構 (Integration Details)

### 3.1 階梯吸籌點位校準 (`StaggeredDipBuyingService`)
- 在精算 3-Tier 階梯限價目標前，呼叫 `CrossMarketDarkPoolPricingService.evaluate_dark_pool_activity`。
- 若體制為 `INSTITUTIONAL_ACCUMULATION` 且 $\text{BlockVWAP} < P_{\text{curr}}$，將 Tier 1 目標價精確錨定至機構換手均價。
- 若體制為 `BLOCK_DISTRIBUTION_FLUSH`，將所有 Tier 等比向下平移，並在 `TickerStaggeredPlan` 記錄 `dark_pool_regime` 與 `dark_pool_shift_pct`。

### 3.2 批次建倉夏普邊界整合 (`BatchCashDeploymentService`)
- 在 `get_deployment_plan` 中調用 `MultiFactorConvexSharpeOptimizerService.optimize_recirculated_capital_allocation`。
- 在批次建倉回報中注入 `convex_sharpe_summary`，並為每個可執行標的標記 `convex_optimal_weight` 與 `convex_marginal_sharpe`。

### 3.3 0-LLM 數理優先與代幣預算保護
- 執行例行任務與指令時消耗 $0\text{ Token}$，計算響應時間 $< 10\text{ms}$。
- 結果自動寫入 Redis 快取（TTL 300s / 86400s），避免高頻重複計算。

---

## 4. 動態配置參數 (Configuration Settings)

於 `config/settings_schema.yaml` 註冊 7 項動態配置鍵：

| 配置鍵名 (`key`) | 類型 | 預設值 | 說明 |
| :--- | :---: | :---: | :--- |
| `enable_dark_pool_pricing` | `bool` | `true` | 總開關：啟用跨市場暗池大宗換手與隔夜掛單動態校準 |
| `dark_pool_accumulation_threshold` | `float` | `0.65` | 暗池大宗機構吸籌買方佔比門檻（預設 65%） |
| `dark_pool_distribution_threshold` | `float` | `0.65` | 暗池大宗機構出貨拋售佔比門檻（預設 65%） |
| `dark_pool_max_limit_shift_pct` | `float` | `0.008` | 暗池大宗換手最大價格校準幅度（預設 0.80% = 80 bps） |
| `enable_convex_sharpe_optimization` | `bool` | `true` | 總開關：啟用利差回流資本最優夏普邊界動態二次規劃 |
| `convex_sharpe_max_weight_cap` | `float` | `0.25` | 凸二次規劃單一標的最高配置權重上限（預設 25%） |
| `convex_sharpe_risk_free_rate` | `float` | `0.045` | 凸二次規劃無風險基準利率（預設 4.5%） |

---

## 5. 0-LLM 雙渠道指令介面 (Direct Commands)

在 `ConversationRouter` 註冊 0-LLM 系統指令，響應時間 $< 5\text{ms}$，消耗 $0\text{ Token}$：

### 5.1 `/darkpool`（暗池大宗換手與校準儀表）
- **別名**：`/prints`, `/blocktrades`, `/暗池`, `/大宗`, `/暗池定價`
- **功能**：即時展示活躍階梯掛單標的之暗池體制（機構吸籌/出貨拋售/中性換手）、Block VWAP、買方佔比與階梯限價校準點位。

### 5.2 `/convex`（夏普邊界二次規劃儀表）
- **別名**：`/sharpe`, `/qp`, `/mvo`, `/凸規劃`, `/夏普邊界`, `/最優配置`
- **功能**：即時精算回流利差與可支配資金在核心高 Alpha 標的之最優夏普配置、年化預期收益、投組波動率與邊際夏普貢獻斜率。
