---
title: ADR-008 條件裁決引擎架構 (Reflex-Arbiter Architecture)
description: 架構決策紀錄 (ADR-008)：引入 Jev 條件裁決引擎與防腐層架構，實現微秒級決策與雙層降級。
tags: [adr, architecture, reflex, jev, arbiter, decision-engine]
---

# 架構決策紀錄 (ADR-008)：引入 Jev 條件裁決引擎與防腐層架構

> **導航跳轉 (Navigation)**: [Wiki 首頁 (Home)](../../Home.md) | [條件裁決引擎 PRD](../../00_Product_Strategy/條件裁決引擎產品規格-PRD-Reflex-Arbiter.md) | [專案輪廓](../專案輪廓-Project-Profile.md)

### 版本紀錄 (Version History)
| 日期 (Date) | 版本 (Version) | 變更說明 (Description) | 作者 (Author) |
| :--- | :--- | :--- | :--- |
| 2026-09-20 | v1.1.0 | 整併至 Wiki 架構提案目錄，標準化雙語標記與雙向索引 | Antigravity |
| 2026-09-20 | v1.0.0 | 初版 ADR-008 決策通過 | Architect Team |

---

### 角色導引 (Persona Guide)
- **目標受眾 (Target Audience)**: 🏛️ **系統架構師 (System Architect)**
- **閱讀時間 (Reading Time)**: 約 4 分鐘 (Approx. 4 mins)
- **文件目的 (Purpose)**: 說明引入非自回歸條件裁決引擎之架構動機、Clean Architecture 防腐層 (ACL) 設計與雙層容錯降級機制。

---

## 🇹🇼 繁體中文 (Traditional Chinese)

### 1. 背景與問題陳述 (Context)
在微決策場景（意圖路由、哨兵事件分級、狀態機終止判定）中，傳統自回歸 LLM 面臨：
1. **生成延遲過高**：Token-by-token 逐字生成需耗時 1.5s ~ 24s，無法應對突發市場崩盤。
2. **Schema 幻覺**：依賴正則解析 Markdown/JSON 脆弱且侵入業務邏輯。
3. **機率未校準**：傳統 LLM 無法提供精準可信的機率分數 (Calibrated Probabilities)。

### 2. 架構決策與防腐層設計 (Decision & Architecture)

引進 **TypeSafe Jev 1.13**，並於應用層建立 **`ArbiterClient` 防腐層 (Anti-Corruption Layer)**：

```mermaid
classDiagram
    direction TB
    class IDecisionEngine {
        <<interface>>
        +evaluate("request: DecisionRequest))") DecisionResponse
    }
    class ISanitizer {
        <<interface>>
        +sanitize("raw_state: dict))") dict
    }
    class HighAssuranceSanitizer {
        +sanitize("raw_state: dict))") dict
    }
    class ZeroKnowledgeAuditor {
        +record_decision(...) str
    }
    class ArbiterClient {
        -litellm_base_url: str
        +decide(domain, state, question_key, question_spec, ...) ArbiterDecision
    }

    ISanitizer <|.. HighAssuranceSanitizer
    ArbiterClient --> ISanitizer : 依賴抽象 (DIP)
    ArbiterClient --> ZeroKnowledgeAuditor : 稽核存證
    ArbiterClient --> IDecisionEngine : 條件裁決
```

#### 關鍵設計要點：
1. **DIP (依賴反轉) 與 SRP (單一職責)**：業務代理人僅依賴 `ArbiterClient`，不直接調用外部 API。
2. **雙層降級職責分離**：
   - *傳輸層 (LiteLLM)*：處理網路逾時 (800ms)、HTTP 5xx、Rate Limit。
   - *語意層 (ArbiterClient)*：處理校準機率低於閾值問題，自動包裝 Prompt 喚醒 System 2 慢思 (GLM-5.2) 覆核。

### 3. 系統互動循序圖 (Sequence Flow)

```mermaid
sequenceDiagram
    autonumber
    actor Caller as SentinelAgent / SkillRouter
    participant ACL as ArbiterClient (防腐層)
    participant SAN as HighAssuranceSanitizer
    participant LLM as LiteLLM Proxy (/decisions/v1)
    participant JEV as OpenRouter (Jev 1.13)
    participant S2 as System 2 (GLM-5.2)
    participant AUD as ZeroKnowledgeAuditor

    Caller->>ACL: decide(state, question_spec, threshold=0.92)
    ACL->>SAN: sanitize(state) [去個資 / 特徵化]
    SAN-->>ACL: sanitized_state
    
    ACL->>LLM: POST /decisions/v1 (Jev 1.13)
    LLM->>JEV: 轉發並注入金鑰 (ZDR 隱私標頭)
    JEV-->>LLM: 結果 (Answer + Calibrated Confidence)
    LLM-->>ACL: Decision Payload

    alt 置信度 >= 0.92
        ACL->>AUD: record_decision(SHA256 Hash)
        ACL-->>Caller: ArbiterDecision(choice, is_escalated=False)
    else 置信度 < 0.92 或 逾時熔斷
        ACL->>S2: chat(system2_fallback_prompt)
        S2-->>ACL: 深度推理結果
        ACL->>AUD: record_decision(SHA256 Hash, escalated=True)
        ACL-->>Caller: ArbiterDecision(choice, is_escalated=True)
    end
```

### 4. 議題 $\times$ 模型階層認知路由標準矩陣 (Issue-to-Tier Routing Matrix)

為解決常態高頻微決策調用大模型的成本與延遲問題，系統建立 `CognitiveRoutingService`，將平台業務議題按複雜度嚴格映射至對應 Tier：

| 議題維度 (Issue Domain) | 核心任務 (Task Categories) | 最適 Tier | 處理引擎 / 模型 | 延遲預期 | 成本拖累與效益 |
|---|---|:---:|---|:---:|:---:|
| **Level 0: 條件式微決策**<br>(結構化分類/門檻判定) | • 用戶自然語言意圖分類 (`intent_routing`)<br>• 新聞與監控標的二元初篩 (`news_relevance`)<br>• 哨兵持倉集中度越界判定 (`sentinel_breach`)<br>• 事件佇列緊急度分級 (`event_prioritization`)<br>• 工作流 DAG 節點終止檢核 (`state_transition`) | **Tier 0<br>Reflex** | **TypeSafe Jev 1.13**<br>(via Decisions API) | **< 70ms** | **$0.042 / MTok**<br>(無輸出 Token 費)<br>*(成本節省 95%+)* |
| **Level 1: 輕量資訊蒸餾**<br>(單向提取/格式轉換) | • 市場快訊觀點與情緒摘要 (`news_summarization`)<br>• 技術面指標特徵描述 (`tech_signal_extraction`)<br>• 全渠道訊息語氣轉譯 (`notification_tone_adapt`)<br>• 每日無交易常規營運摘要 (`routine_digest`) | **Tier 1<br>Fast** | **Claude Haiku /<br>GPT-4o-mini /<br>Gemini Flash** | **300ms ~ 800ms** | **$0.30 In / $2.50 Out**<br>*(文字生成預算控制)* |
| **Level 2: 深度多維分析**<br>(交叉比對/邏輯因果) | • 個股基本面深度財報審計 (`fundamental_analysis`)<br>• 宏觀體制倒掛對沖評估 (`risk_hedging_eval`)<br>• Jev 置信度不足慢思覆核 (`arbitration_escalation`)<br>• 多方研報交叉綜合驗證 (`research_synthesis`) | **Tier 2<br>Smart** | **Claude Sonnet /<br>GPT-4o /<br>DeepSeek V3** | **1.5s ~ 3.5s** | **$1.25 In / $10.00 Out**<br>*(按需精準觸發)* |
| **Level 3: 高維博弈與戰略**<br>(黑天鵝處置/終局仲裁) | • 智庫評議會辯論終局仲裁 (`strategy_synthesis`)<br>• 投資長最終總裁決與危機處置 (`cio_decision`) | **Tier 3<br>Advanced** | **o1 / o3 /<br>Claude Opus /<br>DeepSeek R1** | **5s ~ 25s** | **$3.00 In / $15.00 Out**<br>*(極低頻保護)* |

### 5. 實測成本下降與效率提升分析 (Quantitative ROI)

以量化系統每日約 2,000 次巡檢與微決策為例：
1. **未導入 Jev 前 (全數交由 Fast/Smart 生成)**：每日推論消耗約 3.5M Tokens，每月推論成本約 **$15 ~ $25 USD**，平均延遲約 1,800ms。
2. **導入 Jev 分層後**：
   - 85%~90% 的微決策在 70ms 內由 Jev 以 $0.042/MTok 快速裁決。
   - 僅 10%~15% 複雜議題觸發 Fast/Smart 深入處理。
   - 每月 LLM 推論費用壓制在 **< $1.00 USD（成本下降 90%+）**。
   - 系統平均微決策延遲縮短至 **~110ms（效率提升 16 倍）**。

---

## 🇬🇧 English

### 1. Architectural Decision
We introduce TypeSafe Jev 1.13 via an Anti-Corruption Layer (`ArbiterClient`), decoupling business agents from autoregressive latency bottlenecks.

### 2. Dual-Layer Fault Tolerance
- **Network Level**: LiteLLM circuit breakers handle HTTP timeouts (800ms limit).
- **Semantic Level**: Confidence scores below policy thresholds escalate transparently to System 2 deliberative models.

---

### 參考資源 (References)
- **相關架構文檔 (Related Documents)**:
  - [Wiki 首頁 (Home)](../../Home.md)
  - [條件裁決引擎產品規格 (PRD)](../../00_Product_Strategy/條件裁決引擎產品規格-PRD-Reflex-Arbiter.md)
  - [零外洩資料脫敏架構設計](../../05_Quality_Assurance/零外洩資料脫敏架構-Zero-Leakage-Sanitizer.md)
  - [端到端行為驅動測試規格 (BDD Specs)](../../05_Quality_Assurance/端到端行為驅動測試規格-BDD-E2E-Testing-Specs.md)
- **代碼參照 (Code References)**:
  - 裁決客戶端防腐層: [src/infrastructure/llm/arbiter_client.py](../../../src/infrastructure/llm/arbiter_client.py)
  - 零知識稽核器: [src/infrastructure/llm/audit_trail.py](../../../src/infrastructure/llm/audit_trail.py)
