# 技術債與待辦清單 (Technical Debt & Todos)

### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-08-23 | v2.4 | **新增第 7 節：2026-08-23 冷啟驗證發現**（`positions` 表在 prod 根本不存在、券商同步每 5 分鐘靜默失敗卻回報成功；`transactions`/`position_lots` 的 CHECK 約束一個都沒建；`--activeState=fromJson` 在 regular 模式不支援；Telegram token 401）。 | Claude Opus 5 |
| 2026-08-23 | v2.3 | **PR #50 收尾**：勾掉第 5 節的三項（週報排程、`SentinelService.close()`、114 個未 commit 檔案）並新增死碼 `crypto_utils.py`；第 6 節結掉三項懸案 —— 「架構描述三方互相矛盾」（四個代理人數字都對，各指不同子系統，已建對照表）、「三份回測實作並存」（實際兩份且分工不同，議題過期）、「同一設定值散在五處」（定案 `settings` 表為最高權威）；依裁示移除「eToro demo 權限」一項（不走 demo，直接實盤驗證）。 | Claude Opus 5 |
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
- [x] **`weekly-report-trigger` 排程指向錯誤 task**：
  - 描述: 原指向 `dispatch_market_intelligence`（與 `monthly-report` 同一個任務），所以週報從未被排程產生過。週報邏輯本身不是死碼——`WeeklyWorkflow.run_weekly_cycle()` 有實作也有 e2e 測試覆蓋，但唯一的呼叫者在已退役、無人實例化的 APScheduler 側。
  - 狀態: 已於 2026-08-23 修復 ✅ — 新增 `dispatch_weekly_report` / `generate_weekly_report`（沿用 daily report 樣式，soft limit 1800s）並改指向；新 dispatcher 一併登記進 `DISPATCHER_CHILD_TASKS`，否則會 fan out 而不受 dead-man 監控。
  - 優先級: 中
- [x] **`SentinelService.close()` 有一處必炸的 `AttributeError`**：
  - 描述: 呼叫 `self.settings_service.repo.close_session()`，但 `SettingsService` 暴露的是 `settings_repo`。三個關閉共用一個 `try`，例外被吞成一行 log，排在後面的 `keyword_service` close **也一併被跳過**——每次 `close()` 洩漏兩個 session。
  - 狀態: 已於 2026-08-23 修復 ✅ — 改為逐一獨立捕捉並在 log 指名失敗者；同時改讀私有欄位而非 lazy property（`self.settings_service` 在沒有實例時會**建立**一個，等於為了關閉而先建 session）。
  - 優先級: 中
- [x] **114 個檔案未 commit**：
  - 描述: alembic migrations、prompts、READMEs 等先前 session 的既有工作。
  - 狀態: 已隨 PR #50 併入 ✅ — 工作區目前 `git status` 為 0。
  - 優先級: 中

- [x] **死碼 `src/utils/crypto_utils.py` 內含寫死的 Fernet 金鑰**（2026-08-20 輪換時發現）：
  - 描述: 全庫無人 import，唯二引用是它自己的 log 行與自己的測試檔，但帶著一把寫死的 Fernet 金鑰當作 `MASTER_CRYPTO_KEY` 缺席時的「insecure default」——而 `MASTER_CRYPTO_KEY` 不存在於任何 compose 檔、k8s manifest 或 `.env.example`，也就是說那把預設金鑰是唯一會被走到的路徑。本機 gitleaks 掃得到，CI 掃不到（`secret-scan.yml` 只掃 PR commit 範圍）。
  - 狀態: 已於 2026-08-23 刪除 ✅ — 檔案與其測試一併移除，並加入 `DELETED_MODULES` 斷言清單。
  - 優先級: 中
- [ ] **Hermes 側：`advisor-prod` 虛擬金鑰重試風暴**：
  - 描述: 22,755 次失敗、無 backoff。與 smart tier 付費 fallback（sonnet-5 576 次呼叫）用量高於免費主模型（glm-5.2 382 次呼叫）並列的用量異常，兩者皆在本 repo 的觸發範圍內（非 Hermes 基礎設施本身的問題）。
  - 優先級: 中
- [ ] **Hermes 側：`hermes-daily-model-check` 排程疑似斷更**：
  - 描述: `lastRunAt` 每天仍更新，但 log 自 2026-07-19 起無新條目，需確認排程實際有無執行內容或只是心跳。
  - 優先級: 低

### 6. 2026-08-07~12 事故群與殘留項

本輪四起事故有**同一個成因**：系統回報健康、數字看起來合理，實際上什麼都沒做。
詳見 [靜默失敗防治](靜默失敗防治-Fail-Silent-Prevention)。

**已修（2026-08-10~12）**

- [x] Redis 連線洩漏 → 交易迴圈停擺三天。API 連線數自 10,003 降至 2。
- [x] 監控只看 dispatcher：`.delay()` 送出即回報成功，最後兩天 95 次派工 vs 2 次執行。已加入 dispatcher/child 落差偵測與子任務期望值。
- [x] 信心分數是 ticker 雜湊：DB 存原始廠商模型名，而端點是只服務 tier alias 的 LiteLLM proxy，每次 400 後退回 `_fallback_score()`。約 65% 的買進分數是捏造的。
- [x] 三道 BUY 護欄靜默失效：`decision_outcomes` 為 0 筆，而護欄在資料少於三筆時 `return None`。
- [x] 賣單以寫死的 `confidence_score=100` 送出，必定越過門檻而無人監督。
- [x] 30 分鐘冷卻存在 instance dict 上，跨行程完全無效。

**未修 / 待決策**

- [x] **架構描述三方互相矛盾** → **2026-08-23 結案：四個數字全都對，各指不同子系統**。
  - 描述: 逐一對照原始碼後確認 —— **10** 是 Council 辯論陣容（`SingleTickerAnalysisDAG.AGENT_ROSTER`，含三個 Scout）、**7** 是扣掉 Scout 的分析型 agent、**4** 是買進信心的加權評分集成（`confidence_compositor_service.py` 的 `agent_weights`）、**11** 是職能角色表。先前 `AGENTS.md` 與分層路由頁把「10 個 Debate 代理人」判為未實作的設計，**那個更正改過頭了**。
  - 狀態: 已於 2026-08-23 建立唯一對照表 ✅ — [代理人戰略協定 §2.1](代理人戰略協定-Agent-Swarm-Protocol)，並回頭修正 `AGENTS.md` 與 [動態模型分層路由](動態模型分層路由-Dynamic-Tier-Routing)。日後引用數字請一併指明子系統。
  - 優先級: 中
- [x] **三份回測實作並存** → **2026-08-23 結案：議題已過期，實際只剩兩份且不該合併**。
  - 描述: `backtesting_engine.py` **早已刪除**（`tests/unit/core/test_memory_module_boundaries.py` 的 `DELETED_MODULES` 會確保它不被復活）。剩下的兩份做的是不同的事：`portfolio_backtest_engine.py` 是正統的事件驅動策略回測器（升級閘門讀的就是它的產出），`backtest_service.py` 根本不是回測器，是逐日呼叫 LLM 的 agent 準確度產生器。
  - 狀態: 分工已寫入 [回測驗證關卡 §6.1](回測驗證關卡-Backtest-Validation-Gate) ✅。**剩下的唯一真實成本是命名** —— 若要處理，正確動作是把 `backtest_service.py` 更名（如 `agent_accuracy_service.py`），不是合併。
  - 優先級: 低（僅命名）
- [x] **同一設定值散在五處** → **2026-08-23 定案：`settings` 表為最高權威**。
  - 描述: 優先序 `settings` 表 > `.env` > `litellm-config.yaml` / `llm_tier_bindings` > 程式內建預設，一切讀取都應經過 `SettingsService`。
  - 狀態: 已寫入 [系統設定與金鑰管理 §1.1](系統設定與金鑰管理-System-Configuration) ✅，含**刻意的反向例外**：`TRADING_MODE` 在 `.env` 且蓋過 `settings` 表，因為全域交易煞車不該能被 per-user UI 解除。
  - 優先級: 中
- [x] **eToro token 無 demo 權限** → **2026-08-23 裁示：不處理，不走 demo**。
  - 描述: 本專案不使用 eToro 虛擬帳戶路徑，驗證一律在實盤以最小部位進行（受 `tradable_capital_usd` 上限約束）。
  - 影響: `TRADING_MODE=paper` 只剩「停止一切下單」的煞車意義 —— 掛上去之後所有 broker 呼叫都會回 `InsufficientPermissions`，它**不是可用的降級模式**。
  - 優先級: —（已關閉）
- [ ] **系統從未成交過**：`transactions` 的 `entry_category='trade'` 至今 0 筆。訂單路徑已接通但未經實證。
  - 優先級: 高
- [ ] **`monthly-report` 排程指向錯誤 task**（2026-08-23 修週報時發現）：
  - 描述: 與修好前的 `weekly-report-trigger` 是同一個錯配 —— 也指向 `dispatch_market_intelligence`。刻意沒有一併改，因為**月報沒有可指向的實作**（週報有 `WeeklyWorkflow`），要先決定月報應該產出什麼。
  - 優先級: 低
- [ ] **`smart`/`advanced` tier 延遲 75~89 秒**：免費優先排序的代價（GLM-5.2 為推理模型）。app 端 per-candidate timeout 為 120 秒，可用但不寬裕。
  - 優先級: 低（已知取捨，非缺陷）

### 7. 2026-08-23 冷啟驗證發現 (Found During the Cold-Start Verification)

解除 paper 煞車、冷啟重建 prod 之後逐項驗證時發現。前兩項的成因相同：
**prod 的 schema 從來不是 migration 建出來的，是 `create_all()` 建完再 stamp 的**
（見 [資料庫設計與代碼規範 §1.2](資料庫設計與代碼規範-Database-Git-Standards)），
所以任何「migration 有寫、但 ORM 沒宣告」的東西，prod 都沒有。

- [ ] **🔴 `positions` 表在 prod 不存在，券商同步每 5 分鐘靜默失敗**：
  - 描述: `transaction_repository.save_positions()` 是 `INSERT INTO positions`（raw SQL，該表**不在 ORM 宣告裡**，只由 migration `f9861a2caa12` 建立，而 prod 把那個 migration stamp 過去了）。每次 `sync_broker_positions` 都拋 `UndefinedTable`。
  - **靜默鏈有三層**：例外發生在 `transaction_service.py:202`，於是同一個 try 裡**排在它後面的步驟全部被跳過** —— `position_lots` 種子建立（:206）與 `update_daily_snapshot`（:244）；service 回 `{"status": "error"}`；而 Celery task `sync_broker_positions` **不看回傳值，一律回 `"Success"`**。所以 dispatcher/child 落差監控看到的是一次成功的子任務。
  - 影響: 券商持倉快照從未寫入過，每日快照也未經此路徑更新。log 中每 5 分鐘一筆 ERROR，但沒有任何監控訊號變紅。
  - 優先級: **高**
- [ ] **🔴 `transactions` / `position_lots` 的 CHECK 約束在 prod 一個都沒建**：
  - 描述: migration `b7f2a91c3d0e` 定義了 10 條 CHECK 約束，prod 的 `alembic_version` 早已越過它，但 `pg_constraint` 查出來是**零筆**。commit 19e67a89 把這些約束補進 ORM 宣告之後，`alembic check` 對 prod 從 0 diff 變成 **6 diff**（PR #50 當時量到的 0 是在 ORM 宣告之前）。
  - **且不能直接套用**：`chk_tx_qty_positive` 寫的是無條件 `quantity > 0`，但 prod 有 **10 筆合法的 DEPOSIT/WITHDRAWAL（`entry_category='capital_flow'`，quantity 恆為 0）**會被它擋掉。要先把約束改成豁免 capital_flow，才談得上補建。
  - 優先級: **高**（Layer 1 防線目前完全不存在）
- [ ] **`--activeState=fromJson` 在 regular 部署模式不被支援**：
  - 描述: PR #50 為了防止 n8n 2.x 匯入時停用 workflow 而加的旗標，實測在本專案的部署模式下直接報錯：`The "--activeState=fromJson" flag can only be used when n8n is running in queue or multi-main mode.` 於是 fallback 走沒有旗標的匯入，workflow 仍被停用 —— `show_health` 正確地抓到並回 FAIL。
  - 暫時解法: 匯入後 `n8n update:workflow --id=1 --active=true` 再 `docker restart advisor_prod_n8n`。或平時就設 `SKIP_N8N_IMPORT=1`。
  - 優先級: 中
- [ ] **Telegram bot token 失效（401 Unauthorized）**：
  - 描述: `.env` 與容器內的值一致（輪換有生效），但 Telegram API 對 `getMe` 回 `{"ok":false,"error_code":401}`，`getWebhookInfo` 同樣失敗。token 本身在 BotFather 那端已失效，需重新簽發。
  - 影響: Telegram 通知與雙向指令（含 `/pause` 這個交易總開關）目前全部不通。
  - 優先級: **高**（`/pause` 是實盤下的人工煞車）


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
- [x] **`weekly-report-trigger` points at the wrong task** — FIXED 2026-08-23. It called `dispatch_market_intelligence`, so no weekly report had ever been generated on schedule. `WeeklyWorkflow.run_weekly_cycle()` was implemented and tested all along; its only caller sat on the retired APScheduler side. Added `dispatch_weekly_report` / `generate_weekly_report` and registered the dispatcher in `DISPATCHER_CHILD_TASKS`.
- [x] **Guaranteed `AttributeError` in `SentinelService.close()`** — FIXED 2026-08-23. All three closes shared one `try`, so the swallowed exception also skipped the keyword close: two sessions leaked per call. Each close now stands alone, and it reads the backing fields rather than the lazy properties (which would otherwise BUILD the session it is trying to close).
- [x] **114 uncommitted files** — landed with PR #50. Working tree is clean.
- [x] **Dead module with a hardcoded Fernet key** (`src/utils/crypto_utils.py`) — DELETED 2026-08-23. No importer anywhere; the hardcoded "insecure default" key was the only path that would ever run, since `MASTER_CRYPTO_KEY` is set nowhere. Local gitleaks flagged it; CI did not, because it only scans the PR commit range.
- [ ] **Hermes-side: `advisor-prod` virtual-key retry storm**: 22,755 failures, no backoff; alongside smart-tier paid fallback (sonnet-5, 576 calls) outpacing the free primary model (glm-5.2, 382 calls). Both triggered from within this repo.
- [ ] **Hermes-side: `hermes-daily-model-check` schedule possibly stalled**: `lastRunAt` updates daily but the log has no new entries since 2026-07-19.

## 🔗 Bidirectional Links

- **Standards**: [Database & Git Standards](資料庫設計與代碼規範-Database-Git-Standards)
- **Architecture**: [System Landscape](系統全景圖-System-Landscape)
- **API Security**: [API端點規範](API端點規範-API-Endpoints-Standard)
