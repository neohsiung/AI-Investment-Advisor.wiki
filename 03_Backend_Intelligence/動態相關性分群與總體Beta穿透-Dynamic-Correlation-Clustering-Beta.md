# 動態相關性分群與總體 Beta 曝險穿透 (Dynamic Correlation Clustering & Portfolio Beta Shielder)

## 1. 模組背景與核心痛點

在量化投組管理中，目標為**「極大化夏普比率 ($\text{Sharpe} \ge 1.8$)」**與**「剛性控制最大回撤 ($\text{MDD} \le 12\%$)」**。傳統投資組合架構普遍存在以下兩大結構性盲區：

1. **跨產業隱性共振群聚 (Hidden Correlation Clustering)**：
   - 傳統風控僅以靜態 GICS 一級行業（Sector Cap 40%）進行限制。
   - 實務上，科技股（NVDA、AAPL）、通訊服務（GOOGL、META）與非必須消費（AMZN、TSLA）分屬不同產業標籤，但在宏觀緊縮或流動性反轉時，其 60 日滾動報酬率相關係數常常達 **0.80 ~ 0.95**。
   - 當市場回調時，這些看似分散的部位會產生致命的**同向共振下跌**，直接擊穿最大回撤防線。
2. **總體市場 Beta 曝險失控 (Uncontrolled Market Beta Overflow)**：
   - 每檔標的相對於標普 500 (SPY) 的 Beta 差異巨大（公用事業與防禦股 $\beta \approx 0.5 \sim 0.7$；高成長科技股 $\beta \approx 1.8 \sim 2.2$）。
   - 若在震盪或熊市體制中未對投組加權 Beta 施加總體約束，投組加權 Beta $\beta_p = \sum w_i \beta_i$ 可能高達 1.6~1.8，大盤下跌 2% 投組將重挫 3.5% 以上。

**M2 模組** 實裝了 60 日滾動相關性矩陣、貪婪圖連通分群（Connected Components）、複合集群上限約束（Cluster Cap $\le 30\%$），並穿透每檔標的的市場 Beta，落實投組加權 Beta 的體制自適應阻尼縮放。

---

## 2. 演算法與數學架構

### A. 60 日日報酬率與 Pearson 相關係數矩陣
系統透過 `MarketDataService.get_ohlcv(ticker, days=60)` 提取收盤價，計算百分比日收益率序列 $r_{i,t} = \frac{P_{i,t} - P_{i,t-1}}{P_{i,t-1}}$。
對於任意兩檔標的 $i, j$，計算 Pearson 相關係數：
$$\rho_{ij} = \frac{\text{Cov}(r_i, r_j)}{\sigma_i \sigma_j} = \frac{\sum_{t=1}^T (r_{i,t} - \bar{r}_i)(r_{j,t} - \bar{r}_j)}{\sqrt{\sum_{t=1}^T (r_{i,t} - \bar{r}_i)^2 \sum_{t=1}^T (r_{j,t} - \bar{r}_j)^2}}$$

### B. 貪婪圖連通分群 (Correlation Clustering)
- 定義相關性共振門檻 $\theta_{\text{corr}} = 0.70$ (`alloc_correlation_cluster_threshold`)。
- 建構無向圖 $G=(V, E)$，其中節點 $V$ 為候選標的；若 $\rho_{ij} \ge \theta_{\text{corr}}$，則加入無向邊 $(i, j)$。
- 透過廣度優先搜尋 (BFS) 求解連通分量（Connected Components），輸出高相關集群：
  $$C_1, C_2, \dots, C_K \subseteq V$$
  例如：`[NVDA, MSFT, AAPL]` 自動歸類為同一高相關風險集群。

### C. 複合集群上限約束 (Cluster Cap $\le 30\%$)
- 設定複合集群上限 $W_{\text{cluster\_cap}} = 0.30$ (`alloc_cluster_cap`)。
- 若多標的集群 $C_m$（$|C_m| > 1$）之權重總和 $\sum_{k \in C_m} w_k > W_{\text{cluster\_cap}}$：
  $$w_k \leftarrow w_k \times \frac{W_{\text{cluster\_cap}}}{\sum_{j \in C_m} w_j} \quad \forall k \in C_m$$
- 徹底阻斷跨產業、跨題材之高共振巨額部位綁架。

### D. 標的 60 日市場 Beta 與投組加權 Beta 穿透
- 單檔標的相對於基準指數 (SPY) 的市場 Beta：
  $$\beta_i = \frac{\text{Cov}(r_i, r_{\text{SPY}})}{\text{Var}(r_{\text{SPY}})}$$
- 投組加權市場預期 Beta：
  $$\beta_p = \sum_{i=1}^N w_i \beta_i$$
- 體制自適應目標 Beta 上限：
  - 牛市擴張 (`BULL_MOMENTUM`)：$\beta_{\text{target}} = 1.10$
  - 中性震盪 (`NEUTRAL_RANGE`)：$\beta_{\text{target}} = 0.85$
  - 熊市危機 (`BEAR_CRISIS`)：$\beta_{\text{target}} = 0.40$
  - 全域預設：`alloc_target_beta` = 0.90
- 若預期加權 Beta $\beta_p > \beta_{\text{target}}$，計算 Beta 縮放係數：
  $$\text{BetaScale} = \frac{\beta_{\text{target}}}{\beta_p}$$
  與 M1 波動率縮放係數取最小值：
  $$\text{EffectiveScale} = \min(\text{VolScale}, \; \text{BetaScale})$$
  $$\text{EffectiveTargetSum} = \text{TargetSum} \times \text{EffectiveScale}$$
  削減出的風險敞口安全沉澱至現金儲備，實現系統性風險嚴格受控。

---

## 3. 系統整合架構

```mermaid
flowchart TD
    Universe["活躍標的池<br/>(Active Tickers)"] --> Returns["提取 60 日報酬序列<br/>r_i & r_SPY"]
    Returns --> RiskParity["M1 逆波動平價分子<br/>Score_adj = Score / max(sigma_i, 0.10)"]
    RiskParity --> SectorCap["一級產業限制<br/>(Sector Cap 40%)"]
    SectorCap --> CorrMatrix["計算相關係數矩陣<br/>rho_ij"]
    CorrMatrix --> Clustering["圖連通分群 (rho >= 0.70)<br/>Connected Components"]
    Clustering --> ClusterCap["M2 複合集群上限<br/>(Cluster Cap <= 30%)"]
    ClusterCap --> PrelimNorm["初步權重正規化<br/>sum(w) = 1.0"]
    PrelimNorm --> VolTarget["M1 投組波動率縮放<br/>sigma_p <= 14%"]
    PrelimNorm --> BetaTarget["M2 投組加權 Beta 縮放<br/>beta_p <= 0.90 (體制自適應)"]
    VolTarget --> DualScale["雙重風險阻尼係數<br/>Scale = min(VolScale, BetaScale)"]
    BetaTarget --> DualScale
    DualScale --> HardCap["單檔 20% 剛性上限<br/>min(0.20, norm_w)"]
    HardCap --> TargetDeploy["終端目標配置與現金防線<br/>Target Allocations & Cash"]
```

---

## 4. 設定參數清單 (`config/settings_schema.yaml`)

| 鍵值 (Key) | 型態 | 預設值 | 允許範圍 | 說明 |
| :--- | :--- | :--- | :--- | :--- |
| `alloc_cluster_cap` | float | `0.30` | 0.10 ~ 0.60 | 高相關集群（共振標的群組）最大合計持倉權重上限 (30%)。 |
| `alloc_correlation_cluster_threshold` | float | `0.70` | 0.40 ~ 0.95 | 判定兩檔標的屬於同一風險集群之 60 日滾動相關係數門檻。 |
| `alloc_target_beta` | float | `0.90` | 0.30 ~ 1.50 | 投資組合相對於標普 500 (SPY) 之加權目標市場 Beta。 |
| `alloc_target_volatility` | float | `0.14` | 0.05 ~ 0.40 | 目標投組年化波動率上限 (14%)。 |
| `alloc_max_position` | float | `0.20` | 0.00 ~ 1.00 | 單一標的剛性持倉上限 (20%)。 |

---

## 5. 驗證與測試覆蓋

專屬測試套件位於 [`tests/unit/services/test_correlation_clustering_and_beta.py`](file:///Users/neohsiung/Work/Projects/investment-advisor/tests/unit/services/test_correlation_clustering_and_beta.py)，涵蓋：
1. **收益率精算與空值防禦**：驗證 60 日價格轉日報酬率之正確性與防禦降級。
2. **高/低 Beta 個股判定**：驗證高波成長股（$\beta \approx 2.0$）與防禦公共事業股（$\beta \approx 0.5$）的協方差計算。
3. **相關性分群驗證**：驗證高相關科技股（$\rho \ge 0.85$）自動聚類為同一連通分量，獨立低相關標的自成單一節點。
4. **集群上限削峰**：驗證合計權重達 60% 之高相關集群精準等比壓縮至 30%。
5. **投組 Beta 縮放阻尼**：驗證加權 Beta 為 1.80 時，自動觸發 0.50x 縮放因子，有效投入比例壓降至 47.5%，其餘資金沉澱為避險現金。
6. **體制政策聯動**：驗證 `RegimePolicy` 在牛市 (1.10)、震盪 (0.85) 與熊市 (0.40) 的動態目標約束。
