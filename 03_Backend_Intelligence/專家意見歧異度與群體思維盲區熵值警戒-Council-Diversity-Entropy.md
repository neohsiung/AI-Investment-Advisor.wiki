# 專家意見歧異度與群體思維盲區熵值警戒 (Council Diversity Entropy & Groupthink Shielder, A4)

### 模組規格 (Module Specifications)
- **模組代號**：`A4`
- **所屬領域**：評議會群體智慧與反共振防護 (Council Swarm Diversity & Groupthink Shielder)
- **核心實作**：`src/services/council_diversity_entropy_service.py`
- **關聯服務**：
  - [[自適應評議會元學習閉環-Adaptive-Council-Meta-Learning|A1 自適應評議會元學習 (AdaptiveCouncilMetaLearningService)]]
  - [[在線認知盲區偵測與自動反省校準-Cognitive-Blindspot-Detector|A2 在線認知盲區偵測 (CognitiveBlindspotService)]]
  - [[評議會辯論歷史向量檢索與決策歸因知識庫-Council-Debate-Memory|A3 評議會辯論記憶知識庫 (CouncilDebateMemoryService)]]
  - [[投資組合自適應智慧聚合調度-Portfolio-Adaptive-Intelligence|D1 統一投組自適應智慧聚合 (PortfolioAdaptiveIntelligenceService)]]
- **API 路由**：`src/api/v1/endpoints/council.py` (`POST /api/v1/council/diversity/evaluate`)
- **配置架構**：`config/settings_schema.yaml` (`council_diversity_*`, `groupthink_*`)

---

## 1. 核心理念與設計背景 (Design Philosophy & Motivation)

在多智能體投資決策系統 (Multi-Agent Council Swarm) 中，群體智慧的優勢在於多維度視角的互相制衡（例如基本面質疑技術面超買、風控限制估值膨脹）。然而，大型語言模型 (LLM) 在面對高度共識的市場敘事（如強烈牛市動能或市場崩跌恐慌）時，極易陷入**「回音室效應 (Echo Chamber)」**與**「群體思維 (Groupthink)」**：
1. **多代理人同質化共振**：所有專家 Agent（Technical, Fundamental, Valuation, Sentiment 等）同時受市場主流情緒引導，出現壓倒性全員一致給出 100% BUY 或 100% SELL 的單邊狂熱。
2. **缺乏反面思維防護**：當共識過於一致時，決策者容易產生「過度自信 (Overconfidence Bias)」，忽視肥尾黑天鵝與潛在反轉風險，導致在市場高點建立過重倉位或在恐慌低點被洗出場。

**A4 專家意見歧異度與群體思維盲區熵值警戒 (Council Diversity Entropy & Groupthink Shielder)** 建立了資訊理論驅動的辯論多樣性監控網：
1. **香農多樣性熵值 (Shannon Diversity Entropy)**：定量測量專家投票立場的歧異程度，區分「健康充分的辯論」與「未經審查的盲目共識」。
2. **群體思維警戒 (Groupthink Warning)**：當多樣性熵值顯著低於閾值且單邊立場集中度超過 80% 時，自動亮起警報。
3. **魔鬼代言人強制反駁機制 (Devil's Advocate Inoculation)**：系統主動合成結構化的反向對立黑天鵝假設（如估值壓縮、宏觀收緊、擁擠交易踩踏），剛性注入至 CIO 終審 Prompt，要求主審明確提出防禦解答。
4. **部位安全折減 (Conviction Haircut)**：在確認出現群體思維時，自動對最終建議部位或信號置信度施加保護性折減（預設 25% 折減），杜絕高槓桿集中踩踏。

---

## 2. 數學模型與演算法原理 (Mathematical Formulation)

### 2.1 意見機率分佈 (Opinion Probability Distribution)

設評議會參與投票的專家 Agent 集合為 $\mathcal{E}$。每位專家 $e \in \mathcal{E}$ 給出投票立場 $v_e \in \{\text{BUY}, \text{HOLD}, \text{SELL}\}$，並具有其綜合權重：
$$W_e = w_e \times \max(0.1, \; c_e)$$
其中 $w_e$ 為專家先驗權重（可整合 A1 元學習權重），$c_e \in [0, 1]$ 為專家該次投票的信心度。

歸一化後之三項立場機率分佈 $P = [p_{\text{buy}}, p_{\text{hold}}, p_{\text{sell}}]$ 計算如下：

$$p_k = \frac{\sum_{e: v_e = k} W_e}{\sum_{e \in \mathcal{E}} W_e}, \quad k \in \{\text{BUY}, \text{HOLD}, \text{SELL}\}$$

滿足 $\sum_k p_k = 1.0$。

### 2.2 香農多樣性熵值 (Shannon Diversity Entropy)

依據資訊理論，三元立場之香農多樣性熵值為：

$$H(P) = - \sum_{k \in \{\text{BUY}, \text{HOLD}, \text{SELL}\}, \; p_k > 0} p_k \ln(p_k)$$

在三種立場完全等權分佈（$p_{\text{buy}} = p_{\text{hold}} = p_{\text{sell}} = \frac{1}{3}$）時，系統達到最大可能熵值：
$$H_{\max} = \ln(3) \approx 1.0986$$

由此定義**標準化多樣性熵值 (Normalized Diversity Entropy)**：

$$H_{\text{norm}} = \frac{H(P)}{\ln(3)} \in [0.0, \; 1.0]$$

- 當 $H_{\text{norm}} = 1.0$：意見完全平均分歧，辯論呈現最高多樣性。
- 當 $H_{\text{norm}} = 0.0$：全體專家意見單一極端同質化（例如 100% BUY）。

### 2.3 群體思維警戒等級狀態機 (Groupthink State Machine)

| 多樣性等級 (`diversity_level`) | 判定條件 | 辯論特徵 | 系統保護措施 |
| :--- | :--- | :---: | :--- |
| **`DIVERSE`** | $H_{\text{norm}} \ge 0.65$ | 充分辯論、視角互補 | 正常產出結論，無部位折減。 |
| **`MODERATE_CONSENSUS`** | $0.40 \le H_{\text{norm}} < 0.65$ | 溫和共識、具有收斂方向 | 正常產出結論，記錄日誌。 |
| **`GROUPTHINK_WARNING`** | $H_{\text{norm}} < 0.40$ 且 $\max_k(p_k) \ge 0.80$ | 極端同質化、回音室盲從 | 啟動魔鬼代言人反向審查；部位強制折減 25%。 |

### 2.4 魔鬼代言人反駁與部位折減

當觸發 `GROUPTHINK_WARNING` 時：
1. **生成反向質疑封包**：
   - 若壓倒性看多 ($\text{BUY} \ge 80\%$)：合成估值壓縮 (Multiple Contraction)、宏觀折現率上揚、擁擠交易 (Crowded Trade) 踩踏及供應鏈下行風險。
   - 若壓倒性看空 ($\text{SELL} \ge 80\%$)：合成軋空回補 (Short Squeeze)、估值過度悲觀修復及錯失複利風險。
2. **部位保守折減 (Conviction Haircut)**：
   $$\text{Conviction}_{\text{adjusted}} = \text{Conviction} \times (1.0 - \text{Haircut}_{\text{pct}})$$
   預設 $\text{Haircut}_{\text{pct}} = 0.25$（打七五折），防止高集中度過度自信。

---

## 3. 架構時序與協同流程 (Architecture Sequence)

```mermaid
sequenceDiagram
    autonumber
    actor Swarm as 評議會專家群 (Technical/Fundamental/Risk...)
    participant A4 as A4 多樣性熵值守衛 (CouncilDiversityService)
    participant CIO as CIO 主審決策 (CIO Final Arbitrator)
    participant D1 as D1 投組自適應調度 (AdaptiveOrchestrator)

    Swarm->>A4: 提交專家投票與理由 evaluate_diversity(votes)
    A4->>A4: 計算加權分佈 P 與標準化熵值 H_norm
    alt H_norm < 0.40 且 Dominant >= 80% (GROUPTHINK_WARNING)
        A4->>A4: 合成魔鬼代言人封包 (Devil's Advocate Challenges)
        A4->>A4: 計算部位保護折減 (Haircut = 25%)
        A4-->>CIO: 剛性注入反面論證與審查檢查點 inject_into_prompt()
        CIO->>CIO: 終審必須逐項回應 4 大反向黑天鵝風險
    else H_norm >= 0.40 (DIVERSE / MODERATE)
        A4-->>CIO: 正常傳遞辯論紀錄
    end

    CIO-->>D1: 輸出裁決信號 (折減後之部位大小與風控防線)
```

---

## 4. API 端點規範 (API Specifications)

### 4.1 評估專家意見歧異度與群體思維
- **端點路徑**：`POST /api/v1/council/diversity/evaluate`
- **請求格式**：

```json
{
  "symbol": "NVDA",
  "votes": [
    {
      "agent_name": "Technical",
      "stance": "BUY",
      "weight": 1.0,
      "confidence": 0.95,
      "rationale": "Breakout above 20MA with strong volume."
    },
    {
      "agent_name": "Fundamental",
      "stance": "BUY",
      "weight": 1.0,
      "confidence": 0.90,
      "rationale": "Data center revenue beats expectations."
    },
    {
      "agent_name": "Valuation",
      "stance": "BUY",
      "weight": 1.0,
      "confidence": 0.85,
      "rationale": "PEG ratio reasonable under current guidance."
    },
    {
      "agent_name": "Sentiment",
      "stance": "BUY",
      "weight": 1.0,
      "confidence": 0.90,
      "rationale": "Institutional buying momentum remains high."
    }
  ]
}
```

- **響應格式**：

```json
{
  "symbol": "NVDA",
  "shannon_entropy": 0.0,
  "normalized_entropy": 0.0,
  "distribution": {
    "BUY": 1.0,
    "HOLD": 0.0,
    "SELL": 0.0
  },
  "dominant_stance": "BUY",
  "dominant_ratio": 1.0,
  "diversity_level": "GROUPTHINK_WARNING",
  "groupthink_detected": true,
  "recommended_haircut_pct": 0.25,
  "devils_advocate_challenge": {
    "dominant_stance": "BUY",
    "challenge_headline": "🚨 群體思維警戒：評議會壓倒性一面倒看多 NVDA，啟動魔鬼代言人強制反向審查",
    "counter_arguments": [
      "【估值與多重擴張頂點】市場對 NVDA 的樂觀預期可能已完全 Price-in，面臨估值壓縮風險。",
      "【宏觀流動性背離】若基準利率或央行流動性邊際收緊，現金流折現將面臨重挫。",
      "【過度擁擠交易】所有專家一致看多常為散戶狂熱或主力出貨陷阱，短期稍有利空將爆發踩踏。",
      "【非對稱下行風險】極端看多情緒忽視了供應鏈突發斷鏈或地緣監管衝擊之肥尾情境。"
    ],
    "required_checkpoints": [
      "要求 CIO 確認：若隔夜下跌 10%，是否有明確結構性止損方案？",
      "要求 Risk Agent 重新評估最大可能實施缺口損失。",
      "要求強制執行 25% 建議部位保守折減 (Conviction Haircut)。"
    ]
  },
  "details": {
    "agent_count": 4,
    "max_possible_entropy": 1.0986
  },
  "timestamp": "2026-10-04T14:15:00Z"
}
```

---

## 5. 動態配置參數表 (Configuration Settings)

配置於 `config/settings_schema.yaml`，支援零重啟動態熱更新：

| 參數鍵值 | 類型 | 預設值 | 範圍 | 說明 |
| :--- | :---: | :---: | :---: | :--- |
| `council_diversity_enabled` | bool | `true` | - | 是否啟用評議會多樣性熵值與群體思維守衛 |
| `groupthink_entropy_threshold` | float | `0.40` | `[0.10, 0.80]` | 觸發群體思維警戒的標準化熵值門檻 |
| `groupthink_dominant_ratio_threshold` | float | `0.80` | `[0.50, 0.99]` | 觸發群體思維的多數立場集中度門檻 |
| `groupthink_haircut_pct` | float | `0.25` | `[0.05, 0.60]` | 觸發群體思維時的部位或信心度強制安全折減率 |

---

## 6. 測試覆蓋與品質驗證 (Test Coverage)

本服務具備完整單元測試，檔案路徑為 `tests/unit/services/test_council_diversity_entropy_service.py`：
1. **完全均衡分佈測試 (`test_perfectly_balanced_diversity`)**：驗證三元均勻投票時 $H_{\text{norm}} = 1.0$，等級為 `DIVERSE`，零折減。
2. **極端一面倒看多測試 (`test_extreme_bullish_groupthink_warning`)**：驗證 100% BUY 時 $H_{\text{norm}} = 0.0$，精確觸發 `GROUPTHINK_WARNING`、生成多頭反駁卡並適用 25% 折減。
3. **極端一面倒恐慌看空測試 (`test_extreme_bearish_groupthink_warning`)**：驗證 100% SELL 時觸發空頭反駁卡（軋空風險與恐慌錯殺）。
4. **溫和共識測試 (`test_moderate_consensus`)**：驗證 60% BUY / 40% HOLD 落在 `MODERATE_CONSENSUS`，不觸發警報。
5. **魔鬼代言人 Prompt 注入測試 (`test_devils_advocate_prompt_injection`)**：驗證格式化文字精確附加於 CIO 終審 Prompt。
6. **部位置信度折減計算測試 (`test_conviction_haircut`)**：驗證在警報狀態下 0.80 置信度準確折減為 0.60。
7. **API 端點函數整合測試 (`test_api_endpoint_flow`)**：驗證 FastAPI 端點在輸入 Agent 投票後成功輸出正確結構體。

執行品質守衛驗證：
```bash
bash scripts/pre_push_check.sh
```
確保全項回歸測試通過、Bandit 靜態安全掃描零弱點、Wiki 文件超連結零斷鏈。
