# Webhook 整合與通訊閘道指南 (Webhook Integration Guide)

本文件說明如何將外部事件（如 LINE Bot、市場數據平台）串接至 Investment Advisor 平台。

## 1. 統一存取架構 (Unified Gateway)

平台使用 Nginx 作為反向代理，將公開流量分流至內部容器：

| 路徑 (Path) | 目標內容 (Target) | 範例用途 |
| :--- | :--- | :--- |
| `/` | Frontend (Dashboard) | 使用者介面看板 |
| `/webhook/` | MCP Server (Events) | 市場數據回傳 (Finnhub, Polygon) |
| `/callback/` | MCP Server (Social) | LINE / Messenger 回應 |

---

## 2. LINE Bot 串接設定

### Webhook URL 設定
在 [LINE Developers Console](https://developers.line.biz/) 中，設定 Webhook URL 為：
`https://<你的-ngrok-網址>/callback/line`

### 多使用者身份隔離 (Multi-user Isolation)
系統透過 LINE 的 `userId` 與資料庫中的 `settings` 表進行對齊。
- **認證邏輯**：當 Webhook 進入時，`InteractionService` 會查找 `channel_line_user_id` 匹配的使用者 UUID。
- **安全隔離**：不同使用者的對話紀錄與警報狀態完全獨立。

---

## 3. 市場數據 Webhook (Finnhub / Polygon)

平台支援接收由 Finnhub 與 Polygon 發送的實時警報（如：價格波幅、交易量異常）。

### Step-by-Step 設定流程

#### A. Finnhub 串接
1.  **外部文件**: [Finnhub Webhook Documentation](https://finnhub.io/docs/api/webhook)
2.  **設定網址**: 前往 [Finnhub Dashboard](https://finnhub.io/dashboard) -> Webhooks。
3.  **填寫端點**: `https://<你的-ngrok-網址>/webhook/finnhub`
4.  **安全設定**: 在 Headers 中必須加入 `X-API-Key`，數值請至平台 Dashboard -> Settings 取得。

#### B. Polygon 串接
1.  **外部文件**: [Polygon.io Webhook Documentation](https://polygon.io/docs/stocks/get_v1_webhooks)
2.  **設定流程**:
    - 前往 [Polygon.io Dashboard](https://polygon.io/dashboard/webhooks)。
    - 點擊 **"Create Webhook"** 並選擇 **"Cloud"** 類型。
    - **Endpoint URL**: `https://<你的-ngrok-網址>/webhook/polygon`
    - **Authorization**:
        - 在 **Headers** 部分，新增 Key: `X-API-Key`。
        - Value: 填入平台 Dashboard -> Settings 中顯示的 Webhook Secret (sk_...)。
    - **Trigger Events**: 選擇 `T` (Trades) 或 `A` (Aggregates)。建議選取 `A` 以減少無效高頻觸發。
3.  **驗證狀態**: 點擊 "Test Webhook"，系統若收到 `POLYGON_EVENT` 則表示串接成功。

### 安全驗證 (Security Alignment)
系統強制要求所有入站 Webhook 必須包含 `X-API-Key` Header。
- **API Key 查詢**: `SELECT value FROM settings WHERE key='webhook_api_key';`
- **設定範例**:
  ```http
  POST /webhook/finnhub HTTP/1.1
  Host: your-ngrok-url.ngrok-free.app
  X-API-Key: sk_b9c4c5... (你的 API Key)
  Content-Type: application/json
  ```

---

## 4. n8n 工作流入口

n8n 部署於內部網路，不建議直接對外公開。若需外部觸發 n8n 工作流，請透過 MCP Server 的 `/webhook/n8n/` 轉發或使用內網 URL：
`http://investment_advisor_n8n:5678/webhook/<uuid>`

---

## 5. 常見問題排解 (Troubleshooting)

### 容器狀態為 Unhealthy
- **原因**：通常是 Alembic 資料庫遷移版本分叉 (Multiple Heads)。
- **修復**：執行 `./start.sh migrate`。系統會自動對齊資料庫表頭並恢復服務。

### Webhook 無反應
1. 檢查 `ngrok` 是否已啟動且網址正確。
2. 查看 Nginx 日誌：`docker compose logs nginx`。
3. 確認 LINE 的 `Webhook URL` 設定已啟用 (Enable Webhook)。

### 401 / 403 排解與指紋診斷（2026-08-02 新增）

`WebhookService._resolve_user()`（`src/services/webhook_service.py:174`）依 `X-API-Key` 解析使用者，兩種失敗各代表不同原因：

| 回應 | 原因 |
| :--- | :--- |
| `401 Missing X-API-Key` | Header 根本沒送，非金鑰錯誤 |
| `403 Invalid API Key` | Header 有送，但與資料庫任何 `webhook_api_key` 都不吻合 |

遇到 403 時，`find_user_by_webhook_secret()`（`src/repositories/settings_repository.py:404-421`）會在 log 留下**不洩密的指紋診斷**：只記錄送入值與資料庫候選值的**截斷 SHA-256（8 字元）**與長度，絕不記錄金鑰本身：

```
Webhook secret mismatch: presented(len=63, fp=a1b2c3d4) | candidates=2 | [fp=... len=63 still_enc=False], [fp=... len=44 still_enc=True]
```

- **`still_enc=True`** 代表資料庫候選值解密失敗、仍是密文 —— 通常是 `APP_SECRET_KEY` 被輪換過，導致舊資料解不開，跟金鑰本身是否正確無關。先確認 `APP_SECRET_KEY` 未變動，再比對長度是否一致。
- **`still_enc=False` 但比對不到** —— 貨真價實的金鑰不符，回 Settings UI 重新複製 `webhook_api_key`。
- 排查時只需比對 `fp` 與 `len` 是否一致即可判斷是否為同一把金鑰，不需要、也不應該把明文貼到 log 或 issue 裡。
