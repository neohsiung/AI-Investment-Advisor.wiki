# 企業版運營手冊 (Enterprise Operations Manual)

**版本**: 1.0.0  
**更新日期**: 2026-04-23  
**適用對象**: 運營團隊 / SRE / DevOps

---

## 📋 日常監控與維護

### 每日檢查項目

```bash
#!/bin/bash
# daily_health_check.sh

echo "=== Portfolio Advisor Daily Health Check ==="
echo "Time: $(date)"

# 1. Worker Pool Status
echo -e "\n▶ Worker Pool Status:"
docker ps | grep advisor_prod_worker | awk '{print $1, $7}' | xargs -I {} docker inspect {} --format='{{.State.Status}}'

# 2. Queue Depth
echo -e "\n▶ Queue Depth:"
docker exec advisor_prod_cache redis-cli ZCARD report:daily:queue
docker exec advisor_prod_cache redis-cli ZCARD report:weekly:queue
docker exec advisor_prod_cache redis-cli ZCARD report:priority:queue
docker exec advisor_prod_cache redis-cli LLEN report:dlq:failed

# 3. Recent Job Completion Rate (Last 24h)
echo -e "\n▶ Job Completion Rate (Last 24h):"
docker exec advisor_prod_db psql -U postgres -d portfolio -c "
  SELECT 
    status, 
    COUNT(*) as count 
  FROM report_jobs 
  WHERE created_at > NOW() - INTERVAL '24 hours' 
  GROUP BY status;
"

# 4. Average Job Duration
echo -e "\n▶ Average Job Duration:"
docker exec advisor_prod_db psql -U postgres -d portfolio -c "
  SELECT 
    AVG(EXTRACT(EPOCH FROM (completed_at - started_at))) as avg_duration_sec,
    MAX(EXTRACT(EPOCH FROM (completed_at - started_at))) as max_duration_sec
  FROM report_jobs 
  WHERE status = 'completed' 
  AND completed_at > NOW() - INTERVAL '24 hours';
"

# 5. Failed Jobs
echo -e "\n▶ Failed Jobs (Last 24h):"
docker exec advisor_prod_db psql -U postgres -d portfolio -c "
  SELECT 
    job_id, 
    user_id, 
    error_message, 
    created_at 
  FROM report_jobs 
  WHERE status = 'failed' 
  AND created_at > NOW() - INTERVAL '24 hours' 
  ORDER BY created_at DESC;
"

# 6. Resource Usage
echo -e "\n▶ Docker Resource Usage:"
docker stats --no-stream advisor_prod_worker_1 advisor_prod_worker_2 advisor_prod_cache advisor_prod_db
```

### 運行每日檢查

```bash
chmod +x daily_health_check.sh
./daily_health_check.sh > health_$(date +%Y%m%d).log

# 設置 cron job
0 2 * * * cd /path/to/project && ./daily_health_check.sh >> /var/log/pad_health.log
```

---

## 🚨 常見故障與恢復

### Issue 1: 隊列堆積（Queue Backlog）

**症狀**:
```
report:daily:queue 中有大量未處理的任務
ZCARD report:daily:queue → 500+
```

**根本原因分析**:
```bash
# 檢查 worker 狀態
docker ps | grep advisor_prod_worker
# 如果顯示 Exited，說明 worker 已崩潰

# 檢查 worker 日誌
docker logs --since 1h advisor_prod_worker_1 | grep -i "error\|exception"

# 檢查數據庫連接
docker exec advisor_prod_db psql -U postgres -d portfolio -c "SELECT count(*) FROM pg_stat_activity;"
```

**恢復步驟**:

```bash
# Step 1: 重啟 worker 容器
docker restart advisor_prod_worker_1
docker restart advisor_prod_worker_2

# Step 2: 驗證連接恢復
sleep 5
docker logs advisor_prod_worker_1 | grep "Worker.*started"

# Step 3: 監控隊列清理進度
watch -n 5 "docker exec advisor_prod_cache redis-cli ZCARD report:daily:queue"

# Step 4: 如果隊列仍未清理，增加並發度
docker exec advisor_prod_worker_1 stop
# 編輯 docker-compose.yml，將 --concurrency 從 2 改為 4
docker-compose up -d advisor_prod_worker_1
```

---

### Issue 2: 合成超時（Synthesis Timeout）

**症狀**:
```
報告生成耗時 > 180 秒
日誌: "Stage 4: TIMEOUT after 180s"
```

**根本原因分析**:
```bash
# 檢查失敗的任務
docker exec advisor_prod_db psql -U postgres -d portfolio -c "
  SELECT 
    job_id, 
    model_used, 
    EXTRACT(EPOCH FROM (completed_at - started_at)) as duration_sec,
    error_message
  FROM report_jobs 
  WHERE status = 'failed' 
  AND error_message LIKE '%timeout%'
  ORDER BY created_at DESC 
  LIMIT 10;
"

# 測試 LLM 延遲
time curl -X POST https://openrouter.ai/api/v1/chat/completions \
  -H "Authorization: Bearer $OPENROUTER_API_KEY" \
  -d '{"model": "google/gemini-2.0-pro-exp-02-05", "messages": [{"role": "user", "content": "test"}]}'
```

**恢復步驟**:

```bash
# Step 1: 檢查當前用戶的模型層級
docker exec advisor_prod_db psql -U postgres -d portfolio -c "
  SELECT user_id, llm_tier FROM settings 
  WHERE user_id = '90693c07-6177-42df-97d9-915f3ce7c573';
"

# Step 2: 如果使用 Smart 層，降級到 Fast
docker exec advisor_prod_db psql -U postgres -d portfolio -c "
  UPDATE settings 
  SET llm_tier = 'fast' 
  WHERE user_id = '90693c07-6177-42df-97d9-915f3ce7c573';
"

# Step 3: 恢復失敗的任務
FAILED_JOB_ID=$(docker exec advisor_prod_db psql -U postgres -d portfolio -tc "
  SELECT job_id FROM report_jobs 
  WHERE status = 'failed' 
  ORDER BY created_at DESC 
  LIMIT 1;
")

docker exec advisor_prod_scheduler python /workspace/services/scheduler/src/app.py \
  --resume-job $FAILED_JOB_ID \
  --from-stage 4

# Step 4: 監控恢復進度
docker logs -f advisor_prod_worker_1 | grep $FAILED_JOB_ID
```

---

### Issue 3: 數據庫連接池耗盡（Connection Pool Exhausted）

**症狀**:
```
"FATAL: too many connections" in logs
報告無法完成，卡在 "Fetch Data" 階段
```

**根本原因分析**:
```bash
# 檢查數據庫連接
docker exec advisor_prod_db psql -U postgres -d portfolio -c "
  SELECT datname, count(*) as connection_count 
  FROM pg_stat_activity 
  GROUP BY datname;
"

# 檢查慢查詢
docker exec advisor_prod_db psql -U postgres -d portfolio -c "
  SELECT query, query_start 
  FROM pg_stat_activity 
  WHERE state = 'active' 
  ORDER BY query_start;
"
```

**恢復步驟**:

```bash
# Step 1: 檢查最大連接數
docker exec advisor_prod_db psql -U postgres -d portfolio -c "SHOW max_connections;"

# Step 2: 終止空閒連接
docker exec advisor_prod_db psql -U postgres -d portfolio -c "
  SELECT pg_terminate_backend(pid) 
  FROM pg_stat_activity 
  WHERE state = 'idle' 
  AND query_start < NOW() - INTERVAL '5 minutes';
"

# Step 3: 重啟 PostgreSQL
docker restart advisor_prod_db
sleep 10

# Step 4: 驗證恢復
docker exec advisor_prod_db psql -U postgres -d portfolio -c "SELECT 1;"
```

---

### Issue 4: Dead Letter Queue 堆積（DLQ Backlog）

**症狀**:
```
report:dlq:failed 隊列中有大量項目
任務在 3 次重試後失敗
```

**根本原因分析**:
```bash
# 查看 DLQ 中的任務
docker exec advisor_prod_cache redis-cli LRANGE report:dlq:failed 0 10

# 查看詳細的失敗信息
for JOB_ID in $(docker exec advisor_prod_cache redis-cli LRANGE report:dlq:failed 0 5); do
  docker exec advisor_prod_db psql -U postgres -d portfolio -c "
    SELECT job_id, status, error_message, last_checkpoint_stage 
    FROM report_jobs 
    WHERE job_id = '$JOB_ID';
  "
done
```

**恢復步驟**:

```bash
# Step 1: 分析失敗原因
docker exec advisor_prod_db psql -U postgres -d portfolio -c "
  SELECT 
    error_message, 
    COUNT(*) as count 
  FROM report_jobs 
  WHERE status = 'failed' 
  GROUP BY error_message 
  ORDER BY count DESC;
"

# Step 2: 根據原因恢復
# Case A: LLM 配額問題 → 更換 API 密鑰或等待重設
# Case B: 數據不一致 → 手動驗證並重新排隊
# Case C: 其他錯誤 → 檢查日誌並修復根本原因

# Step 3: 批量恢復 DLQ 中的任務
docker exec advisor_prod_scheduler python -c "
from src.infrastructure.queue.redis_queue_manager import RedisQueueManager
import asyncio

async def recover_dlq():
    manager = RedisQueueManager()
    await manager.connect()
    
    # 從 DLQ 中取出所有任務
    dlq_jobs = await manager.list_dlq_jobs(limit=100)
    
    # 重新排隊
    for job_id in dlq_jobs:
        await manager.resume_from_checkpoint(job_id, from_stage=0)
        print(f'Recovered: {job_id}')

asyncio.run(recover_dlq())
"

# Step 4: 監控恢復進度
watch -n 5 "docker exec advisor_prod_cache redis-cli LLEN report:dlq:failed"
```

---

## 📊 性能調優

### Scenario 1: 報告生成變慢

```bash
# 1. 檢查各階段耗時
docker exec advisor_prod_db psql -U postgres -d portfolio -c "
  SELECT 
    stage_name,
    AVG(duration_ms) as avg_ms,
    MAX(duration_ms) as max_ms,
    COUNT(*) as attempts
  FROM job_telemetry
  WHERE completed_at > NOW() - INTERVAL '24 hours'
  GROUP BY stage_name
  ORDER BY avg_ms DESC;
"

# 2. 如果 Synthesis 階段慢 → 降級 LLM 層級
docker exec advisor_prod_db psql -U postgres -d portfolio -c "
  UPDATE settings SET llm_tier = 'fast' WHERE llm_tier = 'smart';
"

# 3. 如果 Fetch Data 階段慢 → 檢查市場數據 API
curl -i https://api.marketdata.app/v1/quotes/...

# 4. 如果 Dispatch 階段慢 → 檢查通知服務
docker logs advisor_prod_notification | tail -20
```

### Scenario 2: Redis 內存不足

```bash
# 1. 檢查 Redis 內存
docker exec advisor_prod_cache redis-cli INFO memory

# 2. 清理過期隊列項目
docker exec advisor_prod_cache redis-cli EVAL "
  local keys = redis.call('KEYS', 'job:*:state')
  for i, k in ipairs(keys) do
    if redis.call('TTL', k) < 0 then
      redis.call('DEL', k)
    end
  end
  return #keys
" 0

# 3. 增加 Redis maxmemory
docker exec advisor_prod_cache redis-cli CONFIG SET maxmemory 4gb
docker exec advisor_prod_cache redis-cli CONFIG SET maxmemory-policy allkeys-lru
```

### Scenario 3: Worker CPU 使用率高

```bash
# 1. 降低並發度
docker-compose exec advisor_prod_worker_1 \
  python /workspace/services/scheduler/src/app.py \
  --worker --concurrency 2  # 從 4 改為 2

# 2. 增加 worker 實例
docker-compose up -d --scale advisor_prod_worker=4

# 3. 監控 CPU 使用率
docker stats --no-stream advisor_prod_worker_1 advisor_prod_worker_2
```

---

## 📝 定期任務

### 每周

- [ ] 檢查 DLQ 中的失敗任務
- [ ] 查看報告生成統計
- [ ] 驗證所有 worker 都在正常運行
- [ ] 檢查磁盤空間

```bash
# 周報腳本
docker exec advisor_prod_db psql -U postgres -d portfolio -c "
SELECT 
  TO_CHAR(DATE_TRUNC('week', created_at), 'YYYY-WW') as week,
  COUNT(*) as total_jobs,
  SUM(CASE WHEN status = 'completed' THEN 1 ELSE 0 END) as completed,
  ROUND(100.0 * SUM(CASE WHEN status = 'completed' THEN 1 ELSE 0 END) / COUNT(*), 2) as success_rate,
  AVG(EXTRACT(EPOCH FROM (completed_at - started_at))) as avg_duration_sec
FROM report_jobs
WHERE created_at > NOW() - INTERVAL '4 weeks'
GROUP BY 1
ORDER BY 1;
"
```

### 每月

- [ ] 備份數據庫
- [ ] 清理舊的遙測數據
- [ ] 更新文檔
- [ ] 審查成本與使用量

```bash
# 月度備份
docker exec advisor_prod_db pg_dump -U postgres portfolio | gzip > backup_$(date +%Y%m).sql.gz

# 清理 90 天前的遙測數據
docker exec advisor_prod_db psql -U postgres -d portfolio -c "
  DELETE FROM job_telemetry 
  WHERE completed_at < NOW() - INTERVAL '90 days';
"

# 月度成本報告
docker exec advisor_prod_db psql -U postgres -d portfolio -c "
  SELECT 
    DATE_TRUNC('month', created_at)::DATE as month,
    user_id,
    COUNT(*) as jobs,
    SUM(cost_estimate) as total_cost_usd,
    AVG(cost_estimate) as avg_cost_usd
  FROM report_jobs
  WHERE status = 'completed'
  GROUP BY 1, 2
  ORDER BY 1 DESC;
"
```

---

## 🚨 緊急聯繫

如遇以下情況，立即聯繫：

1. **所有 worker 離線** → 聯繫基礎設施團隊
2. **數據庫無響應** → 聯繫 DBA
3. **用戶報告大規模故障** → 啟動事件響應

**聯繫方式**:
- Slack: #pad-alerts
- PagerDuty: (待配置)
- Email: ops-team@company.com

---

## 📈 升級路徑

### 從 v0.x 升級到 Enterprise v1.0

```bash
# Step 1: 備份
docker exec advisor_prod_db pg_dump -U postgres portfolio > pre_upgrade_backup.sql

# Step 2: 執行遷移
docker exec advisor_prod_db alembic upgrade head

# Step 3: 驗證
docker exec advisor_prod_db psql -U postgres -d portfolio -c "\dt report_jobs;"

# Step 4: 啟動 worker
docker-compose up -d advisor_prod_worker_1 advisor_prod_worker_2

# Step 5: 測試
JOB_ID=$(docker exec advisor_prod_scheduler python /workspace/services/scheduler/src/app.py \
  --mode daily --user_id test --async 2>&1 | grep -o '[a-f0-9\-]\{36\}')

# 監控直到完成
watch -n 2 "docker exec advisor_prod_db psql -U postgres -d portfolio -c \"SELECT status FROM report_jobs WHERE job_id = '$JOB_ID';\""
```

---

**文件變更歷史**:
- v1.0.0 (2026-04-23): 初始企業版運營手冊
