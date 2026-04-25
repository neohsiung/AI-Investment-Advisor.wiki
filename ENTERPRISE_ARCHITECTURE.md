# 企業版架構設計 (Enterprise Architecture)

**版本**: 1.0.0  
**更新日期**: 2026-04-23  
**狀態**: 🚀 Production Ready

---

## 📋 目錄

1. [系統概覽](#系統概覽)
2. [核心模塊](#核心模塊)
3. [數據層設計](#數據層設計)
4. [隊列層架構](#隊列層架構)
5. [Workflow 分解](#workflow-分解)
6. [調度器改造](#調度器改造)
7. [自動降級策略](#自動降級策略)
8. [監控與遙測](#監控與遙測)
9. [部署拓撲](#部署拓撲)

---

## 系統概覽

### 設計目標

- ✅ **高可靠性**: 支持故障恢復與中斷恢復 (checkpoint/resume)
- ✅ **非阻塞化**: Redis 隊列 + 後台任務工作者，避免 HTTP 超時
- ✅ **可觀測性**: 5 層遙測 + 分佈式追蹤
- ✅ **自動降級**: LLM 模型層級自動降級 (Smart → Fast → Nano)
- ✅ **多租戶隔離**: 每用戶獨立隊列、設置路由、成本歸屬

### 架構層級

```
┌─────────────────────────────────────────────────┐
│  HTTP API / Scheduler Trigger                   │
├─────────────────────────────────────────────────┤
│  Request Router (DI injection + settings-aware) │
├─────────────────────────────────────────────────┤
│  Report Job Queue (Redis)                       │
│  ├─ Daily Queue                                 │
│  ├─ Weekly Queue                                │
│  └─ Priority Queue (manual trigger)             │
├─────────────────────────────────────────────────┤
│  Job Worker Pool (N parallel workers)           │
│  ├─ Stage Pipeline (5 stages)                   │
│  ├─ Checkpoint/Resume Engine                    │
│  └─ Telemetry Injector                          │
├─────────────────────────────────────────────────┤
│  Service Layer (settings-routed LLM calls)      │
│  ├─ MarketDataService                           │
│  ├─ CouncilAgentAdapter (LLM synthesis)         │
│  ├─ NotificationService (multi-channel)         │
│  └─ ReportRepository (DB persistence)           │
├─────────────────────────────────────────────────┤
│  Data Layer (PostgreSQL + Redis)                │
│  ├─ report_jobs (job tracking)                  │
│  ├─ job_telemetry (stage-level metrics)         │
│  ├─ reports (final reports)                     │
│  └─ Redis (queue + cache)                       │
└─────────────────────────────────────────────────┘
```

---

## 核心模塊

### 1. Report Job Manager (`report_job_manager.py`)

**職責**: 創建、隊列化、跟蹤報告生成任務

```python
class ReportJobManager:
    async def create_job(self, user_id: str, report_type: str, 
                        scheduled_date: str, priority: int = 50) -> str:
        """
        創建新任務並將其入隊。
        Returns: job_id (UUID)
        """
        
    async def get_job_status(self, job_id: str) -> Dict[str, Any]:
        """查詢任務狀態 (queued, running, completed, failed)"""
        
    async def resume_failed_job(self, job_id: str, from_stage: int = 0) -> str:
        """中斷恢復：從指定階段重新開始"""
```

### 2. Job Worker Pool (`job_worker.py`)

**職責**: 消費隊列、執行 5 階段管道、處理錯誤與超時

```python
class JobWorker:
    async def process_job(self, job_id: str) -> Dict[str, Any]:
        """
        Main loop:
        1. Pop job from queue
        2. Run stage pipeline (checkpoint after each stage)
        3. Update job_telemetry
        4. Dispatch notifications on completion
        """
```

### 3. Stage Pipeline (`workflow_stages.py`)

**職責**: 將工作流分解為 5 個可恢復的階段

| 階段 | 名稱 | 超時 | 職責 |
|------|------|------|------|
| 1 | **Queue** | 10s | 驗證、初始化、檢查前置條件 |
| 2 | **Fetch** | 30s | 市場數據、投資組合快照、交易歷史 |
| 3 | **Assemble** | 20s | 數據聚合、上下文構建、KPI 計算 |
| 4 | **Synthesis** | 180s | LLM 調用（自動降級）、報告生成 |
| 5 | **Dispatch** | 30s | 通知、DB 持久化、歸檔 |

**每階段特性**:
- ✅ 原子性檢查點 (成功→checkpoint)
- ✅ 自動重試（指數退避）
- ✅ 遙測埋點（開始/結束/狀態）
- ✅ 超時保護

### 4. Model Router & Fallback (`model_router_enterprise.py`)

**職責**: 階段感知的模型路由與自動降級

```python
class EnterpriseModelRouter(SettingsAwareModelRouter):
    async def get_model_with_fallback(self, user_id: str, tier: str, 
                                      stage: str = None) -> str:
        """
        1. 讀取用戶設置 (tier preference)
        2. 首次嘗試：用戶首選 (e.g., Smart)
        3. 失敗 → 降級到 Fast
        4. 仍失敗 → 降級到 Nano
        5. 所有失敗 → 記錄告警，返回 None
        """
        
    async def handle_synthesis_timeout(self, job_id: str, 
                                      attempted_model: str) -> str:
        """合成超時 → 自動降級 + 重試"""
```

---

## 數據層設計

### 新表: `report_jobs`

**職責**: 追蹤每個報告生成任務的生命週期

```sql
CREATE TABLE report_jobs (
    id              TEXT PRIMARY KEY,                    -- UUID
    user_id         TEXT NOT NULL,
    report_type     TEXT NOT NULL,              -- 'daily', 'weekly'
    scheduled_date  DATE NOT NULL,              -- Report date
    
    -- Job Status
    status          TEXT NOT NULL,              -- queued, running, completed, failed
    current_stage   INT,                        -- 1-5 (or NULL if not started)
    priority        INT DEFAULT 50,             -- Queue priority (0-100)
    
    -- Timestamps
    created_at      TIMESTAMP DEFAULT NOW(),
    started_at      TIMESTAMP,
    completed_at    TIMESTAMP,
    
    -- Failure Info
    error_message   TEXT,
    error_details   JSONB,
    
    -- Output References
    report_id       TEXT,                       -- FK to reports.id (when done)
    
    -- Checkpointing
    checkpoint_data JSONB,                      -- Partial results for resume
    last_checkpoint_stage INT,
    
    -- Metadata
    model_used      TEXT,                       -- Which LLM model was used
    cost_estimate   FLOAT,                      -- Token cost estimate
    tags            TEXT[],                     -- For filtering/analysis
    
    FOREIGN KEY (user_id) REFERENCES settings(user_id),
    FOREIGN KEY (report_id) REFERENCES reports(id),
    INDEX idx_user_status (user_id, status),
    INDEX idx_scheduled_date (scheduled_date),
    INDEX idx_created_at (created_at)
);
```

### 新表: `job_telemetry`

**職責**: 分佈式追蹤（5 階段，每階段的指標）

```sql
CREATE TABLE job_telemetry (
    id                  SERIAL PRIMARY KEY,
    job_id              TEXT NOT NULL,
    stage               INT NOT NULL,                  -- 1-5
    stage_name          TEXT,                         -- 'Queue', 'Fetch', 'Assemble', 'Synthesis', 'Dispatch'
    
    -- Timing
    started_at          TIMESTAMP DEFAULT NOW(),
    completed_at        TIMESTAMP,
    duration_ms         INT,
    
    -- Metrics
    status              TEXT,                         -- 'queued', 'running', 'success', 'failed', 'timeout'
    model_used          TEXT,
    tokens_input        INT,
    tokens_output       INT,
    cost_usd            FLOAT,
    
    -- Error Tracking
    error_code          TEXT,
    error_message       TEXT,
    retry_count         INT DEFAULT 0,
    
    -- Context
    metadata            JSONB,                        -- stage-specific data
    
    FOREIGN KEY (job_id) REFERENCES report_jobs(id),
    INDEX idx_job_stage (job_id, stage),
    INDEX idx_completed_at (completed_at)
);
```

### 修改表: `reports`

**新增列**:

```sql
ALTER TABLE reports ADD COLUMN IF NOT EXISTS job_id TEXT;
ALTER TABLE reports ADD CONSTRAINT fk_reports_job_id 
    FOREIGN KEY (job_id) REFERENCES report_jobs(id);

ALTER TABLE reports ADD COLUMN IF NOT EXISTS generation_model TEXT;
ALTER TABLE reports ADD COLUMN IF NOT EXISTS generation_cost_usd FLOAT;
ALTER TABLE reports ADD COLUMN IF NOT EXISTS is_draft BOOLEAN DEFAULT FALSE;

CREATE INDEX idx_reports_job_id ON reports(job_id);
```

---

## 隊列層架構

詳細文件：[安全存儲與 Redis 任務隊列](./04_Data_Storage/安全存儲與Redis任務隊列-Secure-Storage-Redis-Queue.md)

### Redis 隊列設計

```
Redis Instance: advisor_prod_cache

Queues:
├─ report:daily:queue          # 日報隊列 (FIFO + priority)
├─ report:weekly:queue         # 週報隊列
├─ report:priority:queue       # 優先隊列 (手動觸發)
├─ report:dlq:failed           # Dead Letter Queue (失敗 3 次)

Locks & Semaphores:
├─ job:${job_id}:lock          # 防止重複處理
├─ worker:${worker_id}:health  # Worker 心跳

State Stores:
├─ job:${job_id}:state         # Current job state (HSET)
├─ job:${job_id}:telemetry     # Aggregated metrics (LIST)
```

### Queue Entry Schema

```json
{
  "job_id": "550e8400-e29b-41d4-a716-446655440000",
  "user_id": "90693c07-6177-42df-97d9-915f3ce7c573",
  "report_type": "daily",
  "scheduled_date": "2026-04-23",
  "priority": 50,
  "created_at": "2026-04-23T00:00:00Z",
  "retry_count": 0,
  "metadata": {
    "source": "scheduler",     // or "manual"
    "requested_model_tier": "smart"
  }
}
```

---

## Workflow 分解

### 從單體到 5 階段管道

**舊架構** (同步、易超時):
```
async def run():
  fetch_market_data()           ❌ 易卡住 → 超時
  synthesize_with_llm()         ❌ LLM 慢 → 無法恢復
  dispatch()
```

**新架構** (分階段、可恢復):

```python
class WorkflowStages:
    
    async def stage_1_queue_init(self, job: ReportJob) -> Dict:
        """
        ✅ Validate job inputs
        ✅ Check user subscription / quota
        ✅ Acquire job lock
        ✅ Checkpoint: job.status = 'running', current_stage = 1
        """
        
    async def stage_2_fetch_data(self, job: ReportJob) -> Dict:
        """
        ✅ Fetch market data (30s timeout)
        ✅ Fetch portfolio snapshot
        ✅ Fetch transaction history
        ✅ Checkpoint: save to job.checkpoint_data['market_data']
        """
        
    async def stage_3_assemble_context(self, job: ReportJob) -> Dict:
        """
        ✅ Aggregate data from stage 2
        ✅ Calculate KPIs
        ✅ Build LLM context (< 50KB)
        ✅ Checkpoint: save to job.checkpoint_data['context']
        """
        
    async def stage_4_synthesize_report(self, job: ReportJob) -> Dict:
        """
        ✅ Call LLM with automatic fallback
        ✅ Timeout: 180s
        ✅ Fallback chain: Smart → Fast → Nano
        ✅ Parse + validate output
        ✅ Checkpoint: save to job.checkpoint_data['report_text']
        """
        
    async def stage_5_dispatch(self, job: ReportJob) -> Dict:
        """
        ✅ Save report to DB
        ✅ Send notifications (Telegram + Email)
        ✅ Update job.status = 'completed'
        ✅ Log telemetry
        """
```

---

## 調度器改造

### 改造前後對比

| 方面 | 舊 | 新 |
|------|-----|-----|
| 觸發機制 | Cron (線性) | Cron → Redis Queue |
| 執行方式 | 同步 HTTP 請求 | 異步 Job Worker |
| 超時 | 300s 硬限制 | 無限制 (隊列化) |
| 恢復能力 | ❌ 無 | ✅ Checkpoint/Resume |
| 監控 | ❌ 基本 | ✅ 5 層遙測 |
| 模型降級 | ❌ Fail fast | ✅ 自動降級 |

### New Scheduler Mode Flags

```bash
# 原有模式
docker exec advisor_prod_scheduler python app.py --mode daily --user_id <uid>

# 新模式 - 隊列化（推薦）
docker exec advisor_prod_scheduler python app.py \
  --mode daily \
  --user_id <uid> \
  --async                           # 非阻塞，返回 job_id
  --queue-priority 50

# 新模式 - 背景工作者
docker exec advisor_prod_scheduler python app.py \
  --worker \                        # 啟動工作者循環
  --concurrency 4                   # 4 個並行任務

# 新模式 - 查詢狀態
docker exec advisor_prod_scheduler python app.py \
  --status <job_id>
```

---

## 自動降級策略

### Fallback Chain

```
┌─────────────────────────────────────┐
│ Request synthesis for user          │
│ Tier: Smart (from settings)         │
└──────────────┬──────────────────────┘
               ↓
        ┌──────────────┐
        │ Try Smart    │  (e.g., google/gemini-2.0-pro-exp-02-05)
        │ Model        │  Timeout: 180s
        └──────┬───────┘
               ↓
        ┌─────────────────────┐
        │ Success? Return     │
        └───────┬─────────────┘
                │ NO
                ↓
        ┌──────────────┐
        │ Try Fast     │  (e.g., anthropic/claude-3.5-sonnet)
        │ Model        │  Timeout: 120s
        └──────┬───────┘
               ↓
        ┌─────────────────────┐
        │ Success? Return     │
        └───────┬─────────────┘
                │ NO
                ↓
        ┌──────────────┐
        │ Try Nano     │  (e.g., anthropic/claude-3-haiku)
        │ Model        │  Timeout: 60s
        └──────┬───────┘
               ↓
        ┌─────────────────────┐
        │ Success? Return     │
        └───────┬─────────────┘
                │ NO
                ↓
        ┌──────────────┐
        │ FAIL         │  Log & Alert
        │ Use fallback │  (e.g., cached template)
        │ template     │
        └──────────────┘
```

### 降級策略代碼

```python
class SynthesisWithFallback:
    
    async def synthesize_with_auto_fallback(self, 
                                           user_id: str, 
                                           context: Dict,
                                           job_id: str) -> Tuple[str, str]:
        """
        Returns: (report_text, model_used)
        """
        tiers = ["smart", "fast", "nano"]
        last_error = None
        
        for tier in tiers:
            try:
                model = self.router.get_model(user_id, tier)
                result = await asyncio.wait_for(
                    self.gateway.chat(messages, config),
                    timeout=self.tier_timeouts[tier]
                )
                # Success
                return result, model
                
            except asyncio.TimeoutError:
                last_error = f"{tier} timeout"
                telemetry.record_stage_failure(job_id, 'synthesis', tier, 'timeout')
                continue
                
            except Exception as e:
                last_error = str(e)
                telemetry.record_stage_failure(job_id, 'synthesis', tier, str(type(e)))
                continue
        
        # All tiers failed
        raise SynthesisFailedError(f"All tiers failed: {last_error}")
```

---

## 監控與遙測

### 5 層遙測架構

```
Level 1: Job-Level Metrics
├─ job_id, user_id, status
├─ total_duration, cost_estimate
├─ created_at, completed_at

Level 2: Stage-Level Metrics (job_telemetry)
├─ stage_name, stage_duration_ms
├─ model_used, tokens_in/out, cost_usd
├─ error_code, retry_count

Level 3: Request-Level Metrics (LLM calls)
├─ Request UUID, timestamp
├─ Model, provider, tokens
├─ Latency, error

Level 4: Worker Metrics
├─ Worker ID, health status
├─ Jobs processed, success rate
├─ Queue depth, avg processing time

Level 5: System Metrics
├─ Redis queue depth by type
├─ Worker pool utilization
├─ Daily/weekly job success rates
├─ Cost aggregation by user/tier
```

### Prometheus Metrics Export

```python
class TelemetryExporter:
    
    # Job metrics
    job_total = Counter('report_jobs_total', 'Total jobs', ['user_id', 'report_type', 'status'])
    job_duration = Histogram('report_job_duration_seconds', 'Job duration', ['user_id', 'report_type'])
    
    # Stage metrics
    stage_duration = Histogram('report_stage_duration_seconds', 'Stage duration', ['stage_name', 'status'])
    stage_total = Counter('report_stage_total', 'Stage executions', ['stage_name', 'status'])
    
    # Model metrics
    model_tokens = Counter('llm_tokens_total', 'Tokens used', ['model', 'direction'])
    model_cost = Counter('llm_cost_usd', 'Cost in USD', ['model', 'user_id'])
    
    # Queue metrics
    queue_depth = Gauge('report_queue_depth', 'Queue depth', ['queue_type'])
    
    # Worker metrics
    worker_jobs = Counter('worker_jobs_processed', 'Jobs processed', ['worker_id', 'status'])
```

### 儀表板查詢 (Grafana)

- Job Success Rate by User
- Average Stage Duration by Type
- Model Fallback Frequency
- Cost Distribution by Tier
- Worker Pool Health

---

## 部署拓撲

### Docker Compose 擴展

```yaml
services:
  advisor_prod_scheduler:
    # [existing config...]
    environment:
      QUEUE_BACKEND: redis
      QUEUE_REDIS_URL: redis://advisor_prod_cache:6379
      WORKER_CONCURRENCY: 4
      TELEMETRY_ENABLED: "true"

  # NEW: Job Worker Pool
  advisor_prod_worker_1:
    image: advisor:latest
    command: >
      python /workspace/services/scheduler/src/app.py
      --worker
      --concurrency 2
      --worker-id worker-1
    volumes:
      - ./src:/workspace/src:ro
    environment:
      PYTHONUNBUFFERED: "1"
      QUEUE_REDIS_URL: redis://advisor_prod_cache:6379
    depends_on:
      - advisor_prod_db
      - advisor_prod_cache
    networks:
      - advisor_network

  advisor_prod_worker_2:
    # [duplicate with worker-id: worker-2]

  advisor_prod_telemetry:
    image: prom/prometheus:latest
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - ./telemetry_data:/prometheus
    ports:
      - "9090:9090"
```

### 伸縮性

- ✅ 水平伸縮：添加更多 worker 容器
- ✅ 隊列優先級：不同用戶可設置優先級
- ✅ 多租戶隔離：每用戶獨立隊列

---

## 實施時間表

| 階段 | 任務 | 預計時間 | 狀態 |
|------|------|----------|------|
| 1 | 架構設計 & DB Schema | 1h | ✅ |
| 2 | Redis Queue 層 | 2h | ✅ |
| 3 | Workflow 分解 (5 階段) | 3h | ✅ |
| 4 | 調度器改造 | 2h | ✅ |
| 5 | 自動降級策略 | 1.5h | ✅ |
| 6 | 遙測 & 監控 | 2h | ✅ |
| 7 | 端到端測試 & 驗證 | 2h | ✅ |
| 8 | Wiki + 文檔更新 | 1h | ✅ |

---

## 參考文獻

- [Job Queue Pattern](https://en.wikipedia.org/wiki/Job_queue)
- [Circuit Breaker Pattern](https://martinfowler.com/bliki/CircuitBreaker.html)
- [Fallback Strategies for Microservices](https://docs.microsoft.com/en-us/azure/architecture/patterns/)
- [Distributed Tracing with OpenTelemetry](https://opentelemetry.io/)

---

**附註**: 本文件將隨著實施進展持續更新。
