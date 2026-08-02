# API 端點規範 (API Endpoints Standard)

> **[繁體中文 (Traditional Chinese)](#zh) | [English](#en)**

### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-08-02 | v1.2 | 修正 §2.5 設定端點：移除從未實作的 `accounts/{account_id}/settings/{key}` 系列，改列實際的 `/api/v1/settings` 批次讀寫端點（含同步寫入修正說明）。 | Hermes Agent |
| 2026-04-18 | v1.1 | **Comprehensive Sync (The Great Sync)**: 補齊 `Auth` (Google OAuth/JWT) 與 `Chat` (SSE Streaming) 核心端點規範。 | Antigravity |
| 2026-04-06 | v1.0 | **[NEW]** 首次建立：整合 v9.0 系統所有 MCP Server RESTful 端點規範；`X-API-Key` 認證標準；`account_id` 多租戶路由；Webhook 入站規範；健康檢查端點格式；OpenAPI schema 生成指引。 | Antigravity |

> [!NOTE]
> 本文件描述 MCP Server（主要 API 閘道）所有公開端點的設計規範。**文件狀態：[NEW]**，彌補過去缺少獨立 API 規範的空白。

---

<a id="zh"></a>

## 🇹🇼 API 端點規範概述

### 設計原則

1. **RESTful v1 命名**：所有業務端點前綴 `/api/v1/`。
2. **X-API-Key 認證**：所有非 Webhook 入站端點強制 `X-API-Key` header。
3. **account_id 隔離**：B2C 多租戶系統中，所有用戶數據端點必須包含 `account_id` 路徑參數或 header。
4. **JSON 統一回應格式**：成功返回 `{"status": "ok", "data": {...}}`，錯誤返回 `{"status": "error", "message": "...", "code": 4xx}`。

---

## 1. 認證規範 (Authentication)

### X-API-Key Header

```http
GET /api/v1/portfolio HTTP/1.1
Host: <YOUR_DOMAIN>
X-API-Key: <internal_api_key>
Content-Type: application/json
```

- `internal_api_key` 從 `SettingsService.get(user_id, "internal_api_key")` 讀取。
- 禁止從 env var 讀取 API Key。
- CI `bandit` 掃描確保 0 明文 API Key。

### Webhook 入站（外部觸發）

```http
POST /webhook/tradingview HTTP/1.1
Host: <YOUR_DOMAIN>
X-API-Key: <webhook_api_key>
Content-Type: application/json
```

- `webhook_api_key` 由系統動態生成，存入 PostgreSQL `settings` 表。
- Webhook 端點無需 JWT/Session，僅需 `X-API-Key`。

---

## 2. 核心 API 端點清單 (Core Endpoints)

### 2.1 健康檢查

| Method | Path | 說明 |
| :--- | :--- | :--- |
| `GET` | `/health` | 服務健康檢查（**無需認證**，CI/K8s probe 使用）|
| `GET` | `/health/db` | 資料庫連線健康（mock 於 CI 環境）|

```json
// GET /health 回應
{"status": "ok", "service": "investment-advisor-mcp", "version": "9.0.0"}
```

> [!NOTE]
> `/health/db` 在 CI 環境必須透過 `mocker.patch("src.infrastructure.database.check_db_connection", return_value=True)` mock，避免 CI 無 DB 連線導致 test collection 失敗。

### 2.2 投資組合 (Portfolio)

| Method | Path | 說明 |
| :--- | :--- | :--- |
| `GET` | `/api/v1/accounts/{account_id}/portfolio` | 取得投資組合快照 |
| `GET` | `/api/v1/accounts/{account_id}/positions` | 取得所有持倉 |
| `GET` | `/api/v1/accounts/{account_id}/transactions` | 取得交易記錄 |
| `POST` | `/api/v1/accounts/{account_id}/transactions` | 新增交易記錄 |

### 2.3 Agent 觸發 (Agent Trigger)

| Method | Path | 說明 |
| :--- | :--- | :--- |
| `POST` | `/api/v1/workflows/daily` | 手動觸發日報工作流 |
| `POST` | `/api/v1/workflows/weekly` | 手動觸發週報工作流 |
| `POST` | `/api/v1/council/trigger` | 手動觸發評議會（含 `account_id`）|

### 2.4 通知 (Notification)

| Method | Path | 說明 |
| :--- | :--- | :--- |
| `POST` | `/api/v1/notify` | 發送通知至所有啟用頻道 |
| `GET` | `/api/v1/notification/status` | 查詢通知服務狀態 |

### 2.5 設定 (Settings)

> [!WARNING]
> 2026-08-02 稽核：本節先前列的 `/api/v1/accounts/{account_id}/settings` 系列端點（per-key `PUT`、webhook-key rotate）在目前程式碼中**不存在**，`account_id` 路徑參數也未實作。實際端點是下表的批次讀寫，掛載於 `src/api/v1/router.py:63`（`prefix="/settings"`）。

| Method | Path | 說明 |
| :--- | :--- | :--- |
| `GET` | `/api/v1/settings` | 取得使用者所有設定（缺核心鍵時自動觸發 `initialize_user_settings()`）|
| `POST` | `/api/v1/settings` | **批次**儲存設定（`SettingsBulkSaveRequest`）。2026-08-02 起改為**同步寫入**：呼叫端能拿到真實寫入結果，不再是 fire-and-forget 的 `BackgroundTasks`（券商憑證、交易模式、kill switch 皆走此端點，是全系統最關鍵的寫入路徑之一）。|
| `GET` | `/api/v1/settings/models` | 取得可用 AI 模型清單（OpenRouter）|
| `POST` | `/api/v1/settings/test-notification` | 透過 TelegramAdapter 發送測試通知 |
| `GET`/`POST` | `/api/v1/settings/llm/*` | LLM 多供應商設定（獨立掛載，見 `llm_settings.py`）|

### 2.6 Webhook 入站端點 (Inbound Webhooks)

| Method | Path | 觸發source | 說明 |
| :--- | :--- | :--- | :--- |
| `POST` | `/webhook/tradingview` | TradingView | 技術指標警報 |
| `POST` | `/webhook/line` | LINE Platform | LINE 消息回調 |
| `POST` | `/webhook/telegram` | Telegram | Telegram Bot 回調 |
| `POST` | `/webhook/slack` | Slack | Slack 交互回調 |
| `POST` | `/webhook/stripe` | Stripe | 訂閱付款事件（`account_id` 初始化）|
| `GET` | `/webhook/rss-sources` | n8n / 內部 | RSS 來源配置動態列表 |

### 2.7 認證與身分 (Auth & Identity)

| Method | Path | 說明 |
| :--- | :--- | :--- |
| `GET` | `/api/v1/auth/google/login` | 發起 Google OAuth2 流程 |
| `GET` | `/api/v1/auth/google/callback` | Google 授權回傳處理 |
| `POST` | `/api/v1/auth/refresh` | 續約 Access Token |
| `GET` | `/api/v1/auth/me` | 獲取當前登入者資訊 |
| `POST` | `/api/v1/auth/logout` | 帳號登出 |

### 2.8 對話與諮詢 (Chat & Advisory)

| Method | Path | 說明 |
| :--- | :--- | :--- |
| `POST` | `/api/v1/chat` | AI 投資顧問對話 (即時回應) |
| `POST` | `/api/v1/chat/stream` | **SSE 串流模式**：包含工具調用狀態 (Pulse) 與文字輸出 |

> [!TIP]
> `/chat/stream` 端點採用 Server-Sent Events (SSE) 協議，前端可透過 `EventSource` 或 `fetch` streaming 讀取 `metadata`（如 `tool_call`）與 `chunk`。

---

## 3. 統一回應格式 (Response Schema)

### 成功回應

```json
{
  "status": "ok",
  "data": {
    "account_id": "usr_abc123",
    "portfolio_value": 150000.00
  },
  "request_id": "req_xyz789"
}
```

### 錯誤回應

```json
{
  "status": "error",
  "code": 401,
  "message": "Invalid or missing X-API-Key",
  "request_id": "req_xyz789"
}
```

| HTTP 狀態碼 | 情境 |
| :--- | :--- |
| `200` | 成功 |
| `201` | 建立成功 |
| `400` | 請求格式錯誤 |
| `401` | X-API-Key 缺失或無效 |
| `403` | 帳號無此資源權限（`account_id` 隔離違反）|
| `404` | 資源不存在 |
| `429` | 速率限制超出 |
| `500` | 服務內部錯誤 |

---

## 4. 版本控制策略 (Versioning)

- 目前版本：`v1`（路徑前綴 `/api/v1/`）。
- 未來 breaking change 將推出 `/api/v2/` 並保持 `v1` 向下相容 6 個月。
- Non-breaking changes（新增欄位）視為 patch 更新，無需版本升級。

---

<a id="en"></a>

## 🇺🇸 API Endpoints Standard (English)

### Authentication
- All business endpoints require `X-API-Key` header.
- `webhook_api_key` is stored in PostgreSQL and read via `SettingsService` per `account_id`.
- CI `bandit` enforces 0 plaintext API keys.

### Key Endpoints
- **Health**: `GET /health` (no auth) — CI/K8s probe
- **Portfolio**: `GET /api/v1/accounts/{account_id}/portfolio`
- **Notify**: `POST /api/v1/notify`
- **Settings**: `GET`/`POST /api/v1/settings` (bulk; no `account_id` path param — see §2.5)
- **Webhooks**: `POST /webhook/{source}` (X-API-Key required)

### Response Format
All endpoints return `{"status": "ok/error", "data": {...}, "request_id": "..."}`.

## 🔗 Bidirectional Links

---

## 5. 已知問題與修復 (Known Issues & Fixes)

### 2026-06-14 修復清單

| 問題 | 根因 | 修復 | 檔案 |
| :--- | :--- | :--- | :--- |
| `GET /api/v1/transactions` → HTTP 500 | `TransactionRecord` schema 的 `quantity`/`price` 使用 `gt=0`，DEPOSIT 交易的 0/0 被 Pydantic 擋下 | 改為 `ge=0`，允許現金操作 | `src/api/v1/schemas/transaction_schemas.py` |
| `GET /api/v1/transactions` → date 為空字串 | Endpoint 用 `row.get('date')` 但 DB 欄位是 `trade_date` | 改為 `row.get('trade_date')` | `src/api/v1/endpoints/transactions.py` |
| `GET /api/v1/dashboard/performance/agents` → HTTP 500 | `get_agent_performance()` 是 `async def` 但呼叫時缺少 `await` | 加上 `await` | `src/api/v1/endpoints/dashboard.py` |
| `GET /api/v1/dashboard/performance/history` → 全零 | 舊交易 `leverage=NULL` (NaN)，`qty*price/NaN` 使 `current_cash` 變 NaN，`fillna(0.0)` 歸零 | 加 NaN/0 防衛，預設 `leverage=1.0` | `src/services/performance_service.py` |

### 對應單元測試

- `tests/unit/test_transaction_schema.py` — 8 個測試：schema 驗證 DEPOSIT 零值通過
- `tests/unit/test_performance_reconstruct.py` — 5 個測試：NaN/None/0 leverage 處理
- `tests/unit/test_transaction_schema.py` — 8 tests: schema validation for DEPOSIT with zero values
- `tests/unit/test_performance_reconstruct.py` — 5 tests: NaN/None/0 leverage handling

- **[底層通信協議](智能體調度與通訊規範-Agentic-Orchestration-Specs)**: MCP Server 架構與 async 通信詳情
- **[全通路適配器規範](全通路適配器規範-Omni-Channel-Adapter-Standards)**: 各頻道 Webhook 回調處理
- **[系統設定與金鑰管理](系統設定與金鑰管理-System-Configuration)**: `webhook_api_key` 管理
- **[系統可觀測性規範](系統可觀測性與通知規範-Observability-Notification-Standards)**: API 請求追蹤與日誌
- **[雲端部署](雲端部署-Deployment-GCP-CloudRun)**: K8s Ingress 與 Load Balancer 配置
