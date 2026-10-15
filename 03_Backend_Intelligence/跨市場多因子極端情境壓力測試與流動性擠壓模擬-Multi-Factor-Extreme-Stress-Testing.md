# 跨市場多因子極端情境壓力測試與流動性擠壓模擬 (Multi-Factor Extreme Stress Testing & Liquidity Squeeze Simulator)

## 1. 模組定位與架構背景 (Architecture Background)

在多因子量化投資組合（Phase 66 因子正交殘差收益歸因與 Phase 67 戰術因子衰減調倉）中，常態分佈假設與歷史平穩性往往在黑天鵝事件中被徹底打破：
1. **相關性暴增 (Correlation Collapse)**：在流動性恐慌中，不同產業與不同風格因子的資產相關性急速收縮趨近於 1.0，多元分散效應瞬間蒸發。
2. **做市商抽單與點差暴增 (Microstructure Spread Blowout)**：流動性提供者在極端波動時撤單離場，Bid-Ask Spread 擴大 5~10 倍，深層流動性枯竭。
3. **調倉踩踏與衝擊成本 (Rebalancing Churn & Market Impact)**：若調倉演算法在此時強行換手，非線性市場衝擊滑點將吞噬大量資本。

為此，**Phase 68 跨市場多因子極端情境壓力測試與流動性擠壓模擬服務** 建立起了一套嚴密的多因子極端情境推演引擎，精算極端宏觀衝擊、相關性收縮、做市商抽單懲罰，並檢驗 **20% 剛性防守現金儲備** 與 **25% 換手率上限門禁** 在極端危機下的生存韌性。

此外，本階段同步包含重大**資本輪動工作流防護熱修復 (Hotfix: Capital Rotation Cascade & Pre-Flight Gate)**，徹底防範雙腿換庫時因目標標的風控阻斷而引發的單邊清倉骨牌自噬效應。

---

## 2. 數理模型與核心公式 (Mathematical Formulation)

### 2.1 多因子極端宏觀情境衝擊 (Multi-Factor Extreme Scenario Shocks)

給定投資組合在基準市場 Beta $\beta_{p, \text{mkt}}$ 與五大正交殘差風格因子（動能、價值、品質、低波、流動性）上的淨曝險 $\mathbf{\beta}_p^\perp$：

$$R_{\text{stressed}, \text{factor}} = \beta_{p, \text{mkt}} \cdot \Delta F_{\text{mkt}} + \sum_{k=1}^K \beta_{p, k}^\perp \cdot \Delta F_k$$

系統預設內建四大歷史與合成極端衝擊矩陣：
1. **2007 量化因子踩踏崩塌 (`QUANT_QUAKE_2007`)**：
   - 動能因子遭遇極端 -15σ 反轉衝擊 ($\Delta F_{\text{mom}} = -22.0\%$)，價值因子暴力反彈 ($\Delta F_{\text{val}} = +8.5\%$)。
2. **2020 新冠疫情流動性急凍 (`COVID_LIQUIDITY_CRUNCH_2020`)**：
   - 大盤無差別暴跌 ($\Delta F_{\text{mkt}} = -34.0\%$)，流動性溢價折損 ($\Delta F_{\text{liq}} = -35.0\%$)，VIX > 65。
3. **2022 激進升息與停滯性通膨衝擊 (`RATE_SHOCK_STAGFLATION_2022`)**：
   - 成長與科技動能估值劇烈壓縮 ($\Delta F_{\text{mom}} = -24.5\%$)，價值與防守板塊相對抗跌。
4. **微觀盤口流動性閃崩 (`FLASH_CRASH_SPREAD_BLOWOUT`)**：
   - 做市商抽單，流動性日均量暴跌 85%，Spread 放大 10 倍。

### 2.2 相關性塌陷與等相關矩陣凸收縮 (Equicorrelation Shrinkage)

在危機情境下，資產間相關性向全 1 矩陣 $\mathbf{J}$ 收縮：

$$\mathbf{R}_{\text{stressed}} = (1 - \alpha) \cdot \mathbf{R} + \alpha \cdot \mathbf{J}_{N \times N}$$

其中 $\alpha \in [0, 1]$ 為危機傳導收縮係數。衝擊後投資組合整體年化波動率大幅躍升：

$$\sigma_{\text{stressed}} = \sigma_{\text{base}} \cdot M_{\text{vol}} \cdot \sqrt{1 + 0.45 \cdot \alpha}$$

### 2.3 做市商抽單非線性流動性衝擊滑點 (Nonlinear Liquidity Squeeze)

在極端流動性萎縮情境下，若執行調倉換手（換手率為 $T \le 25\%$），做市商點差與市場衝擊成本呈非線性爆炸：

$$\text{Slippage}_{\text{stressed}} = \text{Spread}_{\text{base}} \cdot M_{\text{spread}} + \eta \left( \frac{T \cdot \text{NLV}}{\text{ADV} \cdot (1 - \text{Haircut})} \right)^\gamma$$

$$\text{Loss}_{\text{liquidity}} = T \cdot \text{NLV} \cdot \text{Slippage}_{\text{stressed}}$$

此時，Phase 67 設立的 **25% 換手率剛性上限** 與 **3.0% 漂移容差帶** 發揮關鍵的防禦作用，杜絕恐慌中的無謂拋售與過度調倉。

### 2.4 壓力風險值 (Stressed VaR & CVaR) 與防守現金生存檢驗

- **10日壓力風險值 (Stressed VaR 99%)**：
  $$\text{VaR}_{99} = -\left( \mu_{\text{daily}} - 2.326 \cdot \sigma_{\text{stressed}} \sqrt{\frac{10}{252}} \right)$$
- **10日條件風險值 (Stressed CVaR / Expected Shortfall)**：
  $$\text{CVaR}_{99} = \text{VaR}_{99} + 0.35 \cdot \sigma_{\text{stressed}} \sqrt{\frac{10}{252}}$$
- **20% 剛性防守現金儲備檢驗**：
  評估現金比率是否足以覆蓋最大保證金追加或極端流動性擠壓：
  $$\text{CashDepletionRisk} = \left( \text{CashRatio} < 0.40 \times |\text{TotalLoss}| \right)$$

---

## 3. 資本輪動工作流防護熱修復 (Hotfix Summary)

在 Phase 68 中，同步修復了長期投資機會成本換庫 (`capital_rotation`) 在真實盤中因雙腿交易解耦所引發的單邊清倉缺陷：
1. **Pre-Flight 飛行前原子性門禁**：
   在執行換庫賣出前，強制調用 `UnifiedRiskGateway.evaluate_trade_risk(target_ticker, "BUY")` 與 `TradingProtections.check`。若買入單因任何風控阻斷（24h Flip-Flop 冷卻、個股回撤冷卻、連虧鎖定），**立即終止賣出提案，嚴禁單邊平倉**。
2. **候選池冷卻過濾 (Candidate Sanitization)**：
   在候選池篩選潛力標的時，自動剔除處於 24h 買賣冷卻中的標的，徹底根除「剛賣出的股票因基本面評分高而立刻反噬成為誘騙其他持倉清倉的誘餌」。
3. **災難性買入失敗熔斷**：
   若賣出成功但買入因未預期原因失敗，系統將自動鎖定該用戶輪動評估冷卻 6 小時，防止多米諾骨牌連環平倉。

---

## 4. 0-LLM 指令操作手冊 (Operational Commands)

| 指令 | 說明 | 輸出內容 |
| :--- | :--- | :--- |
| `/stresstest` 或 `/stress` | 執行四大極端情境壓力測試總覽 | 四大情境衝擊跌幅、流動性磨損、Stressed VaR/CVaR、現金儲備狀態與資本保全評分 |
| `/stresstest <scenario_id>` | 深度穿透剖析指定極端情境 | 例如 `/stresstest covid` 或 `/stresstest quake`，輸出受創最深資產、避險受益資產與應對策略 |
| `/stresstest summary` | 快速返回總覽看板 | 輸出精簡版多因子極端情境總覽儀表板 |

---

## 5. 系統配置參數 (Configuration Settings)

註冊於 `config/settings_schema.yaml` (`group: trading`)：

| 配置鍵名 | 型態 | 預設值 | 說明 |
| :--- | :---: | :---: | :--- |
| `enable_factor_stress_testing` | `bool` | `true` | 啟用跨市場多因子極端情境壓力測試功能開關 |
| `stress_test_var_confidence` | `float` | `0.99` | 壓力測試計算 VaR 與 CVaR 之信賴水準（99%） |
| `stress_test_liquidity_haircut_pct` | `float` | `0.50` | 極端危機情境中預設之市場日均量 (ADV) 萎縮折損比率 (50%) |
| `stress_test_max_tolerable_drawdown` | `float` | `0.20` | 極端衝擊下投組最大可容忍回撤門檻 (20%) |
