# 五階段非同步管線 (5-Stage Async Pipeline)

**版本**: 1.0.0
**核心組件**: `src/infrastructure/workflow/stages.py`
**狀態**: ✅ Implemented

---

## 📋 概覽

為了提供企業級的可靠性，本系統將報告生成流程分解為五個獨立、可監控且可恢復的階段。這種架構允許系統在發生超時或暫時性錯誤時，從最近的檢查點 (Checkpoint) 恢復，而不需要重新開始整個昂貴的生成過程。

## ⚙️ 階段分解 (Stages Breakdown)

| 階段 | 名稱 | 超時限制 | 核心職責 |
| :--- | :--- | :--- | :--- |
| **1** | **QUEUE_INIT** | 10s | 驗證任務參數、檢查用戶訂閱/配額、獲取任務鎖 (Distributed Lock)。 |
| **2** | **FETCH_DATA** | 30s | 異步抓取市場數據、投資組合快照與交易歷史。 |
| **3** | **ASSEMBLE_CONTEXT** | 20s | 聚合數據、計算 KPI、構建 LLM 上下文 (Context) 並驗證大小 (< 50KB)。 |
| **4** | **SYNTHESIS** | 180s | 核心 LLM 生成階段。支持 **自動模型降級** (Smart → Fast → Nano)。 |
| **5** | **DISPATCH** | 30s | 將報告持久化至數據庫、通過多渠道 (Telegram/Email/LINE) 發送通知。 |

---

## 🛡️ 可靠性機制 (Reliability Features)

### 1. 檢查點機制 (Checkpointing)
每個階段完成後，其產出的中間結果會序列化為 JSON 並存儲在 Redis 中 (`job:${job_id}:state`)。
- **優點**: 即使 Worker 崩潰，新的 Worker 可以接手並從失敗的階段重新開始。
- **數據存儲**: `checkpoint_data` 字段包含 `market_data`, `llm_context`, `report_text` 等。

### 2. 超時保護 (Timeout Protection)
每個階段都有嚴格的 `asyncio.wait_for` 保護。
- 若 `SYNTHESIS` 階段超時，會觸發 `_try_model_fallback()`，嘗試使用更快的模型來挽救該任務。

### 3. 遙測與追蹤 (Telemetry)
每個階段的開始、成功、失敗與超時都會記錄到 Redis 列表 (`job:${job_id}:telemetry`)，以便前端實時顯示進度條或運維人員排查瓶頸。

---

## 🛠️ 開發參考 (Developer Reference)

### 啟動管線
```python
pipeline = WorkflowStages(user_id, job_id, queue_manager)
result = await pipeline.run_from_stage(from_stage=1)
```

### 恢復任務
如果任務在第 4 階段失敗，可以通過管理接口調用：
```python
await queue_manager.resume_from_checkpoint(job_id, from_stage=4)
```

---

## 🔗 相關連結
- [企業級 LLM 路由與容錯](./03_Backend_Intelligence/企業級LLM路由與容錯-Enterprise-LLM-Routing.md)
- [Redis 任務隊列設計](./04_Data_Storage/安全存儲與Redis任務隊列-Secure-Storage-Redis-Queue.md)
