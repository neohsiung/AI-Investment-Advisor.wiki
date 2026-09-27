---
title: 標的池品質把關與生命週期 (Ticker Universe Quality Gate & Lifecycle Evolution)
description: QualityGateService 嚴格品質把關閘門、UniverseLifecycleService 宏觀環境體制與標的池動態演化
tags: [universe, quality-gate, lifecycle, macro, scoring, trading, capital-rotation]
version: 1.1.0
created: 2026-09-21
updated: 2026-09-23
---

# 🛡️ 標的池品質把關與生命週期 (Ticker Universe Quality Gate & Lifecycle Evolution)

### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-09-23 | v1.1.0 | 增補候選池四大擴展管道、Celery Beat 週排程自動化、轉倉機會成本門檻 ($\Delta \ge 2.0$)、已淘汰持倉自動清算賣出與現金機會成本根除機制。 | Antigravity |
| 2026-09-21 | v1.0.0 | 初版。建立嚴格品質把關閘門、宏觀體制偵測、劣質剔除與全市場候選補入閉環。 | Antigravity |

---

## 🇹🇼 繁體中文

### 1. 為什麼需要 (Why Needed)

過去的標的池存在以下核心痛點：
1. **無品質篩查**：任何標的皆可被手動加入或由爬蟲導入，容易混入仙股（Penny Stocks）、低流動性或財報極度惡化之標的。
2. **靜態死板**：標的一旦進入標的池，缺乏自動化「汰劣補優」機制，即便基本面全面崩潰或趨勢破壞，仍長期佔據池內配額。
3. **忽視外部宏觀環境**：無法因應外部升息、殖利率倒掛、流動性收緊或恐慌指數（VIX）飆升等宏觀體制變動動態調整標準。
4. **缺乏機會成本轉倉標準與現金閒置浪費**：持倉劣化時缺乏量化的換倉門檻（無摩擦成本考量），且帳戶超額現金長期閒置產生嚴重的時間機會成本。

為達成「長期自主投資運作且無人為過度干預」之目標，系統建立了 **`QualityGateService`（嚴格品質把關閘門）**、**`UniverseLifecycleService`（外部宏觀生命週期演化服務）** 與 **`ConfidenceRebalanceService`（轉倉與現金機會成本再平衡服務）**。

---

### 2. 系統完整工作流程與閘門架構

品質把關閘門設置在關鍵的防線節點，串聯候選池擴展、準入審查、在池複檢、轉倉換庫與現金配置：

```mermaid
flowchart TD
    subgraph S1["階段一：標的發現與擴展 (Candidate Sourcing)]]]"]
        Scout["OpportunityDetectionDAG<br/>(Momentum / Fundamental / Macro Scouts)]]]"]
        ETF["市場龍頭 ETF 成分股<br/>(SPY / QQQ / SMH Top 25)]]]"]
        News["MarketNewsFilterService<br/>(重大催化事件提取)]]]"]
        Manual["用戶自選 / API 注入]]]"]
    end

    subgraph S2["階段二：品質把關與準入審查 (Admission Gate)]]]"]
        Scout & ETF & News & Manual --> Hard{"【閘門 1】硬性一票否決<br/>股價≥$5 | 市值≥$2B | 日額≥$5M}}}"}
        Hard -- "未達標" --> Reject["🚫 拒絕入池並記錄日誌]]]"]
        Hard -- "通過" --> ScoreCalc["三維量化綜合評分<br/>0.45*Fund + 0.35*Tech + 0.20*Liq]]]"]
        MacroEnv["外部宏觀體制偵測<br/>VIX / 殖利率倒掛 / SPY 年線]]]"] -.->|"動態調節標準 (+0.5分)"| ScoreCalc
        ScoreCalc -- "綜合評分 ≥ 6.5 (高波動/倒掛 7.0)" --> Active[("標的池 ticker_universe<br/>status = 'active' (受限於 max_active_tickers)")]
        ScoreCalc -- "評分不足" --> Reject
    end

    subgraph S3["階段三：生命週期複檢與淘汰 (Eviction)]]]"]
        Active --> Review{"【閘門 2】在池品質複檢<br/>(每週一 08:00 EST 排程)}}}"}
        Review -- "評分 < 4.0 或跌破硬門檻" --> Evict["🗑️ 標記淘汰出池<br/>status = 'removed'<br/>進入 60 天冷卻]]]"]
        Review -- "品質優良" --> Retain["保留活躍資格]]]"]
    end

    subgraph S4["階段四：轉倉清算與現金機會成本根除 (Rotation & Cash Deployment)]]]"]
        Evict --> RebalancePlan["ConfidenceRebalanceService<br/>計算最佳目標權重]]]"]
        Retain --> Research["多 Agent 研報確信度與預期報酬]]]"] --> RebalancePlan
        CashCheck{"現金 > 5% 緩衝區？}}}"} --> RebalancePlan
        
        RebalancePlan --> Step1["步驟 1：已淘汰/超配部位全數賣出<br/>(Target Weight = 0.0, SELL)]]]"]
        Step1 --> FreeCash["釋出流動現金]]]"]
        FreeCash --> Step2{"步驟 2：轉倉機會成本判斷<br/>Δ = Score(新) - Score(舊) ≥ 2.0？}}}"}
        Step2 -- "是 (或 Score ≥ 8.0)" --> Buy["步驟 3：依信心加權買入優質標的 (BUY)]]]"]
        Step2 -- "否" --> Skip["略過平庸標的，保留現金]]]"]
    end

    subgraph S5["階段五：實盤安全執行 (Broker Execution)]]]"]
        Buy --> Exec["AutomatedTradingService<br/>- 資本上限 (tradable_capital)<br/>- 單日最大虧損斷路器<br/>- 零靜默失敗 (Constraint #0)]]]"]
        Exec --> Broker["eToro 實盤 Broker API]]]"]
    end
```

---

### 3. 候選池四大擴展管道 (Four Sourcing Pipelines)

系統透過以下四個管道動態、低成本擴展候選標的池：

1. **探勘先鋒 Agent 網絡 (Buy-Side Scouts Pipeline)**：
   - 透過專屬輕量工作流 `OpportunityDetectionDAG`，採用 Fast-Tier 模型定期掃描：
     - **`MomentumScout`**：突破 52 週新高、成交量異動放大、RSI 健康金叉的多頭動能股。
     - **`FundamentalScout`**：營收加速、自由現金流率提高、ROE 連續增長且本益比合理之標的。
     - **`MacroScout`**：受益於當前總經政策或產業主題之領頭羊。
   - Scouts 結果於 `ReduceScouts` 彙整輸出，**完全不浪費高成本的 CIO 決策鏈**。
2. **指數與產業主題 ETF 成分股採集 (Index & Thematic ETF Sweeper)**：
   - `UniverseLifecycleService` 內建跨科技、金融、醫療、消費、工業的核心大型股池 `DEFAULT_CANDIDATE_POOL`。
   - 動態調用 `market.get_etf_holdings("SPY")`、QQQ、SMH 等權重成分股前 25 名，確保產業龍頭始終在雷達範圍內。
3. **市場快訊情報管線的動態提取 (Market News Intelligence)**：
   - 由 `MarketNewsFilterService` 的 5 階段過濾器所篩選出的高價值重大事件（財報超預期、重大併購、重磅技術突破），自動提取提及的新 Ticker 進入候選待審名單。
4. **人工自選與 API 注入 (Manual / Low-Code Injection)**：
   - 用戶可透過 Web 儀表板或 `POST /api/v1/ticker-universe` 端點手動加入指定標的。

---

### 4. 嚴格品質把關閘門架構 (`QualityGateService`)

#### 4.1 硬性安全門檻 (Hard Gates — 一票否決)
任何一項未通過，立即拒絕入池：
1. **仙股排除 (Penny Stock Filter)**：現價必須 $\ge \$5.00$。
2. **市值門檻 (Market Cap)**：總市值必須 $\ge \$2.0\text{B}$（配置鍵 `universe_min_market_cap_billions`）。
3. **流動性門檻 (Liquidity)**：20 日每日平均成交金額（$\text{ADV}_{20} \times \text{Price}$）必須 $\ge \$5.0\text{M}$（配置鍵 `universe_min_daily_volume_millions`）。

#### 4.2 綜合品質評分公式 (Overall Quality Score)
$$\text{Overall Score} = 0.45 \times S_{\text{Fund}} + 0.35 \times S_{\text{Tech}} + 0.20 \times S_{\text{Liq}}$$

- **基本面評分 ($S_{\text{Fund}}$, 0 ~ 10)**：
  - 負債比率（Debt to Equity）：$D/E \le 1.0 \to 10$ 分；$> 3.5 \to 2$ 分。
  - 獲利能力：$\text{ROE} \ge 15\% \to 10$ 分；$\le 0\% \to 2.5$ 分；搭配營業利益率（$\ge 20\% \to 10$ 分）。
  - 成長性：營收年增率 $\ge 15\% \to 10$ 分；負成長 $\to 3$ 分。
  - 估值合理性：本益比 Forward PE 位於 5 ~ 35 之間給予高分（8.5分），虧損（負值）給予 3.5 分。
- **技術趨勢評分 ($S_{\text{Tech}}$, 0 ~ 10)**：
  - 長期趨勢：股價站上 200 日年線（SMA 200）給予 9.0 分（長多格局）；跌破年線給予 3.0 分。
  - 中期趨勢：股價站上 50 日均線（SMA 50）給予 8.5 分。
  - 動能指標：RSI 位於 45 ~ 65 健康吸籌區間給予 9.0 分，$< 35$（恐慌超跌）或 $> 75$（超買）適度折減。
  - 指標共振：MACD 多頭交叉給予 8.5 分，空頭給予 4.0 分。
- **規模與流動性評分 ($S_{\text{Liq}}$, 0 ~ 10)**：依據市值規模（$\ge \$50\text{B} \to 10$）與美元日均成交量（$\ge \$50\text{M} \to 10$）分級給分。

**準入判定**：唯有**硬性門檻全數通過**且**綜合評分 $\ge 6.5$**（`universe_min_quality_score`）方可核准入池。若外部行情或財報數據暫時缺失，系統嚴格標記 `_insufficient_data = True`，絕不填補假數據造成誤判（符合 AGENTS.md Constraint #0）。

---

### 5. 外部環境宏觀體制與動態演化 (`UniverseLifecycleService`)

#### 5.1 宏觀體制識別 (`detect_macro_regime`)
- **指標來源**：VIX 恐慌指數、美國公債殖利率曲線（10Y-2Y Spread）倒掛檢測、S&P 500（SPY）相對 200 日均線位置。
- **體制分類與調整**：
  - `BULL_GROWTH`：SPY 站上年線且 VIX $< 20$。維持標準品質門檻（6.5 分）。
  - `HIGH_VOLATILITY`：VIX $\ge 25$。提高品質要求門檻（$+0.5 \to 7.0$ 分），優先保障流動性。
  - `INVERSION_DEFENSIVE`：殖利率曲線倒掛。衰退防禦姿態，提高門檻（$+0.5 \to 7.0$ 分）並嚴格檢驗槓桿。
  - `NEUTRAL_BALANCED`：平衡型穩健審核。

#### 5.2 劣質標的動態剔除 (`review_and_evict_active_tickers`)
- 若綜合評分惡化跌破剔除門檻（$< 4.0$ 分，`universe_eviction_threshold`）或破壞硬性安全門檻（如暴跌成仙股），自動執行軟刪除 (`status = 'removed'`) 並在 `ticker_universe_logs` 中記錄詳細原因。被剔除標的進入 60 天冷卻期，不再浪費 LLM 算力。

#### 5.3 自動化排程 (Celery Beat Scheduled Tasks)
在 `celery_app.py` 中正式註冊：
- **任務名稱**：`universe-lifecycle-evolution`
- **執行頻率**：每週一 08:00 EST（美股開盤前 1.5 小時）
- **執行邏輯**：調用 `tasks.dispatch_universe_lifecycle` 分派至各活躍租戶，由 `tasks.run_universe_lifecycle` 執行宏觀體制偵測、劣質剔除與全市場候選補入。

---

### 6. 資本轉倉與現金機會成本決策閉環

#### 6.1 已淘汰持倉自動清算 (Evicted Positions Liquidation)
在 `ConfidenceRebalanceService.get_rebalance_plan()` 中，系統會同時遍歷現有實盤持倉：
- 若持倉標的已不在目標配置池中（例如被 `review_and_evict` 淘汰之標的），其目標權重強制設為 **$0.0\%$**，自動產生 **SELL 訂單**。
- 再平衡執行順序為：**先執行全部 SELL 訂單回收現金，再執行 BUY 訂單**。

#### 6.2 轉倉機會成本判斷條件 (Capital Rotation Hurdle)
若買單是因減碼/淘汰現有資產所產生的資本轉倉，候選標的必須滿足：
$$\Delta = \text{Score}_{\text{new}} - \text{Score}_{\text{liquidated}} \ge 2.0 \quad \text{或} \quad \text{Score}_{\text{new}} \ge 8.0$$
確保新進標的具有顯著超額收益優勢，足以覆蓋買賣點差、滑價與手續費磨損。

#### 6.3 根除現金持有機會成本 (Cash Opportunity Cost Elimination)
- 帳戶現金比率若高於緩衝線（`CASH_BUFFER = 5%`），由 `SentinelService` 觸發現金部署信號。
- `cash_deployment` 技能在推薦買入前，**強制調用 `QualityGateService` 驗證候選標的**（$\ge 6.5$ 分）。
- 若無合規外部標的，優先回退至用戶之**活躍標的池（Active Universe）**，次之回退至現有優質持倉，徹底根除閒置現金之機會成本。

---

### 7. 公式分數填入者、產出工作流程與時間點對照表

| 公式名稱 | 核心計算公式 | 誰填入分數？（模組 / 資料源） | 產出工作流程 (Workflow) | 產出時間點 |
|---|---|---|---|---|
| **1. 標的池品質把關綜合分** | $\text{Score} = 0.45 S_{\text{Fund}} + 0.35 S_{\text{Tech}} + 0.20 S_{\text{Liq}}$ | **`QualityGateService`**<br/>由 `MarketDataService`（Polygon / YFinance / FRED）自動計算量化指標 | • `POST /api/v1/ticker-universe`<br/>• `UniverseLifecycleService`<br/>• `cash_deployment` 技能 | **即時 / 週期性**：<br/>1. 新增標的或現金部署時即時計算。<br/>2. 每週一 08:00 EST 排程批次產出。 |
| **2. 買入確信度評分 (Scoring Ensemble)** | $\text{Score} = 0.35 C_{\text{Fund}} + 0.25 C_{\text{Mom}} + 0.20 C_{\text{Sent}} + 0.20 C_{\text{Risk}}$ | **4 位專業 LLM Agent**：<br/>• Fundamental (Smart)<br/>• Momentum / Sentiment / Risk (Fast) | • `SingleTickerAnalysisDAG`<br/>• `ResearchAutomationService` | **每週末排程 / 事件觸發**：<br/>週末盤前批次產出；盤中哨兵偵測突發事件即時產出。 |
| **3. 目標持倉配置優化** | $w_i = \frac{c_i \times (1 + \mu_i)}{\sum_j c_j \times (1 + \mu_j)}$<br/>*(單股 3%~25%、單產業 40%、保留 5% 現金)* | **數理優化器** (`optimize_allocations`)：<br/>• $c_i$：確信度<br/>• $\mu_i$：年化預期報酬率 | `TickerUniverseService.optimize_allocations` | **每週盤前 / 標的池異動時**：<br/>標的池進退換血或確信度更新時重新計算。 |
| **4. 機會成本轉倉差額 (Capital Rotation)** | $\Delta = S_{\text{new}} - S_{\text{old}} \ge 2.0$ | **再平衡與哨兵服務**：<br/>• $S_{\text{new}}$：新候選標的之綜合評分<br/>• $S_{\text{old}}$：被替換/被淘汰資產之留存評分 | • `ConfidenceRebalanceService`<br/>• `SentinelService` | **盤中即時 (每 15 分鐘 / 再平衡時)**：<br/>發現高勝率新標的時自動賣出弱勢部位換入新標的。 |
| **5. 宏觀環境體制參數** | 根據 VIX、殖利率利差 (10Y-2Y)、SPY 年線位置動態分類 | **宏觀識別模組 (`detect_macro_regime`)**：<br/>從 FRED 與市場即時價格讀取，判定體制 | `UniverseLifecycleService.detect_macro_regime` | **每週一 08:00 EST**：<br/>演化前自動偵測，動態調升品質門檻（$+0.5$ 分）。 |

### 8. 活躍標的容量限制與 Candidate 平倉驗證機制 (Capacity Constraint & Candidate Liquidation Architecture)

為適應券商最小委託顆粒度（不可分性約束）並避免過度分散帶來的無效磨損，系統於 `UniverseLifecycleService` 中實施容量管理與狀態機自動收斂機制：

- **容量排序 (Capacity Truncation)**：
  - 當活躍標的數量超出配置上限（如 `universe_max_active_tickers = 8`）時，系統依照三維品質綜合評分進行截面降序排序。
  - 前 $N$ 檔保留為 `status = 'active'`，其餘超出容量的標的自動轉化為 `status = 'candidate'`。
- **持倉集中度收斂 (`alloc_max_holdings`)**：
  - 小資本（例如 $1,000~$2,000 NLV）若過度分散於 15~20 檔標的，每檔僅佔 $10~$20，將造成持倉碎屑化並嚴重流失機會成本。
  - 系統新增全域配置 `alloc_max_holdings`（預設 10 檔，允許 4~30 檔調整）。
  - 在 `TickerUniverseService.optimize_allocations` 中，按置信度由高至低僅保留前 $K$ 檔為核心配置；其餘超出 $K$ 檔之次級標的目標權重強制賦予 $0.0$，於再平衡時自然產生 SELL 清倉委託，確保每檔核心部位享有足夠資本權重（$100~$150）。
- **Candidate 自動歸零與平倉**：
  - 在每週自主再平衡引擎（`ConfidenceRebalanceService`）中，非活躍狀態（`candidate` 或 `removed`）的持倉標的其目標權重自動歸零（$\text{Target Weight} = 0.0$）。
  - 系統嚴格遵循「先賣後買」原則，在執行階段優先釋放非核心標的資金，轉化為可用流動現金。
- **微型碎片主動清倉門檻 (`alloc_prune_micro_threshold_usd`)**：
  - 新增 `alloc_prune_micro_threshold_usd`（預設 $30.0），針對目標權重歸零或低於此市值門檻的碎屑持倉，直接標記為強置清倉（`is_pruned = true`），徹底杜絕 $10 零碎持倉長期霸佔額度。
- **最小單物理門檻過濾 (Minimum Trade Floor)**：
  - 所有產生的再平衡訂單，若金額變動 $|\Delta| < \text{min\_trade\_amount}$（例如 $\$10$），會由 `ConfidenceOptimizer` 自動過濾，杜絕 API 拒單與低效微型調倉。

---

## 🇬🇧 English

### 1. Purpose & Architecture Overview

The **Ticker Universe Quality Gate & Lifecycle Service** establishes an autonomous, self-adaptive investment loop designed to expand candidate tickers, enforce strict quality standards, evict degraded positions, and eliminate cash opportunity costs via confidence-driven rotation:

1. **Four Ingestion Pipelines**:
   - Buy-Side Scouts (`OpportunityDetectionDAG`: Momentum, Fundamental, Macro Scouts).
   - Major Index & Sector ETF Constituents (SPY, QQQ, SMH Top 25 holdings).
   - Market News Intelligence (`MarketNewsFilterService` high-impact event extraction).
   - User Manual & API Ingestion.
2. **Quality Gate Service (`QualityGateService`)**:
   - **Hard Gates**: Enforces minimum price ($\ge \$5.00$), market cap ($\ge \$2.0\text{B}$), and dollar volume ($\ge \$5.0\text{M}$).
   - **Composite Formula**: $\text{Overall Score} = 0.45 \times S_{\text{Fund}} + 0.35 \times S_{\text{Tech}} + 0.20 \times S_{\text{Liq}}$.
   - **Admission**: Requires passing all hard gates with $\text{Overall Score} \ge 6.5$ (raised to $7.0$ in stress regimes).
3. **Lifecycle & Scheduled Eviction (`UniverseLifecycleService`)**:
   - Scheduled weekly on Monday 08:00 EST via Celery Beat (`universe-lifecycle-evolution`).
   - Evicts degraded tickers ($< 4.0$ or broken hard gates) to `status = 'removed'` with 60-day cooldown.
4. **Capital Rotation & Cash Opportunity Cost Elimination**:
   - **Evicted Liquidation**: Positions removed from universe receive target weight $0.0\%$ and are sold first in `ConfidenceRebalanceService`.
   - **Opportunity Cost Hurdle**: Rotation buys require $\Delta = \text{Score}_{\text{new}} - \text{Score}_{\text{old}} \ge 2.0$ points to guarantee transaction friction coverage.
   - **Cash Deployment**: Excess cash ($> 5\%$) is automatically deployed to vetted universe tickers, eliminating idle cash drag.

---

### 9. 相關連結 (Related Links)

- [標的池管理架構](標的池管理架構-Ticker-Universe-Architecture)
- [賣出信心評分](賣出信心評分-Exit-Confidence-Scoring)
- [通知管線重構](通知管線重構-Notification-Pipeline-Refactor)
- [碎股交易與再平衡](碎股交易與再平衡-Fractional-Trading-Rebalance)
- [哨兵與風控服務](哨兵與風控服務-Sentinel-Risk-Services)
- [資本上限政策](資本上限政策-Capital-Policy)
- [金融數據矩陣與整合成本](金融數據矩陣與整合成本-Financial-Data-Matrix-Cost)
