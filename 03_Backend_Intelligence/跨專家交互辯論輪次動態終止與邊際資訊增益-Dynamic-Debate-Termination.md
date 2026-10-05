# 跨專家交互辯論輪次動態終止與邊際資訊增益 (Dynamic Debate Termination & Marginal Information Gain, A5)

### 模組規格 (Module Specifications)
- **模組代號**：`A5`
- **所屬領域**：評議會智慧與動態對話調度 (Council Swarm Intelligence & Dynamic Debate Orchestration)
- **核心實作**：`src/services/dynamic_debate_termination_service.py`
- **資料模型**：`src/api/v1/schemas/debate_termination_schemas.py`
- **關聯服務**：
  - [[專家意見歧異度與群體思維盲區熵值警戒-Council-Diversity-Entropy|A4 評議會多樣性熵值與群體思維守衛 (CouncilDiversityEntropyService)]]
  - [[評議會辯論歷史向量檢索與決策歸因知識庫-Council-Debate-Memory|A3 評議會辯論記憶知識庫 (CouncilDebateMemoryService)]]
  - [[在線認知盲區偵測與自動反省校準-Cognitive-Blindspot-Detector|A2 在線認知盲區偵測 (CognitiveBlindspotService)]]
  - [[自適應評議會元學習閉環-Adaptive-Council-Meta-Learning|A1 自適應評議會元學習 (AdaptiveCouncilMetaLearningService)]]
  - [[統一投組自適應智慧聚合服務-Portfolio-Adaptive-Intelligence|D1 統一投組自適應智慧聚合 (PortfolioAdaptiveIntelligenceService)]]
- **API 路由**：`src/api/v1/endpoints/council.py` (`POST /api/v1/council/debate/terminate-check`)
- **配置架構**：`config/settings_schema.yaml` (`debate_termination_enabled`, `debate_min_rounds`, `debate_max_rounds`, `debate_marginal_info_gain_threshold`, `debate_argument_similarity_threshold`)

---

## 1. 核心理念與設計背景 (Design Philosophy & Motivation)

在多代理人架構 (Multi-Agent Council Swarm) 中，跨專家多輪交互辯論（Multi-Turn Swarm Debate）是達成深思熟慮投資決策的核心環節。然而，在傳統固定的辯論輪次設計下（例如固定執行 4~5 輪），系統面臨兩大核心瓶頸：
1. **無效循環與資源浪費**：多數情況下，專家群在第 2~3 輪便已充分交換關鍵證據並達成共識。後續輪次往往只是在換句話說重複相同論據，導致大量無謂的 Token 消耗（每輪每位專家約 750 tokens）與漫長的推理延遲（每輪約 4.5 秒）。
2. **無解僵局死鎖 (Deadlock)**：當專家對立立場（如多空 50/50 分裂）高度僵持且均無法提出新論據時，繼續空轉無法自發化解矛盾，應儘早將爭端升級至首席投資長 (CIO) 進行最終裁決。

**A5 跨專家交互辯論輪次動態終止與邊際資訊增益 (Dynamic Debate Termination & Marginal Information Gain)** 建立了一套基於資訊理論與自然語言微結構的在線動態收斂判定引擎：
- **雙語語意相似度衡量**：以中英雙語 N-gram Sørensen–Dice 系數即時精算前後輪次論據重複度。
- **邊際資訊增益精算 ($\Delta I$)**：結合論點新穎度與專家立場轉變度，量化當前辯論輪次帶來的邊際認知增量。
- **四級決策狀態機**：動態判定持續辯論、共識提早終止、僵局升級終止或達到硬上限。
- **即時效能與成本節省估算**：即時計算提早終止所節約的 LLM Token 數與 API 等待延遲。

---

## 2. 數學模型與演算法原理 (Mathematical Formulation)

### 2.1 雙語論點語意相似度 (Bilingual Argument Similarity)

設輪次 $r-1$ 與輪次 $r$ 中共同參與的專家集合為 $\mathcal{E}_{\text{common}}$。針對任一專家 $e \in \mathcal{E}_{\text{common}}$，提取其在前後輪發言之論述正文與關鍵論點，構建雙語詞元集合：
- **英文與數字**：提取全小寫單詞詞元 ($w \in \mathcal{T}_{\text{en}}$)。
- **CJK 繁體/簡體中文**：提取單字元 Unigrams 與雙字元 Bigrams ($c \in \mathcal{T}_{\text{cjk}}$)。

令 $A_e, B_e$ 分別為前後兩輪提取的詞元集合。為避免長短句在 Jaccard 聯集計算中的過度稀釋，採用 **Sørensen–Dice 相似度**：

$$S_e(A_e, B_e) = \frac{2 |A_e \cap B_e|}{|A_e| + |B_e|}$$

全體專家的平均輪次語意相似度為：

$$\bar{S}_{\text{semantic}} = \frac{1}{|\mathcal{E}_{\text{common}}|} \sum_{e \in \mathcal{E}_{\text{common}}} S_e(A_e, B_e)$$

### 2.2 專家立場轉變度 (Stance Drift Quantification)

量化專家在辯論過程中是否發生立場鬆動或讓步：

$$\Delta \text{Stance}_e = 0.70 \cdot \mathbb{I}(v_e^{(r-1)} \neq v_e^{(r)}) + 0.30 \cdot \min(1.0, |c_e^{(r-1)} - c_e^{(r)}|)$$

其中 $v_e \in \{\text{BUY}, \text{HOLD}, \text{SELL}\}$ 為投票立場，$c_e \in [0.0, 1.0]$ 為專家置信度。全體平均立場轉變度為：

$$\Delta \text{Stance} = \frac{1}{|\mathcal{E}_{\text{common}}|} \sum_{e \in \mathcal{E}_{\text{common}}} \Delta \text{Stance}_e$$

### 2.3 邊際資訊增益 (Marginal Information Gain, $\Delta I$)

結合論述新穎度 ($1 - \bar{S}_{\text{semantic}}$) 與立場轉變幅度，定義當前輪次的邊際資訊增益 $\Delta I \in [0.0, 1.0]$：

$$\Delta I = \max\Big(0.0, \; \min\big(1.0, \; 0.60 \cdot (1 - \bar{S}_{\text{semantic}}) + 0.40 \cdot \min(1.0, 2.0 \cdot \Delta \text{Stance})\big)\Big)$$

- 當專家提出嶄新論據或立場發生顯著轉向時，$\Delta I$ 顯著上升。
- 當專家重複前一輪論點且立場固化時，$\Delta I \to 0$。

### 2.4 四級決策狀態機 (Decision State Machine)

```mermaid
stateDiagram-v2
    [*] --> RoundCheck
    RoundCheck --> CONTINUE_DEBATE: round_num < min_rounds
    RoundCheck --> MAX_ROUNDS_REACHED: round_num >= max_rounds
    RoundCheck --> DisabledCheck: min_rounds <= round_num < max_rounds
    DisabledCheck --> CONTINUE_DEBATE: is_enabled == False
    DisabledCheck --> EvaluateInfoGain: is_enabled == True
    
    EvaluateInfoGain --> CONTINUE_DEBATE: info_gain >= threshold OR sim < threshold
    EvaluateInfoGain --> ConvergenceCheck: info_gain < threshold AND sim >= threshold
    
    ConvergenceCheck --> CONVERGED_TERMINATION: dominant_ratio >= 0.65 OR 全員一致
    ConvergenceCheck --> DEADLOCK_TERMINATION: dominant_ratio < 0.65 (50/50 僵持)
```

| 決策狀態 (`decision`) | 判定條件 | 系統行為 |
| :--- | :--- | :--- |
| **`CONTINUE_DEBATE`** | $\text{round} < \text{min\_rounds}$，或 $\Delta I \ge 0.12$，或 $\bar{S}_{\text{semantic}} < 0.85$ | 資訊增益充沛或尚未達最低辯論門檻，排程進入下一輪辯論。 |
| **`CONVERGED_TERMINATION`** | $\Delta I < 0.12$ 且 $\bar{S}_{\text{semantic}} \ge 0.85$，且多數立場集中度 $\ge 65\%$ | 專家論述與立場已高度收斂共識，提前終止辯論並交付裁決。 |
| **`DEADLOCK_TERMINATION`** | $\Delta I < 0.12$ 且 $\bar{S}_{\text{semantic}} \ge 0.85$，但多數立場集中度 $< 65\%$ | 各方堅持原論點互不讓步陷入死鎖，提前升級至 CIO 仲裁裁決。 |
| **`MAX_ROUNDS_REACHED`** | $\text{round} \ge \text{max\_rounds}$ | 達到硬性最高輪次上限（預設 5 輪），剛性終止辯論。 |

### 2.5 資源節省精算 (Token & Latency Savings)

提早終止時，系統即時精算剩餘輪次所省下的開銷：

$$\text{Rounds}_{\text{saved}} = \max(0, \; \text{MaxRounds} - \text{CurrentRound})$$
$$\text{Tokens}_{\text{saved}} = \text{Rounds}_{\text{saved}} \times |\mathcal{E}| \times 750$$
$$\text{Latency}_{\text{saved}} = \text{Rounds}_{\text{saved}} \times 4.5 \text{ 秒}$$

---

## 3. 架構整合與交互數據流 (Architectural Integration Flow)

```mermaid
sequenceDiagram
    autonumber
    participant Council as Council Orchestrator
    participant Agents as Swarm Experts (4 Agents)
    participant A5 as DynamicDebateTerminationService
    participant CIO as Chief Investment Officer (CIO)

    Note over Council,Agents: 輪次 1 完成，進入輪次 2
    Agents->>Council: 提交第 2 輪專家論據與投票立場
    Council->>A5: POST /terminate-check (history_rounds=[R1, R2])
    A5->>A5: 計算雙語 Dice 相似度 (0.88) & 邊際增益 ΔI (0.072)
    alt 達成共識 (dominant_ratio >= 0.65)
        A5-->>Council: CONVERGED_TERMINATION (省 3 輪, 9,000 tokens, 13.5s)
        Council->>CIO: 提早總結共識論據，產出最終投資決策
    else 多空僵持死鎖 (50/50 對立)
        A5-->>Council: DEADLOCK_TERMINATION (省 3 輪, 升級 CIO 終審)
        Council->>CIO: 提交死鎖矛盾摘要，由 CIO 強制行使仲裁
    else 資訊增益充沛 (ΔI >= 0.12)
        A5-->>Council: CONTINUE_DEBATE
        Council->>Agents: 發動第 3 輪交叉質詢辯論
    end
```

---

## 4. API 規格與請求範例 (RESTful API Specification)

### 4.1 端點資訊
- **URL**：`POST /api/v1/council/debate/terminate-check`
- **權限**：需通過認證使用者（自動解析租戶或 owner_id）

### 4.2 請求酬載範例 (Request Payload)
```json
{
  "symbol": "AAPL",
  "history_rounds": [
    {
      "round_number": 1,
      "turns": [
        {
          "agent_name": "Technical",
          "stance": "BUY",
          "confidence": 0.85,
          "arguments": "日線突破杯柄型態頸線，成交量放大 1.8 倍。",
          "key_points": ["杯柄突破", "量能充足"]
        },
        {
          "agent_name": "Fundamental",
          "stance": "BUY",
          "confidence": 0.80,
          "arguments": "服務營收連續四季創歷史新高，毛利率擴張至 46%。",
          "key_points": ["服務營收創高", "毛利率擴張"]
        }
      ]
    },
    {
      "round_number": 2,
      "turns": [
        {
          "agent_name": "Technical",
          "stance": "BUY",
          "confidence": 0.85,
          "arguments": "日線突破杯柄型態頸線，成交量放大 1.8 倍，技術面維持看多。",
          "key_points": ["杯柄突破", "量能充足"]
        },
        {
          "agent_name": "Fundamental",
          "stance": "BUY",
          "confidence": 0.80,
          "arguments": "服務營收連續四季創歷史新高，毛利率擴張至 46%，維持買入立場。",
          "key_points": ["服務營收創高", "毛利率擴張"]
        }
      ]
    }
  ]
}
```

### 4.3 回應範例 (Response Payload)
```json
{
  "round_number": 2,
  "decision": "CONVERGED_TERMINATION",
  "marginal_info_gain": 0.081,
  "semantic_similarity": 0.865,
  "stance_drift": 0.0,
  "estimated_tokens_saved": 4500,
  "estimated_latency_saved_seconds": 13.5,
  "rationale": "Arguments converged (Sim=0.87 >= 0.85, InfoGain=0.081 < 0.120). Solidified consensus achieved early at round 2.",
  "evaluated_at": "2026-10-05T08:25:00Z"
}
```

---

## 5. 動態配置參數表 (Configuration Settings)

配置於 `config/settings_schema.yaml`，支援在線熱更新：

| 參數鍵值 | 類型 | 預設值 | 範圍 | 說明 |
| :--- | :---: | :---: | :---: | :--- |
| `debate_termination_enabled` | bool | `true` | - | 是否啟用評議會動態終止與邊際資訊增益計算 |
| `debate_min_rounds` | int | `2` | `[1, 5]` | 辯論允許提早終止的最低輪次（防止辯論未充分展開即結束） |
| `debate_max_rounds` | int | `5` | `[2, 10]` | 評議會辯論硬性上限輪次（達此輪次必強制結束） |
| `debate_marginal_info_gain_threshold` | float | `0.12` | `[0.01, 0.50]` | 邊際資訊增益終止門檻（低於此值且論點相似度高時觸發終止） |
| `debate_argument_similarity_threshold` | float | `0.85` | `[0.50, 0.99]` | 前後輪論點語意相似度門檻（高於此值視為論點重複無新意） |

---

## 6. 測試覆蓋與品質驗證 (Test Coverage)

測試套件位於 `tests/unit/services/test_dynamic_debate_termination_service.py`，涵蓋 8 項核心場景：
1. **最低輪次防禦測試 (`test_termination_below_min_rounds`)**：第 1 輪即使完全重複，亦不允許提前終止，維持 `CONTINUE_DEBATE`。
2. **共識收斂提前終止測試 (`test_converged_termination`)**：前後輪論點高度重複且立場一致時，精確觸發 `CONVERGED_TERMINATION`，並正確精算省下的 Token 與秒數。
3. **高資訊增益持續辯論測試 (`test_continue_debate_on_high_marginal_gain`)**：專家提出新利多或新風險論據時，$\Delta I \ge 0.12$，維持 `CONTINUE_DEBATE`。
4. **僵局死鎖升級測試 (`test_deadlock_termination`)**：多空 50/50 僵持且雙方固化不讓步，精確判定 `DEADLOCK_TERMINATION`，果斷升級 CIO。
5. **硬性輪次上限測試 (`test_max_rounds_reached`)**：達到第 5 輪時，剛性返回 `MAX_ROUNDS_REACHED`。
6. **配置開關停用測試 (`test_disabled_mode`)**：當 `debate_termination_enabled=False` 時，維持 `CONTINUE_DEBATE`。
7. **雙語字詞元相似度測試 (`test_text_similarity_bilingual`)**：繁中與英文混合文本準確提取 Unigram/Bigram，計算 Dice 相似度。
8. **RESTful API 整合測試 (`test_api_terminate_check_endpoint`)**：驗證 FastAPI 端點輸入輸出的結構完整性與精準判定。

執行完整品質守衛確認：
```bash
bash scripts/pre_push_check.sh
```
確保全項回歸測試通過、Bandit 靜態安全掃描零弱點、Wiki 文件超連結零斷鏈。
