# 自適應訂單執行滑價補償與成交回報反饋環 (Adaptive Execution Slippage Compensator)

> **版本**：v9.11  
> **模組編號**：P6 (Execution Feedback & Slippage Compensation Loop)  
> **核心類別**：`AdaptiveExecutionSlippageCompensator` (`src/services/adaptive_execution_slippage_compensator.py`)  
> **關聯服務**：`SmartOrderRoutingService` (E1), `OrderExecutionFeedbackService` (E2), `OpportunityCostService` (M3), `ShadowPromotionOrchestrator` (P5)

---

## 1. 核心定位與設計理念

在傳統高頻演算法交易或被動資產管理中，執行模型往往假設市場衝擊成本或滑價符合理論參數（如靜態 10 bps 或固定的 Almgren-Chriss 平方根定律）。然而在真實交易環境中：
1. **流動性非平穩性**：不同標的、不同時段（開收盤 vs 盤中）、不同市場體制（牛市追價 vs 恐慌踩踏）下的真實滑價可能偏離理論值數倍。
2. **高滑價假 Alpha 陷阱**：若非線性換庫機會成本引擎（M3）使用靜態摩擦估算，系統可能會頻繁發起將核心資產置換為「帳面預期報酬略高但市場深度極淺」的低流動性標的，導致被嚴重的執行滑價吞噬超額 Alpha。
3. **拆單排程過於僵化**：若缺乏即時成交偏離反饋，智能訂單路由（E1 SOR）在滑價擴大時無法自適應切得更細，在流動性充裕時又無法精簡切片以降低時滯風險。

**P6 自適應訂單執行滑價補償器 (Adaptive Execution Slippage Compensator)** 構建了**「成交回報 $\to$ 偏離比率追蹤 $\to$ EWMA 乘數校準 $\to$ 動態調控 E1 拆單與 M3 換庫門檻」**的完整閉環機制。

---

## 2. 系統架構與閉環流程

```mermaid
flowchart TD
    subgraph INGEST ["1. 成交回報與偏離計算 (Execution Ingestion)"]
        FILL["真實/模擬成交回報\n(Order Fill Execution)"]
        CALC["計算實現滑價 S_realized\nvs 模型預期 S_expected"]
        ADV["逆向選擇檢驗\n(Adverse Selection / 3-Sigma)"]
    end

    subgraph ENGINE ["2. 自適應滑價補償引擎 (P6 Compensator)"]
        RATIO["計算偏離比率 R_k =\nmax(S_realized, 0.5) / max(S_expected, 0.5)"]
        EWMA["在線 EWMA 平滑校準\nM_slip = (1-α)*M_old + α*R_k\n限制於 [0.5, 3.0]"]
        BUF["附加逆向選擇安全懲罰緩衝\nPenalty_adverse (預設 5.0 bps)"]
        EFF["產出有效校準滑價\nS_effective = S_base * M_slip + Penalty"]
    end

    subgraph CLOSED_LOOP ["3. 雙向閉環反饋 (Bidirectional Feedback)"]
        E1["E1 智能訂單路由 (SOR)\n- M_slip > 1.25: 提高 Slices、延長時間窗、收緊限價熔斷\n- M_slip < 0.80: 精簡切片、加速執行"]
        M3["M3 機會成本換庫門檻 (Opportunity Cost)\n- 注入賣/買雙邊真實校準摩擦 F_roundtrip\n- 高滑價標的置換門檻自動拔高，防範過度換庫"]
        P5["P5 影子資產提拔 (Shadow Promotion)\n- 提拔與資本輪轉計畫即時採用校準摩擦與自適應 SOR 拆單"]
    end

    FILL --> CALC --> ADV
    ADV --> RATIO --> EWMA --> BUF --> EFF
    EFF --> E1
    EFF --> M3
    EFF --> P5
```

---

## 3. 數學模型與關鍵公式

### 3.1 實現滑價 (Realized Slippage)
相對於訂單抵達市價基準 ($P_{\text{arrival}}$)，實現滑價定義為：
$$
S_{\text{realized}} = 
\begin{cases}
\dfrac{P_{\text{fill}} - P_{\text{arrival}}}{P_{\text{arrival}}} \times 10{,}000 \text{ bps}, & \text{for BUY} \\[8pt]
\dfrac{P_{\text{arrival}} - P_{\text{fill}}}{P_{\text{arrival}}} \times 10{,}000 \text{ bps}, & \text{for SELL}
\end{cases}
$$

### 3.2 模型預期滑價 (Almgren-Chriss Square-Root Law)
根據平方根市場衝擊定律，給定成交股數 $Q$ 與 20 日日均量 $\text{ADV}_{20}$：
$$
\text{Participation Rate } P_R = \frac{Q}{\text{ADV}_{20}}
$$
$$
S_{\text{expected}} = \eta \times \sqrt{P_R} \times 10{,}000 \text{ bps}
$$

### 3.3 EWMA 滑價偏離補償乘數 ($M_{\text{slip}}$)
計算單次成交之偏離比率 $R_k$（設定底限 0.5 bps 避免除以零或雜訊發散）：
$$
R_k = \frac{\max(S_{\text{realized}}, 0.5)}{\max(S_{\text{expected}}, 0.5)}
$$
採用指數加權移動平均 (EWMA) 更新該資產之補償乘數：
$$
M_{\text{slip}}^{(t)} = \max\left(M_{\min}, \min\left(M_{\max}, (1 - \alpha) \cdot M_{\text{slip}}^{(t-1)} + \alpha \cdot R_k\right)\right)
$$
*預設值：$\alpha = 0.20$，$M_{\min} = 0.50$，$M_{\max} = 3.00$。*

### 3.4 有效校準滑價與雙向換手磨擦
若近期（過去 5 筆成交內）被標記逆向選擇或毒性訂單流異常，疊加懲罰緩衝 $\text{Penalty}_{\text{adverse}}$：
$$
\tilde{S}_{\text{bps}}(i) = \max\left(1.0, S_{\text{expected}}(i) \times M_{\text{slip}}(i) + \text{Penalty}_{\text{adverse}}\right)
$$
$$
\tilde{S}_{\text{pct}}(i) = \frac{\tilde{S}_{\text{bps}}(i)}{10{,}000}
$$
對於標的資產 $A$ 置換為 $B$ 的雙向完整輪轉換手摩擦：
$$
F_{\text{roundtrip}}(A \to B) = \left(\tilde{S}_{\text{pct}}(A) + \text{Fee}_A\right) + \left(\tilde{S}_{\text{pct}}(B) + \text{Fee}_B\right)
$$
非線性機會成本門檻自動同步修正為：
$$
\text{Hurdle} = \left(\text{Multiplier} \times F_{\text{roundtrip}}(A \to B)\right) + \text{HurdleRate}
$$

---

## 4. 自適應調控規則

| 滑價體制 | 判斷條件 | E1 SOR 拆單調度 | M3 / P5 換庫行為 |
| :--- | :--- | :--- | :--- |
| **高滑價 / 逆向選擇** | $M_{\text{slip}} \ge 1.25$ 或 $\text{Penalty} > 0$ | 增加切片數（切得更細）、延長執行時間窗、收緊動態限價熔斷門檻、增加隨機微擾 Jitter | 摩擦成本顯著上升，阻擋微幅優勢換庫，徹底防範低流動性陷阱 |
| **正常市場體制** | $0.80 < M_{\text{slip}} < 1.25$ | 維持標準 TWAP / VWAP 切片與預設 30 分鐘時間窗 | 依標準 2.5x 摩擦倍數與 1.0% 超額門檻評估 |
| **流動性充裕 / 極低滑價** | $M_{\text{slip}} \le 0.80$ | 精簡切片數（減少交易筆數）、縮短執行時間窗，降低時滯風險 | 磨擦損耗微小，適度放寬優質標的提拔與換庫流通速度 |

---

## 5. API 規格與設定選項

### 5.1 RESTful API 端點
- `POST /api/v1/execution/slippage/feedback`：回報單筆成交資料，即時計算實現滑價並觸發 EWMA 校準。
- `GET /api/v1/execution/slippage/metrics`：獲取所有標的之即時滑價補償指標字典。
- `GET /api/v1/execution/slippage/metrics/{symbol}`：獲取特定標的之即時滑價指標與樣本統計。
- `GET /api/v1/execution/slippage/recommendations/{symbol}`：獲取針對該標的之即時 SOR 自適應拆單調度建議。
- `GET /api/v1/execution/slippage/friction`：計算兩標的間校準後真實雙向換手磨擦與機會成本門檻。

### 5.2 系統設定鍵 (`config/settings_schema.yaml`)
- `slippage_compensator_enabled` (bool, default: `true`)：啟用自適應訂單執行滑價補償器。
- `slippage_ewma_alpha` (float, default: `0.20`, range: `0.01` ~ `0.50`)：滑價偏離乘數 EWMA 平滑係數。
- `slippage_min_multiplier` (float, default: `0.50`)：高流動性環境補償乘數下限。
- `slippage_max_multiplier` (float, default: `3.00`)：流動性緊縮環境補償乘數上限。
- `slippage_adverse_penalty_bps` (float, default: `5.0`)：逆向選擇安全防護懲罰緩衝。
- `slippage_baseline_bps` (float, default: `10.0`)：冷啟動資產之基準備援滑價。
