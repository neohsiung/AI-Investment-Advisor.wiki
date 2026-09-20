---
title: 標的池品質把關與生命週期 (Ticker Universe Quality Gate & Lifecycle Evolution)
description: QualityGateService 嚴格品質把關閘門、UniverseLifecycleService 宏觀環境體制與標的池動態演化
tags: [universe, quality-gate, lifecycle, macro, scoring, trading]
version: 1.0.0
created: 2026-09-21
updated: 2026-09-21
---

# 🛡️ 標的池品質把關與生命週期 (Ticker Universe Quality Gate & Lifecycle Evolution)

### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-09-21 | v1.0.0 | 初版。建立嚴格品質把關閘門、宏觀體制偵測、劣質剔除與全市場候選補入閉環。 | Antigravity |

---

## 🇹🇼 繁體中文

### 1. 為什麼需要 (Why Needed)

過去的標的池存在以下核心痛點：
1. **無品質篩查**：任何標的皆可被手動加入或由爬蟲導入，容易混入仙股（Penny Stocks）、低流動性或財報極度惡化之標的。
2. **靜態死板**：標的一旦進入標的池，缺乏自動化「汰劣補優」機制，即便基本面全面崩潰或趨勢破壞，仍長期佔據池內配額。
3. **忽視外部宏觀環境**：無法因應外部升息、殖利率倒掛、流動性收緊或恐慌指數（VIX）飆升等宏觀體制變動動態調整標準。

為達成「長期自主投資運作且無人為過度干預」之目標，系統建立了 **`QualityGateService`（嚴格品質把關閘門）** 與 **`UniverseLifecycleService`（外部宏觀生命週期演化服務）**。

---

### 2. 系統完整工作流程與閘門插入位置

品質把關閘門設置在兩個最關鍵的防線節點：
- **【閘門 1】標的準入防線 (Admission Gate)**：任何途徑（手動輸入、API、市場動態篩選）欲寫入 `ticker_universe` 的標的，必須先通過品質閘門審核。
- **【閘門 2】在池品質複檢防線 (Retention/Eviction Gate)**：週期性對池內活躍標的重新跑品質閘門，分數劣質化至門檻以下立即予以剔除 (`status = 'removed'`)。

```mermaid
flowchart TD
    subgraph S1["階段一：標的發現與準入審查 (Admission)"]
        A1["全市場候選 / S&P ETF 持倉 / 手動新增"] --> B1{"【閘門 1】嚴格品質閘門<br/>QualityGateService"}
        B1 -- "❌ 股價<$5 / 市值<$2B / 綜合分<6.5" --> C1["🚫 阻絕於門外<br/>記錄原因 / 拒絕入池"]
        B1 -- "✅ 硬門檻全過 且 綜合分≥6.5" --> D1[("標的池 ticker_universe<br/>status = 'active'")]
    end

    subgraph S2["階段二：宏觀體制與動態淘汰 (Lifecycle Evolution)"]
        M1["外部宏觀體制偵測<br/>VIX / 殖利率倒掛 / SPY年線"] -.->|"動態調整入選標準 (+0.5分)"| B1
        D1 --> E1{"【閘門 2】在池品質複檢<br/>review_and_evict"}
        E1 -- "❌ 分數惡化 < 4.0 或破壞硬門檻" --> F1["🗑️ 自動剔除<br/>status = 'removed'"]
        E1 -- "✅ 維持優良品質" --> G1["保留活躍標的"]
    end

    subgraph S3["階段三：深入研究與多 Agent 評分 (Research)"]
        G1 --> H1["每週 LLM 多 Agent 研究<br/>Fundamental, Momentum, Sentiment, Risk"]
        H1 --> I1[("確信度與論點存入<br/>ticker_research")]
    end

    subgraph S4["階段四：投組權重優化 (Allocation)"]
        I1 --> J1["風險平價目標權重計算<br/>TickerUniverseService.optimize_allocations"]
        J1 --> K1[("目標配置更新<br/>target_allocations")]
    end

    subgraph S5["階段五：實時監控、自主出場與換庫 (Sentinel Tick)"]
        K1 --> L1["盤中哨兵巡檢 (每 15 分鐘)<br/>SentinelService"]
        L1 --> M2{"檢測換庫機會<br/>外池標的評分 - 持倉留存分 ≥ 2.0?"}
        M2 -- "是" --> N1["自動賣出劣勢部位 ➔ 自動轉買目標優質新標的<br/>Capital Rotation"]
        M2 -- "否" --> O1{"多因子出場檢測<br/>均線跌破 / 論點破壞?"}
        O1 -- "是" --> P1["自主賣出<br/>Autonomous Exit"]
        O1 -- "否" --> Q1["持續抱牢長期複利"]
    end
```

---

### 3. 嚴格品質把關閘門架構 (`QualityGateService`)

#### 3.1 硬性安全門檻 (Hard Gates)
任何一項未通過，立即拒絕入池（一票否決）：
1. **仙股排除 (Penny Stock Filter)**：現價必須 $\ge \$5.00$。
2. **市值門檻 (Market Cap)**：總市值必須 $\ge \$2.0\text{B}$（配置鍵 `universe_min_market_cap_billions`）。
3. **流動性門檻 (Liquidity)**：20 日每日平均成交金額（$\text{ADV}_{20} \times \text{Price}$）必須 $\ge \$5.0\text{M}$（配置鍵 `universe_min_daily_volume_millions`）。

#### 3.2 綜合品質評分公式 (Overall Quality Score)
$$\text{Overall Score} = 0.45 \times S_{\text{Fund}} + 0.35 \times S_{\text{Tech}} + 0.20 \times S_{\text{Liq}}$$

- **基本面評分 ($S_{\text{Fund}}$, 0 ~ 10)**：
  - 負債比率（Debt to Equity）：$D/E \le 1.0 \to 10$ 分；$> 3.5 \to 2$ 分。
  - 獲利能力：$\text{ROE} \ge 15\% \to 10$ 分；$\le 0\% \to 2.5$ 分；搭配營業利益率。
  - 成長性：營收年增率 $\ge 15\% \to 10$ 分；衰退 $\to 3$ 分。
  - 估值合理性：本益比 PE 位於 5 ~ 35 之間給予高分，虧損（負值）給予低分。
- **技術趨勢評分 ($S_{\text{Tech}}$, 0 ~ 10)**：
  - 長期趨勢：股價站上 200 日年線（SMA 200）給予 9.0 分（長多格局）；跌破年線給予 3.0 分。
  - 中期趨勢：股價站上 50 日均線（SMA 50）。
  - 動能指標：RSI 位於 45 ~ 65 健康吸籌區間給予滿分，$< 35$（恐慌超跌）或 $> 75$（超買）適度扣分。
  - 指標共振：MACD 黃金交叉狀態加權。
- **規模與流動性評分 ($S_{\text{Liq}}$, 0 ~ 10)**：依據市值規模與美元日均成交量分級給分。

**準入判定**：唯有**硬性門檻全數通過**且**綜合評分 $\ge 6.5$**（`universe_min_quality_score`）方可核准入池。

---

### 4. 外部環境宏觀體制與動態演化 (`UniverseLifecycleService`)

#### 4.1 宏觀體制識別 (`detect_macro_regime`)
- **指標來源**：
  - VIX 恐慌指數
  - 美國公債殖利率曲線（10Y-2Y Spread）倒掛檢測
  - S&P 500（SPY）相對 200 日均線位置
- **體制分類與調整**：
  - `BULL_GROWTH`：SPY 站上年線且 VIX $< 20$。維持標準品質門檻（6.5 分）。
  - `HIGH_VOLATILITY`：VIX $\ge 25$。提高品質要求門檻（$+0.5$ 分），優先保障流動性。
  - `INVERSION_DEFENSIVE`：殖利率曲線倒掛。衰退防禦姿態，提高門檻（$+0.5$ 分）並嚴格檢驗槓桿。
  - `NEUTRAL_BALANCED`：平衡型穩健審核。

#### 4.2 劣質標的動態剔除 (`review_and_evict_active_tickers`)
- 定期對池內活躍標的進行審查。
- 若綜合評分惡化跌破剔除門檻（$< 4.0$ 分，`universe_eviction_threshold`）或破壞硬性安全門檻（如暴跌成仙股），自動執行軟刪除 (`status = 'removed'`) 並在 `ticker_universe_logs` 中記錄詳細原因。

#### 4.3 市場優質候選動態補入 (`screen_and_admit_candidates`)
- 候選池來源包含大型 ETF（SPY）持倉與全市場跨產業龍頭候選標的池。
- 排查未在池中之候選標的，依綜合品質評分由高至低擇優納入自選池，直至活躍標的容量上限（預設 30 檔）。

---

### 5. 公式分數填入者、產出工作流程與時間點對照表

| 公式名稱 | 核心計算公式 | 誰填入分數？（模組 / 資料源） | 產出工作流程 (Workflow) | 產出時間點 |
|---|---|---|---|---|
| **1. 標的池品質把關綜合分** | $\text{Score} = 0.45 S_{\text{Fund}} + 0.35 S_{\text{Tech}} + 0.20 S_{\text{Liq}}$ | **`QualityGateService`**<br/>由 `MarketDataService`（Polygon / YFinance / FRED）自動計算量化指標：<br/>• $S_{\text{Fund}}$：負債比、ROE、利潤率、營收增長、PE<br/>• $S_{\text{Tech}}$：200MA、50MA、RSI、MACD<br/>• $S_{\text{Liq}}$：市值、日均成交金額 | • `POST /api/v1/ticker-universe`<br/>• `GET /quality-check/{ticker}`<br/>• `UniverseLifecycleService.review_and_evict`<br/>• `UniverseLifecycleService.screen_and_admit` | **即時 / 週期性**：<br/>1. 手動或 API 新增標的時**即時**產出。<br/>2. 執行標的池演化時（每週或手動 `/lifecycle/run`）批次產出。 |
| **2. 買入確信度評分 (Scoring Ensemble)** | $\text{Score} = 0.35 C_{\text{Fund}} + 0.25 C_{\text{Mom}} + 0.20 C_{\text{Sent}} + 0.20 C_{\text{Risk}}$ | **4 位專業 LLM Agent**：<br/>• $C_{\text{Fund}}$：**Fundamental Agent**（Smart tier）<br/>• $C_{\text{Mom}}$：**Momentum Agent**（Fast tier）<br/>• $C_{\text{Sent}}$：**Sentiment Agent**（Fast tier）<br/>• $C_{\text{Risk}}$：**Risk Agent**（Fast tier） | • `SingleTickerAnalysisDAG`<br/>• `ResearchAutomationService.run_weekly_research` | **每週排程 / 事件觸發**：<br/>1. 每週末（週六/週日盤前）對所有活躍標的批次產出。<br/>2. 盤中哨兵偵測重大突發事件評議時即時觸發。 |
| **3. 目標持倉配置優化** | $w_i = \frac{c_i \times (1 + \mu_i)}{\sum_j c_j \times (1 + \mu_j)}$<br/>*(單股 3%~25%、單產業 40%、保留 5% 現金緩衝)* | **數理優化器** (`optimize_allocations`)：<br/>• $c_i$：來自 `ticker_research` 之綜合確信度<br/>• $\mu_i$：Agent 預估之年化預期報酬率 | `TickerUniverseService.optimize_allocations` | **每週盤前 / 標的池異動時**：<br/>1. 每週研究完成後自動重新最佳化。<br/>2. 標的池發生進退換血時重新計算。 |
| **4. 機會成本換庫差額 (Capital Rotation)** | $\Delta = S_{\text{new}} - C_{\text{hold}} \ge 2.0$ | **哨兵服務 (`SentinelService`)**：<br/>• $S_{\text{new}}$：外池中最高品質標的之確信度分<br/>• $C_{\text{hold}}$：持有部位中表現最弱標的之留存確信度分 | `SentinelService._check_capital_rotation_opportunities` | **盤中即時 (每 15 分鐘)**：<br/>美股開盤期間由 Celery Beat `sentinel-tick` 排程驅動，發現外部良機時自動賣出弱勢部位並換入新標的。 |
| **5. 宏觀環境體制參數** | 根據 VIX、殖利率利差 (10Y-2Y)、SPY 年線位置動態分類 | **宏觀識別模組 (`detect_macro_regime`)**：<br/>從 FRED 與市場即時價格讀取，判定為 `BULL_GROWTH`、`HIGH_VOLATILITY`、`INVERSION_DEFENSIVE` | `UniverseLifecycleService.detect_macro_regime` | **每週一盤前 / 自選池循環時**：<br/>每次標的池啟動演化前先偵測，用以動態調升品質門檻（$+0.5$ 分）。 |

---

## 🇬🇧 English

### 1. Purpose & Architecture Overview

The **Ticker Universe Quality Gate & Lifecycle Service** introduces automated quality filtering, macro adaptation, and continuous pool evolution:

1. **Quality Gate Service (`QualityGateService`)**:
   - **Hard Gates**: Enforces minimum price ($\ge \$5.00$, penny stock ban), market capitalization ($\ge \$2.0\text{B}$), and 20-day dollar volume ($\ge \$5.0\text{M}$).
   - **Composite Quality Formula**:
     $$\text{Overall Score} = 0.45 \times S_{\text{Fund}} + 0.35 \times S_{\text{Tech}} + 0.20 \times S_{\text{Liq}}$$
   - **Admission Criterion**: Only tickers passing all hard gates with $\text{Overall Score} \ge 6.5$ are admitted.

2. **Universe Lifecycle Service (`UniverseLifecycleService`)**:
   - **Macro Regime Detection**: Monitors 10Y-2Y yield curve inversion, VIX volatility, and SPY 200-day SMA to dynamically adjust quality standards ($+0.5$ in defensive/stress regimes).
   - **Degradation Eviction**: Tickers scoring below eviction threshold ($< 4.0$) or failing hard gates are evicted to `status = 'removed'` with audit logs.
   - **Market Candidate Screening**: Continuously screens top S&P ETF holdings and diversified large-cap leaders, admitting top-scoring qualified candidates up to universe capacity limit.

---

### 6. 相關連結 (Related Links)

- [[標的池管理架構-Ticker-Universe-Architecture|標的池管理架構]]
- [[賣出信心評分-Exit-Confidence-Scoring|賣出信心評分]]
- [[碎股交易與再平衡-Fractional-Trading-Rebalance|碎股交易與再平衡]]
- [[哨兵與風控服務-Sentinel-Risk-Services|哨兵與風控服務]]
