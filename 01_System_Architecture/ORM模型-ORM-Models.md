---
version: 1.0.0
created: 2026-05-03
updated: 2026-05-03
---

# PAD ORM 資料模型總覽

> 基於 SQLAlchemy + declarative_base，共 34 個模型類別，涵蓋 7 大領域。

---

## 領域劃分

### 1. 用戶與訂閱 (5 tables)

| 表名 | 類別 | 說明 |
|:---|:---|:---|
| `users` | `User` | 核心用戶配置，含 preferences/metadata JSON |
| `subscription_plans` | `SubscriptionPlan` | Free/Pro/Enterprise 方案配額定義 |
| `user_identities` | `UserIdentity` | 多身份提供商綁定 (Email/LINE/Telegram) |
| `settings` | `Setting` | 用戶設定鍵值對 (user_id+key PK) |
| `channel_verifications` | `ChannelVerification` | 頻道綁定驗證碼流程 |

### 2. LLM 多層提供商模型 (5 tables)

`LLMProvider` → `LLMModel` → `LLMTierBinding` → `LLMAgentOverride` 四層解耦：

```mermaid
graph LR
    User --> LLMProvider
    LLMProvider --> LLMModel
    LLMModel --> LLMTierBinding
    LLMTierBinding --> LLMAgentOverride
    LLMAgentOverride --> Agent
```

- Provider: 用戶配置的 API 提供商實例 (含加密 API Key)
- Model: 每個提供商的具體模型，含 5 個 capability 標誌
- TierBinding: nano/fast/smart/advanced 四層級綁定，含主/備用模型鏈
- AgentOverride: 特定 Agent 可跳脫 Tier 層級，自定義模型鏈

### 3. 交易與投資組合 (6 tables)

```mermaid
graph RL
    Transaction --> CashFlow
    Transaction --> PositionLot
    PositionLot --> DailySnapshot
    DailySnapshot --> PortfolioSnapshot
    Recommendation -.-> Transaction
```

- `transactions`: 全量帳本 (BUY/SELL/DIVIDEND/FEE/TAX/DEPOSIT/WITHDRAWAL)
- `position_lots`: 稅務批次追蹤，O(1) avg_cost & PnL
- `daily_snapshots`: 歷史 EOD 帳戶快照 (date+user_id+account_id 複合 PK)
- `portfolio_snapshots`: 舊版快照 (legacy)
- `cash_flows`: 出入金紀錄
- `recommendations`: Agent 交易建議

### 4. Agent 記憶與智能 (4 tables)

- `memory_embeddings`: 長期語義記憶 (pgvector 1536d)
- `council_minutes`: Agent 議會討論共識記錄
- `cognitive_memories`: 中短期結構化知識 (insight/conviction/lesson/summary)
- `investment_skills`: 歸納的投資技巧與觸發條件

### 5. 報告與工作 (3 tables)

- `report_jobs`: 多階段報告任務狀態機
- `job_telemetry`: 每階段耗時/Token/錯誤追蹤
- `reports`: 已生成的報告 (daily/weekly/monthly/thematic)

### 6. 系統與反饋 (8 tables)

- `event_logs`, `llm_usage_logs`, `response_feedback`, `prompt_cache`
- `risk_keywords`, `scheduler_logs`, `sentinel_thresholds`, `user_custom_prompts`

### 7. 通知與驗證 (3 tables)

- `web_push_subscriptions`, `agent_feedback`, `agent_reviews`, `skill_learning_config`

---

## 技術要點

### 跨 DB 相容性
- `_JSONB()` → PG: JSONB, SQLite: JSON
- `_ARRAY()` → PG: ARRAY, SQLite: JSON string
- `_DOUBLE()` → PG: DOUBLE PRECISION, SQLite: Numeric

### pgvector 向量欄位
| 模型 | 維度 | 用途 |
|:---|:---:|:---|
| PromptCache | 384 | all-MiniLM-L6-v2 語義快取 |
| MemoryEmbedding | 1536 | OpenAI Ada-002 長期記憶 |
| CouncilMinute | 1536 | 議會共識向量檢索 |
| Report | 1536 | 報告語義搜尋 |
| AgentFeedback | 1536 | 強化學習上下文比對 |

### 複合主鍵與唯一約束
- `DailySnapshot`: date + user_id + account_id (3-field composite PK)
- `Setting`: user_id + key (composite PK)
- `LLMTierBinding`: user_id + tier (UniqueConstraint)
- `LLMProvider`: user_id + provider_code + display_name (UC)

---

## 依賴圖

所有 34 個模型透過 `Base = declarative_base()` 集中管理，依賴 SQLAlchemy + pgvector runtime。

> ⚡ 每個模型都被對應的 Repository 類別 (`src/repositories/`) 使用，Repository 層封裝所有資料庫操作。

---

## 待釐清事項

- `PortfolioSnapshot` (legacy) 是否有仍在使用的引用？
- `PositionLot.close_date` 為何是 String 而非 Date？
- `LLMProvider.encrypted_api_key` 加解密實作細節