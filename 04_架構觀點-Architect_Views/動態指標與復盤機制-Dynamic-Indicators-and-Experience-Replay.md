# 動態指標與復盤機制 (Dynamic Indicators & Experience Replay)

### 版本紀錄 (Version History)
| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-03-05 | v1.3 | **Rule #8 Compliance**: Added `EvaluationService` dynamic thresholding. | Antigravity |
| 2026-02-21 | v1.2 | Added Real-time Accuracy Analytics and Performance Tracking logic. | Neo |
| 2026-02-18 | v1.1 | Standardized structure and added English translations. | Neo |
| 2026-02-14 | v1.0 | Initial Release: Based on Rule #8. | Neo |

---

<a id="zh"></a>

## 🇹🇼 概述 (Overview)
根據系統核心規範 **Rule #8 (動態指標原則)**，本系統嚴禁使用寫死 (Hardcoded) 的閾值。所有監控門檻必須基於歷史數據計算或透過復盤機制進行自動調整。

### 1. 技術架構 (Technical Architecture)

#### 1.1 統計校準與評估引擎 (Calibration & Evaluation)
- **SentinelService**: 在初始化與運行時，會自動調用 `_calibrate_thresholds()` 方法。該方法從歷史數據中計算分位數 (Quantiles) 作為監控基準：
  - **VIX High**: 過去 252 天（1 年）的 90% 分位數。
  - **VIX Extreme**: 過去 252 天的 97.5% 分位數。
- **EvaluationService**: 透過 `SettingsService` 動態獲取 `flat_market_threshold`。若無設定，則回退至預設值 `0.005` (0.5%)。支援建構子注入以覆蓋預設閾值。 ✓
- **自適應 Sigma**: 使用標準差 (Standard Deviation) 計算 Z-Score，偵測異常波動。

#### 1.2 復盤優化機制 (Experience Replay)
`ExperienceReplayService` 負責「閉環優化」(Closed-loop Optimization)，定期分析 `event_logs` 以降低噪訊：
- **噪訊抑制 (Noise Suppression)**: 若某個指標在 7 天內觸發超過 10 次，系統會判定為噪訊過大，自動調高 (例如 +5%) 該閾值。
- **ROI 導向校準**: 將警報訊號與後續 30 天的投資回報率 (ROI) 關聯，自動過濾無效訊號。

#### 1.3 即時準確度分析 (Real-time Accuracy Analytics)
`PerformanceService` 現整合了 `recommendations` 資料表，用於分析 AI 訊號的真實效能：
- **訊號價格擷取 (Price at Signal)**: 當 Agent 發出訊號時，系統自動記錄當時的市場價格。
- **準確度計算 (Accuracy Calculation)**: 通過比對 `price_at_signal` 與當前市場價（或結算價），計算每個 Agent 的成功率 (Success Rate)，作為動態調整權重的依據。

### 2. 數據流圖 (Data Flow)

```mermaid
sequenceDiagram
    participant S as SentinelService
    participant M as MarketData
    participant R as SentinelRepo
    participant ER as ExperienceReplay
    participant D as Database

    S->>M: Fetch 252d Historical Data
    M-->>S: OHLCV / Volatility
    S->>S: Calculate Percentile-based Thresholds
    S->>R:"update_threshold(key, value,""System-Stats", rationale)
    
    Note over ER: Weekly Scheduled Optimization
    ER->>D:"Query event_logs (Last 7 Days)"
    ER->>ER: Analyze Alert Density & Noise
    ER->>R:"update_threshold(key, optimized_val,""ExperienceReplay", rationale)
```

### 3. 設定與管理 (Configuration)
所有的動態門檻皆儲存於 `sentinel_thresholds` 資料表。

| 欄位 | 說明 |
| :--- | :--- |
| `key` | 指標鍵值 (如 `vix_high`) |
| `value` | 當前生效之數值 |
| `last_optimized_by` | 最後優化來源 (System-Stats/ExperienceReplay) |
| `roi_hint` | 指標效能指標 (分析 ROI 關聯性) |

---

<a id="en"></a>

## 🇺🇸 Overview (Dynamic Heuristics)
Following **Rule #8 (Dynamic Variable Principle)**, hardcoded thresholds are strictly forbidden. All monitoring levels are derived from historical statistics or adjusted via the Experience Replay loop.

### 1. Statistical Calibration
- **Percentile-based**: Uses 90th and 97.5th percentiles of the past 252 days (1-year trading window).
- **Z-Score Logic**: Adaptive Sigma detection for intra-day price anomalies.

### 2. Experience Replay Service
- **Noise Suppression**: Frequency-based adjustment. If a trigger fires >10 times in 7 days, the threshold is automatically tightened (+5%).
- **ROI Correlation**: Connects alert signals to subsequent portfolio performance to filter out false positives.

### 3. Management
Thresholds are stored in the `sentinel_thresholds` table and managed by `SentinelRepository`.

## 🔗 Bidirectional Links
- **Sentinel Architecture**: [Sentinel & Council Architecture](哨兵與評議會架構-Sentinel-Council-Architecture)
- **Domain Models**: [Data & Domain Models](資料與領域模型-Data-Domain-Models)
