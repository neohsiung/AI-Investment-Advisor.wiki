# 安全存儲與 Redis 任務隊列 (Secure Storage & Redis Job Queue)

**版本**: 1.0.0
**核心組件**: `src/repositories/settings_repository.py`, `src/infrastructure/queue/redis_queue_manager.py`
**狀態**: ✅ Implemented

---

## 📋 概覽

本系統處理大量的敏感數據（如 API Keys, Exchange Secrets）與高並發的後台任務。為了確保安全性與系統吞吐量，我們實現了透明加密機制與基於 Redis 的優先級隊列系統。

## 🔐 數據安全 (Data Security)

### 1. 透明加密 (Transparent Encryption)
`AlchemySettingsRepository` 集成了基於 `cryptography.fernet` 的對稱加密機制。

- **敏感字段識別**: 所有包含 `api_key`, `token`, `secret`, `password`, `private_key` 等關鍵字的設定項都會被自動加密。
- **加密格式**: 加密後的數據在數據庫中以 `ENC:` 為前綴存儲，防止誤讀。
- **密鑰管理**: 加密密鑰由環境變量 `APP_SECRET_KEY` 提供。若未設置密鑰，系統會回退至明文存儲（僅建議開發環境）。

### 2. 存取隔離 (Access Isolation)
系統強制執行用戶級別的數據隔離。任何未指定 `user_id` 的操作都會被攔截，杜絕了全局「系統」配置可能導致的安全風險。

---

## 🚀 Redis 任務隊列 (Job Queue)

為了支撐大量用戶的定時報告生成，系統採用了 Redis 作為任務調度中心。

### 1. 隊列結構
系統定義了多個不同權重的 ZSET (Sorted Sets) 隊列：

- `report:priority:queue`: 手動觸發或高優先級任務（優先級 > 75）。
- `report:daily:queue`: 標準日報任務。
- `report:weekly:queue`: 週報任務。
- `report:dlq:failed`: **死信隊列 (Dead Letter Queue)**。失敗超過 3 次的任務會進入此隊列，等待管理員人工介入。

### 2. 優先級調度
任務入隊時會根據 `priority` (0-100) 與 `created_at` 計算分值 (Score)。Worker 始終從分值最小（優先級最高）的任務開始執行，確保 VIP 用戶或手動觸發的任務獲得即時響應。

### 3. 分佈式鎖 (Distributed Lock)
為了防止多個 Worker 同時處理同一個任務，我們使用 `job:${job_id}:lock`。
- **Lock Timeout**: 預設為 5 分鐘。
- **防止飢餓**: 若獲取鎖失敗，任務會被重新入隊並施加微小的優先級懲罰，等待下一輪調度。

---

## 🛠️ 管理指令 (Admin Commands)

### 查詢隊列深度
```python
depth = await queue_manager.get_queue_depth()
# {'daily': 120, 'priority': 5, 'dlq': 2}
```

### 恢復死信任務
```python
await queue_manager.resume_from_checkpoint(job_id, from_stage=1)
```

---

## 🔗 相關連結
- [五階段非同步管線](../01_System_Architecture/五階段非同步管線-5-Stage-Pipeline.md)
- [部署拓撲與擴展](../ENTERPRISE_ARCHITECTURE.md#部署拓撲)
