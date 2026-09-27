---
type: architecture-component
tags: [pad, data-layer, repositories]
version: 1.0.0
created: 2026-05-04
updated: 2026-05-04
---

# 儲存庫層 (Repository Layer — 25 Files)

> 位於 `src/repositories/` 目錄，為資料存取層（Repository Pattern）。
> 承接 ORM Models 的資料模型，對服務層提供資料存取介面。

---

## 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-05-04 | v1.0 | 完成全部 25 個 Repository 檔案掃描與分析。 | Hermes |

---

[繁體中文 (Traditional Chinese)](#zh) | [English](#en)

---

<a id="zh"></a>

## 🇹🇼 架構概覽

```
服務層 (Services)
    │ 依賴 Repository 介面
    ▼
Repository Layer (25 files)
    ┌─────────────────────────────────────────┐
    │ Interface Layer: I{X}Repository (ABC)   │
    │ - 抽象方法定義                            │
    └────────────────┬────────────────────────┘
                     │ 實作
    ┌────────────────▼────────────────────────┐
    │ Implementation: Alchemy{X}Repository    │
    │ - SQLAlchemy raw SQL / ORM              │
    │ - 繼承 BaseRepository                   │
    └─────────────────────────────────────────┘
    │
    ▼
PostgreSQL / SQLite / Redis / yfinance
```

## 📋 Repository 完整清單

### 核心底層 (5 files)

| File | Interface | Impl | DB Tables | Key Role |
|:---|:---|:---|:---|:---|
| `data_repository.py` | `IDataRepository` | `AlchemyDataRepository` | transactions, daily_snapshots, cash_flows, positions, reports, settings, prompt_history | 通用資料預覽/查詢 |
| `user_repository.py` | `IUserRepository` + `IAsyncUserRepository` | `AlchemyUserRepository` + `AsyncAlchemyUserRepository` | users, user_identities | 使用者與身分管理 |
| `settings_repository.py` | `ISettingsRepository` | `AlchemySettingsRepository` | settings | 設定存取 + 透明加密(Fernet) |
| `report_repository.py` | `IReportRepository` + `IAsyncReportRepository` | `AlchemyReportRepository` + `AsyncAlchemyReportRepository` | reports | 報表 CRUD |
| `feedback_repository.py` | `IFeedbackRepository` | `AlchemyFeedbackRepository` | agent_feedback, agent_reviews | 回饋 + HR 360 同儕審查 |

### 交易/投資組合 (4 files)

| File | Interface | Impl | DB Tables | Key Role |
|:---|:---|:---|:---|:---|
| `transaction_repository.py` | `ITransactionRepository` | `AlchemyTransactionRepository` | transactions, daily_snapshots, position_lots | 交易 CRUD + 庫存計算 + 調節 |
| `position_lot_repository.py` | `IPositionLotRepository` | `AlchemyPositionLotRepository` | position_lots | O(1) 平均成本 + FIFO 拆分 |
| `snapshot_repository.py` | `ISnapshotRepository` | `AlchemySnapshotRepository` | daily_snapshots | 日快照 CRUD (跨 DB 相容) |
| `market_data_repository.py` | `IMarketDataRepository` | `AlchemyMarketDataRepository` | (yfinance API) | 外部行情資料獲取 |

### Agent 相關 (3 files)

| File | Interface | Impl | Storage | Key Role |
|:---|:---|:---|:---|:---|
| `agent_repository.py` | `IAgentRepository` | `AlchemyAgentRepository` | agent_performance | Agent 效能/權重追蹤 |
| `agent_state_repository.py` | `IAgentStateRepository` | `AlchemyAgentStateRepository` | agent_states | Agent 狀態快取 |
| `pulse_repository.py` | (無) | `AsyncPulseRepository` | Redis/內存 | Agent 心跳監控 |

### LLM 模型系統 (4 files)

| File | Impl | Base | DB Tables | Key Role |
|:---|:---|:---|:---|:---|
| `llm_model_repository.py` | `LLMModelRepository` | BaseRepository | llm_models (ORM) | Model CRUD + 參考查詢 |
| `llm_provider_repository.py` | `LLMProviderRepository` | BaseRepository | llm_providers (ORM) | Provider CRUD + model count |
| `llm_tier_binding_repository.py` | `LLMTierBindingRepository` | BaseRepository | llm_tier_bindings (ORM) | Tier 綁定 upsert |
| `llm_agent_override_repository.py` | `LLMAgentOverrideRepository` | (自建 session) | llm_agent_overrides (ORM) | Agent 模型覆寫 |

### 記憶/向量 (4 files)

| File | Interface | Impl | Storage | Key Role |
|:---|:---|:---|:---|:---|
| `memory_repository.py` | `IMemoryRepository` (domain) | `AlchemyMemoryRepository` | PostgreSQL reports | 記憶回報 |
| `redis_memory_repository.py` | `IMemoryRepository` (domain) | `RedisMemoryRepository` | Redis | Redis 記憶 (同介面多型) |
| `vector_repository.py` | `IVectorRepository` | `AlchemyVectorRepository` | memory_embeddings, council_minutes | pgvector 混合檢索 |
| `vector_cache_repository.py` | (無) | `VectorCacheRepository` | prompt_cache (ORM) | 語義 Prompt 快取 |

### 其他監控/工具 (5 files)

| File | Interface | Impl | DB Tables | Key Role |
|:---|:---|:---|:---|:---|
| `usage_repository.py` | (無) | `UsageRepository` | llm_usage_log (ORM) | LLM 用量 + 計費 |
| `sentinel_repository.py` | `ISentinelRepository` | `AlchemySentinelRepository` | sentinel_thresholds, event_logs | 閾值管理 + 告警 |
| `risk_keyword_repository.py` | `IRiskKeywordRepository` | `AlchemyRiskKeywordRepository` | risk_keywords | 風控關鍵字管理 (202 entries) |
| `prompt_repository.py` | `IPromptRepository` | `AlchemyPromptRepository` | prompt_history | Prompt 變更日誌 |
| `verification_repository.py` | `IVerificationRepository` | `AlchemyVerificationRepository` | channel_verifications (ORM) | 頻道驗證碼管理 |

---

## 🧬 設計模式

### Repository Pattern
- **介面**: `I{X}Repository` (繼承 ABC)
- **實作**: `Alchemy{X}Repository(BaseRepository, I{X}Repository)`
- **基底**: `BaseRepository` 封裝 SQLAlchemy `scoped_session` + JSONB/pgvector 輔助

### 三種實作風格
| 風格 | 數量 | Repositories |
|:---|:---:|:---|
| **Raw SQL (text())** | 14 | data, sentinel, snapshot, memory, prompt, vector, risk_keyword, user, report, feedback, transaction, position_lot, report(sync) |
| **Pure ORM** | 8 | llm_model, llm_provider, llm_tier_binding, llm_agent_override, usage, verification, vector_cache, report(async) |
| **Non-SQL** | 3 | market_data(yfinance), redis_memory(Redis), pulse(Redis/內存) |

---

## 🔗 依賴關係

```mermaid
graph TB
    subgraph "外部依賴"
        BaseRepo["BaseRepository<br/>src.data.database]]"]
        Models["ORM Models<br/>src.data.models]]"]
        Domain[src.domain.entities/interfaces]
    end
    subgraph "Repository 內部關聯"
        TX[transaction_repo]
        PL[position_lot_repo]
    end
    subgraph "服務層消費者"
        SVC[50+ Services]
    end
    BaseRepo --> ALL[All Alchemy Repos]
    Models --> LLM_REPOS[LLM repos + usage + vector_cache]
    Domain --> MEM_REPOS[memory repos]
    TX -.-> PL[get_holdings 匯入]
    PL -.-> TX[backfill 匯入]
    ALL --> DB[(PostgreSQL/SQLite)]
    PULSE[AsyncPulseRepository] --> REDIS[(Redis)]
    MDR[market_data_repo] --> YF[yfinance API]
    SVC --> ALL
```

---

## 🚨 發現的問題

1. **`report_repository.py` AsyncAlchemyReportRepository 類別重複定義** (lines 116-160 = lines 162-206)
2. **方法簽章不一致**: sync `save()` 回傳 `report_id` (str)，async `save_report()` 回傳 `bool`
3. **Legacy Alias 殘留**: 多個檔案底部有 `# Legacy alias removed in v4.1.7` 註解
4. **連線管理不一致**: 部分用 `try/finally session.close()`，部分用 `with self.engine.begin()`

---

## 📊 統計

| 指標 | 數值 |
|:---|:---:|
| 總檔案數 | 25 |
| 含 ABC Interface | 16 (64%) |
| Pure ORM | 8 |
| Raw SQL (text()) | 14 |
| Redis-backed | 2 |
| Async variants | 2 |
| Unique DB Tables | ~22 |
| 跨 Repository 匯入 | 2 (transaction ↔ position_lot) |

---

<a id="en"></a>

## 🇺🇸 Repository Layer — Summary

The `src/repositories/` directory contains **25 files** implementing the Repository Pattern for data access. Each file typically defines:
1. An **ABC interface** (`I{X}Repository`) with abstract method signatures
2. An **implementation** (`Alchemy{X}Repository`) extending `BaseRepository` from `src.data.database`

### Three Implementation Styles
- **Raw SQL** (14 repos): Uses `sqlalchemy.text()` for cross-DB (PostgreSQL + SQLite) compatibility
- **Pure ORM** (8 repos): Uses SQLAlchemy ORM models with scoped sessions
- **Non-SQL** (3 repos): yfinance API, Redis, in-memory dict

### Key Findings
- The `AsyncAlchemyReportRepository` class is **duplicated** (identical code twice) in `report_repository.py`
- 2 repos share a circular-like import relationship: `transaction_repo` ↔ `position_lot_repo`
- Settings repo uses Fernet encryption for sensitive values (api_key, token, secret)
- Vector repo implements hybrid search (pgvector cosine + BM25 + time decay)

---

> 最後更新: 2026-05-04 | 狀態: ✅ 完成掃描