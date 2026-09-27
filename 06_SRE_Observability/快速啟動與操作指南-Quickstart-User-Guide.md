# 快速啟動與操作指南 (Quickstart & User Guide)

### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-08-23 | v5.0 | **更正系統入口埠口**（區分 dev/prod，prod 正門是 `127.0.0.1:8088` 而非 `localhost:80`，dev nginx 不發佈埠口）；**新增 §0.1 健康檢查與重啟**（`show_health` 具 exit code 可當關卡、熱重啟只重建三個服務、`.env` 改動需 `--force-recreate`、冷啟前必須確認 `NGROK_DOMAIN` 在 `.env` 裡）。 | Claude Opus 5 |
| 2026-04-06 | v4.0 | **v8.x/v9.0 更新**：Futu 移除；Telegram 雙向互動新增；`X-API-Key` webhook 標準；Next.js Dashboard 說明；ITierRouter 設定流程；`webhook_api_key` 動態路由；GROQ 語音新增；`account_id` B2C 隔離；FastAPI Auth Hub 流程；Python 3.11 Only。 | Antigravity |
| 2026-02-20 | v3.5 | Production Ready: 標準化內部連結。 | Neo |
| 2026-02-15 | v3.4 | 新增 LINE Bot 與 Sentinel 監控設定。 | Neo |

> **[繁體中文 (Traditional Chinese)](#zh) | [English](#en)**

---

<a id="zh"></a>

## 🇹🇼 快速啟動與操作指南 (v4.0)

## 0. 系統入口 (System Entry Points)

> [!IMPORTANT]
> **2026-08-23 更正**：本表原本列的埠口有數項與實際發佈的不符，且沒有區分 dev 與 prod。
> 兩套環境的埠口不同，且 prod 全部綁在 `127.0.0.1`（不對外）。以 `docker-compose*.yml` 的
> `ports:` 為準。

**Production（`./start.sh prod`）**

| 入口 | URL | 說明 |
| :--- | :--- | :--- |
| **Gateway（唯一正門）** | `http://127.0.0.1:8088` | nginx，所有對外流量的入口。**不是 `localhost:80`** —— 特權埠需要 vmnetd helper，已改綁 8088 |
| **Next.js Dashboard** | `http://127.0.0.1:3001` | B2C SaaS 主前端 |
| **FastAPI / MCP Server** | `http://127.0.0.1:8000` | API 後端、Webhook 端點 |
| **SigNoz** | `http://localhost:8080` | APM 監控 |

**Development（`./start.sh dev`）**

| 入口 | URL | 說明 |
| :--- | :--- | :--- |
| **Next.js Dashboard** | `http://localhost:3001` | |
| **FastAPI / MCP Server** | `http://localhost:8001` | 注意與 prod 的 8000 不同 |
| **n8n** | `http://localhost:5678` | |
| **ngrok 檢視器** | `http://localhost:4040` | |

> dev 的 nginx **不發佈任何 host 埠口**，直接打上面的服務即可。

---

## 0.1 健康檢查與重啟 (Health Checks & Restarts)

### `./start.sh health` 可以當自動化關卡

`show_health` **會回傳 exit code**，所以可以直接寫進腳本：

```bash
./start.sh health || { echo "cluster unhealthy"; exit 1; }
```

它檢查全部九個 `advisor_prod_*` 容器、Redis 佇列型別、DB 連線，以及 n8n workflow 的啟用狀態。

### `prod` 有兩條路徑，差別很大

| 情況 | `./start.sh prod` 的行為 |
| :--- | :--- |
| 叢集**已在執行** | **熱重啟**：只 `docker rm -f` 並重建 `celery_beat` / `worker_1` / `worker_2` 三個服務。**api、ngrok、ui、gateway 完全不動** |
| 叢集**未執行** | **冷啟**：`up --build -d --remove-orphans`，全部重建 |

> [!WARNING]
> **改了 `.env` 想讓它生效，熱重啟不夠。**
> Docker 的 `env_file` 只在**建立容器時**讀取一次，`docker start` / `docker restart` 都不會重讀。
> 熱重啟只重建三個服務，所以 api 會繼續帶著舊的 `FINNHUB_WEBHOOK_SECRET`、
> ngrok 會繼續帶著舊的 `NGROK_AUTHTOKEN` 無限 crash-loop（`ERR_NGROK_107`），
> 而 `TRADING_MODE` 的變更只到 worker/beat —— **實盤與紙上交易腦裂**。
>
> 要讓 `.env` 全面生效：`./start.sh stop` 再 `./start.sh prod`。

### 冷啟前的檢查清單

```bash
grep -c '^NGROK_DOMAIN=' .env    # 必須為 1
```

`docker-compose.prod.yml` 的 ngrok 服務是 `command: http --url=${NGROK_DOMAIN} ...`。
`NGROK_DOMAIN` 若不在 `.env` 裡，compose 會渲染出空的 `--url=`，隧道起不來，
**所有 inbound webhook（Finnhub、Telegram）全斷**。曾經發生過這個變數只存在於
執行中容器的 `Cmd`、不在 `.env` 裡的狀況 —— 那種情況下一旦 `stop`，值就只能回 ngrok 後台找。

> `./start.sh stop` 對應 `docker compose down --remove-orphans`，**不帶 `-v`**，named volume 保留。
> **`./start.sh prune` 是 `docker system prune -af --volumes`，會刪掉資料庫。**

---

## 1. 核心功能與流程 (Features & Flows)

### 1.1 全非同步 Agent Swarm 流程 (v8.x)

```mermaid
graph LR
    User["使用者/Webhook]]]]"] -->|"訊號/輸入\n(X-API-Key auth)"| Entry["FastAPI / MCP Server]]]]"]
    Entry -->|"asyncio.gather"| Swarm["Agent Swarm (11 Roles)\nAll async def run()]]]]"]
    Swarm -->|"ActionExtractorAgent\n結構化 JSON"| ATS{"AutomatedTradingService}}}}"}
    ATS -->|"confidence > threshold"| Exec["自動下單\n(eToro/IBKR)]]]]"]
    ATS -->|"confidence <= threshold"| Appr["等待人工審批\n(LINE/Telegram 5 min)]]]]"]

    subgraph "ITierRouter 路由"
        Swarm --> Nano["Nano (分類)]]]]"]
        Swarm --> Fast["Fast (情緒掃描)]]]]"]
        Swarm --> Smart["Smart (標準分析)]]]]"]
        Swarm --> Advanced["Advanced (CIO 裁決)]]]]"]
    end
```

### 1.2 顧問互動流程

1. **問題輸入**: 使用者在 Next.js Dashboard 或 Streamlit AI 顧問欄位提問。
2. **CIO 指派**: `WorkflowService` async 啟動全 Agent Swarm，`asyncio.gather` 並行執行。
3. **ActionExtractorAgent**: 解析 CIO 結論 → 結構化 JSON 交易提案。
4. **SSE 串流回傳**: LLM 推論結果透過 SSE 即時串流至前端。

---

## 2. 操作欄位定義 (Operational Glossary)

| 欄位 | 說明 | 填寫建議 |
| :--- | :--- | :--- |
| **代號 (Ticker)** | 股票或 ETF 代號 | `AAPL`, `VOO`, `TSLA` |
| **動作 (Action)** | 交易類型 | `BUY`, `SELL`, `DIVIDEND`, `DEPOSIT`, `WITHDRAW` |
| **數量 (Quantity)** | 交易股數（支援 4 位小數）| — |
| **信心分數 (Confidence)** | Agent 建議信心（1-10）| > `auto_trade_threshold` = 自動執行 |

---

## 3. 操作詳解 (Operation Details)

### 3.1 儀表板觀測 (Dashboard)

- **Next.js**: WebSocket 即時更新 NLV、Cash、Leverage；`usePortfolioStream` hook。
- **Streamlit**: `@st.cache_data(TTL=300s)` 降低 API 成本。
- **風險預警**: Leverage > 1.5x 黃色警告；> 2.0x 紅色危險。

### 3.2 資料管理 (Data Management)

**手動輸入**:
- **依數量 (By Quantity)**: 輸入具體股數與單價。
- **依槓桿 (By Leverage)**: 輸入「本金」與「槓桿倍數」（系統自動換算）。

**批次匯入 (CSV Import)**: 支援 Robinhood、IBKR、Simple 格式，原子化寫入。

### 3.3 AI 投資顧問對話 (Advisor Chat)

- 輸入包含股票代碼（如 `AAPL`）的問題 → 自動調用 **Stock Analyst Agent Swarm**。
- 一般性問題 → **CIO Agent**（Advanced Tier）整合總經環境建議。
- 語音輸入（若啟用 **Groq Whisper**）→ 語音轉文字後觸發 Swarm。

### 3.4 深度研究週報 (Weekly Report)

```bash
# 手動觸發完整週報（強制 Advanced Tier，結果存入 Redis/PostgreSQL）
python run_production_report.py
```

### 3.5 系統設定 (System Settings)

**關鍵設定**（Settings > AI 模型設定）:

| 項目 | 設定鍵 | 說明 |
| :--- | :--- | :--- |
| 券商 | `preferred_broker` | `etoro` / `ibkr`（Futu 已移除）|
| 自動交易門檻 | `auto_trade_threshold` | 預設 9（1-10 分）|
| 模型 Nano | `ai_model_nano` | 分類萃取任務 |
| 模型 Fast | `ai_model_fast` | 快速掃描 / Sentinel |
| 模型 Smart | `ai_model_smart` | 標準分析（多數 Agent）|
| 模型 Advanced | `ai_model_advanced` | CIO 最終裁決 |

### 3.6 通知管道設定 (Notification Setup — v4.0)

#### LINE Bot 設定

1. [LINE Developers Console](https://developers.line.biz/) 建立 **Messaging API** Channel。
2. 取得 **Channel access token**（Messaging API 分頁 → Issue）與 **Channel secret**（Basic settings）。
3. 於 Settings > 通道管理 > LINE 填入 token 與 secret。
4. 設定 Webhook URL: `https://<YOUR_DOMAIN>/webhook/line`
5. 驗證連線（點擊 Verify）。

#### Telegram Bot 設定 (v2.0 雙向互動)

1. 向 `@BotFather` 建立 Bot，取得 **Bot Token**。
2. 於 Settings > 通道管理 > Telegram 填入 token。
3. 設定 Webhook: `https://<YOUR_DOMAIN>/webhook/telegram`
4. 對機器人發送任意訊息取得 **Chat ID**（查看 MCP Server 日誌）。

> ℹ️ v2.0 修復了 Telegram async handler，雙向互動（審批回覆、驗證碼）現已穩定。

#### 語音指令 (Groq Whisper — NEW v4.0)

1. 前往 [Groq Console](https://console.groq.com) 取得 API Key。
2. 於 Settings > 資料來源 > Groq 填入 `source_groq_api_key`。
3. 語音輸入按鈕將在 Next.js Dashboard 中啟用。

### 3.7 外部訊號 Webhook (Inbound Webhook — v4.0)

#### Webhook API Key 生成

1. Settings > 通道管理 > Webhook → 點擊「生成新金鑰」
2. 複製 `webhook_api_key`，用作外部服務（TradingView）的 `X-API-Key` header。

#### TradingView 設定

```json
// TradingView Alert > Webhook URL
// URL: https://<YOUR_DOMAIN>/webhook/tradingview
// Headers: {"X-API-Key": "<YOUR_WEBHOOK_API_KEY>"}
// Body:
{
  "symbol": "{{ticker}}",
  "action": "{{strategy.order.action}}",
  "price": {{close}},
  "reason": "TradingView Alert"
}
```

#### Webhook 觸發流程

```mermaid
sequenceDiagram
    participant TV as TradingView
    participant WHS as WebhookService
    participant SEN as SentinelService v5.4
    participant ACT as ActionExtractorAgent
    participant ATS as AutoTradingService

    TV->>WHS: POST /webhook/tradingview\n("X-API-Key: <personal_key>)))")
    WHS->>WHS: find_user_by_webhook_secret(key) → user_id
    WHS->>SEN: process_event(user_id, event)
    SEN->>ACT: extract_action(event_text)
    ACT-->>SEN: {action: "SELL", ticker: "AAPL"}
    alt extreme SELL signal
        SEN->>ATS: propose_emergency_liquidation()
    else normal signal
        SEN->>Council: wake_for_debate()
    end
```

---

## 4. 常見問題 (FAQ)

| 問題 | 可能原因 | 解決方案 |
| :--- | :--- | :--- |
| 儀表板損益為 0 | 缺少初始 `BUY` 記錄 | 手動補齊歷史買入資訊 |
| AI 無回應 | `source_tavily_api_key` 失效 | Settings > 資料來源 重新填入 |
| CSV 匯入失敗 | 格式不符或代號錯誤 | 下載標準模板重新匯入 |
| Telegram/LINE 未收到審批通知 | async handler 未正確啟動 | 重啟 MCP Server，查看 `mcp_server.log` |
| Webhook 401 | API Key 不匹配 | 重新生成 `webhook_api_key` |

---

<a id="en"></a>

## 🇺🇸 Quickstart & User Guide (v4.0)

### System Entry Points

Production (`./start.sh prod`) — everything binds to `127.0.0.1`:

| Service | URL | Note |
|:---|:---|:---|
| Gateway (front door) | `http://127.0.0.1:8088` | nginx. NOT `localhost:80` — the privileged port needs a vmnetd helper |
| Next.js Dashboard | `http://127.0.0.1:3001` | B2C main frontend |
| FastAPI/MCP | `http://127.0.0.1:8000` | API backend, Webhooks |
| SigNoz | `http://localhost:8080` | APM |

Development (`./start.sh dev`): dashboard `:3001`, API `:8001`, n8n `:5678`,
ngrok inspector `:4040`. The dev nginx publishes no host port at all.

### Key v4.0 Changes

- **Futu removed**: Only eToro + IBKR (skeleton) supported.
- **Telegram**: Bidirectional interaction stable (async handler fixed).
- **webhook_api_key**: Per-user dynamic webhook routing via `X-API-Key`.
- **Groq Whisper**: Voice-to-text for voice commands.
- **Next.js**: Main frontend for B2C with SSE streaming + WebSocket.

### Notification Setup

**LINE**: Create Messaging API channel → get token + secret → set in Settings > Channel.

**Telegram**: Create bot via `@BotFather` → set token → Webhook URL.

**Webhook**: Generate personal key in Settings → use as `X-API-Key` header in TradingView alerts.

## 🔗 Bidirectional Links

- **Dev Guide**: [Environment Setup](環境設定與本地開發-Environment-Local-Dev)
- **System Config**: [System Configuration](系統設定與金鑰管理-System-Configuration)
- **Testing**: [Testing & External Services](測試與外部服務整合-Testing-External-Services)
- **PM Specs**: [Core System Specs](核心系統規格-Core-System-Specs)
