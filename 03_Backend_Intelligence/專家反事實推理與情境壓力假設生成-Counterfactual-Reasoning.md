# 專家反事實推理與情境壓力假設生成 (Counterfactual Reasoning & Stress Scenario Generation, A6)

### 模組規格 (Module Specifications)
- **模組代號**：`A6`
- **所屬領域**：評議會智慧與認知壓力檢驗 (Council Swarm Intelligence & Deliberative Stress Testing)
- **核心實作**：`src/services/counterfactual_reasoning_service.py`
- **資料模型**：`src/api/v1/schemas/counterfactual_schemas.py`
- **關聯服務**：
  - [[跨專家交互辯論輪次動態終止與邊際資訊增益-Dynamic-Debate-Termination|A5 評議會辯論動態終止與邊際增益 (DynamicDebateTerminationService)]]
  - [[專家意見歧異度與群體思維盲區熵值警戒-Council-Diversity-Entropy|A4 評議會多樣性熵值與群體思維守衛 (CouncilDiversityEntropyService)]]
  - [[評議會辯論歷史向量檢索與決策歸因知識庫-Council-Debate-Memory|A3 評議會辯論記憶知識庫 (CouncilDebateMemoryService)]]
  - [[在線認知盲區偵測與自動反省校準-Cognitive-Blindspot-Detector|A2 在線認知盲區偵測 (CognitiveBlindspotService)]]
  - [[自適應評議會元學習閉環-Adaptive-Council-Meta-Learning|A1 自適應評議會元學習 (AdaptiveCouncilMetaLearningService)]]
  - [[統一投組自適應智慧聚合服務-Portfolio-Adaptive-Intelligence|D1 統一投組自適應智慧聚合 (PortfolioAdaptiveIntelligenceService)]]
- **API 路由**：`src/api/v1/endpoints/council.py` (`POST /api/v1/council/counterfactual/inoculate`)
- **配置架構**：`config/settings_schema.yaml` (`council_counterfactual_enabled`, `council_counterfactual_max_scenarios`, `council_counterfactual_conviction_threshold`)

---

## 1. 核心理念與設計背景 (Design Philosophy & Motivation)

在多代理人投資決策系統中，當全體專家代理人（Technical, Fundamental, Valuation, Sentiment 等）達成高置信度共識時（例如全員強烈推薦 90% BUY），系統容易陷入**「確認偏誤 (Confirmation Bias)」**與**「前向過度自信 (Forward-Looking Overconfidence)」**。專家往往過度專注於支持其共識論點的順風因子，而低估了未來突發黑天鵝或因果關係逆轉的破壞力。

**A6 專家反事實推理與情境壓力假設生成 (Counterfactual Reasoning & Stress Scenario Generation)** 在首席投資長 (CIO) 簽署最終裁決前，強制引入**「反事實疫苗注射 (Counterfactual Inoculation)」**機制：
1. **反事實因果推演 ("What-If" Probing)**：主動合成違背當前共識假設的極端壓力情境（如「若基準利率短線反彈 50 bps？」、「若雲端巨頭削減 25% 資本支出？」、「若特定市場出口許可遭全面撤銷？」）。
2. **多維脆弱度診斷**：涵蓋總體宏觀 (MACRO)、地緣政治 (GEOPOLITICAL)、微觀流動性 (LIQUIDITY) 與特質基本面 (IDIOSYNCRATIC) 四大壓力維度。
3. **剛性終審約束清單 (Mandatory Defense Checkpoints)**：將反事實情境與專家質詢問題編譯為結構化 Markdown 卡片，剛性注入至 CIO 終審 Prompt，強制要求在核准前滿足**結構性停損**、**尾部最大虧損控制**與**凱利部位安全折減**三大防線。

---

## 2. 數學模型與情境生成邏輯 (Formulation & State Logic)

```mermaid
flowchart TD
    Consensus["評議會專家達成共識<br/>(BUY / HOLD / SELL, 置信度 Conviction)"] --> ThresholdCheck{"Conviction >= 0.70<br/>且 Enabled == True ?"}
    ThresholdCheck -- No --> Passthrough["直接交付 CIO 常態終審裁決"]
    ThresholdCheck -- Yes --> StanceBranch{"共識立場分析"}

    StanceBranch -- BUY (多頭共識) --> BullishStress["合成下行壓力情境:<br/>1. 宏觀利率反彈 (+50 bps 折現率衝擊)<br/>2. 巨頭 Capex 砍單 (產業需求腰斬)<br/>3. 地緣出口管制 (關鍵市場斷供)"]
    StanceBranch -- SELL (空頭共識) --> BearishStress["合成向上軋空情境:<br/>1. 擁擠空單踩踏 (短線 +20% 軋空)<br/>2. 降本增效扭轉 (營業利潤率暴增)"]
    StanceBranch -- HOLD (觀望共識) --> NeutralStress["合成突破踏空情境:<br/>1. 單邊劇烈突破 (機會成本非線性侵蝕)"]

    BullishStress --> FormatCard["格式化 CIO 反事實審查卡片"]
    BearishStress --> FormatCard
    NeutralStress --> FormatCard

    FormatCard --> Checkpoints["附加 3 大強制防護查核點:<br/>1. 結構性停損錨定 (AVWAP / POC)<br/>2. 尾部單日損失 <= 2.5%<br/>3. 0.25x 分數凱利部位折減"]
    Checkpoints --> InjectCIO["剛性注入 CIO System Prompt 進行終審"]
```

### 2.1 情境分類矩陣 (Stress Scenarios Matrix)

| 情境類別 (`category`) | 衝擊假說 ("What-if") | 傳導機制與市場衝擊 | 暴露之共識脆弱點 | 嚴重度等級 |
| :--- | :--- | :--- | :--- | :---: |
| **`MACRO`** | 美國核心通膨意外飆升，10年期公債殖利率急拉 35~50 bps | 長天期折現率攀升，高本益比成長股面臨 -8%~-12% 估值倍數壓縮 (Multiple Compression) | 估值過度擴張、市場完全 Price-in 降息預期 | `HIGH` |
| **`IDIOSYNCRATIC`** | 一線雲端巨頭 (Hyperscalers) 宣布將下半年資本支出由 +40% 下修至持平 | 供應鏈訂單能見度驟降，產業鏈上游單季營收與毛利增長腰斬 | 大客戶訂單集中度過高、重複下單 (Double Ordering) 庫存反噬 | `HIGH` |
| **`GEOPOLITICAL`** | 跨國主管機關頒布嚴格出口許可或外國投資審查管制 | 特定海外市場即刻斷供，全球供應鏈物流與重置成本暴增 | 單一區域營收敞口過大、關鍵代工產能過度集中 | `EXTREME_TAIL` |
| **`LIQUIDITY`** | 突發超預期利多協議，引發極度擁擠空頭倉位踩踏平倉 | 短線單日急拉 +15% ~ +25%，空方保證金被強制追繳 | 空頭部位過度擁擠、未預留左側軋空停損安全緩衝 | `HIGH` |

---

## 3. 架構整合與交互數據流 (Architectural Integration Flow)

```mermaid
sequenceDiagram
    autonumber
    participant Council as Council Swarm (Experts)
    participant A6 as CounterfactualReasoningService
    participant CIO as Chief Investment Officer (CIO)
    participant Execution as E1 SOR / Broker Execution

    Council->>Council: 專家完成多輪交互辯論，達成高度共識 (90% BUY NVDA)
    Council->>A6: POST /counterfactual/inoculate (Symbol=NVDA, Stance=BUY, Conviction=0.90)
    A6->>A6: 偵測多頭共識與半導體產業類別
    A6->>A6: 生成【宏觀利率反彈】、【巨頭砍單】與【出口管制】3 大反事實情境
    A6->>A6: 附加上 3 項 CIO 剛性防守查核清單 (Checkpoints)
    A6-->>CIO: 注入 Markdown 反事實審查卡片至 Prompt
    CIO->>CIO: 嚴格核對停損防線 (AVWAP支撐) 與部位安全折減 (0.25x Kelly)
    CIO->>Execution: 簽署附帶防守約束之終審投資決策
```

---

## 4. API 規格與請求範例 (RESTful API Specification)

### 4.1 端點資訊
- **URL**：`POST /api/v1/council/counterfactual/inoculate`
- **權限**：需通過認證使用者（自動解析租戶或 owner_id）

### 4.2 請求酬載範例 (Request Payload)
```json
{
  "symbol": "NVDA",
  "consensus_stance": "BUY",
  "conviction": 0.90,
  "sector": "Technology",
  "max_scenarios": 3
}
```

### 4.3 回應範例 (Response Payload)
```json
{
  "symbol": "NVDA",
  "consensus_stance": "BUY",
  "scenarios": [
    {
      "scenario_id": "CF_MACRO_RATES_NVDA",
      "title": "【宏觀反事實】基準利率與通膨再度抬頭 (Rates Rebound +50 bps)",
      "category": "MACRO",
      "shock_hypothesis": "假設美國核心 PCE 或 CPI 意外月增 0.5%，10年期公債殖利率短線急升 35~50 bps。",
      "assumed_market_impact": "長天期科技股折現率攀升，高本益比成長股面臨 -8% ~ -12% 估值倍數壓縮 (Multiple Compression)。",
      "targeted_vulnerabilities": [
        "估值倍數過度擴張 (P/E / EV/Sales 過高)",
        "市場完全 Price-in 降息預期之非對稱下行風險"
      ],
      "challenge_questions_for_experts": [
        "若估值下修 10%，NVDA 是否具備足夠的自由現金流與獲利護城河維持開倉？",
        "基本面專家：預估降息延後 6 個月，對該標的營收增長影響幅度為何？"
      ],
      "severity_level": "HIGH"
    }
  ],
  "cio_inoculation_prompt": "### 🔮 【A6 評議會反事實推理與情境壓力假設卡】(Counterfactual Stress Inoculation)\n**審查標的**：`NVDA` | **共識立場**：`BUY`\n> ⚠️ **審查指令**：在簽署最終裁決前，CIO 必須針對以下極端反事實情境進行抗跌防禦檢驗...",
  "required_defense_checkpoints": [
    "結構性停損防線檢驗",
    "尾部風險最大回撤承受度",
    "部位規模凱利係數防禦折減"
  ],
  "is_stress_tested": true,
  "evaluated_at": "2026-10-05T15:35:00Z"
}
```

---

## 5. 動態配置參數表 (Configuration Settings)

配置於 `config/settings_schema.yaml`，支援在線熱更新：

| 參數鍵值 | 類型 | 預設值 | 範圍 | 說明 |
| :--- | :---: | :---: | :---: | :--- |
| `council_counterfactual_enabled` | bool | `true` | - | 是否啟用評議會反事實推理與情境壓力假設生成 |
| `council_counterfactual_max_scenarios` | int | `3` | `[1, 6]` | 單次終審反事實情境最大生成數量 |
| `council_counterfactual_conviction_threshold` | float | `0.70` | `[0.50, 0.95]` | 強制觸發反事實壓力測試的共識置信度門檻（預設 0.70 即 70%） |

---

## 6. 測試覆蓋與品質驗證 (Test Coverage)

測試套件位於 `tests/unit/services/test_counterfactual_reasoning_service.py`，涵蓋 7 項核心場景：
1. **多頭共識情境生成測試 (`test_bullish_consensus_scenarios`)**：驗證科技股多頭共識自動涵蓋利率、Capex 與地緣政治壓力假說。
2. **空頭共識軋空防禦測試 (`test_bearish_consensus_scenarios`)**：驗證空方共識生成擁擠空頭軋空與業績轉向反事實假設。
3. **觀望共識踏空防禦測試 (`test_neutral_consensus_scenarios`)**：驗證震盪觀望標的生成單邊突破機會成本情境。
4. **產業類別動態適應測試 (`test_non_tech_consumer_scenarios`)**：非科技板塊自動適應為消費力道疲弱與毛利擠壓假說。
5. **情境數量上限約束測試 (`test_max_scenarios_limit`)**：驗證 `max_scenarios=1` 嚴格約束輸出長度。
6. **配置開關停用測試 (`test_disabled_counterfactual_service`)**：驗證停用時返回空情境與中性跳過標記。
7. **RESTful API 整合測試 (`test_api_counterfactual_inoculate_endpoint`)**：驗證 FastAPI 端點輸出結構與 Prompt 完整性。

執行完整品質守衛確認：
```bash
bash scripts/pre_push_check.sh
```
確保全項回歸測試通過、Bandit 靜態安全掃描零弱點、Wiki 文件超連結零斷鏈。
