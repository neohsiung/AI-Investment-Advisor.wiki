# 跨板塊標的即時波動率相關性動態阻尼 (Intraday Cross-Sector Correlation & Beta Damping)

## 1. 架構概述與金融工程動機 (Overview & Rationale)

在投資組合集中度自癒與多角化建倉體系中，系統透過跨板塊動能注入機制（Cross-Sector Momentum Funnel）挑選防守型優質標的（如金融 Visa `V`、能源 ConocoPhillips `COP`、材料 Ecolab `ECL`）以打破科技股過度集中（$\text{HHI} > 0.25$）。

然而在盤中實盤交易（Intraday Execution）環境下，跨板塊標的面臨兩大動態微觀風險：
1. **大盤系統性跳水傳染 (Systemic Liquidity Contagion)**：當標普 500 指數（`SPY`）在盤中發生急跌或流動性抽離時，原先看似低相關之跨板塊標的可能轉化為高貝塔（High Beta）暴跌，若於 14:00 盤中盲目向上追單改價或於 15:50 尾盤無差別轉為 MOC（Market-On-Close）市價接管，將導致接飛刀與現金儲備非必要損耗。
2. **優質防守解耦錯失 (Defensive Decoupling Opportunity)**：若標的在大盤疲軟或震盪時展現顯著獨立性（$\beta \le 0.75, \rho \le 0.40$）與相對強勢（Relative Strength $> 0$），機械式的固定折價掛單可能導致整日無法成交，錯失以折價快速分散投組 HHI 集中度的黃金窗口。

為此，Phase 58 建立**跨板塊標的即時波動率相關性動態阻尼引擎 (`IntradayCrossSectorBetaDampingService`)**。該引擎於盤中即時追蹤標的與大盤基準（`SPY`）之滾動協方差、有效 Beta 與 Pearson 相關係數，並結合 4 級體制狀態機，即時指揮主力階梯吸籌（`StaggeredDipBuyingService`）之盤中追單改價與尾盤 MOC 金額縮放，嚴格守衛現金儲備與打贏大盤 10% 淨 Alpha 財務目標。

---

## 2. 核心數學模型與狀態機 (Mathematical Formulation & State Machine)

```mermaid
flowchart TD
    A["即時報價與 30 日日線歷史"] --> B["1. 歷史 Beta 與相關性 (Cov / Var)"]
    A --> C["2. 日內即時相對強度 (RS = R_ticker - R_spy)"]
    B & C --> D["3. 有效 Beta 動態融合 (70% Hist + 30% Intraday)"]
    D --> E{"4. 4 級體制狀態機判定"}
    E -->|SPY <= -1.2% 且 Beta >= 0.85| F["MARKET_STRESS_DAMPED<br/>(剛性阻尼 0.50x, FREEZE_STALKING)"]
    E -->|Beta >= 1.25 或 (Beta > 1.0 且 Corr >= 0.75)| G["CONTAGION_AMPLIFIED<br/>(自適應阻尼 0.60x~0.85x, DAMP_STALKING)"]
    E -->|Beta <= 0.75 且 Corr <= 0.40| H["DEFENSIVE_DECOUPLED<br/>(激勵加速 1.15x, BOOST_STALKING)"]
    E -->|其餘常規中性| I["NEUTRAL_BALANCED<br/>(標準基線 1.00x, STANDARD_STALKING)"]
    F & G & H & I --> J["5. 盤中追單改價 (14:00) 調節折價係數"]
    F & G & H & I --> K["6. 尾盤 MOC 接管 (15:50) 動態縮放金額 (>= $10)"]
```

### 2.1 歷史基準 Beta 與 Pearson 相關性精算

給定標的日收益率序列 $R_y$ 與大盤基準 `SPY` 日收益率序列 $R_x$（長度 $N \ge 5$）：

$$\text{Cov}(y, x) = \frac{1}{N - 1} \sum_{i=1}^N (R_{y, i} - \bar{R}_y)(R_{x, i} - \bar{R}_x)$$

$$\text{Var}(x) = \frac{1}{N - 1} \sum_{i=1}^N (R_{x, i} - \bar{R}_x)^2$$

$$\beta_{\text{hist}} = \frac{\text{Cov}(y, x)}{\text{Var}(x)}, \quad \rho_{\text{hist}} = \frac{\text{Cov}(y, x)}{\sigma_y \sigma_x}$$

數值防禦：若資料不足 5 筆或 $\text{Var}(x) < 10^{-7}$，安全回退至標準預設值 $\beta = 1.0, \rho = 0.50$。

### 2.2 日內相對強度與有效 Beta 融合

1. **日內即時漲跌幅與相對強度 (RS)**：
   $$R_{\text{intraday}, y} = \frac{P_{\text{last}, y} - P_{\text{open}, y}}{P_{\text{open}, y}}, \quad R_{\text{intraday}, x} = \frac{P_{\text{last}, x} - P_{\text{open}, x}}{P_{\text{open}, x}}$$
   $$\text{RS}_{\text{intraday}} = R_{\text{intraday}, y} - R_{\text{intraday}, x}$$

2. **有效 Beta 動態融合 ($\beta_{\text{eff}}$)**：
   當大盤日內波動 $|R_{\text{intraday}, x}| \ge 0.20\%$ 時，引入日內隱含貝塔 $\beta_{\text{intraday}} = \text{clip}(R_{\text{intraday}, y} / R_{\text{intraday}, x}, -0.5, 2.5)$：
   $$\beta_{\text{eff}} = 0.70 \beta_{\text{hist}} + 0.30 \max(0.1, \beta_{\text{intraday}})$$
   否則直接採用 $\beta_{\text{eff}} = \beta_{\text{hist}}$，夾緊於 $[0.1, 3.0]$。

### 2.3 4 級體制狀態機與阻尼決策矩陣

| 體制狀態 (Regime) | 觸發條件 (Condition) | 阻尼乘數 (Damping Factor) | 追單策略 (Stalking Action) | 金融工程處置意圖 |
| :--- | :--- | :---: | :---: | :--- |
| **`MARKET_STRESS_DAMPED`** | $R_{\text{intraday}, \text{SPY}} \le -1.2\%$ 且 $\beta_{\text{eff}} \ge 0.85$ | **0.50x** (剛性減額) | `FREEZE_STALKING` | 大盤急跌跳水且標的敏感，全面凍結向上追單，MOC 額度對半收縮，死守現金 |
| **`CONTAGION_AMPLIFIED`** | $\beta_{\text{eff}} \ge 1.25$ 或 $(\beta_{\text{eff}} > 1.0 \land \rho \ge 0.75)$ | **0.60x ~ 0.85x** ($1.0 / \beta$) | `DAMP_STALKING` | 呈現高貝塔系統性傳染，放慢追單折價收斂速度，等比縮小 MOC 接管部位 |
| **`DEFENSIVE_DECOUPLED`** | $\beta_{\text{eff}} \le 0.75$ 且 $\rho \le 0.40$ | **1.15x** (激勵增額) | `BOOST_STALKING` | 具備真實防守解耦特性，加速向上追單微調折價，確保籌碼吸納以分散 HHI |
| **`NEUTRAL_BALANCED`** | 其餘中性區間 | **1.00x** (基準基線) | `STANDARD_STALKING` | 相關性與波動率平穩，維持常規階梯限價與標準 MOC 接管 |

---

## 3. 階梯吸籌與尾盤 MOC 接管整合 (Integration Details)

### 3.1 14:00 盤中追單改價折價係數調節 (`stalk_and_reprice_pending_orders`)

在每日 14:00 盤中追單巡檢時：
- **`FREEZE_STALKING`**：直接跳過該筆訂單之向上微調改價，限價單維持原深層折價，杜絕接飛刀。
- **`DAMP_STALKING`**：折價縮減係數設為 `0.75`（相較基準 `0.55` 保持較大安全邊際，放慢價格追近市價之步伐）。
- **`BOOST_STALKING`**：折價縮減係數由 `0.55` 激勵加速至 `0.45`，使限價貼近現價，促成快速成交。
- **異步防禦性解包**：全面套用 `await quote_call if inspect.isawaitable(quote_call) else quote_call`，杜絕協程未等待異常。

### 3.2 15:50 尾盤 MOC 接管動態縮額 (`convert_unfilled_dip_orders_to_moc`)

在每日 15:50 尾盤收盤前 10 分鐘：
- 優先挑選跨板塊注入標的（`is_cross_sector_injected=True`）進行 MOC 接管以消滅閒置現金。
- 遇 `damping_factor < 1.0`（如受傳染或大盤承壓）：
  $$\text{Amount}_{\text{MOC}} = \max(\$10.00, \text{round}(\text{Amount}_{\text{planned}} \times \text{damping\_factor}, 2))$$
- 嚴格守衛券商最低下單物理約束（$\ge \$10.00\text{ USD}$）。

---

## 4. 動態配置參數 (Configuration Keys)

註冊於 `config/settings_schema.yaml`，支援零重啟熱讀取：

| 配置鍵名 (`key`) | 類型 | 預設值 | 範圍 | 說明 |
| :--- | :---: | :---: | :---: | :--- |
| `enable_cross_sector_beta_damping` | `bool` | `true` | - | 總開關：啟用跨板塊標的即時波動率相關性動態阻尼 |
| `beta_damping_contagion_threshold` | `float` | `1.25` | `1.0 ~ 2.5` | 高貝塔系統性傳染門檻（$\ge 1.25$ 觸發 CONTAGION 阻尼） |
| `beta_damping_decoupled_threshold` | `float` | `0.75` | `0.2 ~ 1.0` | 低貝塔解耦防守門檻（$\le 0.75$ 且弱相關時觸發 BOOST 激勵） |
| `beta_damping_correlation_threshold` | `float` | `0.75` | `0.4 ~ 0.95` | 相關性傳染門檻（與 $\beta > 1.0$ 組合判定系統性傳染） |
| `beta_damping_market_stress_drawdown_pct` | `float` | `-1.2` | `-5.0 ~ -0.5` | 大盤跳水剛性阻尼觸發門檻（SPY 日內跌幅 $\le -1.2\%$） |

---

## 5. 0-LLM 雙渠道指令 (`/betadamp`)

使用者或自動化巡檢可透過 `/betadamp`（別名 `/beta`, `/damping`, `/corrdamp`, `阻尼`, `貝塔阻尼`, `大盤相關性`）即時獲取 0-Token 消耗之阻尼儀表：

```text
🛡️ 【跨板塊標的即時波動率相關性動態阻尼儀表】
━━━━━━━━━━━━━━━━━━
• 標的：V [Financials] vs SPY
• 體制狀態：🟢 低貝塔解耦 (DEFENSIVE_DECOUPLED)
• 即時行情：V +0.85% | SPY -0.15% | 相對強度 (RS): +1.00%
• 核心指標：有效 Beta 0.68 | 相關性 +0.32
• 阻尼調度決策：乘數 1.15x (追單策略: BOOST_STALKING)
• 處置說明：低貝塔與弱相關 (Beta: 0.68 <= 0.75, 相關性: 0.32)；具備真正防守多角化特性，啟動 1.15x 激勵追單以分散 HHI
──────────────────
💡 調度聯動：14:00 盤中追單自動調整折價收斂係數，15:50 尾盤 MOC 動態縮放執行金額。
💡 快捷指令：輸入 /spread 檢視利差競標，輸入 /dipbuy stalk 檢視追單改價。
```

---

## 6. 品質與回歸驗證 (Verification Baseline)

- **單元測試套件**：`tests/unit/services/test_intraday_cross_sector_beta_damping.py`（12/12 綠燈通過）。
- **既有回歸測試**：`tests/unit/services/test_staggered_dip_buying_service.py`、`test_alpha_spread_bidding_service.py`、`test_settings_schema.py` 100% 通過。
- **全量預檢守衛**：`scripts/pre_push_check.sh` 665 項測試全綠，Ruff 0 undefined names，Bandit SAST 0 漏洞，Wiki 0 內部斷鏈。
