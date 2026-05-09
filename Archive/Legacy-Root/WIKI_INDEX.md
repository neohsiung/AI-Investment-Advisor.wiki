# 企業版完整架構與 Wiki 索引

**版本**: 1.0.0  
**編製日期**: 2026-04-23  
**文件清單**: 5 份核心文檔

---

## 📚 Wiki 文檔導航

### 🏗️ 架構與設計

| 文檔 | 目的 | 讀者 |
|------|------|------|
| [ENTERPRISE_ARCHITECTURE.md](ENTERPRISE_ARCHITECTURE) | 系統架構概覽、8 階段管道、技術決策 | 架構師、Tech Lead |
| [五階段非同步管線](五階段非同步管線-5-Stage-Pipeline) | 詳解 5-Stage 管道、檢查點與恢復邏輯 | 開發者、架構師 |
| [企業級 LLM 路由與容錯](企業級LLM路由與容錯-Enterprise-LLM-Routing) | 模型降級鏈、超時管理與成本控制 | 開發者、Tech Lead |
| [安全存儲與 Redis 任務隊列](安全存儲與Redis任務隊列-Secure-Storage-Redis-Queue) | 數據加密 (Fernet)、Redis ZSET 隊列與 DLQ | DevOps、後端開發 |
| [DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE) | 完整部署步驟、Docker 配置、環境設置 | DevOps / SRE |
| [INFRASTRUCTURE_STABILIZATION_V10.md](INFRASTRUCTURE_STABILIZATION_V10) | **(NEW)** Celery 遷移與動態風險控管邏輯 | DevOps、架構師 |
| [OPERATIONS_MANUAL.md](OPERATIONS_MANUAL) | 日常運維、故障排除、性能調優 | 運營團隊 / on-call |
| [Agent-Playbook.md](Agent-Playbook) | **(NEW)** AI Agent 操作手冊、基礎設施配置與故障排除工作流 | 接手 Agent、維運團隊 |
| [Gamma 成本優化規劃](Gamma成本優化規劃-Gamma-Cost-Optimization-Plan) | LLM 認知分層、語義快取、動態 Tier 降級策略 | 架構師、Tech Lead |
| [前端整合待辦](前端整合待辦-Frontend-Integration-TODO) | 後端已就緒但前端尚未對接的功能清單 | 前端開發 |

### 📊 數據模型

| 表名 | 用途 | 關鍵字段 |
|------|------|----------|
| `report_jobs` | 任務隊列與狀態追蹤 | `job_id`, `status`, `current_stage`, `checkpoint_data` |
| `job_telemetry` | 各階段性能指標 | `stage`, `duration_ms`, `model_used`, `tokens_*` |
| `reports` (modified) | 報告內容與生成源 | `job_id`, `generation_model`, `is_draft` |

### 🔄 處理流程

```
用戶請求
    ↓
[scheduler] → enqueue_daily_report()
    ↓
[Redis] report:daily:queue ← 優先級排序
    ↓
[worker pool] ← 4 個並發 worker
    ↓
[5-stage pipeline]
  1. Queue Init (10s)
  2. Fetch Data (30s)
  3. Assemble Context (20s)
  4. Synthesis with Fallback (180s)
  5. Dispatch (30s)
    ↓
[report_jobs] ← 狀態更新
[job_telemetry] ← 性能記錄
[reports] ← 報告内容
    ↓
通知 (Telegram + Email)
```

---

## 🎯 核心組件

### 1. Redis 隊列層 (`redis_queue_manager.py`)

**責任**: 優先級隊列、分布式鎖、重試管理

```python
# 排隊任務
job_id = await manager.enqueue_job(
    user_id="90693c07-...",
    report_type="daily",
    scheduled_date="2026-04-23",
    priority=50  # 0-100 (50=正常)
)

# 取出任務並獲取鎖
job = await manager.dequeue_job(worker_id="worker-1")

# 標記完成或失敗
await manager.mark_job_complete(job_id, report_id="rep-123")
# 或
await manager.mark_job_failed(job_id, error_message="Timeout")
# → 自動重試或移入 DLQ
```

**隊列結構**:
- `report:daily:queue` — 日報（優先級排序）
- `report:weekly:queue` — 周報
- `report:priority:queue` — 高優先級（用戶手動）
- `report:dlq:failed` — 失敗隊列（3 次重試後）

### 2. 5 階段流程 (`stages.py`)

**各階段超時與職責**:

| 階段 | 超時 | 輸入 | 輸出 | 失敗策略 |
|------|------|------|------|----------|
| Queue Init | 10s | job_id | user_id ✓ | 中止 |
| Fetch Data | 30s | user_id | market_data | 中止 |
| Assemble Context | 20s | market_data | llm_context | 中止 |
| **Synthesis** | **180s** | llm_context | report_text | **自動降級** |
| Dispatch | 30s | report_text | report_id | 重試 |

**Synthesis 自動降級鏈**:
```
Smart (120s timeout) → google/gemini-2.0-pro-exp-02-05
  ↓ (timeout/error)
Fast (90s timeout)  → anthropic/claude-3.5-sonnet
  ↓ (timeout/error)
Nano (60s timeout)  → anthropic/claude-3-haiku
  ↓ (timeout/error)
[FAIL] → DLQ
```

### 3. Worker 池 (`job_worker.py`)

**架構**:
```
JobWorkerPool (concurrency=4)
  ├─ JobWorker #1
  ├─ JobWorker #2
  ├─ JobWorker #3
  └─ JobWorker #4
```

**各 worker 獨立循環**:
```python
while running:
    job = await queue_manager.dequeue_job(worker_id)
    if job:
        stages = WorkflowStages(job.user_id, job.job_id, queue_manager)
        result = await stages.run_from_stage(current_stage)
        # 成功 → mark_job_complete()
        # 失敗 → mark_job_failed() → DLQ
```

### 4. 企業模型路由器 (`enterprise_router.py`)

**功能**:
- 根據用戶設置選擇初始層級（smart/fast/nano）
- 超時自動降級到下一層
- 記錄成本與 token 使用

```python
# 自動降級呼叫
response, model_used, metadata = await router.call_llm_with_auto_fallback(
    user_id="90693c07-...",
    messages=[...],
    job_id="job-123",
    initial_tier="smart"  # 可選，預設從設定讀取
)
# metadata = {
#   'tier_used': 'fast',
#   'attempts': 2,
#   'fallback_count': 1,
#   'attempted_tiers': ['smart', 'fast'],
#   'total_time': 45.3
# }
```

---

## 🛠️ 部署架構

### Docker 容器清單

```yaml
advisor_prod_api:
  - 主 API 服務 (FastAPI)
  - 端口: 8000

advisor_prod_scheduler:
  - 排隊觸發器
  - 命令: python app.py --scheduler
  - 職責: 定時排隊日報/周報

advisor_prod_worker_1, worker_2, ...:
  - 任務處理器 (4+ 個)
  - 命令: python app.py --worker --concurrency 2
  - 職責: 執行 5 階段管道

advisor_prod_db:
  - PostgreSQL 14+
  - 表: report_jobs, job_telemetry, reports, settings, ...

advisor_prod_cache:
  - Redis 6.2+
  - 用於: 隊列、鎖、臨時狀態

advisor_prod_notification (可選):
  - 通知服務
  - 發送 Telegram / Email
```

### 環境變數

```bash
# 資料庫
DATABASE_URL=postgresql://postgres:PASSWORD@advisor_prod_db:5432/portfolio

# 隊列
QUEUE_REDIS_URL=redis://advisor_prod_cache:6379

# LLM
OPENROUTER_API_KEY=sk-or-...
AI_PROVIDER=OpenRouter

# Worker
WORKER_CONCURRENCY=2
WORKER_MAX_RETRIES=3

# 監控
TELEMETRY_ENABLED=true
```

---

## 📈 性能指標

### 關鍵指標

```sql
-- 日報成功率 (24h)
SELECT 
  COUNT(CASE WHEN status='completed' THEN 1 END)::FLOAT / COUNT(*) * 100 as success_rate
FROM report_jobs
WHERE report_type='daily' AND created_at > NOW() - INTERVAL '24 hours';

-- 平均生成時間
SELECT 
  AVG(EXTRACT(EPOCH FROM (completed_at - started_at))) as avg_duration_sec
FROM report_jobs
WHERE status='completed' AND created_at > NOW() - INTERVAL '24 hours';

-- 模型使用分佈
SELECT 
  generation_model, 
  COUNT(*) as count,
  ROUND(100.0 * COUNT(*) / SUM(COUNT(*)) OVER (), 2) as pct
FROM reports
WHERE created_at > NOW() - INTERVAL '7 days'
GROUP BY generation_model
ORDER BY count DESC;

-- 階段瓶頸分析
SELECT 
  stage_name,
  AVG(duration_ms) as avg_ms,
  PERCENTILE_CONT(0.95) WITHIN GROUP (ORDER BY duration_ms) as p95_ms,
  COUNT(*) as samples
FROM job_telemetry
WHERE completed_at > NOW() - INTERVAL '7 days'
GROUP BY stage_name
ORDER BY avg_ms DESC;
```

### 監控儀表板 (Grafana/Prometheus)

- **隊列深度** — 實時隊列大小（daily/weekly/priority/dlq）
- **Worker 利用率** — 處理中任務數 / 總容量
- **成功率** — 已完成 / 總計 (%)
- **平均延遲** — p50/p95/p99 持續時間
- **模型使用** — 各層級使用次數
- **成本趨勢** — USD/day 消費

---

## 🔄 常見場景與解決方案

### Scenario A: 緊急增加報告生成速度

```bash
# 1. 臨時增加 worker 並發度
docker exec advisor_prod_worker_1 \
  python app.py --worker --concurrency 4  # 從 2→4

# 2. 降低優先級任務的 LLM 層級
docker exec advisor_prod_db psql -U postgres -d portfolio -c "
  UPDATE settings SET llm_tier = 'fast' 
  WHERE llm_tier = 'smart';
"

# 3. 監控隊列清理進度
watch -n 5 "docker exec advisor_prod_cache redis-cli ZCARD report:daily:queue"
```

### Scenario B: 某個用戶的報告一直失敗

```bash
# 1. 查看失敗原因
docker exec advisor_prod_db psql -U postgres -d portfolio -c "
  SELECT job_id, error_message, last_checkpoint_stage 
  FROM report_jobs 
  WHERE user_id='90693c07-...' AND status='failed'
  ORDER BY created_at DESC;
"

# 2. 如果是超時 → 降級 LLM 層級
docker exec advisor_prod_db psql -U postgres -d portfolio -c "
  UPDATE settings SET llm_tier = 'nano' 
  WHERE user_id = '90693c07-...';
"

# 3. 從檢查點恢復
docker exec advisor_prod_scheduler python app.py \
  --resume-job JOB_ID \
  --from-stage 1

# 4. 監控恢復
docker logs -f advisor_prod_worker_1 | grep JOB_ID
```

### Scenario C: 隊列堆積無法清理

```bash
# 1. 檢查 worker 狀態
docker ps | grep advisor_prod_worker

# 2. 如果 worker 已停止，重啟
docker restart advisor_prod_worker_1 advisor_prod_worker_2

# 3. 增加臨時 worker
docker run -d \
  --name advisor_prod_worker_temp \
  --network advisor_network \
  advisor:latest \
  python app.py --worker --concurrency 4

# 4. 監控進度
watch -n 2 "docker exec advisor_prod_cache redis-cli ZCARD report:daily:queue"

# 5. 清理完成後移除臨時 worker
docker stop advisor_prod_worker_temp && docker rm advisor_prod_worker_temp
```

---

## 📋 檢查清單

### 部署前

- [ ] 所有環境變數已設置
- [ ] 數據庫遷移已執行
- [ ] Redis 連接正常
- [ ] 至少 2 個 worker 容器可用
- [ ] 隊列測試通過 (enqueue → dequeue)
- [ ] 備份已創建
- [ ] 文檔已更新

### 生產環境

- [ ] Worker pool 正在運行 (4+ 實例)
- [ ] 隊列深度 < 100 (正常範圍)
- [ ] 日報成功率 > 95%
- [ ] 平均生成時間 < 120s
- [ ] DLQ 為空或 < 5 項
- [ ] 监控告警已配置
- [ ] on-call 團隊已受訓

---

## 🔗 相關連結

| 資源 | URL |
|------|-----|
| OpenRouter API 文檔 | https://openrouter.ai/docs |
| Redis 文檔 | https://redis.io/documentation |
| PostgreSQL 文檔 | https://www.postgresql.org/docs/ |
| Alembic 遷移指南 | https://alembic.sqlalchemy.org/ |
| Prometheus 查詢 | https://prometheus.io/docs/prometheus/latest/querying/ |

---

## ✅ Wiki 完成狀態

```
✅ ENTERPRISE_ARCHITECTURE.md      — 架構、決策、8 階段管道
✅ DEPLOYMENT_GUIDE.md             — 完整部署步驟、Docker 配置
✅ OPERATIONS_MANUAL.md            — 日常運維、故障排除、性能調優
✅ WIKI_INDEX.md (本文件)          — 導航、快速參考、檢查清單
✅ 數據庫遷移腳本                   — report_jobs, job_telemetry 表
✅ Redis 隊列層 (redis_queue_manager.py)
✅ 5 階段流程 (stages.py)
✅ Worker 池 (job_worker.py)
✅ 企業模型路由器 (enterprise_router.py)
```

---

## 📞 支援

遇到問題？

1. **查閱文檔** → 先檢查 [OPERATIONS_MANUAL.md](OPERATIONS_MANUAL)
2. **檢查日誌** → `docker logs advisor_prod_worker_1`
3. **測試連接** → Redis/DB/LLM API
4. **聯繫團隊** → Slack #pad-alerts

---

**文件版本**: 1.0.0  
**最後更新**: 2026-04-23  
**維護者**: DevOps 團隊
