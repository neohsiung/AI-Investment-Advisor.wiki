# 企業版部署指南 (Enterprise Deployment Guide)

**版本**: 1.0.0  
**更新日期**: 2026-04-23  
**適用對象**: DevOps / Infrastructure 工程師

---

## 📋 快速開始

### 1️⃣ 先決條件

```bash
# 檢查環境
docker --version              # Docker 20.10+
docker-compose --version      # Docker Compose 2.0+
redis-cli --version           # Redis CLI (用於測試)
psql --version                # PostgreSQL Client 14+

# 檢查網絡連接
curl http://advisor_prod_cache:6379    # Redis 連接
psql -h advisor_prod_db -U postgres    # PostgreSQL 連接
```

### 2️⃣ 部署資料庫遷移

```bash
cd /Users/neohsiung/Work/Projects/AI/investment-advisor

# 執行 Alembic 遷移以建立新表
docker exec advisor_prod_db alembic upgrade head

# 驗證新表
docker exec advisor_prod_db psql -U postgres -d portfolio -c "\dt"
```

**預期輸出**:
```
 public | report_jobs            | table
 public | job_telemetry          | table
 public | reports                | table (modified)
```

### 3️⃣ 啟動 Worker 池

```bash
# 在 Docker Compose 中添加 worker 服務（見下方配置）
docker-compose up -d advisor_prod_worker_1 advisor_prod_worker_2

# 驗證 worker 狀態
docker logs advisor_prod_worker_1
docker logs advisor_prod_worker_2
```

### 4️⃣ 測試隊列流程

```bash
# 測試：排隊一個日報
docker exec advisor_prod_scheduler python /workspace/services/scheduler/src/app.py \
  --mode daily \
  --user_id 90693c07-6177-42df-97d9-915f3ce7c573 \
  --async

# 預期：輸出 job_id
# 範例: Job queued: 550e8400-e29b-41d4-a716-446655440000

# 查詢任務狀態
docker exec advisor_prod_scheduler python /workspace/services/scheduler/src/app.py \
  --status 550e8400-e29b-41d4-a716-446655440000
```

---

## 🏗️ 架構部署

### Docker Compose 擴展

在 `docker-compose.yml` 中添加：

```yaml
version: '3.8'

services:
  # [existing services...]
  
  # NEW: Job Worker Pool (2-4 workers)
  advisor_prod_worker_1:
    image: advisor:latest
    container_name: advisor_prod_worker_1
    command: >
      python /workspace/services/scheduler/src/app.py
      --worker
      --concurrency 2
      --worker-id worker-1
    
    environment:
      PYTHONUNBUFFERED: "1"
      QUEUE_REDIS_URL: redis://advisor_prod_cache:6379
      DATABASE_URL: postgresql://postgres:password@advisor_prod_db:5432/portfolio
      AI_PROVIDER: OpenRouter
      OPENROUTER_API_KEY: ${OPENROUTER_API_KEY}
    
    volumes:
      - ./src:/workspace/src:ro
      - ./services/scheduler/src:/workspace/services/scheduler/src:ro
      - ./logs:/workspace/logs
    
    depends_on:
      - advisor_prod_db
      - advisor_prod_cache
      - advisor_prod_api
    
    networks:
      - advisor_network
    
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  advisor_prod_worker_2:
    image: advisor:latest
    container_name: advisor_prod_worker_2
    command: >
      python /workspace/services/scheduler/src/app.py
      --worker
      --concurrency 2
      --worker-id worker-2
    
    environment:
      PYTHONUNBUFFERED: "1"
      QUEUE_REDIS_URL: redis://advisor_prod_cache:6379
      DATABASE_URL: postgresql://postgres:password@advisor_prod_db:5432/portfolio
      AI_PROVIDER: OpenRouter
      OPENROUTER_API_KEY: ${OPENROUTER_API_KEY}
    
    volumes:
      - ./src:/workspace/src:ro
      - ./services/scheduler/src:/workspace/services/scheduler/src:ro
      - ./logs:/workspace/logs
    
    depends_on:
      - advisor_prod_db
      - advisor_prod_cache
      - advisor_prod_api
    
    networks:
      - advisor_network
    
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  # Monitor Service (可選)
  advisor_prod_monitor:
    image: prom/prometheus:latest
    container_name: advisor_prod_monitor
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    ports:
      - "9090:9090"
    networks:
      - advisor_network
    restart: unless-stopped

  # Grafana for dashboards (可選)
  advisor_prod_grafana:
    image: grafana/grafana:latest
    container_name: advisor_prod_grafana
    environment:
      GF_SECURITY_ADMIN_PASSWORD: admin
    ports:
      - "3000:3000"
    volumes:
      - grafana_data:/var/lib/grafana
      - ./monitoring/grafana/dashboards:/etc/grafana/provisioning/dashboards
    networks:
      - advisor_network
    restart: unless-stopped

volumes:
  prometheus_data:
  grafana_data:

networks:
  advisor_network:
    driver: bridge
```

### 環境變數 (.env)

```bash
# .env
OPENROUTER_API_KEY=sk-or-...
DATABASE_URL=postgresql://postgres:PASSWORD@advisor_prod_db:5432/portfolio
QUEUE_REDIS_URL=redis://advisor_prod_cache:6379
AI_PROVIDER=OpenRouter

# Worker Configuration
WORKER_CONCURRENCY=2
WORKER_MAX_RETRIES=3
QUEUE_BATCH_SIZE=10

# Monitoring
TELEMETRY_ENABLED=true
PROMETHEUS_PORT=9090
```

---

## 🚀 生產部署步驟

### Step 1: 準備環境

```bash
# 複製環境文件
cp .env.example .env

# 編輯 .env 填寫敏感資訊
nano .env

# 驗證 Redis 連接
redis-cli -h advisor_prod_cache ping
# 預期: PONG
```

### Step 2: 執行數據庫遷移

```bash
# 備份現有數據庫
docker exec advisor_prod_db pg_dump -U postgres portfolio > backup_$(date +%Y%m%d).sql

# 執行遷移
docker exec advisor_prod_db \
  alembic upgrade head \
  -c /alembic.ini

# 驗證新表
docker exec advisor_prod_db psql -U postgres -d portfolio -c "SELECT COUNT(*) FROM report_jobs;"
# 預期: 0 rows (新表為空)
```

### Step 3: 啟動 Worker 池

```bash
# 更新 docker-compose.yml 以包含 worker 服務
# 然後執行:

docker-compose up -d advisor_prod_worker_1 advisor_prod_worker_2

# 等待 workers 啟動
sleep 10

# 檢查日誌
docker logs -f advisor_prod_worker_1 &
docker logs -f advisor_prod_worker_2 &
```

### Step 4: 驗證隊列連接

```bash
# 連接到 Redis
docker exec -it advisor_prod_cache redis-cli

# 檢查隊列狀態
127.0.0.1:6379> KEYS report:*:queue
1) "report:daily:queue"
2) "report:weekly:queue"
3) "report:priority:queue"
4) "report:dlq:failed"

127.0.0.1:6379> ZCARD report:daily:queue
(integer) 0  # 空隊列是正常的
```

### Step 5: 測試端到端流程

```bash
# 1. 排隊一個日報
JOB_ID=$(docker exec advisor_prod_scheduler python /workspace/services/scheduler/src/app.py \
  --mode daily \
  --user_id 90693c07-6177-42df-97d9-915f3ce7c573 \
  --async 2>&1 | grep "Job queued:" | cut -d' ' -f3)

echo "Job ID: $JOB_ID"

# 2. 監控任務執行
watch -n 2 "docker exec advisor_prod_scheduler python /workspace/services/scheduler/src/app.py --status $JOB_ID"

# 3. 檢查報告是否生成
docker exec advisor_prod_db psql -U postgres -d portfolio -c \
  "SELECT id, created_at, published_at FROM reports WHERE job_id = '$JOB_ID' LIMIT 1;"
```

### Step 6: 監控與告警

```bash
# 設置 Prometheus 數據收集
docker exec advisor_prod_monitor curl -s http://localhost:9090/-/healthy
# 預期: Prometheus Server is Healthy

# 檢查 worker 健康狀態
docker exec advisor_prod_worker_1 curl -s http://localhost:8000/health
# 預期: {"status": "healthy", "workers": 2, ...}
```

---

## 📊 監控儀表板

### Prometheus 查詢

```promql
# 日報成功率
rate(report_jobs_total{report_type="daily", status="completed"}[1h]) 
  / 
rate(report_jobs_total{report_type="daily"}[1h])

# 平均合成時間（秒）
histogram_quantile(0.95, 
  rate(report_stage_duration_seconds_bucket{stage_name="Synthesis"}[5m]))

# Worker 池利用率
(
  sum(rate(worker_jobs_processed_total{status="success"}[5m])) 
  +
  sum(rate(worker_jobs_processed_total{status="failed"}[5m]))
)
/ 
(count(worker_jobs_processed_total) * 0.1)  # 假設 10 jobs/sec 最大

# 模型降級頻率（Smart → Fast）
rate(llm_fallback_total{from_tier="smart", to_tier="fast"}[1h])
```

### Grafana 儀表板

創建 `monitoring/grafana/dashboards/pad-enterprise.json`:

```json
{
  "dashboard": {
    "title": "PAD Enterprise Dashboard",
    "panels": [
      {
        "title": "Daily Job Success Rate",
        "targets": [
          {
            "expr": "rate(report_jobs_total{report_type=\"daily\",status=\"completed\"}[1h]) / rate(report_jobs_total{report_type=\"daily\"}[1h])",
            "legendFormat": "Success Rate"
          }
        ]
      },
      {
        "title": "Average Synthesis Duration",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(report_stage_duration_seconds_bucket{stage_name=\"Synthesis\"}[5m]))",
            "legendFormat": "p95 Duration (s)"
          }
        ]
      },
      {
        "title": "Model Tier Usage",
        "targets": [
          {
            "expr": "sum by (tier) (rate(llm_tokens_total[5m]))",
            "legendFormat": "{{tier}}"
          }
        ]
      },
      {
        "title": "Queue Depth",
        "targets": [
          {
            "expr": "report_queue_depth",
            "legendFormat": "{{queue_type}}"
          }
        ]
      }
    ]
  }
}
```

---

## 🔧 故障排除

### Worker 不處理任務

```bash
# 檢查 worker 日誌
docker logs advisor_prod_worker_1 | tail -50

# 常見原因:
# 1. Redis 連接失敗
# 2. 數據庫連接失敗
# 3. 任務 lock 衝突

# 強制清除 deadlock lock
docker exec advisor_prod_cache redis-cli DEL job:$(UUID):lock
```

### 任務超時

```bash
# 檢查合成階段是否慢
docker logs advisor_prod_worker_1 | grep -i "synthesis\|timeout"

# 測試 LLM 響應時間
curl -X POST https://openrouter.ai/api/v1/chat/completions \
  -H "Authorization: Bearer $OPENROUTER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "google/gemini-2.0-pro-exp-02-05",
    "messages": [{"role": "user", "content": "Hi"}],
    "max_tokens": 100
  }'

# 如果太慢，編輯用戶設置以使用 fast/nano 層
docker exec advisor_prod_db psql -U postgres -d portfolio -c "
  UPDATE settings 
  SET llm_tier = 'fast' 
  WHERE user_id = '90693c07-6177-42df-97d9-915f3ce7c573';
"
```

### 隊列堆積

```bash
# 檢查隊列深度
docker exec advisor_prod_cache redis-cli ZCARD report:daily:queue

# 如果堆積，檢查 worker 是否正常運行
docker ps | grep advisor_prod_worker

# 增加 worker 並發度
docker exec advisor_prod_worker_1 \
  python /workspace/services/scheduler/src/app.py \
  --worker --concurrency 4  # 從 2 增加到 4
```

### Dead Letter Queue 堆積

```bash
# 檢查失敗的任務
docker exec advisor_prod_cache redis-cli LRANGE report:dlq:failed 0 10

# 檢查失敗原因
docker exec advisor_prod_db psql -U postgres -d portfolio -c "
  SELECT job_id, status, error_message 
  FROM report_jobs 
  WHERE status = 'failed' 
  ORDER BY created_at DESC 
  LIMIT 10;
"

# 手動恢復失敗的任務
docker exec advisor_prod_scheduler python /workspace/services/scheduler/src/app.py \
  --resume-job JOB_ID \
  --from-stage 1
```

---

## 📈 性能優化

### 調整 Worker 並發度

```yaml
# docker-compose.yml 中的 advisor_prod_worker_1
command: python /workspace/services/scheduler/src/app.py \
  --worker \
  --concurrency 4         # ← 根據 CPU 調整 (建議: CPU核心數)
  --worker-id worker-1
```

**推薦值**:
- 小型部署 (< 10 用戶): concurrency = 2
- 中型部署 (10-100 用戶): concurrency = 4
- 大型部署 (100+ 用戶): concurrency = 8-16

### Redis 優化

```bash
# 檢查 Redis 內存使用
docker exec advisor_prod_cache redis-cli INFO memory

# 設置最大內存政策
docker exec advisor_prod_cache redis-cli CONFIG SET maxmemory 2gb
docker exec advisor_prod_cache redis-cli CONFIG SET maxmemory-policy allkeys-lru
```

### 數據庫優化

```sql
-- 創建索引以加快查詢
CREATE INDEX idx_report_jobs_user_status ON report_jobs(user_id, status);
CREATE INDEX idx_job_telemetry_job_stage ON job_telemetry(job_id, stage);

-- 分析查詢計劃
EXPLAIN ANALYZE 
  SELECT * FROM report_jobs 
  WHERE user_id = '...' AND status = 'queued' 
  ORDER BY priority DESC;
```

---

## ✅ 檢查清單

部署前的最終檢查:

- [ ] 所有環境變數已設置 (.env)
- [ ] 數據庫遷移已執行 (report_jobs, job_telemetry 表存在)
- [ ] Redis 連接正常
- [ ] 至少 2 個 worker 容器啟動
- [ ] 隊列連接測試通過
- [ ] Prometheus 和 Grafana（可選）已配置
- [ ] 備份已創建
- [ ] 團隊已通知（如適用）

---

## 📞 支持與聯繫

如遇問題，請檢查：
1. Worker 日誌: `docker logs advisor_prod_worker_1`
2. Redis 連接: `redis-cli -h advisor_prod_cache ping`
3. 數據庫連接: `psql -h advisor_prod_db -U postgres`
4. Sentry/監控面板: `http://localhost:3000`

---

**版本變更歷史**:
- v1.0.0 (2026-04-23): 初始企業版部署指南
