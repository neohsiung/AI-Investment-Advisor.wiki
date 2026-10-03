# 非線性換庫機會成本與持倉 Alpha 衰減輪動 (Dynamic Opportunity Cost & Alpha Decay Swapping)

## 1. 模組背景與核心痛點

在量化投組管理中，目標為**「極大化夏普比率 ($\text{Sharpe} \ge 1.8$)」**與**「剛性控制最大回撤 ($\text{MDD} \le 12\%$)」**。在完成了 M1（動態目標波動率與現金防線）與 M2（相關性分群與總體 Beta 穿透）後，系統仍面臨以下三大交易摩擦與部位管理盲區：

1. **靜態固定門檻導致頻繁過度交易 (Churning & Friction Drag)**：
   - 傳統再平衡僅依賴固定分數差門檻（例如分數高 1.5 分即觸發換庫）。
   - 忽視了賣出舊部位與買入新標的的**雙向交易摩擦**（佣金手續費與市場滑價）。若新標的僅具微弱優勢（如預期超額收益 0.5%），換庫產生的雙向摩擦（0.3%~0.6%）將迅速侵蝕淨值，大幅拖累夏普比率。
2. **沉沒成本偏誤與死抱鈍化部位 (Disposition Bias & Stagnant Holdings)**：
   - 部位開倉後隨時間推移，原先推升股價的催化劑與動能逐步消散（Alpha 衰減）。
   - 若僅依賴硬性停損點，橫盤整理或緩跌的鈍化部位將長期霸佔寶貴的資本額度，導致外圍影子池（Shadow Ledger）中經過 7~14 天嚴格驗證的高 Alpha 新晉標的無法及時獲得配置。
3. **誤傷常規風控再平衡 (Conflating De-risking with Swapping)**：
   - 傳統架構容易混淆「純風控減倉（如標的跌破 200MA、或部位因權重膨脹需回歸目標權重）」與「以現有持倉置換新標的之戰術換庫」。
   - 若對純風控減倉錯誤施加換庫機會成本限制，將導致系統延誤避險，放大最大回撤。

**M3 模組** 實裝了**非線性換庫機會成本評估服務 (`OpportunityCostService`)** 與 **持倉 Alpha 衰減輪動服務 (`AlphaDecayService`)**，結合雙向摩擦阻尼倍數、動態利差門檻、贏家複利保護與動能鈍化指數衰減，達成資本自然高效輪動。

---

## 2. 演算法與數學架構

### A. 雙向交易摩擦精算 (Roundtrip Friction)
換庫涉及「賣出當前標的 $A$」與「買入候選標的 $B$」，雙向交易總摩擦率 $F_{\text{roundtrip}}$ 定義為：
$$F_{\text{roundtrip}} = 2 \times (\text{SlippageRate} + \text{CommissionRate})$$
預設基準滑價 $\text{SlippageRate} = 0.05\%$，佣金手續費 $\text{CommissionRate} = 0.10\%$，則：
$$F_{\text{roundtrip}} = 2 \times (0.0005 + 0.0010) = 0.0030 \quad (0.30\%)$$

### B. 非線性機會成本利差門檻 (Dynamic Opportunity Cost Hurdle)
為了確保新候選標的的超額報酬足以完全覆蓋雙向交易摩擦與不確定性溢價，建立非線性門檻：
$$\text{Hurdle} = M_{\text{friction}} \times F_{\text{roundtrip}} + H_{\text{rate}}$$
- $M_{\text{friction}}$ 為摩擦阻尼倍數 (`rotation_friction_multiplier`，預設 $2.5$)。
- $H_{\text{rate}}$ 為最低淨利差安全邊際 (`rotation_hurdle_rate`，預設 $0.010$ 即 $1.0\%$)。
- 預設總門檻 $\text{Hurdle} = 2.5 \times 0.30\% + 1.0\% = 1.75\%$。

換庫核准之充要條件為預期利差大於動態門檻：
$$\Delta \text{ExpectedProfit} = \text{Return}_{\text{buy}} - \text{Return}_{\text{sell}} > \text{Hurdle}$$
若以 0~10 分制評分體系換算：
$$S_{\text{candidate}} - S_{\text{holding}} > \max\left(\Delta_{\text{min}}, \; \text{Hurdle} \times 10\right)$$
未達門檻之邊際交易自動標註為 `HOLD_INSUFFICIENT_EDGE`，予以直接攔截，根除微幅利差帶來的無謂換手。

### C. 持倉天數與 Alpha 鈍化衰減 (Alpha Decay & Momentum Check)
系統追蹤部位自開倉（`open_date`）以來的持倉交易日數 $T$。

```mermaid
flowchart TD
    Start(["持倉部位監控<br/>Holding Days: T"]) --> CheckDays{"持有天數 T > 20 天?<br/>(寬限期檢驗)"}
    CheckDays -- "否 (T <= 20)" --> Grace["寬限期保護<br/>Decay Factor = 1.0"]
    CheckDays -- "是 (T > 20)" --> CheckMomentum{"動能與趨勢健全度<br/>(P > 20MA 且 RSI >= 45 且 Alpha >= 0)"}
    CheckMomentum -- "是 (趨勢健全)" --> WinnerCompounding["贏家複利保護<br/>Decay Factor = 1.0<br/>(讓利潤持續奔跑)"]
    CheckMomentum -- "否 (動能鈍化)" --> CalcDecay["指數阻尼衰減<br/>Decay = exp(-lambda * (T - 20))<br/>Floor = 0.40"]
    CalcDecay --> ApplyWeight["調整有效信心分數<br/>Score_adj = Score * Decay<br/>縮減目標配置釋放資本"]
```

1. **初始寬限期保護 ($T \le 20$ 日)**：
   - 給予新建立部位充分的催化發酵時間，在此期間不施加任何衰減：
     $$\text{DecayFactor} = 1.0$$
2. **贏家複利保護機制 (Winner Protection)**：
   - 當持有超過 20 交易日，若價格仍位於 20 日均線上方 ($P > \text{SMA}_{20}$)、相對強弱指標健康 ($\text{RSI}_{14} \ge 45$) 且超額 Alpha 為正值，系統判定為強勢贏家部位。
   - **完全不施加衰減** ($\text{DecayFactor} = 1.0$)，落實「截斷虧損，讓利潤奔跑」的複利原則。
3. **動能鈍化指數衰減 (Momentum Exhaustion Exponential Decay)**：
   - 若標的跌破 20 日均線、RSI 疲弱或 Alpha 轉負，判定為動能鈍化部位。
   - 依超額持有天數 $\Delta T = T - 20$ 施加連續指數衰減，並設有剛性下限：
     $$\text{DecayFactor} = \max\left(D_{\text{floor}}, \; \exp\left(-\lambda \times \Delta T\right)\right)$$
   - 其中衰減率 $\lambda = 0.035$ (`holding_decay_rate`)，衰減下限 $D_{\text{floor}} = 0.40$ (`holding_decay_floor`)。
   - 經衰減後之有效評分 $\text{Score}_{\text{adj}} = \text{Score} \times \text{DecayFactor}$ 輸入資產配置優化器，使鈍化部位權重平滑縮減，釋放出的現金直接導向影子池中畢業的新強勢標的。

---

## 3. 系統整合與呼叫流程

```mermaid
sequenceDiagram
    autonumber
    participant Rebal as ConfidenceRebalanceService
    participant Agg as PortfolioAggregatorService
    participant Decay as AlphaDecayService
    participant Univ as TickerUniverseService
    participant Opp as OpportunityCostService

    Rebal->>Agg: 聚合當前持倉 (保留 open_date, position_id, pnl)
    Agg-->>Rebal: 持倉部位映射表 (positions_map)
    Rebal->>Univ: optimize_allocations(current_holdings=positions_map)
    Univ->>Decay: evaluate_holding_decay(holding, market_data)
    Decay-->>Univ: 鈍化指數衰減係數 (decay_factors)
    Univ-->>Rebal: 衰減調節後之目標配置 (target_allocations)
    
    Rebal->>Opp: evaluate_swap(selling_ticker, buying_ticker)
    Note over Opp: 檢驗利差 > 2.5 * 摩擦 + 1.0%
    Opp-->>Rebal: SwapDecision (is_approved, hurdle, net_edge)
    Rebal->>Opp: filter_rebalance_trades(trades)
    Opp-->>Rebal: 攔截邊際微幅利差交易 (HOLD_INSUFFICIENT_EDGE)
```

### 雙系統相容架構 (Dual System Compatibility)
`OpportunityCostService` 原生具備雙重呼叫介面：
1. **Sentinel 即時部位監控**：支援 `evaluate_swap(holding_ticker, candidate_ticker, min_delta_override)`，兼容 0~10 分評分系統與歷史回測契約。
2. **Confidence 再平衡引擎**：支援 `evaluate_swap(selling_ticker, buying_ticker, sell_expected_return, buy_expected_return)`，提供百分比利差精算與批次再平衡過濾。

---

## 4. 設定參數清單 (`config/settings_schema.yaml`)

| 鍵值 (Key) | 型態 | 預設值 | 允許範圍 | 說明 |
| :--- | :--- | :--- | :--- | :--- |
| `rotation_friction_multiplier` | float | `2.5` | 1.0 ~ 5.0 | 雙向交易摩擦阻尼倍數，換庫預期利差需達到摩擦之倍數。 |
| `rotation_hurdle_rate` | float | `0.010` | 0.000 ~ 0.050 | 換庫之最低淨利差安全門檻 (1.0%)。 |
| `holding_decay_start_days` | int | `20` | 5 ~ 90 | 持倉寬限期天數，超過此天數若動能衰退才啟動 Alpha 衰減。 |
| `holding_decay_rate` | float | `0.035` | 0.005 ~ 0.200 | 持倉動能鈍化指數衰減率 ($\lambda$)。 |
| `holding_decay_floor` | float | `0.40` | 0.10 ~ 0.90 | 持倉信心衰減下限，防止評分被完全歸零。 |

---

## 5. 驗證與測試覆蓋

專屬測試套件位於 [`tests/unit/services/test_opportunity_cost_and_alpha_decay.py`](file:///Users/neohsiung/Work/Projects/investment-advisor/tests/unit/services/test_opportunity_cost_and_alpha_decay.py)，涵蓋 15 項核心測試案例：
1. **雙向摩擦計算**：驗證滑價與手續費在不同費率下的精確累計。
2. **門檻核准與否決**：驗證微幅利差（如 0.8%）遭到剛性拒絕，顯著超額利差（如 3.5%）獲准換庫。
3. **交易過濾器轉換**：驗證邊際利差交易被安全轉換為 `HOLD_INSUFFICIENT_EDGE`。
4. **持倉天數精算**：驗證日曆日與交易日換算、無開倉日期的寬限防禦。
5. **寬限期免衰減**：驗證開倉 10 日內即使價格回調仍維持 100% 信心。
6. **強勢股贏家保護**：驗證開倉 45 日之強勢股因守在 20MA 上方且 RSI 健康，享有 1.0 因子不衰減。
7. **動能鈍化指數衰減**：驗證開倉 50 日且跌破 20MA 的標的，信心平滑降至 0.40~0.50。
8. **衰減底線剛性約束**：驗證極端超期持倉（180 日）受限於 `holding_decay_floor = 0.40`，不被完全抹除。
9. **Sentinel 舊契約 100% 向後相容**：驗證 `min_score_delta`、`score_delta` 與 `SwapDecision` 屬性映射無縫銜接。
