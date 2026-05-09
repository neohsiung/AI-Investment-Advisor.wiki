# Agent Playbook (AI Agent Operation Guide)

## 🎯 目的 (Purpose)

這份 Playbook 是專為後續接手的 AI Agent（如 Antigravity）與維運團隊準備的操作手冊。它詳述了目前的基礎設施配置、部署與健康檢查命令，以及針對常見問題的標準故障排除工作流。

---

## 🏗️ 基礎設施狀態 (Infrastructure State)

目前的生產環境架構 (`advisor_prod` cluster) 已整合了完整的可觀測性與自動化工作流：

### 核心服務
- **API Server** (`advisor_prod_api`): 處理外部請求與 MCP 通訊，運行於 Port 8000。
- **排程與工作節點** (`advisor_prod_scheduler`, `advisor_prod_worker_1`, `advisor_prod_worker_2`): 負責非同步任務與定時報表生成。
- **工作流引擎** (`advisor_prod_n8n`): n8n 自動化流程引擎，運行於 Port 5678。
- **反向代理** (`advisor_prod_gateway`): Nginx，統一入口。

### 可觀測性與資料庫
- **資料庫** (`advisor_prod_db`): PostgreSQL 14+。
- **快取與隊列** (`advisor_prod_cache`): Redis 6.2+。
- **監控與追蹤** (`signoz-otel-collector`, 等 SigNoz 相關元件): 負責 OpenTelemetry (OTEL) 的日誌與追蹤收集。
  - OTEL Exporter Endpoint: `http://otel-collector:4317`

### 環境變數與上下文
- `PRIMARY_USER_ID`: 在「無系統用戶」的約束下，所有 Agentic 進程（如 Sentinel, InteractionService）皆綁定至預設的 Primary User (`ac1b9257-eb9e-4531-8ee4-33fb2633cd38`)。

---

## 🚀 部署與健康檢查命令 (Deployment & Health Checks)

所有的生命週期管理統一透過根目錄的 `start.sh` 腳本進行。

### 1. 啟動與重啟服務
```bash
# 啟動生產環境叢集 (含基礎設施與核心 API)
./start.sh prod

# 如果需要強制重建映像檔
./start.sh prod --build
```

### 2. 系統健康檢查
在進行任何變更後，或懷疑系統異常時，**必須**執行健康檢查：
```bash
# 執行全局健康狀態驗證
./start.sh health
```
這會檢查所有核心容器 (`api`, `worker_1`, `worker_2`, `scheduler`, `n8n`) 是否處於 `healthy` 狀態。

### 3. 可觀測性驗證
驗證 SigNoz Trace Flow 是否正常：
```bash
# 檢查 OTel Collector 狀態
docker logs signoz-otel-collector

# 進入 API 容器檢查特定連線
docker exec -it advisor_prod_api bash
```

---

## 🔧 常見故障排除工作流 (Troubleshooting Workflows)

### 1. 資料庫 Schema 遷移衝突 (Database Migration Conflicts)
- **徵兆**: 容器啟動失敗，日誌顯示 `relation "xxx" does not exist`。
- **排查步驟**:
  1. 檢查 `src/data/models.py` 是否遺漏了對應的模型定義（例如先前的 `sentinel_thresholds` 錯誤就是因為使用 Raw SQL 但未定義 Model，導致被 Alembic 誤刪）。
  2. 使用 `alembic history` 檢查遷移歷史。
  3. 若確定是增量遷移導致的破壞，考慮修正最新的 migration file 或是修復 `models.py` 後重新產生 revision。

### 2. eToro API Unauthorized 錯誤
- **徵兆**: `portfolio_aggregator_service` 日誌持續報錯 401 Unauthorized。
- **排查步驟**:
  1. 這通常不是基礎架構問題，而是憑證過期。
  2. 需要觸發 eToro 重新驗證流程或更新儲存於 `settings` 表中的憑證。
  3. 請參閱對應的憑證管理模組或執行專門的 Debug Session。

### 3. Telegram Webhook 收不到通知
- **徵兆**: 系統未響應 Telegram 訊息，或 webhook 測試腳本失敗。
- **排查步驟**:
  1. 確保 `ngrok` (若在本地) 或正式 Domain 已正確對應至 API 端口。
  2. 檢查 `settings` 表中的 `TELEGRAM_BOT_TOKEN` 解密是否正常。
  3. 檢視 API 容器日誌：`docker logs advisor_prod_api | grep telegram`。

### 4. 監控/追蹤未送達 SigNoz
- **徵兆**: SigNoz Dashboard 內沒有來自 API 的 trace。
- **排查步驟**:
  1. 檢查 `OTEL_EXPORTER_OTLP_ENDPOINT` 是否為 `http://otel-collector:4317`。
  2. 檢查 API 服務啟動時的 Instrumentor 註冊（參閱 `src/app/__init__.py` 與 `src/utils/tracing.py`）。

---

## 📝 後續 Agent 執行守則 (Rules for Future Agents)

1. **優先檢查 KIs 與 Playbook**: 在進行任何除錯或開發前，務必先閱讀此 Playbook 與 Knowledge Items。
2. **保持 Schema 同步**: 凡新增任何資料庫表，即使只打算用 Raw SQL 操作，也必須在 `models.py` 中建立 dummy ORM Model，以防 Alembic 自動遷移時將其 Drop。
3. **安全編輯 docker-compose**: 遵循 `docker-compose-safe-edit` Skill，避免 YAML 縮排或環境變數覆蓋錯誤。
4. **測試覆蓋率**: 提交任何變更前，確保單元測試覆蓋率不受影響，必要時隔離 Mock 外部依賴。
