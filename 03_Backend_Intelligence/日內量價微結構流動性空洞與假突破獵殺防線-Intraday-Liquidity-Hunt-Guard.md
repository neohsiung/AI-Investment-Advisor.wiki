# 日內量價微結構流動性空洞與假突破獵殺防線 (Intraday Liquidity Hole & Stop-Hunt Guard, E4)

### 模組規格 (Module Specifications)
- **模組代號**：`E4`
- **所屬領域**：微觀結構執行保護與掠奪性演算法防禦 (Microstructure Execution Protection & Predatory Algorithm Shielder)
- **核心實作**：`src/services/intraday_liquidity_hunt_guard_service.py`
- **關聯服務**：
  - [[執行層智能訂單路由與流動性感知分批執行-Smart-Order-Routing|E1 智能訂單路由 (SmartOrderRoutingService)]]
  - [[即時訂單執行監控與成交回報反饋-Order-Execution-Feedback|E2 訂單執行反饋 (OrderExecutionFeedbackService)]]
  - [[訂單簿深度失衡與毒性流偵測器-Order-Book-Imbalance-VPIN|E3 毒性流偵測器 (OrderBookToxicityDetectorService)]]
  - [[自適應訂單執行滑價補償與成交回報反饋環-Adaptive-Execution-Slippage-Compensator|P6 自適應滑價補償器 (AdaptiveExecutionSlippageCompensator)]]
  - [[盤中流動性衝擊與自適應緊急熔斷器-Intraday-Liquidity-Circuit-Breaker|P7 盤中流動性熔斷器 (IntradayLiquidityCircuitBreakerService)]]
- **API 路由**：`src/api/v1/endpoints/execution.py` (`/api/v1/execution/guard/*`)
- **配置架構**：`config/settings_schema.yaml` (`liquidity_hunt_guard_*`, `liquidity_hole_*`, `stop_hunt_*`, `hunt_guard_cooldown_seconds`)

---

## 1. 核心理念與設計背景 (Design Philosophy & Motivation)

在現代金融高頻撮合市場中，做市商 (Market Makers) 與掠奪性高頻演算法 (Predatory HFT Algorithms) 經常利用散戶與傳統執行演算法的行為弱點發動特定微結構攻擊：

1. **流動性空洞 (Liquidity Hole / Vacuum)**：
   - 當大額市價單或跨市場猛烈吃單瞬間穿透頂部掛單佇列，或是做市商集體退後報價時，盤口深度 ($V_{\text{bid}} + V_{\text{ask}}$) 會在數百毫秒內驟減 $70\% \sim 90\%$，買賣點差急劇拉大。
   - 若 E1 智能訂單路由 (SOR) 在此瞬間送出市價單或激進穿透限價單，將直接穿透流動性真空，承受高達 $30 \sim 100\text{ bps}$ 的非預期實施缺口滑價。
2. **假突破掃蕩獵殺 (Predatory Stop-Hunt / Liquidity Sweep)**：
   - 技術分析群體通常在日高、日低、重大均線或支撐/阻力位密集掛設條件停損單 (Stop-Loss Orders)。
   - 掠奪性演算法常在關鍵價位刻意拉抬或摜壓，引導價格微幅穿透關鍵點位（如穿透 $0.1\% \sim 0.5\%$），一次性吃乾淨聚集在該價位的停損流動性（Liquidity Pool），隨後**立即反向均值回歸吞沒**。
   - 傳統順勢或追單策略往往在假突破的最高點追買 (Bull Trap) 或最低點停損追空 (Bear Trap)，成為做市商獲利了結的流動性來源。

**E4 日內量價微結構流動性空洞與假突破獵殺防線** 專為解決上述兩大執行痛點而設計：
- **前瞻預警**：在盤口深度崩塌時即時識別流動性空洞，強制 E1 SOR 轉為被動限價掛單 (`FORCE_PASSIVE_LIMIT`) 或冷卻等待 (`DELAY_EXECUTION`)。
- **偽信號過濾**：在關鍵技術點位即時監控突破穿透度、迅速反轉回吞比與爆量比率，當確認為誘多/誘空獵殺時，果斷阻斷追單指令 (`ABORT_BREAKOUT_CHASE`)。

---

## 2. 數學模型與演算法原理 (Mathematical Formulation)

```
                 +-----------------------------------------+
                 |    Market Feed: Level-1/2 Quotes & Bars |
                 +-----------------------------------------+
                                      |
             +------------------------+------------------------+
             |                                                 |
             v                                                 v
+-----------------------------+               +---------------------------------+
|  Liquidity Hole Detection   |               |     Stop-Hunt Sweep Detection   |
|-----------------------------|               |---------------------------------|
| DDR = 1.0 - Depth/Depth_base|               | ReversionRatio = |Peak - Close|/|
| SER = Spread / Spread_base  |               | VolSpike = Volume / BaseVolume  |
| Rule: DDR >= 0.70 & SER>=2.0|               | SHS = 0.45*Rev + 0.35*Vol + ... |
+-----------------------------+               +---------------------------------+
             |                                                 |
             +------------------------+------------------------+
                                      |
                                      v
                 +-----------------------------------------+
                 |  E4 Microstructure Guard State Machine  |
                 |-----------------------------------------|
                 |  NORMAL / LIQUIDITY_HOLE /              |
                 |  HUNT_SWEEP_ALERT / DEFENSIVE_PAUSE     |
                 +-----------------------------------------+
                                      |
             +------------------------+------------------------+
             |                                                 |
             v                                                 v
+-----------------------------+               +---------------------------------+
|  E1 SOR Directives          |               |   P6 Slippage Compensation      |
|-----------------------------|               |---------------------------------|
| - PROCEED_NORMAL            |               | Adverse Slippage Buffer:        |
| - FORCE_PASSIVE_LIMIT       |               | +15 ~ +35 bps Buffer added to   |
| - ABORT_BREAKOUT_CHASE      |               | expected slippage calculations. |
| - DELAY_EXECUTION (Cooldown)|               |                                 |
+-----------------------------+               +---------------------------------+
```

### 2.1 流動性空洞深度枯竭評估 (Depth Depletion Ratio, DDR)

設當前最佳買賣價位之總掛單深度為：
$$\text{Depth}_{\text{curr}} = V_{\text{bid}} + V_{\text{ask}}$$

維護長度為 $N=50$ 的滾動報價佇列，計算基準深度 $\text{Depth}_{\text{base}}$ 與基準點差 $\text{Spread}_{\text{base}}$。深度枯竭比率 $DDR$ 與點差膨脹比率 $SER$ 分別為：

$$DDR = \max\left(0.0, \; 1.0 - \frac{\text{Depth}_{\text{curr}}}{\text{Depth}_{\text{base}}}\right) \in [0.0, 1.0]$$

$$SER = \frac{\text{Spread}_{\text{curr}}}{\text{Spread}_{\text{base}}}$$

**觸發準則**：
$$\text{IsHole} = \left( DDR \ge \tau_{\text{DDR}} \right) \;\land\; \left( SER \ge \tau_{\text{SER}} \right)$$
預設門檻：$\tau_{\text{DDR}} = 0.70$（深度消失逾 70%），$\tau_{\text{SER}} = 2.0$（點差膨脹 2.0 倍以上）。

---

### 2.2 假突破獵殺綜合評分 (Stop-Hunt Score, SHS)

針對所有關鍵點位 $P_{\text{ref}}$（支撐位 Support 或阻力位 Resistance）：

#### 1. 穿透度 (Penetration Percentage)
- 阻力位（誘多掃蕩）：$\text{Pen} = (\text{High} - P_{\text{ref}}) / P_{\text{ref}}$
- 支撐位（誘空掃蕩）：$\text{Pen} = (P_{\text{ref}} - \text{Low}) / P_{\text{ref}}$
- 典型假突破穿透區間為 $[0.05\%, 2.5\%]$。若穿透超過 $2.5\%$，通常已演變為真實趨勢突破。

#### 2. 即時均值回歸回吐比 (Reversion Ratio)
- 阻力位：$\text{RevRatio} = \frac{\text{High} - \text{Close}}{\text{High} - P_{\text{ref}}}$。若 $\text{Close} \le P_{\text{ref}}$，回吐比 $\ge 1.0$（完全吞沒回跌）。
- 支撐位：$\text{RevRatio} = \frac{\text{Close} - \text{Low}}{P_{\text{ref}} - \text{Low}}$。若 $\text{Close} \ge P_{\text{ref}}$，回吐比 $\ge 1.0$（完全吞沒回拉）。

#### 3. 爆量倍數 (Volume Spike Ratio, VSR)
$$VSR = \frac{\text{Volume}}{\text{Volume}_{\text{base}}}$$

#### 4. 綜合掃蕩評分公式 (Composite Stop-Hunt Score)
$$SHS = 0.45 \cdot \min(1.0, \text{RevRatio}) + 0.35 \cdot \min\left(1.0, \frac{VSR - 1.0}{3.0}\right) + 0.20 \cdot \min\left(1.0, \frac{\text{Pen}}{0.005}\right)$$

當 $SHS \ge \tau_{\text{hunt}}$（預設 $0.65$）時，判定為確認之假突破掃蕩獵殺 (`is_hunt_detected = True`)。

---

## 3. 防線狀態機與閉環防禦 (State Machine & Guard Actions)

| 狀態機狀態 (`GuardState`) | 觸發條件 | 執行建議動作 (`GuardAction`) | 建議延遲秒數 | 額外滑價緩衝 (`bps`) |
| :--- | :--- | :--- | :--- | :--- |
| `NORMAL` | 無空洞且無獵殺 | `PROCEED_NORMAL` | 0s | 0.0 bps |
| `LIQUIDITY_HOLE` | 僅偵測到流動性真空 | `FORCE_PASSIVE_LIMIT` | 15~30s | 20.0 bps |
| `HUNT_SWEEP_ALERT` | 僅偵測到假突破獵殺 | `ABORT_BREAKOUT_CHASE` | 30~45s | 25.0 bps |
| `DEFENSIVE_PAUSE` | 雙重異常疊加或冷卻中 | `DELAY_EXECUTION` | 60s (冷卻期) | 35.0 bps |

### 閉環聯防效果：
1. **與 E1 SOR 聯防**：
   - 遭遇 `FORCE_PASSIVE_LIMIT` 時，禁止市價單與積極限價穿透，改採掛單排隊 (Passive Pegging) 或冰山委託 (Iceberg)。
   - 遭遇 `ABORT_BREAKOUT_CHASE` 時，立即取消順勢追買/追賣指令，避免買在做市商倒貨頂部。
2. **與 P6 滑價補償器聯防**：
   - 將 `adverse_slippage_buffer_bps` (+15~35 bps) 疊加至預期滑價模型，防止摩擦低估。

---

## 4. RESTful API 規格

- **`POST /api/v1/execution/guard/evaluate`**：傳入報價快照、K線與技術點位，返回完整評估與防禦建議。
- **`GET /api/v1/execution/guard/status`**：查詢所有追蹤標的之目前微結構狀態、冷卻剩餘時間與最近觸發資訊。
- **`POST /api/v1/execution/guard/reset`**：手動重設指定標的之狀態機回到 `NORMAL`。

---

## 5. 動態參數配置 (Settings Schema)

- `liquidity_hunt_guard_enabled` (bool, default `true`): 啟用微結構流動性空洞與假突破獵殺防線。
- `liquidity_hole_depth_depletion_threshold` (float, default `0.70`, range `[0.30, 0.95]`): 深度枯竭門檻。
- `liquidity_hole_spread_expansion_threshold` (float, default `2.0`, range `[1.2, 10.0]`): 點差膨脹倍數門檻。
- `stop_hunt_score_threshold` (float, default `0.65`, range `[0.30, 0.95]`): 綜合獵殺評分門檻。
- `hunt_guard_cooldown_seconds` (int, default `60`, range `[10, 600]`): 警報冷卻秒數。
