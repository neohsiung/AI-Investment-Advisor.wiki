# 核心系統規格 (Core System Specifications)

> **[繁體中文 (Traditional Chinese)](#zh) | [English](#en)**

<a id="zh"></a>

## 🇹🇼 核心系統規格彙編 (v3.1)

本文件是系統的功能定義書 (Functional Spec)，旨在支援 **Spec-Driven Design**。開發者或 AI IDE 應能僅憑此文件理解並實作系統核心邏輯。

---

### 1. 代理人集群規格 (Agent Swarm Specification)

系統採用多專家協作架構，每個專家均有明確的定義與邊界。

#### 1.1 專家角色定義 (Expert Roles)

| 代理人 (Agent) | 職責與邏輯 (Role & Logic) | 輸入 (Input) | 輸出 (Output) |
| :--- | :--- | :--- | :--- |
| **Momentum** | 技術面分析師。計算動能指標並判斷趨勢強度。 | 價格歷史、成交量、RSI (14)、MACD、SMA (20/50/200)。 | 趨勢判斷 (Bull/Bear)、支撐/壓力位、量價分析報告。 |
| **Fundamental** | 基本面分析師 (價值投資風格)。評估內在價值。 | 10-K/Q 財報、財報會議逐字稿 (Transcripts)。 | 估值分析 (估值 vs 市價)、成長驅動、主要風險點。 |
| **Macro** | 總體經濟分析師。判斷宏觀環境與週期階段。 | FRED 數據 (GDP, CPI, 非農, 殖利率曲線)。 | 經濟週期階段 (復甦/擴張/衰退)、類股輪動建議。 |
| **Sentiment** | 市場情緒分析師。判斷群眾心理。 | 新聞標題、Tavily 摘要、恐懼貪婪指數、VIX 指數。 | 情緒分數 (0-100)、市場情緒狀態 (Panic/Euphoria)。 |
| **CIO** | 決策者 (投資長)。綜合分析並執行最終權衡。 | 以上所有專家報告 + 當前投資組合與槓桿狀態。 | 最終買/賣/持有決策、精選報告、資產配置權重。 |

#### 1.2 v4 板塊驅動工作流 (Interaction Flow)

1.  **全局戰略 (Step 1)**: `CIO` 結合 `Macro` 分析總經趨勢，識別目標進攻板塊。
2.  **候選篩選 (Step 2)**: `CIO` 篩選 15 檔候選股 (排除 ETF)。
3.  **深度研究 (Step 3)**: 並行調用 `Momentum`, `Fundamental`, `Sentiment` 對現有持倉與候選股進行地毯式分析。
4.  **最終報告 (Step 4)**: `CIO` 綜合研究筆記，挑選 Top 3-5 標的並生成最終 HTML 報告。

---

### 2. 自適應智能機制 (Adaptive Intelligence)

#### 2.1 智慧新鮮度 (Smart Freshness)
為減少 Token 消耗並提升性能，系統實作了基於雜湊的快取機制：
- **雜湊算法**: `SHA256(Input Context + Configuration Hash)`。
- **快取鍵 (Cache Key)**: 例如 `Momentum_AAPL` 或 `Fundamental_TSLA_2026Q1`。
- **邏輯**: 若 `當前 Hash == 資料庫歷史 Hash`，直接返回快取回應；若不一致則調用 LLM 並更新快取。

#### 2.2 模型分級 (Model Tiering)
| 層級 (Tier) | 適用範圍 | 推薦模型 (Models) |
| :--- | :--- | :--- |
| **SMART (智囊)** | 複雜推理、宏觀推論、全域決策。 | Gemini 1.5 Pro, GPT-4o。 |
| **FAST (前鋒)** | 數據清洗、技術指標解析、對話路由。 | Gemini 1.5 Flash, GPT-4o-mini。 |

---

### 3. 確定性分析引擎 (Deterministic Analytics Engine)

系統嚴格區分「AI 推論」與「數學計算」。所有財務指標必須由 Python 代碼精確計算：

- **真實槓桿 (True Leverage)**:
    - `TNV (總名義價值) = Sum(abs(Quantity * Price))`
    - `NLV (淨流動資產) = Cash + Market Value of Positions`
    - `Leverage Ratio = TNV / NLV` (閾值: > 1.5 警告, > 2.0 危險)。
- **績效指標 (ROI)**:
    - `Simple ROI = (Net Profit / Net Invested Capital) * 100%`
    - `Net Invested Capital = Sum(Deposits) - Sum(Withdrawals)`。

---

### 4. HR 協議與自我修正 (HR & Self-Correction)

#### 4.1 殭屍偵測 (Zombie Detection)
- 監控 `agent_states` 資料表。
- 若任何 Agent 的 `last_run_time` 超過 7 天，自動發出 `[HR_ALERT]` 並要求 Engineer Agent 介入檢查。

#### 4.2 提示詞優化 (DSPy Loop)
藉由 **Engineer Agent** 實現閉環優化：
1.  **收集結果**: 記錄 Agent 生成的訊號 vs 真實股價變動。
2.  **評分 (Scoring)**: 每週計算 `Win Rate` 與 `Prediction Error`。
3.  **優化 (Optimize)**: 若績效低於基準，Engineer 會利用 DSPy 生成數組候選 Prompt 並進行測試。
4.  **熱替換 (Hot-swap)**: 測試通過後，自動更新 `prompts/*.txt` 檔案，無須重啟服務。

---

<a id="en"></a>

## 🇺🇸 Core System Specifications (v3.1)

### 1. Agent Swarm
Specialized nodes: **Momentum** (Tech), **Fundamental** (Value), **Macro** (FRED), **Sentiment** (Mood), and **CIO** (Finalizer).

### 2. Adaptive Logic
- **Smart Freshness**: Hash-based logic to avoid redundant LLM calls.
- **Tiers**: Strategy of using high-reasoning vs high-speed models.

### 3. Analytics Engine
Standard mathematical formulas (TNV, NLV, Leverage, ROI) calculated via Python to ensure 0% hallucination risk in financial data.

### 4. Self-Correction
**HR Protocol** identifies inactive agents, while the **Engineer Agent** uses DSPy to auto-tune prompts based on portfolio performance outcomes.

## 🔗 See Also
- [Future Roadmap Specs](Future-Roadmap-Specs)
- [Evolutionary Roadmap](產品演進藍圖-Evolutionary-Roadmap)
