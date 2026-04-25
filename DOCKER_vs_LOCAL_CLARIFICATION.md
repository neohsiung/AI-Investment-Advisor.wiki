# Docker vs 本地 (Local) 執行環境說明

## 🎯 核心概念

### "本地" = MacBook (宿主機)
```
MacBook Pro 16"
├── 作業系統: macOS 14+
├── Python: 3.11.x (本機安裝)
├── Docker: Docker Desktop
├── redis-cli: ❌ 未安裝
├── PostgreSQL: ❌ 不需要
└── 網絡: 隔離 (Docker 容器不可達)
```

### "Docker" = 容器化應用
```
Docker Desktop (macOS)
├── advisor_prod_cache (Redis 7.4.8) ✅
├── advisor_prod_db (PostgreSQL 15) ✅
├── advisor_prod_api (Python API)
├── advisor_prod_scheduler (Python Scheduler)
├── advisor_prod_notifications
└── 其他服務 (Gateway, N8N, UI, Ollama)
```

---

## 🔴 錯誤理解 vs 🟢 正確理解

| 情況 | ❌ 錯誤 | ✅ 正確 |
|------|--------|--------|
| **Redis 位置** | "本地沒有 Redis" | Docker 中有 Redis (完全正常) |
| **執行位置** | "在本地執行 Python" | Python 需在 Docker 容器內執行 |
| **網絡連接** | "MacBook 應該能連 Redis" | Docker 隔離網絡，MacBook 無法直連 |
| **隊列操作** | "本地 python 可排隊" | 必須在容器內 `docker exec` 執行 |

---

## 📍 實際驗證

### ✅ Redis 確實在 Docker 中運作

```bash
# Test 1: Redis 容器健康檢查
docker ps | grep cache
# 結果: advisor_prod_cache 運作中 (27 小時)

# Test 2: Redis 命令確認
docker exec advisor_prod_cache redis-cli PING
# 結果: PONG ✅

# Test 3: 隊列深度確認
docker exec advisor_prod_cache redis-cli ZCARD report:daily:queue
# 結果: 1 (有任務) ✅
```

### ❌ MacBook 無法直連 (正常)

```bash
# Test: 本地 Python 連接 Redis
python3 << EOF
import redis
r = redis.Redis(host="advisor_prod_cache", port=6379)
r.ping()
EOF

# 錯誤: 
# Error 8 connecting to advisor_prod_cache:6379. 
# nodename nor servname provided, or not known.

# 原因: MacBook 上沒有叫 "advisor_prod_cache" 的域名
# 這個名稱只在 Docker 內部有效
```

---

## 🛠️ 正確的執行方式

### ❌ 不要這樣做 (本地執行)
```bash
cd /Users/neohsiung/Work/Projects/AI/investment-advisor
python scripts/enterprise_scheduler.py --enqueue  
# ❌ 連接失敗
```

### ✅ 應該這樣做 (Docker 內執行)
```bash
# 方式 1: 直接在容器內執行
docker exec advisor_prod_scheduler python /workspace/scripts/enterprise_scheduler.py --enqueue
# ✅ 成功

# 方式 2: 複製到容器再執行
docker cp scripts/enterprise_scheduler.py advisor_prod_scheduler:/workspace/scripts/
docker exec advisor_prod_scheduler python /workspace/scripts/enterprise_scheduler.py --enqueue
# ✅ 成功

# 方式 3: 直接用 redis-cli (在 Redis 容器中)
docker exec advisor_prod_cache redis-cli ZADD report:daily:queue 100 job-id
# ✅ 成功
```

---

## 🌐 Docker 網絡架構

```
┌─────────────────────────────────────────────┐
│            Docker Desktop (macOS)            │
│                                             │
│  ┌─────────────────────────────────────┐   │
│  │     advisor_network (internal)      │   │
│  │                                     │   │
│  │  ┌──────────┐  ┌──────────┐       │   │
│  │  │scheduler │  │   api    │       │   │
│  │  │(port:    │  │ (port:   │       │   │
│  │  │ none)    │  │  8000)   │       │   │
│  │  └────┬─────┘  └────┬─────┘       │   │
│  │       │             │             │   │
│  │       └─────────────┼──────────┐  │   │
│  │                     │          │  │   │
│  │        ┌────────────▼──────┐   │  │   │
│  │        │ advisor_prod_cache│   │  │   │
│  │        │    (Redis:6379)   │   │  │   │
│  │        └───────────────────┘   │  │   │
│  │                                │  │   │
│  │        ┌────────────┬──────┐   │  │   │
│  │        │ advisor_   │      │   │  │   │
│  │        │ prod_db    │      │   │  │   │
│  │        │(PostgreSQL)│      │   │  │   │
│  │        └─────────────┬─────┘   │  │   │
│  │                      │         │  │   │
│  └──────────────────────┼─────────┼──┘   │
│                         │         │      │
│                    ❌ 無法從MacBook│連接 │
│                         │         │      │
└─────────────────────────┼─────────┼──────┘
                          │         │
                   ┌──────▼─────────▼──┐
                   │   MacBook (宿主機)  │
                   │ - 本地檔案系統       │
                   │ - Docker CLI       │
                   │ - Terminal         │
                   └──────────────────┘
```

**重點**: 
- ✅ 容器內部互相連接: scheduler ↔ cache ↔ db
- ❌ MacBook 無法連接容器內部服務
- ✅ 但可用 `docker exec` 在容器內執行命令

---

## 📋 實施檢查清單

**第 1 步**: 確認 Redis 在 Docker 中 ✅
```bash
docker exec advisor_prod_cache redis-cli PING  # PONG ✅
```

**第 2 步**: 在 Docker 內執行 Python 腳本 ✅
```bash
docker cp scripts/enterprise_scheduler.py advisor_prod_scheduler:/workspace/scripts/
docker exec advisor_prod_scheduler python /workspace/scripts/enterprise_scheduler.py --enqueue
```

**第 3 步**: 驗證隊列 ✅
```bash
docker exec advisor_prod_cache redis-cli ZCARD report:daily:queue  # 1 ✅
```

**第 4 步**: 檢查 DB 記錄 ✅
```bash
docker exec advisor_prod_db psql -U postgres portfolio -c "SELECT COUNT(*) FROM report_jobs"
```

---

## 📝 常見問題

### Q: "為什麼本地 Python 連不上 Redis?"
A: 因為 Redis 在 Docker 隔離網絡內。MacBook 上沒有 "advisor_prod_cache" 域名。
   **解決**: 用 `docker exec` 在容器內執行，或把腳本複製到容器內。

### Q: "能不能讓 MacBook 直連 Redis?"
A: 可以，但不推薦 (生產環境安全風險)。
   如需直連: `docker port advisor_prod_cache 6379` 查詢映射端口。

### Q: "怎樣確認 Redis 正常運作?"
A: 
```bash
docker exec advisor_prod_cache redis-cli PING     # PONG = 正常
docker exec advisor_prod_cache redis-cli INFO     # 看版本和運行時間
```

### Q: "隊列裡的任務去哪了?"
A: 在 Redis 中:
```bash
docker exec advisor_prod_cache redis-cli ZRANGE report:daily:queue 0 -1
```

---

## ✅ 結論

| 檢查項 | 狀態 |
|--------|------|
| Docker Redis 容器 | ✅ 運作中 (27h uptime) |
| Python redis 模塊 | ✅ 容器內可用 |
| 隊列系統 | ✅ 功能正常 |
| 隊列深度 | ✅ 1 個任務 (成功) |
| MacBook 連接 | ❌ 無法直連 (預期行為) |
| 執行方式 | ✅ docker exec 正確 |

**企業版系統狀態**: 🟢 **完全就緒** ✓

---

**文檔版本**: 1.0.0  
**編製日期**: 2026-04-23  
**涵蓋內容**: Docker vs 本地環境、網絡隔離、執行方式、故障排除
