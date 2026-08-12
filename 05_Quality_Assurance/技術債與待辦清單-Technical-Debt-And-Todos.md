# 技術債與待辦清單 (Technical Debt & Todos)

### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-08-12 | v2.2 | **更正一項錯誤宣稱**：「Redis 標準化 已於 2026-04-05 完成 ✅」只涵蓋記憶層，連線層從未標準化，並直接導致 2026-08-10 交易迴圈停擺三天。新增「6. 2026-08-07~12 事故群與殘留項」。 | Claude Opus 5 |
| 2026-08-02 | v2.1 | 新增「5. 2026-08-02 事故殘留項」：eToro 憑證修復輪次中發現但未修的 6 項殘留（ORM session 收尾、錯誤排程指向、AttributeError 死角、未 commit 檔案、Hermes 側用量異常）。 | Hermes Agent |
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
  - 描述: `CognitiveMemoryManager` (Phase 7) 已導入 Redis 緩存 + PostgreSQL double-write。LTM TTL 已按 `cognitive_memories.importance_score` 自適應。
  - 狀態: **記憶層**部分已於 2026-04-05 完成 ✅；**連線層**直到 2026-08-10 才完成 ✅
  - 優先級: 中

  > ⚠️ **2026-08-12 更正**：本項原本標記為「已於 2026-04-05 完成 ✅」，那是**錯的**，
  > 而且這個錯誤有實際代價。當時完成的只有「記憶層使用 Redis」，**連線管理從未標準化**：
  > 全庫 14 處各自呼叫 `redis.from_url()`，其中只有 1 處會關閉。
  >
  > 2026-08-10 因此發生事故：`/health` 端點每次請求建立一個 `redis.asyncio` client 卻
  > 從不關閉（`redis==5.0.1` 的 async `Connection` 沒有 `__del__`，GC 無法回收 socket），
  > 30 秒一次的健康檢查每天洩漏 2880 條連線，約三天打滿 `maxclients=10000`，
  > 兩個 Celery worker 死亡、**交易迴圈停擺三天**。實測 API 曾持有 10,003 條連線。
  >
  > 真正的連線層標準化是 `src/infrastructure/cache/redis_client.py`（2026-08-10 新增），
  > 詳見 [Redis連線池](../01_System_Architecture/Redis連線池-Redis-Connection-Pool.md)。
  >
  > **教訓**：本清單上的「✅ 已完成」若只涵蓋原始描述的一部分，就會讓後續的人跳過檢查。
  > 標記完成時請寫清楚「完成的是哪一部分」。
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

### 5. 2026-08-02 事故殘留項 (Found But Not Fixed This Round)

> 本次 eToro 憑證 + 風控事故修復輪次中發現，但確認超出本輪範圍、留待後續處理的項目。

- [ ] **Repository session 生命週期 Stage 3 未做**：
  - 描述: 8 個 ORM repository 尚未統一改用 `session_scope()`；另有 6 處 service 層殘留的 `close_session()` 呼叫可清除。純衛生性——正確性已在 Stage 2 達成（session 已改為 per-instance，不再共享全域 session）。
  - 優先級: 低
- [ ] **`weekly-report-trigger` 排程指向錯誤 task**：
  - 描述: 目前指向 `dispatch_market_intelligence`，看起來不是週報任務，應指向週報生成邏輯。屬先前既有問題，非本輪範圍。
  - 優先級: 中
- [ ] **`SentinelService.close()` 有一處必炸的 `AttributeError`**：
  - 描述: `sentinel_service.py:1684` 呼叫 `self.settings_service.repo.close_session()`，但 `SettingsService` 實際暴露的屬性是 `settings_repo`（`settings_service.py:25`），不是 `repo`。因為包在 `try/except` 裡（`close()` 本體），例外被吞掉只留一行 warning log，`keyword_service` 的 close 也連帶跳過，不會中斷服務，但每次呼叫 `close()` 都在默默出錯。
  - 優先級: 中
- [ ] **114 個檔案未 commit**：
  - 描述: alembic migrations、prompts、READMEs 等，皆為先前 session 的既有工作，本輪 eToro/風控修復未觸碰，需另外審查後決定是否併入。
  - 優先級: 中
- [ ] **Hermes 側：`advisor-prod` 虛擬金鑰重試風暴**：
  - 描述: 22,755 次失敗、無 backoff。與 smart tier 付費 fallback（sonnet-5 576 次呼叫）用量高於免費主模型（glm-5.2 382 次呼叫）並列的用量異常，兩者皆在本 repo 的觸發範圍內（非 Hermes 基礎設施本身的問題）。
  - 優先級: 中
- [ ] **Hermes 側：`hermes-daily-model-check` 排程疑似斷更**：
  - 描述: `lastRunAt` 每天仍更新，但 log 自 2026-07-19 起無新條目，需確認排程實際有無執行內容或只是心跳。
  - 優先級: 低

### 6. 2026-08-07~12 事故群與殘留項

本輪四起事故有**同一個成因**：系統回報健康、數字看起來合理，實際上什麼都沒做。
詳見 [靜默失敗防治](靜默失敗防治-Fail-Silent-Prevention.md)。

**已修（2026-08-10~12）**

- [x] Redis 連線洩漏 → 交易迴圈停擺三天。API 連線數自 10,003 降至 2。
- [x] 監控只看 dispatcher：`.delay()` 送出即回報成功，最後兩天 95 次派工 vs 2 次執行。已加入 dispatcher/child 落差偵測與子任務期望值。
- [x] 信心分數是 ticker 雜湊：DB 存原始廠商模型名，而端點是只服務 tier alias 的 LiteLLM proxy，每次 400 後退回 `_fallback_score()`。約 65% 的買進分數是捏造的。
- [x] 三道 BUY 護欄靜默失效：`decision_outcomes` 為 0 筆，而護欄在資料少於三筆時 `return None`。
- [x] 賣單以寫死的 `confidence_score=100` 送出，必定越過門檻而無人監督。
- [x] 30 分鐘冷卻存在 instance dict 上，跨行程完全無效。

**未修 / 待決策**

- [ ] **架構描述三方互相矛盾**：`AGENTS.md` 已更正為 4 個評分代理人，但 wiki 多處仍寫「7-agent swarm」或「10 個 Debate 代理人」。需一次掃過對齊。
  - 優先級: 中
- [ ] **三份回測實作並存**：`backtest_service.py`（LLM 逐日，實為 agent 準確度產生器）、`backtesting_engine.py`（61 行）、`portfolio_backtest_engine.py`（真正的事件驅動引擎）。需先決定哪份是正統再合併。
  - 優先級: 中
- [ ] **同一設定值散在五處**：`settings` 表、`.env`、程式預設、`litellm-config.yaml`、`llm_tier_bindings`，優先序不一致且未文件化。
  - 優先級: 中
- [ ] **eToro token 無 demo 權限**：`TRADING_MODE=paper` 下所有 broker 呼叫回 `InsufficientPermissions`，紙上交易驗證路徑因此走不通。需在 eToro 開發者後台啟用虛擬帳戶存取。
  - 優先級: 高（阻擋上線前驗證）
- [ ] **系統從未成交過**：`transactions` 的 `entry_category='trade'` 至今 0 筆。訂單路徑已接通但未經實證。
  - 優先級: 高
- [ ] **`smart`/`advanced` tier 延遲 75~89 秒**：免費優先排序的代價（GLM-5.2 為推理模型）。app 端 per-candidate timeout 為 120 秒，可用但不寬裕。
  - 優先級: 低（已知取捨，非缺陷）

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

### 5. Found But Not Fixed This Round (2026-08-02 Incident)

- [ ] **Repository session lifecycle Stage 3**: 8 ORM repositories still not on `session_scope()`; 6 leftover service-layer `close_session()` calls to remove. Hygiene only — Stage 2 already fixed correctness (sessions are per-instance now).
- [ ] **`weekly-report-trigger` points at the wrong task**: Currently calls `dispatch_market_intelligence`, not weekly-report logic. Pre-existing, out of this round's scope.
- [ ] **Guaranteed `AttributeError` in `SentinelService.close()`**: `sentinel_service.py:1684` calls `self.settings_service.repo.close_session()`, but `SettingsService` exposes `settings_repo`, not `repo`. Swallowed by a `try/except`, so it never breaks the service, but every `close()` call silently fails.
- [ ] **114 uncommitted files**: alembic migrations, prompts, READMEs from prior sessions, untouched by this round's eToro/risk fixes.
- [ ] **Hermes-side: `advisor-prod` virtual-key retry storm**: 22,755 failures, no backoff; alongside smart-tier paid fallback (sonnet-5, 576 calls) outpacing the free primary model (glm-5.2, 382 calls). Both triggered from within this repo.
- [ ] **Hermes-side: `hermes-daily-model-check` schedule possibly stalled**: `lastRunAt` updates daily but the log has no new entries since 2026-07-19.

## 🔗 Bidirectional Links

- **Standards**: [Database & Git Standards](資料庫設計與代碼規範-Database-Git-Standards)
- **Architecture**: [System Landscape](系統全景圖-System-Landscape)
- **API Security**: [API端點規範](API端點規範-API-Endpoints-Standard)
