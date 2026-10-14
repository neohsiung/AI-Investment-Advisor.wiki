# 遲滯回差帶過濾、做市商摩擦感知與核心/衛星倉位分級隔離 (Trend Hysteresis & Friction-Aware Tranche Sizing)

## 📌 概述與問題背景 (Overview & Problem Statement)

在量化交易與自動化調倉執行中，若策略僅依據單一基準均線（如 20MA）或固定閾值進行買賣判定，當標的現價在決策臨界點窄幅震盪時，極易引發**邊界反覆翻轉磨損（Flip-Flop Churning）**。
具體表現為：
1. **反覆無效換手**：第 1 天價格微漲觸發買入，第 2 天微幅拉回 0.5% 觸發賣出，第 3 天再度微漲追買。
2. **做市商摩擦成本侵蝕 Alpha**：每一次買賣皆承受做市商買賣價差（Bid-Ask Spread）、瞬時流動性衝擊滑價（Slippage）以及券商手續費（Commission/Financing Fees）。在震盪市中，即使標的大趨勢向上，頻繁洗盤依然會導致真實淨利（Net Alpha）嚴重虧損。
3. **牛市被洗下車**：在大週期宏觀多頭格局中（SMA50 > SMA200 且現價 > SMA50），常規調倉策略往往過早賣出核心資產，錯失長週期複利增長。

為此，Phase 63 實裝兩大 0-LLM 數理引擎與 Sentinel 現代化郵件防護升級：
- **Phase 63A: 遲滯回差帶過濾器與大趨勢單向持股鎖定引擎 (`TrendHysteresisLockoutService`)**
- **Phase 63B: 做市商摩擦成本感知與核心/衛星倉位分級隔離引擎 (`FrictionAwareTrancheSizingService`)**
- **Sentinel 現代卡片流響應式 HTML 郵件與 5 分鐘滑動時間窗防抖聚合 (Debounce & Aggregation)**

---

## 📐 核心數理機制 (Core Mathematical Formulations)

### 1. 施密特觸發器雙門檻遲滯帶 (Schmitt Trigger Hysteresis Band)

借鑑電子工程學之施密特觸發器原理，引入非對稱雙觸發門檻與狀態記憶迴路：

$$\text{State}(t) = \begin{cases}
\text{BULL\_ACTIVE} & \text{if } Conf \ge 8.0 \land \frac{P - \text{MA}_{20}}{\text{MA}_{20}} \ge +1.5\% \\
\text{BEAR\_ACTIVE} & \text{if } Conf \le 5.0 \land \frac{P - \text{MA}_{20}}{\text{MA}_{20}} \le -1.5\% \\
\text{State}(t-1) & \text{if } -1.5\% < \frac{P - \text{MA}_{20}}{\text{MA}_{20}} < +1.5\% \text{ (Deadband Buffer)}
\end{cases}$$

- **狀態記憶機制（Hysteresis Memory）**：
  - 若前一狀態為 `BULL_ACTIVE`，現價拉回至緩衝帶（$\pm 1.5\%$）時，**維持多頭狀態**，全面阻斷常規賣出（防洗下車），允許低吸加碼或繼續持有。
  - 若前一狀態為 `BEAR_ACTIVE`，現價反彈至緩衝帶時，**維持空頭狀態**，全面阻斷追買（防買在半山腰），允許停損或平倉。
  - 若系統初始或無確定先驗狀態（`NEUTRAL`），在緩衝帶內強制判定為 `HOLD_BUFFER`，過濾無效訊號。

### 2. 宏觀牛市單向持股鎖定 (Macro Bull Long-Only Lock)

判定標的宏觀主趨勢是否進入長多通道：

$$\text{IsMacroBull} = (\text{SMA}_{50} > \text{SMA}_{200}) \land (P_{\text{spot}} > \text{SMA}_{50})$$

- 當 $\text{IsMacroBull} = \text{True}$ 時，觸發 **Long-Only Lock**：
  - 阻斷所有常規輪轉（Rotation）、再平衡（Rebalance）與常規獲利平倉賣單。
  - 徹底杜絕在大牛市中將獲利標的過早獲利了結。
- **Fail-Open 資本安全豁免**：
  - 硬性停損（`stop_loss`）、移動停利（`trailing_stop`）、緊急避險（`emergency_exit`）與微觀熔斷器（`circuit_breaker`）維持 100% 放行，使用者永遠不會被困在持倉中。

### 3. 做市商摩擦成本與 Net Alpha 換手門檻 (Market Maker Friction & Hurdle)

精算每一次訂單產生的顯性與隱性摩擦成本：

$$\text{Friction}_{\text{roundtrip}} = \text{Spread}_{\text{bid\_ask}} + \text{Slippage}_{\text{impact}} + \text{Fee}_{\text{commission}}$$

$$\alpha_{\text{net}} = \alpha_{\text{gross}} - \text{Friction}_{\text{roundtrip}}$$

- 換手門檻條件：
  $$\text{ClearHurdle} = (\alpha_{\text{net}} \ge \alpha_{\text{hurdle\_min}}) \quad (\text{預設 } 0.8\% = 80 \text{ bps})$$
- 若預期超額報酬扣除摩擦後小於 80 bps，系統直接判定換手無實質獲利意義，予以攔截。

### 4. 70/30 核心與衛星倉位分級隔離 (Core / Satellite Tranche Sizing)

將目標持倉資產切割為兩大獨立風控子帳：
1. **70% 核心底倉 (Core Tranche)**：
   - 專注捕捉宏觀 Beta 與長週期複利增長。
   - 除非遭遇結構性空頭破位或硬停損，嚴禁任何常規微調調倉。
2. **30% 衛星波段 (Satellite Tranche)**：
   - 負責戰術波段增減與動態對沖。
   - 需通過 Net Alpha 摩擦成本門檻方可執行。

---

## 🛡️ Sentinel 現代化卡片 HTML 郵件與防抖聚合

### 1. 響應式卡片流排版 (Modern Card-Based HTML Layout)
- 導入現代 CSS3 Grid/Flexbox 結構，適配 Desktop 與 Mobile 雙端。
- 支援 Dark Mode 自動適配。
- 區分專屬卡片層次：
  - **【系統已自主完成之防守處置】**（綠色/藍色防禦徽章，記載自動執行的在途鎖、風控阻斷與狀態轉換）。
  - **【用戶手動介入指南】**（琥珀色/紅色警示徽章，明確告知需人工決策的選項與操作步驟）。

### 2. 滑動時間窗防抖聚合 (Debounce & Aggregation)
- 採用 Redis 5 分鐘滑動時間窗去重機制。
- 同一標的在 5 分鐘內若觸發相同類型的 Sentinel 警戒，自動進行彙整抑制，杜絕頻繁連續刷屏。

---

## 🔌 風控真理閘門集成 (UnifiedRiskGatewayService Integration)

在事前風控單一真理閘門中註冊 Step 10 與 Step 11：

```mermaid
flowchart TD
    REQ["訂單請求 (Order Request)"] --> S1["Step 1: Trading Protections (回撤/連損)"]
    S1 --> S2["Step 2: Calendar Blackout (財報黑名單)"]
    S2 --> S3["Step 3: VPIN Toxicity (微觀毒性流)"]
    S3 --> S8["Step 8: Option GEX (做市商負伽馬加速)"]
    S8 --> S9["Step 9: Kalman Pairs (協整破裂停損)"]
    S9 --> S10["Step 10: Trend Hysteresis & Macro Lock"]
    S10 --> S11["Step 11: Friction Hurdle & Tranche Sizing"]
    S11 --> PASS["✅ 風控放行 (Order Approved)"]
    
    S10 --"牛市鎖定 / 死區雜訊"--> BLOCK["❌ 攔截 (BLOCKED)"]
    S11 --"Net Alpha < 0.8%"--> BLOCK
```

- **Fail-Closed on BUY**：買單遇任何風控異常或死區一律嚴格攔截。
- **Fail-Open on SELL**：賣單遇到緊急停損或非風控阻斷時，一律放行以保護資本流動性。

---

## ⚡ 0-LLM 指令直通 (Conversation Router Commands)

| 指令 | 說明 | 消耗 Token | 延遲 |
| :--- | :--- | :--- | :--- |
| `/trend [ticker]` | 查詢標的之施密特狀態機體制、偏離度、MA20/50/200 矩陣與大趨勢鎖定狀態 | 0 Token | < 2ms |
| `/tranche [ticker]` | 查詢標的之做市商摩擦成本（Spread/Slippage/Fee）、Net Alpha 門檻與 70/30 倉位分級 | 0 Token | < 2ms |

---

## ⚙️ 設定參數清單 (Configuration Schema)

| 設定項 Key | 預設值 | 說明 |
| :--- | :--- | :--- |
| `enable_trend_hysteresis_lockout` | `true` | 是否啟用施密特遲滯回差帶過濾器 |
| `trend_hysteresis_confidence_buy` | `8.0` | 觸發多頭突破之信心門檻 |
| `trend_hysteresis_confidence_sell` | `5.0` | 觸發空頭破位之信心門檻 |
| `trend_hysteresis_price_band_pct` | `0.015` | MA20 遲滯緩衝帶寬度 ($\pm 1.5\%$) |
| `enable_macro_trend_long_only_lock` | `true` | 宏觀牛市單向持股鎖定開關 |
| `enable_friction_aware_tranche_sizing` | `true` | 做市商摩擦感知與分級倉位開關 |
| `friction_min_net_alpha_hurdle_pct` | `0.008` | 最小淨 Alpha 換手門檻 (0.8%) |
| `tranche_core_ratio` | `0.70` | 核心長期底倉比例 (70%) |
| `tranche_satellite_ratio` | `0.30` | 衛星波段倉位比例 (30%) |
| `enable_sentinel_email_debounce` | `true` | Sentinel 郵件 5 分鐘滑動防抖開關 |
