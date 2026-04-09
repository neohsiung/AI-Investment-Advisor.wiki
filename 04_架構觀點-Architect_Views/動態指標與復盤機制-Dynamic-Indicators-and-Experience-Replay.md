# 動態指標、復盤機制與策略Alpha優化 (Dynamic Indicators, Experience Replay & Alpha Optimization)

> **[繁體中文 (Traditional Chinese)](#zh) | [English](#en)**

### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-04-06 | v2.0 | **P3 重整合併**：將「策略復盤與Alpha優化」納入本文件，補充多智能體聯合復盤協議（Multi-Agent Joint Retrospective Protocol）章節。 | Antigravity |
| 2026-04-06 | v1.5 | v8.x async 更新：ExperienceReplayService 全面 async def；RiskConsistencyGuard (Phase 7)；account_id 加入所有審計方法簽名 | Antigravity |
| 2026-03-08 | v1.4 | Risk & Cash Calibration：動態現金比例（CPI + VIX 自動校準）| Antigravity |
| 2026-02-14 | v1.0 | Initial Release：Rule #8 動態指標原則 | Neo |

---

<a id="zh"></a>

## 🇹🇼 核心願景 (Vision)

根據系統核心規範 **Rule #8 (動態指標原則)**，本系統嚴禁使用寫死（Hardcoded）的閾值。所有監控門檻必須基於歷史數據計算，並透過「多智能體共同復盤（Multi-Agent Joint Retrospective）」閉環優化，建立能自主識別決策偏誤、修正策略權重、最終產生穩定超額收益（Alpha）的系統。

---

## 1. 技術架構 (Technical Architecture)

### 1.1 統計校準引擎 (Statistical Calibration)

`SentinelService` 定期執行 `_calibrate_thresholds()`：

- **百分位基準**：VIX 警報門檻 = 過去 252 交易日的 P90（High）與 P97.5（Extreme）
- **Z-Score 自適應**：使用價格波動標準差偵測異常，非固定百分比
- **動態現金比例**：`Target = Base * (1 + Inflation_CPI) * VIX_Modifier`

### 1.2 閉環復盤優化 (Experience Replay — Closed-loop)

```mermaid
graph TD
    A["Agent 發出訊號]"] --> B{"PerformanceService<br/>即時準確度分析}"}
    B --> |記錄 price_at_signal + ROI| C["recommendations 表]"]

    D["SentinelService]"] --> |記錄觸發事件| E["event_logs 表]"]

    C --> F["ExperienceReplayService<br/>（每週定期執行）]"]
    E --> F

    F --> |敘事漂移偵測| G["核對 conviction_level vs time_horizon]"]
    F --> |噪訊抑制| H["自動調高高頻觸發閾值 (+5%)]"]
    F --> |現金優化| I["optimize_cash_ratio()]"]

    H --> J["sentinel_thresholds 表]"]
    I --> J
```

| 機制 | 說明 |
| :--- | :--- |
| **噪訊抑制** | 指標 7 天觸發 >10 次 → 自動縮緊閾值 (+5%) |
| **ROI 導向校準** | 警報與後續 30 天 ROI 關聯，自動過濾無效訊號 |
| **敘事漂移偵測** | 比對 `conviction_level` 與 `time_horizon`，偵測 System 1 情動偏移 |
| **現金優化** | `optimize_cash_ratio()` 根據歷史回撤與獲利能力動態微調目標水位 |

### 1.3 即時準確度分析 (Real-time Accuracy Analytics)

`PerformanceService` 整合 `recommendations` 資料表：

- **訊號價格擷取**：Agent 發出訊號時自動記錄當時市場價（`price_at_signal`）
- **準確度計算**：比對 `price_at_signal` 與結算價，計算各 Agent 的成功率（作為動態調整權重的依據）

```mermaid
sequenceDiagram
    participant S as SentinelService
    participant M as MarketData
    participant R as SentinelRepo
    participant ER as ExperienceReplay

    S->>M: Fetch 252d Historical Data
    M-->>S: OHLCV / Volatility
    S->>S: Calculate Percentile Thresholds
    S->>R: update_threshold(key, value, "System-Stats", rationale)

    Note over ER: Weekly Scheduled
    ER->>R: Query event_logs (Last 7 Days)
    ER->>ER: Analyze Alert Density & ROI Correlation
    ER->>R: update_threshold(key, optimized_val, "ExperienceReplay", rationale)
```

---

## 2. 多智能體聯合復盤協議 (Multi-Agent Joint Retrospective Protocol)

### 2.1 復盤職責對照表

| 智能體 | 復盤任務 | 數據源 |
| :--- | :--- | :--- |
| **RetrospectiveAgent** | **主編排器**：收集各方分析與真實 P&L，生成歸因報告 | Transaction DB, Decision Logs |
| **AttributionAnalyzer** | **歸因分析**：拆解收益來源（Beta/Sector Alpha/Specific Alpha）| MarketData, PortfolioService |
| **RealityChecker** | **真實性核查**：比對「預期收益」與「實際結果」的偏差（Delta）| Broker API（Realized P&L）|
| **StrategyRefiner** | **權重修正**：根據 Delta 調整 CIO Agent 的信心係數或 Agent 排序 | PromptRepository（Weights）|

### 2.2 復盤工作流 (Retrospective Workflow)

```
1. 數據匯聚 (Fan-in)
   每週末自動觸發：從 DecisionLog 提取該週所有買入/賣出指令 + Agent 理由鏈

2. 績效對帳 (Reconciliation)
   RealityChecker 比對買入價格 vs 當前價格，計算各持倉的超額表現（vs Benchmark）

3. 多維辯論 (Fractal Retrospective)
   - 挑戰者：若虧損發生，RiskAgent 挑戰 CIOAgent 當時的決策邏輯
   - 辯解者：CIOAgent 提出當時的數據支撐（News/Fundamentals）
   - 裁判：RetrospectiveAgent 判斷「運氣因素」vs「邏輯缺陷」

4. 政策更新 (Policy Update)
   - 若判定邏輯缺陷：錯誤模式存入 LTM（Long-term Memory）
   - 下週 TaskPlanner 優先查詢 LTM，避免重複錯誤
```

### 2.3 決策快照規範 (Decision Persistence)

為確保 `RetrospectiveAgent` 能精確對帳，系統必須以確定性格式記錄：

| 欄位 | 說明 |
| :--- | :--- |
| **price_at_decision** | 決策時的當前 Bid/Ask 價格 |
| **expected_tp_sl** | 預期止盈/止損位 |
| **agent_cot** | Agent 理由鏈（Chain-of-Thought）|
| **sub_agent_id** | 生成訊號的 Sub-Agent ID（歸因用途）|
| **env_context** | 當時的 VIX、宏觀指標數值 |

---

## 3. 設定與管理 (Configuration)

所有動態門檻儲存於 `sentinel_thresholds` 資料表：

| 欄位 | 說明 |
| :--- | :--- |
| `key` | 指標鍵值（如 `vix_high`）|
| `value` | 當前生效數值 |
| `last_optimized_by` | 最後優化來源（System-Stats / ExperienceReplay）|
| `roi_hint` | 指標效能指標（ROI 關聯性分析）|

### Alpha 優化指標 (Success Metrics)

| 指標 | 說明 |
| :--- | :--- |
| **歸因準確度** | 系統能否正確識別虧損來源 |
| **學習增益** | 復盤後策略在回測中的表現 vs 原策略 |
| **策略存活率** | 核心因子在不同市場體制下的穩定性 |

---

<a id="en"></a>

## 🇺🇸 Dynamic Indicators & Multi-Agent Retrospective (Summary)

### Rule #8: No Hardcoded Thresholds

All monitoring levels derived from historical statistics or Experience Replay:
- **Percentile-based**: P90/P97.5 of past 252 trading days
- **Noise Suppression**: Auto-tighten (+5%) if trigger fires >10x in 7 days
- **ROI Correlation**: Filter out signals with negative 30-day ROI correlation

### Multi-Agent Retrospective Protocol

| Role | Task |
|:---|:---|
| `RetrospectiveAgent` | Orchestrator: collect P&L + generate attribution report |
| `AttributionAnalyzer` | Decompose return sources (Beta/Alpha) |
| `RealityChecker` | Compare expected vs realized P&L (Delta) |
| `StrategyRefiner` | Adjust CIO Agent confidence weights based on Delta |

### Weekly Flow
`Fan-in → Reconciliation → Fractal Debate → Policy Update → LTM Storage`

## 🔗 Bidirectional Links

- **Sentinel Architecture**: [哨兵與評議會架構](哨兵與評議會架構-Sentinel-Council-Architecture)
- **Config & Dynamic Params**: [配置管理與動態參數規範](配置管理與動態參數規範-Config-and-Dynamic-Parameter-Standards)
- **Memory System**: [記憶與儲存系統架構](記憶與儲存系統架構-Memory-Storage-Architecture)
- **Domain Models**: [資料與領域模型](資料與領域模型-Data-Domain-Models)
- **Agent Swarm**: [代理人戰略協定](代理人戰略協定-Agent-Swarm-Protocol)
