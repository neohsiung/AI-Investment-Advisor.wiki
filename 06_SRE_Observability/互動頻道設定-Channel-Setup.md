# 互動頻道設定 (Channel Setup Guide)

本文件提供全通路 (Omni-Channel) 互動設定的 Step-by-Step Runbook。支援的頻道包括 LINE, Telegram, Slack, Email 與外部 Webhook。

### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-04-06 | v4.0 | **v8.x 更新**：Telegram 雙向互動注意事項（async handler 修復）；`Settings > 通道管理` 頁面路徑更新；`webhook_api_key` 動態路由說明；Chat ID 取得方式更新（MCP Server 日誌）；憑證儲存 PostgreSQL `settings` 表（SettingsService 唯一入口）。 | Antigravity |
| 2026-02-16 | v3.8.1 | Updated for Omni-Channel Factory & Settings. | Neo |

> **提示**: 所有設定均可透過儀表板 `Settings > 通道管理` 頁面進行動態管理。系統啟動時將自動透過 `ChannelFactory` 載入所有已啟用的頻道。所有憑證**存入 PostgreSQL `settings` 表**，由 `SettingsService` 統一讀取（不讀 env var）。

---

## 🧭 通用流程 (General Workflow)

```mermaid
graph LR
    A["User/Admin]]]]"] --> B["External Provider\n(LINE/Telegram/etc)]]]]"]
    B --> A
    A --> C["Dashboard Settings\n(通道管理 Tab)]]]]"]
    C --> D["PostgreSQL settings 表\n(SettingsService)]]]]"]
    E["ChannelFactory]]]]"] --> D
    E --> F["NotificationService\n(asyncio.gather)]]]]"]
    F --> G["Users (All enabled channels)]]]]"]
```

---

## 1. LINE (Personal)

最完整的個人化互動體驗，支援 Rich Menu 與 Postback 按鈕。

### Step 1: 建立 Provider 與 Channel

1. 前往 **[LINE Developers Console](https://developers.line.biz/)**。
2. 建立一個新的 **Provider**（或使用既有的）。
3. 建立一個 **Messaging API** Channel。

### Step 2: 取得憑證 (Credentials)

1. 在 **Basic settings** 頁籤，找到 **Channel Secret**。
2. 在 **Messaging API** 頁籤，找到 **Channel access token**（若無則點擊 Issue）。
3. 關閉 "Auto-reply messages" 與 "Greeting messages"。
4. 設定 **Webhook URL**: `https://<YOUR_DOMAIN>/webhook/line`（需啟用 Use webhook）。

### Step 3: 系統設定

1. 進入系統 Dashboard → **Settings** → **通道管理** → **LINE**。
2. 填入 **Channel Access Token** 與 **Channel Secret**。
3. 勾選 **Enable LINE Channel**。
4. 點擊 **Save Settings**。

### Step 4: 驗證

1. 點擊 **Send Test Message** 按鈕。
2. 檢查手機 LINE 是否收到 "Test Message from Investment Advisor"。

---

## 2. Telegram (Personal/Group) — v8.x 雙向互動

> [!NOTE]
> **Telegram async handler 已在 v8.x 修復**：雙向互動（審批回覆、驗證碼）現已穩定。若收到空白回覆，請重啟 MCP Server 並查看 `mcp_server.log`。

### Step 1: 建立 Bot

1. 在 Telegram 搜尋 **@BotFather**。
2. 輸入指令 `/newbot`。
3. 依指示設定 Bot Name 與 Username。
4. 取得 HTTP API **Token**（格式 `1234567890:ABC-...`）。

### Step 2: 取得 Chat ID

1. 啟動你的 Bot（點擊 Start）。
2. 傳送一則任意訊息給 Bot。
3. 方式 A（推薦）：查看 **MCP Server 日誌**（`mcp_server.log`）中的 `telegram_chat_id` 欄位。
4. 方式 B：呼叫 API：`https://api.telegram.org/bot<YourToken>/getUpdates`，在回應 JSON 中找到 `"chat": {"id": 123456789}`。

### Step 3: 系統設定

1. Dashboard → **Settings** → **通道管理** → **Telegram**。
2. 填入 **Bot Token** 與 **Chat ID**。
3. 勾選 **Enable Telegram Channel** 並儲存。

### Step 4: 設定 Webhook（接收回覆）

設定 Telegram 主動推播回覆至 MCP Server：

```bash
curl -X POST "https://api.telegram.org/bot<TOKEN>/setWebhook" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://<YOUR_DOMAIN>/webhook/telegram"}'
```

---

## 3. Slack (Group)

### Step 1: 建立 App

1. 前往 **[Slack API Apps](https://api.slack.com/apps)** → **Create New App** → **From scratch**。
2. 選擇你的 Workspace。

### Step 2: 設定權限與 Scope

1. 進入 **OAuth & Permissions**，新增 Bot Token Scopes: `chat:write`, `channels:read`。
2. 點擊 **Install to Workspace** 並授權，取得 **Bot User OAuth Token** (`xoxb-...`)。
3. 啟用 **Interactivity & Shortcuts**，Request URL: `https://<YOUR_DOMAIN>/webhook/slack`。

### Step 3: 取得 Channel ID

1. 對目標頻道按右鍵 → **Copy Link**，網址最後字串為 Channel ID（`C012345678`）。
2. 邀請 App 至頻道：`/invite @YourApp`。

### Step 4: 系統設定

Dashboard → **Settings** → **通道管理** → **Slack** → 填入 Bot Token 與 Channel ID。

---

## 4. Email (SMTP)

Dashboard → **Settings** → **通道管理** → **Email**：

| 設定 | 說明 |
| :--- | :--- |
| `smtp_host` | SMTP 伺服器（e.g., `smtp.gmail.com`）|
| `smtp_port` | 465（TLS）或 587（STARTTLS）|
| `smtp_user` | 寄件帳號 |
| `smtp_password` | 應用程式密碼（非帳號密碼）|
| `smtp_to` | 收件人（預設與帳號相同）|

---

## 5. 外部 Webhook 路由 (Inbound Webhook — NEW v4.0)

### 動態 webhook_api_key 生成

1. Dashboard → **Settings** → **通道管理** → **Webhook**。
2. 點擊「生成新金鑰」（自動產生強隨機字串）。
3. 複製 `webhook_api_key`，用作外部服務的 `X-API-Key` header。

### TradingView 設定

```json
{
  "url": "https://<YOUR_DOMAIN>/webhook/tradingview",
  "headers": {"X-API-Key": "<YOUR_WEBHOOK_API_KEY>"},
  "body": {
    "symbol": "{{ticker}}",
    "action": "{{strategy.order.action}}",
    "price": {{close}}
  }
}
```

---

## ✅ 驗證策略 (Verification Strategy)

1. **連線測試**: 使用 Dashboard 的 "Send Test Message" 功能。
2. **審核流程測試**:
   - 觸發需審核的交易（可透過手動腳本或模擬信號）。
   - 確認是否在所有啟用頻道收到 "Approve/Reject" 請求。
   - 在任一頻道回覆「執行」或「OK」。
   - 確認系統收到回覆並執行後續動作。
3. **Telegram 雙向互動特別確認** (v8.x 修復):
   - 向 Bot 發送「總結」或「status」，檢查是否收到 AI 回覆而非空白。
   - 若非同步 handler 尚未就緒，請重啟 MCP Server。

---

## 🔗 相關文件 (See Also)

- **[快速啟動與操作指南](快速啟動與操作指南-Quickstart-User-Guide)**: 系統整體啟動流程。
- **[全通路適配器規範](全通路適配器規範-Omni-Channel-Adapter-Standards)**: 深入了解適配器架構。
- **[系統設定與金鑰管理](系統設定與金鑰管理-System-Configuration)**: API Key 管理與 `webhook_api_key`。
- **[通知微服務架構](排程與通知系統-Scheduler-Notification)**: 通知微服務上下文。
