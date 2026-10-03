# 動態目標波動率與體制自適應配置 (Dynamic Volatility Targeting & Regime Cash Buffer)

> **所屬模組**：`src/services/market_regime_service.py`、`src/services/confidence_rebalance_service.py`、`src/services/ticker_universe_service.py`  
> **相關文檔**：[[單機轉型路線圖-Transformation-Roadmap-M1-M8|單機轉型路線圖 (Roadmap M1-M8)]]、[[服務層開發指南-Service-Layer-Blueprints|服務層開發指南]]、[[標的池生命週期管理-Ticker-Universe-Lifecycle|標的池生命週期管理]]、[[Home|首頁]]

---

## 1. 架構背景與核心目標 (Architecture Background & Objectives)

在追求投資目標「控制最大回撤（$\text{MDD} \le 12\%$）」與「極大化風險調整後報酬（$\text{Sharpe Ratio} \ge 1.8$）」的過程中，傳統定期定額或靜態資產配置系統存在兩個根本性脆弱點：

1. **靜態現金緩衝缺陷 (Static Cash Buffer Fragility)**：
   - 傳統系統採用硬編碼之靜態 5.0% 現金緩衝，在牛市、盤整與空頭崩盤時均一視同仁。
   - 當大盤跌破 200 日均線或恐慌指數 (VIX) 飆升時，若現金維持僅 5%，賣出弱勢股所釋放之流動性會被立刻全額重新買入新標的，造成「在崩盤中不斷接下墜飛刀」的致命非對稱回撤。
2. **波動率盲區與科技股綁架 (Volatility Blindness & Asymmetric Risk Concentration)**：
   - 僅依據研究確信度與預期報酬進行權重最佳化，未考量個股歷史年化波動率差異。
   - 高 Beta 科技標的（如年化波動率 45% 的槓桿或半導體股）與防禦型穩健標的（如年化波動率 15% 的公用事業或必需消費股）在相同高確信度下獲得相同權重，導致整體投組曝險被少數高波動科技股嚴重綁架。

為了消除上述結構性缺陷，系統於 **M1 里程碑** 全面導入「雙層防禦架構」：
- **Top-Down 總體層**：[[動態目標波動率與體制自適應配置-Dynamic-Volatility-Targeting|體制感知動態現金防線]]（牛市 5%、震盪 20%、熊市危機 50%），熊市危機時強制阻斷新開常規買入部位。
- **Bottom-Up 個股與投組層**：**逆波動率風險平價加權 (Inverse-Volatility Risk Parity / ERC)** 搭配 **目標投資組合年化波動率縮放 (Target Portfolio Volatility Scaling $\le 14\%$)** 與單檔 20% 剛性上限。

---

## 2. 雙層防禦運作架構 (Two-Layer Defensive Architecture)

```mermaid
flowchart TD
    subgraph MacroData ["1. 總體宏觀數據源"]
        SPY["S&P 500 (SPY 即時價 & 200MA)"]
        VIX["CBOE 恐慌指數 (VIX)"]
        HIST["個股 60 日歷史日報酬率序列"]
    end

    subgraph Layer1 ["Top-Down 第一層：大盤體制感知引擎"]
        MR["MarketRegimeService<br/>classify_regime(SPY, SMA200, VIX)"]
        SPY & VIX --> MR
        MR -->|SPY>=1.02*SMA200 & VIX<20| P_BULL["BULL_MOMENTUM<br/>• 現金防線: 5%<br/>• 准許開倉: True<br/>• 停損倍數: 2.5x ATR"]
        MR -->|SPY~SMA200 or 20<=VIX<=28| P_NEU["NEUTRAL_RANGE<br/>• 現金防線: 20%<br/>• 准許開倉: True<br/>• 停損倍數: 2.0x ATR"]
        MR -->|SPY<0.98*SMA200 or VIX>28| P_BEAR["BEAR_CRISIS<br/>• 現金防線: 50%<br/>• 准許開倉: False (阻斷買入)<br/>• 停損倍數: 1.5x ATR"]
    end

    subgraph Layer2 ["Bottom-Up 第二層：逆波動率與目標波動率配置核心"]
        TU["TickerUniverseService.optimize_allocations()"]
        HIST --> VOL["個股 60 日年化波動率計算<br/>σ_i = std(r_60d) * sqrt(252)"]
        VOL --> ERC["逆波動率風險平價加權<br/>Score_adj = Score / max(σ_i, 0.10)"]
        ERC --> CLAMP["單檔上限剛性約束<br/>w_i <= alloc_max_position (20%)"]
        CLAMP --> PORT_VOL["投組預期年化波動率估算<br/>σ_p = sqrt(w^T Σ w) (ρ = 0.40)"]
        PORT_VOL --> SCALE["目標年化波動率縮放 (Target = 14%)<br/>Scale = min(1.0, 0.14 / σ_p)"]
    end

    subgraph ExecutionBridge ["執行與再平衡行控中心"]
        CR["ConfidenceRebalanceService.get_rebalance_plan()"]
        P_BULL & P_NEU & P_BEAR --> CR
        SCALE --> CR
        CR --> PLAN["生成自適應再平衡交易計畫 (Plan)"]
        PLAN --> AT["AutomatedTradingService / eToro 下單撮合"]
    end
```

---

## 3. 數學模型與演算法細節 (Mathematical Models & Algorithms)

### 3.1 個股 60 日年化波動率計算 ($\sigma_i$)
系統讀取標的過去 60 個交易日收盤價序列 $P_t$，計算日收益率標準差並進行年化轉換：
$$r_t = \frac{P_t - P_{t-1}}{P_{t-1}}$$
$$\sigma_i = \text{std}(r_{1\dots 60}) \times \sqrt{252}$$
若新上市標的或測試環境數據不足 10 筆，系統自動採用預設基準波動率 $\sigma_{\text{default}} = 0.25$（25% 年化標準差）。

### 3.2 逆波動率風險平價加權 (Inverse-Volatility Sizing)
傳統確信度加權分子為 $\text{Score}_i = \text{ConfidenceBoost}_i \times (1 + \mu_i)$。在 M1 中引入逆波動率懲罰因子：
$$\text{Score}_{\text{adj}, i} = \frac{\text{Score}_i}{\max(\sigma_i, 0.10)}$$
- 分母設置 $\max(\sigma_i, 0.10)$ 底限，防止超低波動標的（如貨幣市場基金）出現除零或權重過度發散。
- **效果實證**：對於相同確信度與預期報酬的標的，年化波動率 15% 的防禦標的其加權權值為年化波動率 45% 的高風險科技標的的 **3.0 倍**，落實 Equal Risk Contribution (ERC) 風險平價理念。

### 3.3 投組年化波動率估算與目標波動率縮放 (Target Volatility Scaling)
在設定多標的資產權重 $w_i$ 後，系統基於典型多元化股票平均相關係數 $\bar{\rho} = 0.40$ 估算投組預期年化波動率 $\sigma_p$：
$$\sigma_p = \sqrt{\sum_{i} (w_i \sigma_i)^2 + 2 \sum_{i < j} w_i w_j \bar{\rho} \sigma_i \sigma_j}$$
對比設定系統中的目標年化波動率 $\sigma_{\text{target}}$（`alloc_target_volatility`，預設 0.14 即 14.0%）：
$$\text{ScaleFactor} = \min\left(1.0, \; \frac{\sigma_{\text{target}}}{\sigma_p}\right)$$
$$\text{EffectiveTargetSum} = \text{TargetSum} \times \text{ScaleFactor}$$
- 若投組標的綜合波動過大（例如 $\sigma_p = 28\%$），縮放因子為 $14\% / 28\% = 0.50$。
- 整體股票持倉目標由 95% 線性調降為 $95\% \times 0.50 = 47.5\%$，剩餘 $52.5\%$ 資金自動無縫沉澱為現金防禦儲備。

### 3.4 體制動態現金防線與買入行控
在 `ConfidenceRebalanceService` 中：
$$\text{TargetCashUSD} = \text{PortfolioValue} \times \left(\frac{\text{Policy.cash\_reserve\_pct}}{100.0}\right)$$
$$\text{AvailableCash} = \text{TotalSells} + \max(0, \; \text{CurrentCash} - \text{TargetCashUSD})$$
- **熊市危機專屬鎖定**：當進入 `BEAR_CRISIS` 體制時，`Policy.allow_new_buys = False`。
- 系統自動清空買入候選名單（`buys = []`），所有因停損、汰除淘汰標的所釋放之資金，100% 強制保留於現金帳戶，杜絕逆勢抄底虧損。

---

## 4. 參數設定規格 (Configuration Reference)

所有配置參數均整合於 `config/settings_schema.yaml` 中的 `allocation` 群組，支援資料庫動態覆蓋無須重啟容器：

| 參數鍵值 (Setting Key) | 型態 | 預設值 | 範圍 | 繁體中文說明 |
| :--- | :--- | :--- | :--- | :--- |
| `alloc_max_position` | float | **0.20** | 0.0 ~ 1.0 | 單一標的最大配置權重剛性上限（20%），杜絕單一標的極端非對稱回撤 |
| `alloc_min_position` | float | 0.03 | 0.0 ~ 1.0 | 最小建倉權重底限（3%），過濾微型碎屑委託 |
| `alloc_sector_cap` | float | 0.40 | 0.0 ~ 1.0 | 單一產業板塊累計曝險上限（40%） |
| `alloc_target_sum` | float | 0.95 | 0.0 ~ 1.0 | 目標最大股票投入比例（95%），常態保留 5% 緩衝 |
| `alloc_target_volatility` | float | **0.14** | 0.05 ~ 0.40 | 目標投資組合年化波動率（14.0%）。超標時同比例壓降股票配置轉入現金 |
| `alloc_max_holdings` | int | 10 | 4 ~ 30 | 集中度限制：僅配置評分前 K 檔核心標的，防止資本碎裂 |

---

## 5. 測試驗證與品質保證 (Verification & Testing)

專屬單元測試套件建立於 `tests/unit/services/test_dynamic_volatility_rebalance.py`，並已正式納入 `scripts/pre_push_check.sh` 本地預檢守衛：

```bash
# 執行 M1 專屬驗證套件
pytest tests/unit/services/test_dynamic_volatility_rebalance.py -v
```

### 核心測試涵蓋矩陣
1. `test_classify_bull_momentum`：驗證 SPY/SMA200 >= 1.02 且 VIX < 20 判定為牛市進攻模式，5% 現金儲備。
2. `test_classify_bear_crisis_price_break`：驗證 SPY 跌破 200MA 判定為熊市危機模式，50% 現金儲備與買入阻斷。
3. `test_classify_bear_crisis_vix_spike`：驗證 VIX > 28 恐慌飆升觸發危機防禦模式。
4. `test_classify_neutral_range`：驗證震盪盤整期採用 20% 現金儲備緩衝。
5. `test_bull_regime_deploys_capital_with_5pct_buffer`：驗證牛市時 95% 資金充分部署至高確信度標的。
6. `test_bear_crisis_halts_all_buys_and_locks_cash`：驗證危機模式下即使有海量賣出流動性，`buys` 依然為空，資金全額落袋保全。
7. `test_inverse_volatility_gives_more_weight_to_lower_volatility_stock`：驗證相同確信度下，低波動標的權重達高波動標的 2.0 倍以上。
8. `test_portfolio_target_volatility_scaling`：驗證當投組年化波動率高達 28% 時，整體持倉線性縮減至 47.5%，差額歸入現金。
9. `test_single_position_hard_cap_at_20pct`：驗證極端超高評分標的在任何情況下絕不突破 20% 單一部位上限。
10. `test_get_current_regime_fallback_without_market_data`：驗證在離線或無外部行情連線下，系統安全降級至中性防護而不崩潰。
