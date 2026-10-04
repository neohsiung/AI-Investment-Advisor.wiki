# 評議會辯論歷史向量檢索與決策歸因知識庫 (Council Debate Memory & Vector Retrieval)

> **系統版本**：v9.12  
> **核心模組**：`CouncilDebateMemoryService` (A3 Engine)  
> **關聯服務**：`CouncilService`, `AlchemyVectorRepository`, `decision_outcomes`, `council_minutes`

---

## 1. 架構概述與設計目標

在多代理人投資評議會（Agent Council）運作中，各專家 Agent（如 Macro, Fundamental, Momentum, Risk 等）與 CIO 過去曾就各類市況進行深入辯論並達成投資共識。然而，若歷史辯論紀要僅停留於事後查閱的「靜態文字」，評議會便無法自過往的決策勝敗中汲取智慧。

**評議會辯論歷史向量檢索與決策歸因知識庫 (A3 Engine)** 構建了一個高信號、情境感知的情節記憶（Episodic Contextual Memory）檢索系統：
1. **語意向量與事後超額歸因在線打通**：將歷史評議會紀要（`council_minutes`）與事後真實結算的投資績效、超額報酬 Alpha 及覆盤教訓（`decision_outcomes`）在線關聯。
2. **多因子複合重排（Multi-Factor Re-Ranking）**：結合語意嵌入向量相似度（Cosine Similarity）、時間半衰期衰減（Recency Decay）、事後歸因信賴加權（Attribution Bonus）以及標的代號匹配加權，精準過濾出具備高借鑑價值的經典前例。
3. **提示詞結構化合成與終審注入**：將歷史前例之議題背景、歷史共識裁決、真實實現報酬、基準 Alpha 及血淚經驗教訓，合成結構化 Markdown 區塊，注入評議會專家系統提示詞與 CIO 終審裁決流程。
4. **離線安全降級與多租戶防護**：嵌入模型服務不可用時自動降級至 PostgreSQL 全文檢索；全流程嚴格綁定 `user_id` 租戶隔離，確保前例絕不跨租戶外洩。

```mermaid
flowchart TD
    A["評議會開啟新議題 (Topic & Market Context)"] --> B["語意向量嵌入 (nomic-embed-text 768-dim)"]
    B -->|向量嵌入成功| C["pgvector 餘弦相似度候選檢索"]
    B -->|嵌入離線/降級| D["PostgreSQL 全文檢索 (plainto_tsquery)"]
    C --> E["提取候選會議 session_ids"]
    D --> E
    E --> F["批次聯查 decision_outcomes (實現報酬/Alpha/覆盤教訓)"]
    F --> G["多因子複合排序評分 (Score = 0.50 Sim + 0.20 Recency + 0.30 Attribution)"]
    G --> H["前例提示詞合成器 (Synthesize Prompt Block)"]
    H --> I["注入 10 專家 Agent System Prompt & CIO 終審裁決"]
    I --> J["評議會形成兼具歷史借鑑之高階共識"]
```

---

## 2. 零遷移架構設計 (Zero-Migration Database Design)

本架構充分復用系統既有資料庫綱要，完全無需執行 Alembic DDL 資料庫遷移：

| 資料表 | 關鍵欄位 | 說明 |
| :--- | :--- | :--- |
| `council_minutes` | `id`, `session_id`, `user_id`, `topic`, `consensus`, `transcript`, `embedding`, `created_at` | 儲存會議完整紀要、共識及 768 維 pgvector 向量嵌入。 |
| `decision_outcomes` | `id`, `session_id`, `user_id`, `ticker`, `signal`, `realized_return_pct`, `alpha_pct`, `lesson`, `resolved_at` | 儲存真實事後結算表現、基準超額報酬及因果經驗教訓。 |

兩表原生具備 `session_id` 關聯鍵，檢索引擎可於記憶體中實施高效率批次關聯，兼具極速查詢性能與零停機風險。

---

## 3. 多因子複合重排演算法 (Multi-Factor Re-Ranking)

傳統語意檢索僅依據文字向量距離排序，容易召回「語意相似但無事後結果驗證」或「年代久遠已失效」的無效先例。A3 引擎實施多因子動態評分模型：

$$\text{RelevanceScore} = 0.50 \times \text{Similarity} + 0.20 \times \text{Recency} + 0.30 \times \text{AttributionBonus} + \text{TickerBonus}$$

其中：
- **語意相似度 ($\text{Similarity}$)**：查詢議題與歷史紀要之餘弦相似度（$\in [0, 1]$）。
- **時間衰減係數 ($\text{Recency}$)**：採用 30 天半衰期之指數衰減函數：
  $$\text{Recency} = \exp\left(-\frac{\Delta t_{\text{days}}}{30}\right)$$
- **事後歸因加權 ($\text{AttributionBonus}$)**：
  - 若前例關聯之決策已結算（`resolved_at IS NOT NULL`），基礎得分為 $1.0$；
  - 若決策產生極大超額報酬或嚴重回撤（$|\text{Alpha}| > 5.0\%$），額外追加 $+0.5$ 放大權重，確保極端市場教訓優先呈現。
- **標的匹配增益 ($\text{TickerBonus}$)**：若當前分析標的直接命中歷史前例議題，額外給予 $+0.20$ 權重加成。

---

## 4. 提示詞結構化合成範例

檢索出的 Top-K 前例會被合成為標準 Markdown 區塊，直接注入評議會決策提示詞：

```markdown
### 🏛️ 評議會歷史相似辯論前例與事後歸因 (Council Debate Precedents & Attribution):
- 【先例 #1】議題: "NVDA AI chip momentum and valuation" (2026-08-15, 關聯度: 0.94):
  * 歷史共識裁決: Consensus was to BUY NVDA with 3% allocation on data center guidance.
  * 事後結算表現: [NVDA] 訊號=BUY, 實現報酬=+14.50%, 基準超額 Alpha=+10.30%
  * 事後經驗教訓: "Strong demand validated thesis despite high multiple; scale-in strategy protected drawdowns."
- 【先例 #2】議題: "Semiconductor margin compression" (2026-07-10, 關聯度: 0.78):
  * 歷史共識裁決: Hold position without trimming.
  * 事後結算表現: [AMD] 訊號=HOLD, 實現報酬=-4.20%, 基準超額 Alpha=-6.10%
  * 事後經驗教訓: "Ignored channel inventory buildup; should have set strict trailing stops."
```

---

## 5. RESTful API 介面規範

### 5.1 向量前例語意檢索
- **端點**：`POST /api/v1/council/memory/search`
- **速率限制**：20 次 / 分鐘

#### Request Body
```json
{
  "query": "半導體庫存週期與高估值修正",
  "ticker": "NVDA",
  "min_alpha": 2.0,
  "limit": 3
}
```

#### Response (200 OK)
```json
{
  "status": "success",
  "query": "半導體庫存週期與高估值修正",
  "total_found": 1,
  "synthesized_prompt_context": "### 🏛️ 評議會歷史相似辯論前例與事後歸因...",
  "precedents": [
    {
      "minute_id": "min-uuid-1",
      "session_id": "sess-uuid-1",
      "topic": "NVDA AI chip momentum and valuation",
      "consensus": "Consensus was to BUY NVDA...",
      "created_at": "2026-08-15T12:00:00Z",
      "similarity": 0.88,
      "relevance_score": 0.94,
      "has_attribution": true,
      "avg_alpha_pct": 10.3,
      "outcomes": [
        {
          "outcome_id": "out-uuid-1",
          "ticker": "NVDA",
          "agent_name": "CIO",
          "signal": "BUY",
          "realized_return_pct": 14.5,
          "benchmark_return_pct": 4.2,
          "alpha_pct": 10.3,
          "lesson": "Strong demand validated thesis despite high multiple.",
          "resolved_at": "2026-09-01T00:00:00Z"
        }
      ],
      "participants": "Fundamental, Momentum, Risk"
    }
  ]
}
```

### 5.2 辯論完整明細查詢
- **端點**：`GET /api/v1/council/memory/{session_id}`
- **功能**：獲取特定會議之完整辯論逐字稿、共識及所有關聯之決策結算明細。

---

## 6. 動態系統設定登錄 (`config/settings_schema.yaml`)

| 設定鍵 | 類型 | 預設值 | 說明 |
| :--- | :---: | :---: | :--- |
| `council_memory_retrieval_enabled` | bool | `true` | 是否啟用評議會歷史前例向量檢索與提示詞注入開關。 |
| `council_memory_similarity_threshold` | float | `0.60` | pgvector 餘弦相似度最低篩選門檻（範圍 0.10 ~ 0.99）。 |
| `council_memory_top_k` | int | `3` | 注入評議會專家與 CIO 上下文之歷史相似前例數量上限（範圍 1 ~ 10）。 |

---

## 7. 守衛原則與安全防護

1. **嚴格租戶隔離（Multi-Tenant Scope）**：所有向量檢索與 SQL 查詢均強制過濾 `user_id = :uid`，嚴禁任何跨租戶前例檢索或資訊洩漏。
2. **無阻塞非關鍵路徑（Non-Blocking Execution）**：記憶檢索與提示詞合成皆包裹於 `try-except` 防護罩中，任何檢索異常或網路波動均優雅降級為空前例，評議會決策流程絕不中斷。
3. **嵌入模型故障自癒（Fail-Safe Downgrade）**：當 `nomic-embed-text` 嵌入模型服務出現連線異常時，系統自動切換至 PostgreSQL 本地全文檢索（Full-Text Search），維持前例檢索功能正常運作。
