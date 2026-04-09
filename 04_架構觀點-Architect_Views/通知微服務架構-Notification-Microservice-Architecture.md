# 通知微服務架構 (Notification Microservice Architecture)

### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-04-06 | v2.0 | **v8.x 全非同步化**：LINE/Telegram async handler 修復（LLM gateway config mismatch）；DB 憑證載入修復（不再讀取缺失的 env vars）；`X-API-Key` header 標準化；Telegram Bot 雙向互動穩定化；`InteractionService` 全局回覆匹配修復；`WebhookService` 動態 `account_id` 路由。 | Antigravity |
| 2026-03-22 | v1.2 | **Formatting Rules**：LINE/Telegram Markdown 預處理，提升手機端可讀性。 | Antigravity |
| 2026-03-07 | v1.1 | **Verification Loop**：`VerificationService` 挑戰應答流程。 | Antigravity |
| 2026-02-21 | v1.0 | 初版：通知微服務架構、API 端點、過濾邏輯。 | Antigravity |

---

<a id="zh"></a>

## 🇹🇼 通知微服務概覽 (v2.0)

通知系統採用 **Strangler Fig 模式**從單體應用中抽離，形成獨立的 **FastAPI 微服務**。負責透過多管道（LINE、Telegram、Email、Slack、Google Chat、Web）非同步發送警報、報告與審批請求。

### 架構全景圖 (v2.0 Async)

```mermaid
graph TB
    subgraph "主應用 / MCP Server"
        WF["WorkflowService\n(async)]"]
        Sent["SentinelService v5.4\n(async + ActionExtractor)]"]
        WHS["WebhookService\n(dynamic account_id routing)]"]
    end

    subgraph "通知微服務 :8001"
        API["FastAPI\n(X-API-Key auth)]"]
        NS["NotificationService\n(asyncio.gather)]"]
        NF["InterestBasedFilter]"]
        CF["ChannelFactory]"]

        subgraph "管道適配器 (all async)"
            LINE["LineAdapter\n(strip Markdown)]"]
            TG["TelegramAdapter\n(HTML mode)]"]
            EMAIL["EmailAdapter\n(aiosmtplib)]"]
            SLACK["SlackAdapter]"]
            WEB["WebAdapter\n(SSE)]"]
        end
    end

    WF & Sent & WHS -->|"POST /api/v1/notify\n(X-API-Key)"| API
    API --> NS --> NF
    NS --> CF --> LINE & TG & EMAIL & SLACK & WEB
```

---

## 1. 關鍵修復 (v8.x Critical Fixes)

### 1.1 LINE/Telegram Async Handler 修復

> [!IMPORTANT]
> v8.x 之前，LINE/Telegram message handler 使用同步調用 LLM gateway，導致 config mismatch 404 錯誤。

**問題根因**:
```python
# ❌ 舊版（v1.x）— 同步調用 async LLM
def handle_line_message(event):
    response = agent.run(event.message.text)  # 忘記 await
```

**修復方案**:
```python
# ✅ v2.0 — 全非同步 handler
async def handle_line_message(event: MessageEvent):
    response = await agent.run(event.message.text)
    await line_bot_api.reply_message_async(
        event.reply_token,
        TextSendMessage(text=response)
    )
```

### 1.2 LLM Gateway Config Mismatch 修復

**問題**: handler 中硬編讀取 env var（`os.environ["AI_PROVIDER"]`），在 DB 管理時找不到值。

**修復**:
```python
# ✅ 憑證從 SettingsService 讀取，不直接讀 env
class TelegramAdapter:
    def __init__(self, settings_service: SettingsService, user_id: str):
        self.bot_token = settings_service.get(user_id, "notification_telegram_bot_token")
        # — 不再使用 os.environ["TELEGRAM_BOT_TOKEN"]
```

### 1.3 InteractionService 全局回覆匹配

修復 Telegram/LINE 回覆無法匹配 pending verification 的問題：

```python
# src/services/interaction_service.py
async def handle_reply(self, user_id: str, text: str, channel: str):
    """全局匹配：先檢查 pending approval，再檢查 verification"""
    # 1. 檢查是否為交易審批回覆
    if pending := await self.approval_repo.get_pending(user_id):
        return await self._process_approval(pending, text)
    # 2. 回退至 VerificationService（全通道）
    return await self.verification_service.verify_any_reply(user_id, text)
```

---

## 2. API 端點 (API Endpoints — v2.0)

### `GET /health`

```json
{"status": "ok", "service": "notification_api", "version": "2.0"}
```

### `POST /api/v1/notify`

**認證**: `X-API-Key` header（v2.0 標準化）

| 欄位 | 類型 | 必填 | 說明 |
| :--- | :--- | :--- | :--- |
| `user_id` | `string` | ✅ | UUID 或 Email |
| `title` | `string` | ✅ | 通知標題 |
| `content` | `string` | ✅ | 通知內容 |
| `channels` | `List[str]` | ❌ | 預設 `["line", "email"]` |
| `category` | `string` | ❌ | 預設 `"sentinel"` |
| `actions` | `List[Dict]` | ❌ | 互動按鈕（審批請求） |

**Response**: HTTP 202（背景任務處理）

> 📌 通知在 `FastAPI BackgroundTasks` 中 async 執行，API 立即回傳 202。

---

## 3. 核心元件 (Core Components)

### 3.1 NotificationService (async)

```mermaid
sequenceDiagram
    participant API as FastAPI
    participant NS as NotificationService
    participant Filter as InterestBasedFilter
    participant UR as UserRepository
    participant Adapters as "All Channel Adapters"

    API->>NS: notify_all(user_id, title, content, channels, category)
    NS->>Filter: should_notify(adapter, category)
    NS->>UR: _resolve_channel_id(user_id, adapter_type)
    NS->>Adapters: asyncio.gather(*send_tasks)
    Adapters-->>NS: {channel: (success, message)}
```

**`asyncio.gather` 並行發送**: 所有管道適配器同時發送，不等待相互完成。

### 3.2 WebhookService — 動態 account_id 路由 (NEW v2.0)

```python
# src/services/webhook_service.py
class WebhookService:
    async def route(self, request: Request) -> Response:
        # 從 X-API-Key 動態解析 account_id
        api_key = request.headers.get("X-API-Key")
        user_id = await self.settings_repo.find_user_by_webhook_secret(api_key)
        if not user_id:
            raise HTTPException(status_code=401)
        # 路由至對應 user 的 SentinelService
        await self.sentinel_service.process_event(user_id, request.json())
```

### 3.3 管道適配器預處理 (Adapter Preprocessing — v1.2)

| 適配器 | 格式處理 | 說明 |
| :--- | :--- | :--- |
| **LineAdapter** | Strip Markdown `**` / `__` | Flex Message 不支援 Markdown |
| **TelegramAdapter** | `**text**` → `<b>text</b>` (HTML parse mode) | 避免 MarkdownV2 特殊符號解析失敗 |
| **EmailAdapter** | Markdown → HTML (aiosmtplib async) | 支援 TLS(465) / STARTTLS(587) |

### 3.4 InterestBasedFilter — 興趣過濾器

| 條件 | 結果 |
| :--- | :--- |
| `category == "system"` | 永遠發送 |
| 無 `SettingsService` | 永遠發送（Fallback）|
| 使用者設定包含 category | 發送 |
| 否則 | 過濾 |

**設定鍵格式**: `channel_{adapter_type}_interests`（e.g., `channel_line_interests = "sentinel,approval"`）

---

## 4. 部署拓撲 (Deployment)

```mermaid
graph LR
    subgraph "K8s Cluster"
        Main["主應用 :8501]"]
        MCP["MCP Server :8000]"]
        Notif["通知微服務 :8001]"]
        Sched["排程器]"]
    end
    Main & MCP & Sched -->|"POST /api/v1/notify\n(X-API-Key)"| Notif
    Notif --> PG["PostgreSQL]"]
    Main & MCP --> PG
```

---

## 🇺🇸 Summary (English)

### Key v2.0 Fixes

| Fix | Detail |
|:---|:---|
| LINE/Telegram async handler | All handlers rewritten as `async def`; await all LLM calls |
| LLM config mismatch | Credentials loaded from `SettingsService`/DB, not env vars |
| Global reply matching | `InteractionService` checks pending approvals before verification fallback |
| `X-API-Key` auth | All notification API endpoints standardized to `X-API-Key` header |
| `WebhookService` routing | Dynamic `account_id` routing via `find_user_by_webhook_secret()` |
| Telegram HTML parse mode | Prevents MarkdownV2 parsing failure on special characters |

## 🔗 Bidirectional Links

- **全通路規範**: [全通路適配器規範](全通路適配器規範-Omni-Channel-Adapter-Standards)
- **互動頻道設定**: [互動頻道設定](互動頻道設定-Channel-Setup)
- **系統全景圖**: [系統全景圖](系統全景圖-System-Landscape)
- **設定管理**: [配置管理架構](配置管理架構-Configuration-Management)
- **可觀測性規範**: [系統可觀測性與通知規範](系統可觀測性與通知規範-Observability-Notification-Standards)
