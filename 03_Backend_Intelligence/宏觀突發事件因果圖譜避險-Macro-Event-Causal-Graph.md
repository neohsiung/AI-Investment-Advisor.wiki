# 宏觀突發事件因果圖譜避險 (Macro Event Causal Graph)

本模組文檔定義 AI Investment Advisor 系統的「宏觀突發事件因果圖譜避險引擎」（Macro Event Causal Graph Engine），利用有向加權因果網絡（Directed Weighted Causal Graph）建模突發地緣政治、政策黑天鵝或流動性斷裂事件，在股價尚未完全反映破位前，沿產業因果鏈完成阻尼擴散傳播並前瞻啟動避險減碼。

---

## 1. 架構動機 (Motivation)

傳統量化哨兵多依賴行情價格破線（如均線跌破、動態 ATR 止盈停損），但在遭遇重磅突發事件（如中東封鎖海峽油價暴漲、晶片出口突發制裁）時，價格往往瞬間跳空，傳統技術指標產生嚴重滯後。
因果圖譜引擎提供以下能力：
1. **結構化因果網絡**：預先構建「宏觀衝擊源 $\to$ 產業樞紐 $\to$ 個股標的」的傳播鏈。
2. **阻尼傳播擴散 (Damped Propagation)**：沿有向圖計算多跳（Multi-hop）受損程度與衰減權重。
3. **半衰期自愈 (Exponential Half-life Decay)**：市場情緒消化後衝擊強度指數衰減，自動解除避險。

---

## 2. 核心網絡拓撲與傳導節點 (Graph Topology)

```mermaid
graph LR
    OilShock[GEOPOLITICAL_OIL 產油衝突] -->|0.80| EnergyHub[ENERGY_EQUIPMENT 能源板塊]
    OilShock -->|-0.65| TransHub[AIRLINES_LOGISTICS 運輸物流]
    
    EnergyHub -->|+0.70| COP[COP 康菲石油]
    TransHub -->|-0.85| AirlineStock[航空物流標的]
    
    SemiSanction[TECH_SANCTIONS 科技制裁] -->|-0.90| SemiHub[SEMI_CHIPS 半導體晶片]
    SemiHub -->|-0.95| NVDA[NVDA 輝達]
    SemiHub -->|-0.90| TSM[TSM 台積電]
    SemiHub -->|-0.80| AMD[AMD 超微]
```

---

## 3. 受損度計算與評級標準 (Damage Tiers)

對每一檔標的 $s$，系統計算其承受的所有活躍事件之加權傳導淨受損度 $D_{\text{net}}(s)$：

$$D_{\text{net}}(s) = \sum_{e \in \text{ActiveEvents}} I(e) \cdot \alpha^{\text{hops}(e, s)} \cdot \prod_{k \in \text{path}} w_k \cdot \exp\left(-\frac{\Delta t}{\tau}\right)$$

其中：
* $I(e)$：事件初始衝擊強度 $[-1.0, +1.0]$。
* $\alpha$：阻尼衰減因子（預設 $0.70$）。
* $\tau$：半衰期時間常數（預設 48 小時）。

### 衝擊處置評級表

| 淨受損度 $D_{\text{net}}$ | 衝擊評級 | 處置建議 | 建倉防線行為 |
| :--- | :--- | :--- | :--- |
| $\le -0.60$ | `CRITICAL_SHOCK` | `BLOCK` | 強制阻斷建倉，立即觸發防守減碼 50% |
| $[-0.60, -0.35)$ | `SEVERE_DAMAGE` | `TRIM` | 暫緩加碼，優先列為修剪換強標的 |
| $[-0.35, -0.15)$ | `MODERATE_DAMAGE` | `DEFER` | 批次建倉暫緩，等待衝擊波消化 |
| $[-0.15, +0.15]$ | `NEUTRAL` | `HOLD` | 未受波及，維持常規配置 |
| $> +0.15$ | `BENEFICIARY` | `ACCUMULATE` | 結構性受益標的，權重適度放大 |

---

## 4. 系統指令 (Conversation Router)

* `/eventgraph`（別名：`/causal`, `/narrative`, `/shock`, `/因果圖譜`）：輸出當前因果網絡節點數、活躍事件與受損度前列標的。
* `/eventgraph sim <SCENARIO>`：模擬注入宏觀衝擊（如 `oil`、`rates`、`semis`）並檢視傳播效應。
* `/eventgraph clear`：清除模擬事件，恢復生產常態。
