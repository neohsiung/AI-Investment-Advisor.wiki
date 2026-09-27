---
title: 條件裁決引擎產品規格 (PRD Reflex-Arbiter)
description: 產品需求規格書：條件裁決引擎與毫秒級避險體系，定義市場哨兵與意圖路由之雙門檻風控規則。
tags: [prd, reflex, arbiter, risk-management, sentinel]
---

# 產品需求規格書：條件裁決引擎與毫秒級避險體系 (PRD Reflex-Arbiter)

> **導航跳轉 (Navigation)**: [Wiki 首頁 (Home)](../Home.md) | [產品需求規格總綱](./產品需求規格總綱-PRD-Master-System-Specs.md) | [架構決策 (ADR-008)](../01_System_Architecture/design-proposals/ADR-008-條件裁決引擎架構-Reflex-Arbiter-Architecture.md)

### 版本紀錄 (Version History)
| 日期 (Date) | 版本 (Version) | 變更說明 (Description) | 作者 (Author) |
| :--- | :--- | :--- | :--- |
| 2026-09-20 | v1.1.0 | 整併至 Wiki 產品策略體系，標準化雙語標記與雙向索引 | Antigravity |
| 2026-09-20 | v1.0.0 | 初版條件裁決引擎 PRD 發布 | Product Team |

---

### 角色導引 (Persona Guide)
- **目標受眾 (Target Audience)**: 👑 **產品經理 (Product Manager)** / **量化策略師 (Quant Strategist)**
- **閱讀時間 (Reading Time)**: 約 3~4 分鐘 (Approx. 3-4 mins)
- **文件目的 (Purpose)**: 定義市場哨兵 (Sentinel) 與意圖路由 (SkillRouter) 之延遲目標、雙門檻風控規則與產品驗收合格線。

---

## 🇹🇼 繁體中文 (Traditional Chinese)

### 1. 產品背景與痛點 (Problem Statement)

```mermaid
journey
    title 現有系統 vs 裁決引擎產品體驗旅程
    section 市場黑天鵝事件
      VIX 暴漲/極端跳水: 1: 投資人
      現有哨兵 GLM-5.2 (24秒慢思): 1: 系統 (延遲滑點損失)
      Arbiter 條件裁決 (150ms 搶先避險): 5: 系統 (毫秒級鎖定利潤)
    section 盤中查詢
      查股價/查持倉 (等待 2 秒): 2: 投資人
      即時意圖分流 (70ms 響應): 5: 投資人 (直覺無延遲)
```

- **痛點 1 (交易延遲滑點)**：Sentinel 原先依賴慢速推理模型（GLM-5.2 耗時 24.1 秒），遇到崩盤時反應過慢，無法即時發出 Webhook 執行 eToro 避險平倉。
- **痛點 2 (語法解析崩潰)**：傳統 LLM 生成的 Markdown 表格或 JSON 偶發格式錯誤（約 1.2% 故障率），導致警報處理中斷。
- **痛點 3 (運算成本過高)**：每 60 秒例行巡檢耗費大量付費 Token，月均基礎成本過高。

### 2. 雙軌風控執行機制 (Dual-Threshold Policy)

```mermaid
flowchart TD
    Trigger([市場異態觸發]) --> JevCheck[Reflex 裁決引擎判定]
    JevCheck --> DecisionQ{優先級與置信度}
    DecisionQ -->|P0 且 置信度 >= 0.96 且 VIX >= 30| AutoHedge["自動避險執行: eToro 立即平倉/減倉]]"]
    DecisionQ -->|置信度 0.70 ~ 0.95| Escalate["升級至 CIO 評議會: 召開深度辯論]]"]
    DecisionQ -->|置信度 < 0.70 或 P3| Ignore["記錄日誌: 視為常態雜訊不干擾交易]]"]
    Escalate --> DebateResult{評議會投票}
    DebateResult -->|共識通過| AutoHedge
    DebateResult -->|否決| Keep[維持原投資組合]
```

### 3. 核心業務指標 (KPI Targets)

| 指標名稱 | 原有基準 (Baseline) | 目標規格 (Target) | 驗收合格線 |
|---|---|---|---|
| **端到端警報延遲** | 24,100 ms | **< 200 ms** | $\le 300\text{ ms}$ |
| **意圖路由響應延遲** | 1,250 ms | **< 100 ms** | $\le 150\text{ ms}$ |
| **結構解析例外率** | 1.2% | **0.00%** | 0 異常 (強型別) |
| **月度巡檢 Token 成本** | ~$50 USD / 月 | **< $2 USD / 月** | 降低 $\ge 80\%$ |

### 4. 異常降級與使用者告知
1. **無感自癒**：當 Jev 雲端發生網路波動或 800ms 逾時，系統自動啟用斷路器降級至本機模型，使用者與交易流程無感知中斷。
2. **升級標記**：若因置信度不足喚醒 System 2 慢思覆核，前端儀表板顯示 `[深思審核中]` 徽章，提供決策可解釋性。

---

## 🇬🇧 English

### 1. Problem Statement
Traditional LLM inference introduces intolerable latency (24.1s) during severe market drawdowns. The Reflex-Arbiter replaces autoregressive generation with calibrated sub-200ms non-autoregressive decision engines.

### 2. Dual-Threshold Policy
- **Auto-Hedge**: High confidence ($\ge 0.96$) triggers immediate execution on broker endpoints.
- **Council Escalation**: Intermediate confidence ($0.70 \sim 0.95$) delegates to CIO multi-agent debates.
- **Noise Suppression**: Low confidence ($< 0.70$) is filtered out to avoid over-trading.

---

### 參考資源 (References)
- **相關需求文檔 (Related Documents)**:
  - [產品需求規格總綱 (Master PRD)](./產品需求規格總綱-PRD-Master-System-Specs.md)
  - [條件裁決引擎架構決策 (ADR-008)](../01_System_Architecture/design-proposals/ADR-008-條件裁決引擎架構-Reflex-Arbiter-Architecture.md)
  - [零外洩資料脫敏架構設計](../05_Quality_Assurance/零外洩資料脫敏架構-Zero-Leakage-Sanitizer.md)
  - [端到端行為驅動測試規格 (BDD Specs)](../05_Quality_Assurance/端到端行為驅動測試規格-BDD-E2E-Testing-Specs.md)
- **代碼參照 (Code References)**:
  - 裁決防腐層: [src/infrastructure/llm/arbiter_client.py](../../src/infrastructure/llm/arbiter_client.py)
  - 哨兵服務: [src/services/sentinel_service.py](../../src/services/sentinel_service.py)
