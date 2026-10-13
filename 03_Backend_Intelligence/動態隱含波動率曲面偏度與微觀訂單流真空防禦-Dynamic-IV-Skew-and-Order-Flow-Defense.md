# 動態隱含波動率曲面偏度與微觀訂單流真空防禦 (Dynamic IV Skew & Order Flow Defense)

## 1. 架構概述與金融工程動機 (Overview & Rationale)

在量化交易體系中，系統已具備**暗池大宗換手底價校準**與**利差回流夏普最優二次規劃**（Phase 60）。然而，在邁向更高勝率與淨超額（年化超越大盤 $+10\%$，即約 $+\$168\text{ USD}$ 淨利潤）的過程中，系統在極端尾部定價與高頻微觀撮合層面仍需防禦兩大潛在威脅：

1. **選擇權隱含波動率曲面極端尾部定價恐慌 (Dynamic IV Surface Skew & Tail Risk Hedging)**：
   機構法人在遭遇潛在黑天鵝或重大地緣/宏觀衝擊前，通常會提前在選擇權市場大量掃貨價外 Put（虛值看跌期權）進行崩盤避險，導致 **25-Delta Put vs Call 偏度（IV Skew）** 急劇放大。同時，突發恐慌衝擊會推升近月隱含波動率遠高於遠月，造成 **期限結構倒掛（Term Structure Backwardation Inversion）**。若現貨量化模型在機構已提前定價極端尾部崩盤時仍以常規步長進行吸籌買入，極易遭遇現貨暴跌「接飛刀」。為此，建立 **動態隱含波動率曲面偏度與極端尾部避險引擎**（`DynamicIVSurfaceSkewHedgingService`），動態度量 Skew Ratio、期限結構斜率與綜合尾部風險指數，於恐慌倒掛時強制收緊風險預算至 40%，並將階梯限價單防禦性下移 20~80 bps。
2. **高頻微觀訂單流失衡與做市商流動性真空 (Microstructure Order Flow Imbalance & Liquidity Vacuum Defense)**：
   在美股連續競價微觀結構中，高頻做市商（Market Makers）是提供盤口深度的核心來源。然而，當突發賣壓湧現或資訊不對稱急劇升高時，做市商常透過微秒級撤單（Quote Cancellation）抽離流動性，導致買賣價差（Bid-Ask Spread）瞬間跳增 $2.5\times \sim 5.0\times$，盤口厚度驟降，形成「**流動性真空（Liquidity Vacuum）**」。若在此時執行市價單或寬幅掛單，將遭遇嚴重的非理性衝擊成本與滑點侵蝕。為此，建立 **微觀訂單流失衡率與做市商流動性真空防禦引擎**（`MicrostructureOrderFlowImbalanceService`），落實 Cont et al. (2014) 的 Order Flow Imbalance (OFI) 演算法，並在偵測到做市商撤單價差衝擊時，啟動為期 120 秒的流動性真空防禦冷凍（Freeze），直接在中央風控閘門（`UnifiedRiskGatewayService`）阻斷新買單，守衛資本不被空洞盤口吞噬。

---

## 2. 核心數學模型與狀態機 (Formulation & State Machines)

```mermaid
flowchart TD
    subgraph PartA["Part A: 隱含波動率曲面偏度 (DynamicIVSurfaceSkewHedgingService)"]
        A1["選擇權鏈隱含波動率 (25Δ Put/Call, 30d/90d)"] --> A2["精算 Skew Ratio = σ_put / σ_call<br/>期限結構 Slope_TS = σ_90d - σ_30d"]
        A2 --> A3["計算綜合尾部風險指數 I_tail ∈ [0.0, 1.0]"]
        A3 --> A4{"4 級波動率曲面體制"}
        A4 -->|I_tail < 0.35 且 Contango| A5["NORMAL_SMILE<br/>(預算 100%, 0 bps 平移)"]
        A4 -->|0.35 <= I_tail < 0.65| A6["ELEVATED_SKEW_WARNING<br/>(預算 75%, 限價下移 25 bps)"]
        A4 -->|I_tail >= 0.65 或 倒掛| A7["EXTREME_TAIL_INVERSION<br/>(預算 40% 或阻斷, 限價下移 60~80 bps)"]
        A4 -->|Skew < 0.88| A8["CALL_EUPHORIA_OVERHEATED<br/>(防追高, 警惕軋空反轉)"]
        A6 & A7 --> A9["StaggeredDipBuyingService 階梯掛單防禦平移"]
    end

    subgraph PartB["Part B: 微觀訂單流與做市真空 (MicrostructureOrderFlowImbalanceService)"]
        B1["盤口委託報價更新 (P_t^b, q_t^b, P_t^a, q_t^a)"] --> B2["Cont et al. (2014) OFI 差分累計: OFI_t = ΔB_t - ΔA_t"]
        B2 --> B3["計算即時價差擴張比率: SpreadRatio = Spread_curr / Spread_med"]
        B3 --> B4{"4 級微觀流動性體制"}
        B4 -->|SpreadRatio >= 2.5x| B5["LIQUIDITY_VACUUM_FREEZE<br/>(觸發做市商撤單冷凍 120 秒)"]
        B4 -->|OFI_Ratio < -0.45| B6["SELL_PRESSURE_DRAIN<br/>(主動賣壓傾瀉, 掛單下置)"]
        B4 -->|OFI_Ratio > +0.45| B7["BUY_PRESSURE_ACCUMULATION<br/>(主動買盤強勁, 積極撮合)"]
        B4 -->|平衡且價差正常| B8["DEEP_LIQUIDITY_HEALTHY<br/>(常規執行)"]
        B5 --> B9["UnifiedRiskGatewayService 阻斷買單 Fail-Closed"]
    end
```

### 2.1 Part A: 隱含波動率曲面偏度度量

1. **25-Delta Put / Call 偏度比率 (Skew Ratio)**：
   $$\text{SkewRatio} = \frac{\sigma_{\text{put}, 25\Delta}}{\sigma_{\text{call}, 25\Delta}}$$
   美股一般標的正常因下行崩盤保險需求，$\text{SkewRatio} \approx 1.05 \sim 1.25$。
2. **期限結構斜率 (Term Structure Slope)**：
   $$\text{Slope}_{\text{TS}} = \sigma_{90d} - \sigma_{30d}$$
   常態處於 Contango（$\text{Slope}_{\text{TS}} \ge 0$）；當短期黑天鵝爆發時轉為 Backwardation（$\text{Slope}_{\text{TS}} < -0.03$）。
3. **綜合尾部風險指數 (Composite Tail Risk Index)**：
   $$I_{\text{tail}} = \min\left(1.0, \max\left(0.0, 0.60 \times \frac{\text{SkewRatio} - 1.0}{0.50} + 0.40 \times \frac{\max(0.0, -\text{Slope}_{\text{TS}})}{0.05}\right)\right)$$
4. **4 級波動率曲面體制判斷**：
   - **`NORMAL_SMILE`**（$I_{\text{tail}} < 0.35$）：曲面平穩，尾部風險平靜，預算 $100\%$，階梯限價 $0\text{ bps}$ 平移。
   - **`ELEVATED_SKEW_WARNING`**（$0.35 \le I_{\text{tail}} < 0.65$ 或 $\text{SkewRatio} \ge 1.25$）：Put 避險升溫，預算調節為 $75\%$，階梯掛單防禦性下移 $25\text{ bps}$。
   - **`EXTREME_TAIL_INVERSION`**（$I_{\text{tail}} \ge 0.65$ 或 $\text{SkewRatio} \ge 1.50$ 或 $\text{Slope}_{\text{TS}} \le -3.0\%$）：極端黑天鵝恐慌，預算縮減至 $40\%$（或由風控閘門阻斷），階梯掛單下移 $60 \sim 80\text{ bps}$。
   - **`CALL_EUPHORIA_OVERHEATED`**（$\text{SkewRatio} < 0.88$）：Call 買盤過熱，警惕散戶軋空狂熱衰竭與反轉。

---

### 2.2 Part B: Cont et al. (2014) OFI 與流動性真空防禦

1. **微觀報價差分量 (Order Flow Imbalance Formulation)**：
   在相鄰委託更新 $t-1 \to t$ 間：
   $$\Delta B_t = \begin{cases} q_t^b & \text{若 } P_t^b > P_{t-1}^b \\ q_t^b - q_{t-1}^b & \text{若 } P_t^b = P_{t-1}^b \\ -q_{t-1}^b & \text{若 } P_t^b < P_{t-1}^b \end{cases}$$
   $$\Delta A_t = \begin{cases} -q_t^a & \text{若 } P_t^a < P_{t-1}^a \\ q_t^a - q_{t-1}^a & \text{若 } P_t^a = P_{t-1}^a \\ q_{t-1}^a & \text{若 } P_t^a > P_{t-1}^a \end{cases}$$
   $$\text{OFI}_t = \Delta B_t - \Delta A_t, \quad \text{OFI\_Ratio} = \frac{\Delta B_t - \Delta A_t}{|\Delta B_t| + |\Delta A_t| + \epsilon} \in [-1.0, 1.0]$$
2. **做市商撤單價差衝擊 (Spread Shock)**：
   $$\text{SpreadRatio} = \frac{P_{\text{curr}}^a - P_{\text{curr}}^b}{\max(\text{Spread}_{\text{med}}, 0.01)}$$
   當 $\text{SpreadRatio} \ge 2.5\times$ 時，判定做市商撤單，觸發 `LIQUIDITY_VACUUM_FREEZE`。
3. **微觀防禦冷凍 (Liquidity Vacuum Freeze)**：
   以標的為粒度寫入 Redis 鍵 `ofi:freeze:{user_id}:{ticker}`，持續時間預設 $120\text{ 秒}$。冷凍期間 `UnifiedRiskGatewayService` 將 BUY 訂單判定為阻斷（`RiskSeverity.BLOCKED`），徹底隔絕非理性滑點。

---

## 3. 系統整合架構 (Integration Details)

### 3.1 中央風控閘門集成 (`UnifiedRiskGatewayService`)
- 第 6 道守衛：`DynamicIVSurfaceSkewHedgingService`，若標的處於 `EXTREME_TAIL_INVERSION`，標記 `RiskSeverity.DEGRADED` 並記錄原因。
- 第 7 道守衛：`MicrostructureOrderFlowImbalanceService`，若標的處於 `LIQUIDITY_VACUUM_FREEZE`，BUY 訂單一票否決阻斷（`RiskSeverity.BLOCKED`, `primary_blocker="LiquidityVacuumFreeze"`）。

### 3.2 階梯限價吸籌集成 (`StaggeredDipBuyingService`)
- 在精算點位後，調用 `_get_iv_surface_service()`。
- 若偵測到 `recommended_downward_shift_pct > 0`，所有 Tier 等比向下平移 $20 \sim 80\text{ bps}$，防止接下墜飛刀。

### 3.3 0-LLM 數理優先與代幣預算保護
- 執行例行任務與 `/ivskew`、`/ofi` 指令時消耗 $0\text{ Token}$，計算響應時間 $< 5\text{ms}$。
- 結果自動寫入 Redis 快取（TTL 180s ~ 300s），避免高頻重複計算。

---

## 4. 動態配置參數 (Configuration Settings)

於 `config/settings_schema.yaml` 註冊 8 項動態配置鍵：

| 配置鍵名 (`key`) | 類型 | 預設值 | 說明 |
| :--- | :--- | :--- | :--- |
| `enable_iv_surface_skew_hedging` | `bool` | `true` | 是否啟用動態隱含波動率曲面偏度與極端尾部避險引擎 |
| `iv_skew_warning_threshold` | `float` | `1.25` | 25-Delta Put/Call IV 偏度預警門檻（超過時限價單下移 25 bps） |
| `iv_skew_extreme_threshold` | `float` | `1.50` | 25-Delta Put/Call IV 極端恐慌門檻（超過時預算壓縮至 40%） |
| `iv_term_structure_inversion_threshold` | `float` | `-0.03` | 期限結構倒掛門檻（遠期減近期 IV 小於此值視為極端恐慌） |
| `iv_skew_max_limit_shift_pct` | `float` | `0.008` | 隱含波動率偏度恐慌時限價單最大向下平移幅度（預設 80 bps） |
| `enable_microstructure_ofi_defense` | `bool` | `true` | 是否啟用微觀訂單流失衡率與做市商流動性真空防禦 |
| `ofi_spread_shock_multiplier` | `float` | `2.5` | 做市商價差跳增衝擊倍數門檻（超過時觸發真空冷凍） |
| `ofi_vacuum_cooldown_seconds` | `int` | `120` | 流動性真空防禦冷凍冷卻時長（秒，預設 120 秒） |

---

## 5. 0-LLM 對話指令直通 (Direct Commands)

- `/ivskew` 或 `/skew`：即時輸出標的池與大盤指數（SPY, QQQ, NVDA, TSM, AAPL）之 25Δ Skew Ratio、期限結構斜率與尾部避險處置建議。
- `/ofi` 或 `/orderflow`：即時輸出高頻核心標的之 OFI 失衡比率、委託厚度、當前價差倍數與流動性真空狀態。
