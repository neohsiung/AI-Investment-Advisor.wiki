# 動態指標與復盤機制 (Dynamic Indicators & Experience Replay)

## 1. 概述 (Overview)
根據系統核心規範 **Rule #8 (動態指標原則)**，本系統嚴禁使用寫死 (Hardcoded) 的閾值。所有監控門檻必須基於歷史數據計算或透過復盤機制進行自動調整。

## 2. 技術架構 (Technical Architecture)

### 2.1 統計校準引擎 (Statistical Calibration Engine)
`SentinelService` 在初始化與運行時，會自動調用 `_calibrate_thresholds()` 方法。該方法從歷史數據中計算分位數 (Quantiles) 作為監控基準：
- **VIX High**: 過去 252 天（1 年）的 90% 分位數。
- **VIX Extreme**: 過去 252 天的 97.5% 分位數。
- **自適應 Sigma**: 使用標準差 (Standard Deviation) 計算 Z-Score，偵測異常波動。

### 2.2 復盤優化機制 (Experience Replay)
`ExperienceReplayService` 負責「閉環優化」(Closed-loop Optimization)，定期分析 `event_logs` 以降低噪訊：
- **噪訊抑制 (Noise Suppression)**: 若某個指標在 7 天內觸發超過 10 次，系統會判定為噪訊過大，自動調高 (例如 +5%) 該閾值。
- **ROI 導向校準**: (開發中) 將警報訊號與後續 30 天的投資回報率 (ROI) 關聯，自動過濾無效訊號。

## 3. 數據流圖 (Data Flow)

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
    S->>R: update_threshold(key, value, "System-Stats", rationale)
    
    Note over ER: Weekly Scheduled Optimization
    ER->>D: Query event_logs (Last 7 Days)
    ER->>ER: Analyze Alert Density & Noise
    ER->>R: update_threshold(key, optimized_val, "ExperienceReplay", rationale)
```

## 4. 設定與管理 (Configuration)
所有的動態門檻皆儲存於 `sentinel_thresholds` 資料表，並可透過 `SentinelRepository` 進行 CRUD 操作。

| 欄位 | 說明 |
| :--- | :--- |
| `key` | 指標鍵值 (如 `vix_high`) |
| `value` | 當前生效之數值 |
| `last_optimized_by` | 最後優化來源 (System-Stats/ExperienceReplay) |
| `roi_hint` | 指標效能指標 (實驗中) |
| `updated_at` | 最後調整時間 |
