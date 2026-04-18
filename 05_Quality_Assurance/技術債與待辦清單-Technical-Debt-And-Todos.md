# 技術債與待辦清單 (Technical Debt & Todos)

### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-04-06 | v2.0 | **v8.x/v9.0 大清算**：標記已完成項目（Rule #10 Safe-SQL CI ✅、asyncpg 全面導入 ✅、RiskConsistencyGuard ✅、SecretRedactor ✅、account_id 多租戶 ✅）；新增 B2C 三個新技術債項目。 | Antigravity |
| 2026-02-18 | v1.1.1 | Mark Test Coverage Gaps as completed | Antigravity |
| 2026-02-18 | v1.1.0 | Mark AsyncIO integration as completed | Antigravity |
| 2026-02-17 | v1.0.0 | Initial Release | Neo |

---

> **[繁體中文 (Traditional Chinese)](#zh) | [English](#en)**

---

<a id="zh"></a>

## 🇹🇼 技術債與待辦清單 (v2.0)

本文件追蹤系統當前的技術債 (Technical Debt) 與未來待辦的技術優化事項。

### 1. 基礎設施優化 (Infrastructure)

- [x] **Redis 標準化**:
  - 描述: `CognitiveMemoryManager` (Phase 7) 已導入 Redis 緩 Tree + PostgreSQL double-write。LTM TTL 已按 `cognitive_memories.importance_score` 自適應。
  - 狀態: 已於 2026-04-05 完成 ✅
  - 優先級: 中
- [ ] **ElasticSearch 整合集 (Phase 2)**:
  - 描述: 當資料量增長至臨界點時，實作 `ElasticsearchSearchEngine` 以提供更強大的日誌分析能力。
  - 優先級: 低
- [ ] **時序資料優化**:
  - 描述: 評估將市場日誌 (OHLCV) 遷移至 `TimescaleDB` 擴充，以利用其自動分區與壓縮機制。
  - 優先級: 低
- [x] **智能體集群篩選邏輯**:
  - 描述: `SwarmOrchestrator` + `asyncio.gather` 並行已完全實裝，並形成 Fast/Smart/Advanced 3-tier 動態路由。
  - 狀態: 已於 2026-04-05 完成 ✅
  - 優先級: 低

### 2. 代碼與架構 (Code & Architecture)

- [x] **ORM 已全面移除**:
  - 描述: 所有 Repository 已遷移到 `AsyncBaseRepository` + Raw Parameterized SQL（Rule #10 CI 強制）。ORM (SQLAlchemy) 已在 v8.x 全面廢棄。
  - 狀態: 已於 2026-04-05 完成 ✅ — [Rule #10 CI](資料庫設計與代碼規範-Database-Git-Standards)
  - 優先級: 高
- [x] **非同步 (AsyncIO) 深度導入**:
  - 描述: 所有 Network I/O 已全面非同步化，包含 `NotificationService`、`BrokerService`、`IntelligenceService`。
  - 狀態: 已於 2026-04-05 完成 ✅
  - 優先級: 高
- [x] **測試覆蓋率缺口**:
  - 描述: 964 tests passed，`AsyncMock` 全面導入。
  - 狀態: 已於 2026-04-05 完成 ✅
  - 優先級: 高
- [ ] **多使用者排程優化**:
  - 描述: 優化 `SchedulerService` 以從所有使用者投資組合中取得不重複的標的，減少重複抓取。
  - 優先級: 中
- [x] **精準績效評估**:
  - 描述: `ExperienceReplayService` 已實作 ROI 導向校準 (Rule #8)，`PerformanceService` 對比信號價格與出場價格。
  - 狀態: 已於 2026-04-05 完成 ✅
  - 優先級: 中

### 3. 安全性 (Security)

- [x] **SQL 靜態分析自動化**:
  - 描述: `Safe-SQL-Only` Rule #10 已整合入 CI（`bandit` + `grep` AST 掃描）。
  - 狀態: 已於 2026-04-06 完成 ✅
  - 優先級: 中
- [x] **SecretRedactor 全面化**:
  - 描述: `SecretRedactor` 已整合進 `BaseAgent` 與所有日誌 handler，含 Sentinel Trace ID 脫敏。
  - 狀態: 已於 2026-04-06 完成 ✅
  - 優先級: 高

### 4. B2C SaaS 新增技術債 (New Debt — v9.0)

- [ ] **Next.js 全端高優先**:
  - 描述: Streamlit 首頁 → Next.js App Router 鍵盤測試和對話流程仍未完全遷陞。
  - 優先級: 展望中 (B2C Phase 2)
- [ ] **`account_id` 隔離完整性強制**:
  - 描述: CI 尚缺乏自動檢查「缺少 `account_id` 的 Repository 呼叫」的 linting rule。
  - 優先級: 中
- [ ] **K8s Health Probe 明確化**:
  - 描述: 4 Pod 展開後，`/health` endpoint Mock 強制抽出至正式 liveness/readiness probe spec。
  - 優先級: 中

---

<a id="en"></a>

## 🇺🇸 Technical Debt & Todos (v2.0)

This document tracks current technical debt and planned technical optimizations.

### 1. Infrastructure Optimization

- [x] **Redis Standardization**: `CognitiveMemoryManager` (Phase 7) with Redis cache tree + PostgreSQL double-write. ✅
- [ ] **ElasticSearch Integration (Phase 2)**: Implement `ElasticsearchSearchEngine` for advanced log analytics.
- [ ] **Time-Series Optimization**: Evaluate migrating OHLCV to `TimescaleDB`.
- [x] **Agent Swarm Filtering**: `SwarmOrchestrator` + Fast/Smart/Advanced 3-tier routing fully implemented. ✅

### 2. Code & Architecture

- [x] **ORM Fully Removed**: All repositories migrated to `AsyncBaseRepository` + parameterized SQL. Rule #10 CI enforced. ✅
- [x] **Deep AsyncIO Integration**: All network I/O fully async (NotificationService, BrokerService, IntelligenceService). ✅
- [x] **Test Coverage Gaps**: 964 tests passed, AsyncMock everywhere. ✅
- [ ] **Multi-user Scheduler Optimization**: Deduplicate tickers across users.
- [x] **Precision Performance Metrics**: ROI-driven calibration via `ExperienceReplayService`. ✅

### 3. Security

- [x] **Automated SQL Static Analysis**: Rule #10 CI with bandit + grep AST. ✅
- [x] **SecretRedactor**: Integrated in `BaseAgent` and all log handlers. ✅

### 4. B2C SaaS New Debt

- [ ] **Next.js Migration**: Streamlit → Next.js App Router (B2C Phase 2).
- [ ] **account_id Isolation Linting**: CI rule for missing account_id in Repository calls.
- [ ] **K8s Health Probe Spec**: Formal liveness/readiness probe spec for 4-pod deployment.

## 🔗 Bidirectional Links

- **Standards**: [Database & Git Standards](資料庫設計與代碼規範-Database-Git-Standards)
- **Architecture**: [System Landscape](系統全景圖-System-Landscape)
- **API Security**: [API端點規範](API端點規範-API-Endpoints-Standard)
