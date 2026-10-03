# 即時訂單執行監控與成交回報反饋 (Order Execution Feedback & Real-Time Slippage Analytics)

> **版本支援**：v9.5+  
> **核心模組**：`OrderExecutionFeedbackService` (`src/services/order_execution_feedback_service.py`)  
> **關聯模組**：[執行層智能訂單路由與流動性感知分批執行 (Smart Order Routing & Slicing)](執行層智能訂單路由與流動性感知分批執行-Smart-Order-Routing)  
> **關聯配置**：`execution_feedback_enabled`, `execution_slippage_alert_threshold_bps`, `almgren_chriss_eta_default`, `execution_dynamic_eta_calibration`

---

## 1. 架構背景與執行閉環挑戰 (Execution Loop Dilemma & Implementation Shortfall)

在現代量化交易架構中，決策層（M1~M6、O1、D1）產生目標權重，執行路由層（E1）負責透過 TWAP/VWAP 演算法拆解大額委託。然而，若缺乏「後執行（Post-Trade）即時回饋與滑價學習機制」，交易系統將處於「開環（Open-Loop）」盲目狀態：
1. **執行成本缺乏精確歸因**：
   - 傳統成交記錄僅記錄成交價格，無法解答滑點究竟來自下單延遲（Delay）、市場衝擊（Impact）、行情自然波動（Timing Drift）、券商佣金（Fees），還是未成交部分（Rollover）在行情走高時的機會成本（Opportunity Cost）。
2. **市場衝擊參數靜態失效**：
   - 拆單模型若假設固定的市場衝擊係數，一旦個股流動性驟降或做市商薄盤，靜態時間窗口將嚴重不足，引發大幅滑點；反之，若過度保守拆單，又將承擔過長的時滯風險。
3. **缺乏跨券商與執行場所 (Venue) 橫向品質評比**：
   - 無法即時比較 Interactive Brokers (IBKR)、eToro、紙盤 (Paper Trading) 或加密貨幣交易所的真實撮合品質、拒單率與滑價分佈。

**模組 E2 (Order Execution Feedback & Real-Time Slippage Analytics)** 構建了完整的微觀結構執行閉環：透過實時監控成交回報 (Fill Reports)、落實 Perold (1988) 實施缺口分解、在線校準 Almgren-Chriss (2000) 平方根衝擊係數 $\eta$，並主動反饋調節 E1 的分批時間窗與限價保護。

---

## 2. 核心架構與數學建模 (Architecture & Mathematical Formulations)

```mermaid
flowchart TD
    A["券商/場所成交回報 (Fill Event: Fill Price, Qty, Fees, Timestamp)"] --> B["即時真實滑價計算 (Realized Slippage bps)"]
    
    B --> C{"逆向選擇與異常檢驗 (Adverse Selection Alert)"}
    C -->|Slippage > 25 bps 或 > 3σ| D["🚨 標記毒性訂單流 / 做市商埋伏異常\n觸發即時風控預警"]
    C -->|正常滑價| E["寫入滾動執行樣本庫 (Rolling Buffer)"]
    
    E --> F["Perold (1988) 實施缺口 (IS) 四分法分解"]
    F --> F1["延遲成本 (Delay Cost)"]
    F --> F2["市場衝擊 (Market Impact)"]
    F --> F3["時滯波動 (Timing Drift)"]
    F --> F4["顯性手續費 (Explicit Fees)"]
    F --> F5["未成交機會成本 (Opportunity Cost)"]
    
    E --> G["Almgren-Chriss (2000) 衝擊參數在線校準 (η Calibration)"]
    G --> H["平方根法則反推: Observed η = Slippage / sqrt(Qty/ADV20)"]
    H --> I["EWMA 平滑更新: η_t = (1-λ)η_{t-1} + λ Observed η"]
    
    I -->|閉環反饋| J["反饋至 E1 SOR: 自適應微調未來拆單時間窗口與限價保護"]
    E --> K["執行場所品質評估 (Venue Quality Score [0, 100])"]
```

### A. 即時真實滑價與市場衝擊計量 (Realized Slippage & Market Impact)

對於任一成交子筆 (Fill)：
$$\text{Realized Slippage (bps)} = \begin{cases} \dfrac{P_{\text{fill}} - P_{\text{arrival}}}{P_{\text{arrival}}} \times 10{,}000 & (\text{BUY}) \\[8pt] \dfrac{P_{\text{arrival}} - P_{\text{fill}}}{P_{\text{arrival}}} \times 10{,}000 & (\text{SELL}) \end{cases}$$

若包含撮合瞬間的對應盤口市價 $P_{\text{market\_at\_fill}}$，則同期市場衝擊為：
$$\text{Market Impact (bps)} = \begin{cases} \dfrac{P_{\text{market\_at\_fill}} - P_{\text{arrival}}}{P_{\text{arrival}}} \times 10{,}000 & (\text{BUY}) \\[8pt] \dfrac{P_{\text{arrival}} - P_{\text{market\_at\_fill}}}{P_{\text{arrival}}} \times 10{,}000 & (\text{SELL}) \end{cases}$$

### B. Perold (1988) 實施缺口 (Implementation Shortfall) 結構化歸因

針對整個母單或演算法執行計畫（Slicing Plan），總實施缺口分解為 5 項獨立因子：
$$\text{IS}_{\text{total}} = \text{Delay Cost} + \text{Market Impact} + \text{Timing Drift} + \text{Explicit Fees} + \text{Unfilled Opportunity Cost}$$

1. **延遲成本 (Delay Cost)**：投資決策抵達 ($P_0$) 至首筆委託下達 ($P_{\text{first}}$) 之間的價格漂移：
   $$\text{Delay Cost (bps)} = \frac{P_{\text{first}} - P_0}{P_0} \times 10{,}000$$
2. **市場衝擊成本 (Market Impact)**：首筆報價至加權平均成交價 ($P_{\text{vwap}}$) 的推升成本：
   $$\text{Impact Cost (bps)} = \frac{P_{\text{vwap}} - P_{\text{first}}}{P_0} \times 10{,}000$$
3. **顯性佣金費用 (Explicit Fees)**：手續費與券商規費佔成交總額比例：
   $$\text{Fee Cost (bps)} = \frac{\sum \text{Fees}}{\sum (q_i \cdot p_i)} \times 10{,}000$$
4. **未成交機會成本 (Unfilled Opportunity Cost)**：因 ADV 限制或流動性不足未成交股數 ($Q_{\text{unfilled}}$) 相對最終收盤市價 ($P_{\text{final}}$) 的踏空損失：
   $$\text{Opportunity Cost (bps)} = \frac{P_{\text{final}} - P_0}{P_0} \times \left(\frac{Q_{\text{unfilled}}}{Q_{\text{ordered}}}\right) \times 10{,}000$$
5. **時滯波動漂移 (Timing Drift)**：分批拆單跨度中自然隨機遊走殘差：
   $$\text{Timing Drift (bps)} = \text{CumSlippage} - (\text{Delay} + \text{Impact})$$

### C. Almgren-Chriss (2000) 衝擊參數動態校準 ($\eta$ Calibration)

依據經典微觀結構平方根法則 (Square-Root Law)，訂單佔日均量比例之暫時市場衝擊滿足：
$$\mathbb{E}[\text{Slippage (bps)}] \approx \eta \cdot \sqrt{\frac{V_{\text{order}}}{\text{ADV}_{20}}} \times 10{,}000$$

每次真實成交發生時，透過實際滑點倒推單次觀測到的市場衝擊強度：
$$\text{Observed } \eta = \frac{\max(0, \text{Realized Slippage} / 10{,}000)}{\sqrt{\max(10^{-5}, V_{\text{fill}} / \text{ADV}_{20})}}$$

利用指數加權移動平均 (EWMA，$\lambda = 0.15$) 平滑更新標的專屬衝擊參數 $\hat{\eta}_t$：
$$\hat{\eta}_t = (1 - \lambda) \cdot \hat{\eta}_{t-1} + \lambda \cdot \text{Observed } \eta, \quad \hat{\eta} \in [0.01, 2.50]$$

### D. 逆向選擇異常預警 (Adverse Selection Alert)

當成交滑價顯著惡化時，判定是否存在做市商搶先交易 (Front-Running) 或毒性訂單流 (Toxic Flow)：
$$\text{Trigger Anomaly} \iff \text{Slippage} > \max\left(\text{Threshold}_{\text{alert}}, \mu_{\text{symbol}} + 3\sigma_{\text{symbol}}\right)$$
- 觸發時將在 `ExecutionFill` 中標記 `is_anomaly = True` 並寫入系統警報日誌。

### E. 執行場所品質評分模型 (Venue Execution Score $[0, 100]$)

$$S_{\text{venue}} = 100 - \Big(1.2 \cdot \overline{\text{Slip}} + 0.8 \cdot \sigma_{\text{slip}} + 0.5 \cdot \overline{\text{Fee}}\Big) \times \Big(2.0 - \text{FillRate}\Big)$$
- 成交率 (Fill Rate) 未達 100% 將放大懲罰權重；低滑點與低手續費場所獲得高評分（如 IBKR 評分常態維持在 85~95）。

---

## 3. 與 E1 智能訂單路由 (SOR) 閉環協同機制 (Closed-Loop Integration)

1. **參數反向注入**：
   - E1 `SmartOrderRoutingService` 建立時可選注入 `OrderExecutionFeedbackService`。
   - 在產生拆單計畫時，呼叫 `estimate_expected_slippage(symbol, qty, adv_20)`。
2. **自適應時間窗口延展**：
   - 當薄盤或標的 $\hat{\eta}$ 偏高導致預期滑點超過 15 bps 時，E1 自動將拆單時間窗口從預設 30 分鐘向外擴展（最長可達 240 分鐘），降低每分鐘交易速率 $v$，有效平抑市場衝擊。
3. **逐筆成交自動同步**：
   - 當 E1 呼叫 `record_fill` 時，自動同步回傳成交細節至 E2，持續滾動校準衝擊參數 $\eta$。

---

## 4. 系統配置與預設值字典 (Settings Dictionary)

| 配置鍵名 (`key`) | 類型 | 預設值 | 允許範圍 | 核心功能說明 |
| :--- | :---: | :---: | :---: | :--- |
| `execution_feedback_enabled` | bool | `true` | - | 啟用即時訂單執行監控、成交回報反饋與實施缺口分析。 |
| `execution_slippage_alert_threshold_bps` | float | `25.0` | 5.0 ~ 100.0 | 單筆成交相對於抵達價格之逆向選擇滑價警報門檻 (bps)。 |
| `almgren_chriss_eta_default` | float | `0.15` | 0.01 ~ 1.00 | Almgren-Chriss 平方根市場衝擊模型之初始基準衝擊係數 $\eta$。 |
| `execution_dynamic_eta_calibration` | bool | `true` | - | 啟用依據真實成交樣本在線動態 EWMA 校準各資產之 $\eta$ 參數。 |

---

## 5. 測試驗證與覆蓋矩陣 (Testing Coverage)

專屬測試套件位於 `tests/unit/services/test_order_execution_feedback.py`，全數通過：
- ✅ **單筆買賣滑點計算**：驗證 BUY/SELL 正負方向之精確基點 (bps) 換算與手續費計算。
- ✅ **盤口市場衝擊提取**：驗證下單抵達至成交時刻盤口價格變動之衝擊隔離。
- ✅ **逆向選擇預警**：覆蓋靜態門檻超標與樣本統計 3-sigma 異常偵測。
- ✅ **Perold 實施缺口分解**：驗證 Delay、Impact、Fee、Opportunity Cost 與 Total Shortfall 數值精確平衡。
- ✅ **完全未成交情境**：驗證 0 成交率時機會成本與總缺口之數值穩定性。
- ✅ **Almgren-Chriss 係數動態校準**：驗證平方根法則倒推與 EWMA 衰減平滑更新。
- ✅ **場所品質評比**：多場所（IBKR vs. eToro vs. Paper）綜合指標與品質評分排行。
- ✅ **E1 SOR 雙向閉環**：驗證高衝擊標的自適應窗口拉長與子單成交自動反饋閉環。
- ✅ **動態設定覆寫**：驗證各項參數在 `SettingsRepository` 覆寫時之生效邏輯。
