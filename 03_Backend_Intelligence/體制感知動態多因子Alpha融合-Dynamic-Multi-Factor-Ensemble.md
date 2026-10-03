# 體制感知動態多因子 Alpha 融合 (Regime-Conditioned Dynamic Multi-Factor Alpha Ensemble)

> **版本支援**：v9.0+  
> **核心模組**：`MultiFactorEnsembleService` (`src/services/multi_factor_ensemble_service.py`)  
> **關聯配置**：`factor_ensemble_enabled`, `factor_momentum_weight_bull`, `factor_quality_weight_neutral`, `factor_low_vol_weight_bear`, `factor_winsorize_std`

---

## 1. 架構背景與收益痛點 (Context & Problem Statement)

在量化資產管理中，將年化回報目標從 $15\%$ 提升至 $25\%+$ 的核心關鍵在於**「Alpha 的捕獲純度與持續性」**：
1. **單一因子風格漂移與動量崩潰 (Factor Drift & Momentum Crash)**：
   - 傳統策略往往依賴單一動能（如突破買入）或固定權重的信心評分。然而在牛市尾聲或震盪初期，高動能資產常遭遇劇烈的風格切換與高檔踩踏。
   - 在震盪市追求動能往往造成頻繁追高殺低；在熊市中若未全面偏向低波動與資產負債表品質，將承受毀滅性回撤。
2. **多維橫截面因子量化標準化缺口**：
   - 需要一套能夠跨越技術面、基本面、籌碼面與風險面的五維因子評估矩陣，在每日前瞻性地對標的池進行 3 個標準差縮尾（Winsorization）與標準化橫截面打分。
   - 最關鍵的是：**因子權重必須隨宏觀市場體制（牛市/震盪/熊市危機）動態自適應輪動**，確保在任何市場週期皆由當前最具統計勝率的因子主導持倉。

---

## 2. 核心數學原理與演算法 (Mathematical Formulation)

```mermaid
flowchart TD
    A["候選標的池多維數據 (OHLCV, 財報, AVWAP, POC)"] --> B["五大因子庫特徵工程"]
    
    B --> C["動能因子 F_mom (12-1M, 60d超額, RSI)"]
    B --> D["品質因子 F_qual (ROE, 毛利率, 負債比)"]
    B --> E["價值因子 F_val (PEG, Forward P/E)"]
    B --> F["低波因子 F_low_vol (60d年化波動, 下行半方差)"]
    B --> G["籌碼因子 F_smart (AVWAP溢價, POC支撐)"]
    
    C & D & E & F & G --> H["橫截面 3σ 縮尾 (Winsorization) & 百分位標準化 [0, 1]"]
    
    I["宏觀市場體制總線 (SPY / SMA200 / VIX)"] --> J["動態因子權重分配矩陣 w(Regime)"]
    
    H & J --> K["加權矩陣內積合成 Alpha 分數 (Composite Score in [0.1, 1.0])"]
    K --> L["輸出標的信念增強與風格歸因分解"]
```

### A. 五大因子庫量化定義

1. **動能因子 ($F_{\text{mom}}$)**：
   - 12-1 個月價格動能（去除近 21 天反轉雜訊）：$R_{12-1} = (P_{t-21} - P_{t-252}) / P_{t-252}$。
   - 60 日相對標普 500 超額回報：$\alpha_{60d} = R_{60d, i} - R_{60d, \text{SPY}}$。
   - RSI-14 動能健康度（以 60 為中心區間衰減評分）。
2. **品質因子 ($F_{\text{qual}}$)**：
   - 股東權益報酬率 (ROE)。
   - 營業利潤率 / 毛利率 (Operating / Gross Margin)。
   - 財務槓桿安全性：$1 - \text{DebtToEquityPercentile}$。
3. **成長價值因子 ($F_{\text{val}}$)**：
   - 本益成長比 (PEG Ratio = P/E / EPS Growth Rate，越低且為正越優)。
   - 預期本益比 (Forward P/E) 橫截面便宜度。
4. **低波動因子 ($F_{\text{low\_vol}}$)**：
   - 60 日歷史年化波動率反比：$1 - \text{VolPercentile}$。
   - 下行半方差 (Downside Semi-Variance) 反比。
5. **主力籌碼因子 ($F_{\text{smart\_money}}$)**：
   - Anchored VWAP 溢價度：$(P_t - \text{AVWAP}) / \text{AVWAP}$（站上主力平均成本）。
   - Volume Profile POC (Point of Control) 籌碼密集區支撐強度。

### B. 橫截面縮尾 (Winsorization) 與百分位標準化
對全部活躍候選標的在各因子維度實施 3 個標準差縮尾，消除單一妖股或異常值造成的截面扭曲：
$$F_{i, k}^{\text{win}} = \max\left(\mu_k - 3\sigma_k, \; \min\left(\mu_k + 3\sigma_k, \; F_{i, k}\right)\right)$$
縮尾後依升序/降序映射為 $[0.0, 1.0]$ 百分位數分數 $Z_{i, k}$。

### C. 體制自適應因子權重矩陣
根據宏觀體制動態調整因子暴露矩陣 $\mathbf{w}(\text{Regime})$：

| 因子柱 (Factor Pillar) | 牛市體制 (`BULL_TREND`) | 震盪體制 (`NEUTRAL_SIDEWAYS`) | 熊市危機 (`BEAR_CRISIS`) |
| :--- | :--- | :--- | :--- |
| **動能因子 ($F_{\text{mom}}$)** | **40.0%** (主導進攻) | 10.0% | 5.0% |
| **主力籌碼 ($F_{\text{smart}}$)** | **25.0%** (跟隨主力) | 15.0% | 5.0% |
| **品質因子 ($F_{\text{qual}}$)** | 15.0% | **35.0%** (核心防守) | **35.0%** (現金流護城河) |
| **成長價值 ($F_{\text{val}}$)** | 10.0% | **25.0%** (估值錨點) | 15.0% |
| **低波動 ($F_{\text{low\_vol}}$)** | 10.0% | 15.0% | **40.0%** (主導防禦) |

### D. 合成 Alpha 評分與排序
$$S_{i, \text{ensemble}} = \sum_{k=1}^5 w_k(\text{Regime}) \cdot Z_{i, k}$$
輸出嚴格收斂至 $[0.10, 1.00]$，並自動依合成得分進行降序排序，標註領導因子與風格貢獻分解。

---

## 3. 系統核心組件與介面 (`MultiFactorEnsembleService`)

- `get_regime_weights(regime: str) -> dict[str, float]`：提取當前體制之動態權重向量。
- `score_factor_pillars(metrics_list: list[RawFactorMetrics]) -> list[StandardizedFactorScores]`：完成橫截面縮尾與五大因子標準化打分。
- `compute_ensemble_alphas(metrics_list: list[RawFactorMetrics], current_regime: str) -> list[EnsembleAlphaResult]`：完成融合計算、排名賦予與決策原因說明。

---

## 4. 配置註冊表規範 (`config/settings_schema.yaml`)

| 配置鍵名 (Key) | 型態 | 預設值 | 範圍 | 說明 |
| :--- | :--- | :--- | :--- | :--- |
| `factor_ensemble_enabled` | bool | `true` | - | 是否啟用體制感知動態多因子融合評分。 |
| `factor_momentum_weight_bull` | float | `0.40` | 0.10 ~ 0.70 | 牛市體制下賦予動能因子之最高配置權重（預設 40.0%）。 |
| `factor_quality_weight_neutral` | float | `0.35` | 0.10 ~ 0.60 | 震盪橫盤體制下賦予品質因子之核心配置權重（預設 35.0%）。 |
| `factor_low_vol_weight_bear` | float | `0.40` | 0.15 ~ 0.70 | 熊市危機體制下賦予低波動因子之最高防禦權重（預設 40.0%）。 |
| `factor_winsorize_std` | float | `3.0` | 1.5 ~ 5.0 | 橫截面因子極端值縮尾截斷之標準差倍數門檻（預設 3.0 個標準差）。 |

---

## 5. 品質保證與回歸測試 (Testing & Verification)

- **專屬測試**：`tests/unit/services/test_multi_factor_ensemble.py`
  - `test_regime_weights_adaptation`：驗證牛市動能主導、熊市低波主導、震盪品質主導之權重和為 1.0。
  - `test_cross_sectional_factor_scoring`：驗證成長股、防禦股、價值股在五大維度的橫截面相對優勢。
  - `test_regime_style_rotation_leadership`：驗證同組候選池在牛市時成長股排第 1，在熊市時防禦股自動輪動排第 1。
  - `test_composite_score_bounds_and_contributions`：驗證合成得分介於 $[0.10, 1.00]$ 且因子貢獻分解精確。
  - `test_empty_and_single_candidate_edge_cases`：驗證空清單與單一標的極限邊界。
- **本地預檢守衛**：`scripts/pre_push_check.sh`
  - Ruff 靜態分析 0 警報。
  - Bandit SAST 0 安全漏洞。
  - Wiki 扁平鏈結 0 斷鏈。
  - 核心量化風控回歸測試 258/258 100% 全數通過。
