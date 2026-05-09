# 企業版實施計劃 (Implementation Roadmap)

**版本**: 1.0.0  
**編製日期**: 2026-04-23  
**預計完成**: 2026-05-15  
**負責人**: Neo (Tech Lead) / DevOps Team

---

## 🎯 實施階段

### Phase 1️⃣: 基礎設施準備 (1 週)

#### 1.1 數據庫升級 (2 天)

```bash
# Day 1: 備份與測試
[ ] 備份現有 PostgreSQL 數據
    docker exec advisor_prod_db pg_dump -U postgres portfolio > backup_pre_enterprise.sql

[ ] 測試環境驗證遷移腳本
    # 在測試 DB 上運行遷移
    docker exec advisor_test_db alembic upgrade head

[ ] 驗證新表結構
    docker exec advisor_test_db psql -U postgres -d portfolio -c "\dt report_jobs"

# Day 2: 生產遷移
[ ] 排程維護窗口 (非高峰時段)
[ ] 執行 Alembic 遷移
    docker exec advisor_prod_db alembic upgrade head

[ ] 驗證表與索引
    docker exec advisor_prod_db psql -U postgres -d portfolio -c "
      SELECT tablename FROM pg_tables WHERE schemaname='public' ORDER BY tablename;
    "

[ ] 執行數據完整性檢查
    # 檢查所有報告是否正確關聯
    SELECT COUNT(*) as reports_without_job FROM reports WHERE job_id IS NULL;
```

**檢查清單**:
- [ ] 備份已驗證且可還原
- [ ] 遷移腳本在測試環境通過
- [ ] 新表已建立，索引正常
- [ ] 生產 DB 連接正常

---

#### 1.2 Redis 隊列部署 (2 天)

```bash
# Day 1: 配置與驗證
[ ] 確認 Redis 連接
    docker exec advisor_prod_cache redis-cli ping
    # 預期: PONG

[ ] 配置 Redis 持久化
    docker exec advisor_prod_cache redis-cli CONFIG SET appendonly yes
    docker exec advisor_prod_cache redis-cli CONFIG SET maxmemory 2gb
    docker exec advisor_prod_cache redis-cli CONFIG SET maxmemory-policy allkeys-lru

[ ] 測試隊列操作
    docker exec advisor_prod_cache redis-cli ZADD report:daily:queue 1 test
    docker exec advisor_prod_cache redis-cli ZCARD report:daily:queue

# Day 2: 隊列層部署
[ ] 部署 redis_queue_manager.py
    cp /path/to/redis_queue_manager.py /workspace/src/infrastructure/queue/

[ ] 安裝依賴
    pip install redis==5.0.0

[ ] 執行隊列 smoke 測試
    python -c "
    import asyncio
    from src.infrastructure.queue.redis_queue_manager import RedisQueueManager
    
    async def test():
        mgr = RedisQueueManager()
        await mgr.connect()
        job_id = await mgr.enqueue_job('test-user', 'daily', '2026-04-23')
        print(f'Enqueued: {job_id}')
        await mgr.disconnect()
    
    asyncio.run(test())
    "
```

**檢查清單**:
- [ ] Redis 持久化已啟用
- [ ] 內存政策已配置
- [ ] Queue manager smoke 測試通過

---

#### 1.3 環境與依賴 (1 天)

```bash
[ ] 更新 requirements.txt
    # 添加新依賴
    - redis==5.0.0
    - asyncio-contextmanager==1.0.0
    
[ ] 安裝依賴
    pip install -r requirements.txt

[ ] 驗證 import
    python -c "from src.infrastructure.queue.redis_queue_manager import RedisQueueManager; print('OK')"
    python -c "from src.infrastructure.workflow.stages import WorkflowStages; print('OK')"
    python -c "from src.infrastructure.scheduler.job_worker import JobWorkerPool; print('OK')"

[ ] 更新 Docker image
    docker build -t advisor:latest .
    docker tag advisor:latest advisor:enterprise-v1.0.0
```

**檢查清單**:
- [ ] 所有新模塊可正常 import
- [ ] Docker image 已重建

---

### Phase 2️⃣: Worker 池部署 (1 週)

#### 2.1 Docker Compose 更新 (2 天)

```bash
# Day 1: 配置
[ ] 備份現有 docker-compose.yml
    cp docker-compose.yml docker-compose.yml.backup

[ ] 更新 docker-compose.yml
    # 添加 advisor_prod_worker_1, advisor_prod_worker_2 服務
    # 參考: DEPLOYMENT_GUIDE.md

[ ] 驗證 compose 文件語法
    docker-compose config > /dev/null && echo "OK"

# Day 2: 啟動測試
[ ] 在測試環境啟動 1 個 worker
    docker-compose -f docker-compose.test.yml up -d advisor_test_worker_1

[ ] 監控 worker 日誌
    docker logs -f advisor_test_worker_1

[ ] 測試隊列處理
    # 排隊一個任務
    docker exec advisor_test_scheduler python app.py --mode daily --user_id test --async
    
    # 監控 worker 處理
    docker logs -f advisor_test_worker_1 | grep -i "job\|stage"

[ ] 驗證報告生成
    docker exec advisor_test_db psql -U postgres -d portfolio -c "
      SELECT id, status FROM reports WHERE created_at > NOW() - INTERVAL '10 minutes' LIMIT 1;
    "
```

**檢查清單**:
- [ ] Docker compose 配置無誤
- [ ] Worker 容器可正常啟動
- [ ] 測試任務被正確處理

---

#### 2.2 生產部署 (3 天)

```bash
# Day 1: 單 worker 驗證
[ ] 啟動單個 worker
    docker-compose up -d advisor_prod_worker_1

[ ] 驗證連接與日誌
    docker logs advisor_prod_worker_1 | head -20

[ ] 測試小規模隊列
    # 排隊 5 個任務
    for i in {1..5}; do
      docker exec advisor_prod_scheduler python app.py \
        --mode daily \
        --user_id 90693c07-6177-42df-97d9-915f3ce7c573 \
        --async
    done
    
    # 監控完成狀況
    watch -n 2 "docker exec advisor_prod_db psql -U postgres -d portfolio -c \
      \"SELECT status, COUNT(*) FROM report_jobs WHERE created_at > NOW() - INTERVAL '1 hour' GROUP BY status;\""

# Day 2: 多 worker 擴展
[ ] 啟動第 2、第 3 worker
    docker-compose up -d advisor_prod_worker_2 advisor_prod_worker_3

[ ] 驗證所有 worker 健康
    docker ps | grep advisor_prod_worker | wc -l
    # 預期: >= 3

[ ] 測試並發隊列處理
    # 排隊 20 個任務，觀察並行處理

# Day 3: 性能基準測試
[ ] 運行 24h 基準測試
    # 監控隊列深度、worker CPU/Memory、成功率

[ ] 記錄性能指標
    - 隊列處理速率: X 任務/小時
    - 平均完成時間: Y 秒
    - CPU 使用率: Z%
    - Memory: M GB
```

**檢查清單**:
- [ ] 3+ worker 正常運行
- [ ] 隊列處理速率符合預期
- [ ] 無明顯內存泄漏

---

### Phase 3️⃣: 遷移現有流程 (1 週)

#### 3.1 Scheduler 集成 (2 天)

```bash
# Day 1: 雙模式運行
[ ] 更新 scheduler 以支持 async/worker 模式
    # app.py 中添加 --mode 參數
    - --mode sync: 舊流程（向後相容）
    - --mode async: 新隊列模式

[ ] 部署更新的 scheduler
    docker build -t advisor-scheduler:enterprise .
    docker-compose up -d advisor_prod_scheduler

[ ] 測試 async 模式
    docker exec advisor_prod_scheduler python app.py \
      --mode daily \
      --async \
      --user_id 90693c07-6177-42df-97d9-915f3ce7c573

# Day 2: 流量遷移
[ ] 配置流量分流 (80/20 -> 100% async)
    # 初期: 80% 舊流程, 20% 新隊列
    # Week 2: 50/50
    # Week 3: 100% 新隊列

[ ] 監控兩種模式的成功率
    # 比較 async vs sync 性能
```

**檢查清單**:
- [ ] Dual-mode scheduler 部署
- [ ] 流量分流正常
- [ ] 兩種模式成功率都 > 95%

---

#### 3.2 現有報告補充 (2 天)

```bash
# Day 1: 遷移待處理報告
[ ] 查詢所有未完成的舊任務
    SELECT COUNT(*) FROM reports WHERE published_at IS NULL;

[ ] 為未完成的報告創建 job_id
    UPDATE reports 
    SET job_id = uuid_generate_v4() 
    WHERE job_id IS NULL AND published_at IS NULL;

# Day 2: 補發
[ ] 排隊所有待發送的報告
    # 對每個待發送報告創建優先級隊列項目
    INSERT INTO report_jobs (...)
    SELECT ... FROM reports WHERE published_at IS NULL;
```

**檢查清單**:
- [ ] 舊報告已遷移關聯
- [ ] 待發送報告已排隊

---

#### 3.3 驗證與優化 (3 天)

```bash
# Day 1: 完整流程測試
[ ] 端到端測試
    - 排隊 → 處理 → 發送通知 → 驗證數據

[ ] 負載測試
    # 排隊 100 個任務，觀察性能

# Day 2: 成本分析
[ ] 收集 LLM 成本數據
    SELECT 
      SUM(cost_estimate) as total_cost,
      AVG(cost_estimate) as avg_cost,
      COUNT(*) as jobs
    FROM report_jobs WHERE created_at > NOW() - INTERVAL '1 day';

# Day 3: 文檔更新
[ ] 更新 runbook
[ ] 訓練 on-call 團隊
```

**檢查清單**:
- [ ] 端到端流程驗證
- [ ] 負載測試通過
- [ ] 成本符合預期

---

### Phase 4️⃣: 監控與告警 (1 週)

#### 4.1 Prometheus 設置 (2 天)

```bash
[ ] 部署 Prometheus
    docker-compose up -d advisor_prod_monitor

[ ] 配置抓取目標
    # prometheus.yml 中添加:
    - job_name: 'pad-workers'
      targets: ['localhost:8000']
    
    - job_name: 'redis'
      targets: ['localhost:6379']

[ ] 驗證指標收集
    curl http://localhost:9090/api/v1/query?query=up
```

**檢查清單**:
- [ ] Prometheus 正在收集指標
- [ ] 至少 5 個關鍵指標可用

---

#### 4.2 Grafana 儀表板 (2 天)

```bash
[ ] 部署 Grafana
    docker-compose up -d advisor_prod_grafana

[ ] 導入儀表板
    # 使用提供的 JSON 配置（見 DEPLOYMENT_GUIDE.md）

[ ] 配置告警規則
    - 隊列深度 > 100
    - Worker 失敗率 > 5%
    - DLQ 項目 > 10
```

**檢查清單**:
- [ ] Grafana 可訪問 (http://localhost:3000)
- [ ] 儀表板顯示實時數據
- [ ] 告警規則已配置

---

#### 4.3 告警集成 (2 天)

```bash
[ ] 配置告警通道
    - Slack: #pad-alerts
    - PagerDuty (如適用)
    - Email

[ ] 測試告警
    # 手動觸發告警以驗證通知
```

**檢查清單**:
- [ ] 告警通知正常工作

---

### Phase 5️⃣: 生產上線 (1 週)

#### 5.1 預發佈驗證 (3 天)

```bash
# Day 1: 最終檢查清單
[ ] 所有測試通過
[ ] 文檔完成
[ ] 團隊培訓完成
[ ] 回滾計劃就位

# Day 2: 金絲雀發佈
[ ] 將 5% 流量導向新系統
    # 監控 24 小時

# Day 3: 擴大發佈
[ ] 將 50% 流量導向新系統
    # 監控 24 小時
```

**檢查清單**:
- [ ] 金絲雀部署成功率 > 98%
- [ ] 無 P1/P2 事件

---

#### 5.2 完全遷移 (2 天)

```bash
# Day 1: 100% 流量遷移
[ ] 所有新任務使用隊列系統
[ ] 舊系統進入維護模式

# Day 2: 監控與調優
[ ] 實時監控關鍵指標
[ ] 準備應急回滾計劃
```

**檢查清單**:
- [ ] 100% 流量正常處理
- [ ] 成功率 > 99%

---

#### 5.3 上線慶祝與文檔 (2 天)

```bash
[ ] 發布版本公告
[ ] 更新團隊 wiki
[ ] 歸檔舊文檔
[ ] 回顧會議
```

---

## 📊 成功指標

| 指標 | 基準 | 目標 | 驗證方法 |
|------|------|------|----------|
| 隊列成功率 | 85% | > 99% | SQL query on report_jobs |
| 平均完成時間 | 180s | < 120s | job_telemetry 表 |
| Worker 利用率 | N/A | > 70% | Prometheus metrics |
| DLQ 堆積 | 常見 | < 5 項/天 | Redis LLEN |
| 系統可用性 | 95% | > 99.5% | Uptime 監控 |

---

## 🚨 回滾計劃

如遇重大問題，立即執行：

```bash
# Step 1: 切換回舊系統
docker-compose down advisor_prod_worker_1 advisor_prod_worker_2 advisor_prod_worker_3
docker-compose up -d advisor_prod_scheduler_legacy

# Step 2: 驗證舊系統正常
docker exec advisor_prod_scheduler_legacy python app.py --mode sync --test

# Step 3: 恢復數據庫（如需要）
docker exec advisor_prod_db psql -U postgres portfolio < backup_pre_enterprise.sql

# Step 4: 通知團隊
# 發送回滾公告
```

---

## 📅 甘特圖概覽

```
Week 1 (4/23-4/29):   [DB Migration] [Redis Setup] [Dependencies]
Week 2 (4/30-5/6):    [Worker Deployment] [Scheduler Integration]
Week 3 (5/7-5/13):    [Migration] [Verification] [Optimization]
Week 4 (5/14-5/20):   [Monitoring] [Canary] [Production]
                      
Total: ~3-4 週 (假設無重大問題)
```

---

## ✅ 最終檢查清單

**上線前必須完成**:
- [ ] Phase 1-4 全部完成
- [ ] 所有關鍵指標符合目標
- [ ] 文檔 100% 完成
- [ ] 團隊 100% 培訓
- [ ] 回滾計劃已測試
- [ ] 領導層簽核
- [ ] 客戶通知（如適用）

---

**文件版本**: 1.0.0  
**編製日期**: 2026-04-23  
**預計完成**: 2026-05-15
