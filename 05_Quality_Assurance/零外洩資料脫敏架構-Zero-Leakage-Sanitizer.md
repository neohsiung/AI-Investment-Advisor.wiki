---
title: 零外洩資料脫敏架構 (Zero-Leakage Sanitizer)
description: 資安與合規架構設計：零資料外洩與密碼學稽核管線，定義特徵去識別化與不可篡改雜湊存證。
tags: [security, compliance, sanitizer, privacy, zdr, cryptography]
---

# 零外洩資料脫敏架構 (Zero-Leakage Sanitizer)

> **導航跳轉 (Navigation)**: [Wiki 首頁 (Home)](../Home.md) | [產品需求規格總綱](../00_Product_Strategy/產品需求規格總綱-PRD-Master-System-Specs.md) | [條件裁決引擎 PRD](../00_Product_Strategy/條件裁決引擎產品規格-PRD-Reflex-Arbiter.md)

### 版本紀錄 (Version History)
| 日期 (Date) | 版本 (Version) | 變更說明 (Description) | 作者 (Author) |
| :--- | :--- | :--- | :--- |
| 2026-09-20 | v1.1.0 | 整併至 Wiki 品質與資安規範目錄，落實單一受眾與雙向索引 | Antigravity |
| 2026-09-20 | v1.0.0 | 初版資安與合規設計發布 | Security Team |

---

### 角色導引 (Persona Guide)
- **目標受眾 (Target Audience)**: 🛡️ **資安與合規稽核員 (Security & Compliance Auditor)**
- **閱讀時間 (Reading Time)**: 約 3~4 分鐘 (Approx. 3-4 mins)
- **文件目的 (Purpose)**: 說明外部外發請求之去識別化、正則機密遮罩、雲端零資料留存 (ZDR) 協議與 SHA-256 稽核存證管線。

---

## 🇹🇼 繁體中文 (Traditional Chinese)

### 1. 信任邊界與威脅模型 (Threat Model)

```mermaid
flowchart LR
    subgraph TrustedPerimeter ["受信任本機環境 (Local Trusted Perimeter)"]
        RawData[(原始金融資料庫)]
        Agent[Sentinel / 業務代理人]
        Sanitizer[HighAssuranceSanitizer]
        Auditor[(不可篡改雜湊日誌)]
    end

    subgraph DemilitarizedZone ["受控網關層 (Local DMZ)"]
        LiteLLM["LiteLLM Proxy: 加簽/去頭]]"]
    end

    subgraph UntrustedCloud ["非受信任第三方雲端 (Untrusted Cloud)"]
        OpenRouter[OpenRouter Decisions API]
    end

    RawData --> Agent
    Agent -->|含真實金額與帳號| Sanitizer
    Sanitizer -->|特徵化/遮罩後 State| LiteLLM
    Sanitizer -.->|計算 SHA-256| Auditor
    LiteLLM -->|HTTPS TLS 1.3 / ZDR Header| OpenRouter
```

### 2. 三層資安防禦機制 (Three-Tier Defense)

1. **第一層：欄位黑名單與相對比率特徵化**：
   - 外部管線直接剔除 `account_id`, `cash_balance`, `total_balance`, `user_id`, `broker_credentials`。
   - 實體部位異動轉換為四位小數相對權重比率（`relative_weight_delta`），外部無法反推真實資金部位。
2. **第二層：高熵值機密正則掃描**：
   - 攔截 `sk-[a-zA-Z0-9_-]{20,}`、`ghp_*`、`Bearer *`、64-bit Hex 私鑰，強制替換為 `[REDACTED_SECRET]`。
3. **第三層：雲端零資料留存協議 (ZDR)**：
   - LiteLLM 外發強制附加 `X-Data-Collection: deny` 與 `Cache-Control: no-store`。

### 3. 密碼學零知識存證 (Zero-Knowledge Audit Trail)

透過 `ZeroKnowledgeAuditor`，將脫敏後的狀態字典計算 SHA-256 摘要值並隨同決策寫入日誌：

```json
{
  "timestamp": 1790409600.12,
  "decision_id": "dec_8f7b2c9a1e04",
  "domain": "sentinel",
  "state_sha256": "4b227777d4dd1fc61c6f884f48641d02b4d121d3fd328cb08b5531fcacdabf8a",
  "choice": "P0",
  "confidence": 0.98,
  "tier": "reflex"
}
```

---

## 🇬🇧 English

### 1. Zero-Leakage Privacy Architecture
`HighAssuranceSanitizer` guarantees that no financial balances, real account IDs, or private API keys ever leave the local trusted perimeter. 

### 2. Cryptographic Audit Trail
Each external evaluation generates a SHA-256 hash representing the scrubbed payload, ensuring regulatory non-repudiation without storing plain secrets.

---

### 參考資源 (References)
- **相關需求文檔 (Related Documents)**:
  - [Wiki 首頁 (Home)](../Home.md)
  - [產品需求規格總綱 (Master PRD)](../00_Product_Strategy/產品需求規格總綱-PRD-Master-System-Specs.md)
  - [端到端行為驅動測試規格 (BDD Specs)](./端到端行為驅動測試規格-BDD-E2E-Testing-Specs.md)
  - [條件裁決引擎架構 (ADR-008)](../01_System_Architecture/design-proposals/ADR-008-條件裁決引擎架構-Reflex-Arbiter-Architecture.md)
- **代碼參照 (Code References)**:
  - 脫敏器實作: [src/infrastructure/llm/security_sanitizer.py](../../src/infrastructure/llm/security_sanitizer.py)
  - 稽核存證實作: [src/infrastructure/llm/audit_trail.py](../../src/infrastructure/llm/audit_trail.py)
  - 單元測試: [tests/test_arbiter_client.py](../../tests/test_arbiter_client.py)
