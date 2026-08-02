# 系統設定與金鑰管理 (System Configuration & Key Management)

### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-04-06 | v2.0 | **v8.x 全面更新**：移除 Futu（富途）設定；新增 `webhook_api_key`、`GROQ_API_KEY`；PostgreSQL 取代 SQLite（金鑰儲存正確說明）；`ITierRouter` 四層模型設定；B2C `account_id` 多租戶；`AI_PROVIDER` 廢棄警告；`SettingsService` 唯一入口說明。 | Antigravity |
| 2026-02-14 | v1.0 | Initial Release: Settings UI & Broker Config. | Neo |

---

## 1. 概觀 (Overview — v2.0)

**AI Investment Advisor** 透過網頁介面（Settings UI）管理所有關鍵設定，包含券商連線、AI 模型金鑰與通知服務。無需重啟容器即可動態調整。

> [!IMPORTANT]
> **v8.x 重要變更**：所有設定以 **PostgreSQL `settings` 資料表**為來源（不再是 SQLite）。系統透過 `SettingsService`（唯一入口）讀取，優先序：`DB > .env > 預設值`。

---

## 2. 交易設定 (Trading Settings)

前往 **Settings > 交易與風控 (Trading & Risk)** 分頁：

### 券商連線 (Broker Connections — v8.x)

| 設定 | 狀態 | 說明 |
| :--- | :--- | :--- |
| **Enable eToro** | ✅ Production | eToro Official Public API（`https://public-api.etoro.com`）|
| **Enable IBKR** | 🔧 Skeleton | Interactive Brokers TWS API（骨架實作）|
| ~~Enable Futu~~ | ⛔ **已移除** | `futu-api` 於 v5.0 移除 |

**金鑰管理**:
- API Key 加密儲存於 PostgreSQL `settings` 資料表（`type="password"` 遮蔽）。
- 優先序：資料庫設定 > `.env` 環境變數。
- **禁止** 明文存入 `.env` 提交至 Git。
- eToro **實際上是兩個獨立欄位**（`etoro_api_key` / `etoro_user_key`），對應到不同 header 且不可互換；交易模式（demo/real）由 `etoro_mode` 控制，非 `TRADING_MODE`。完整對應表與實測結果見 [eToro 憑證設定](eToro憑證設定-Etoro-Credentials-Setup)。

### 風控參數 (Risk Controls)

| 設定鍵 | 說明 | 預設值 |
| :--- | :--- | :--- |
| `auto_trade_threshold` | 自動交易信心門檻（1-10 分）| 9 |
| `max_single_position_pct` | 單一標的最大持倉比例 | 0.10 (10%) |
| `min_trade_amount` | 最低交易金額 (USD) | 10.0 |
| `target_cash_ratio` | 目標現金比例 | 0.10 (10%) |
| `max_daily_trades` | 每日最大交易次數 | 10 |
| `trading_risk_profile` | 風控設定 (`conservative`/`balanced`/`aggressive`) | `balanced` |

---

## 3. AI 模型設定 (AI Configuration — ITierRouter)

前往 **Settings > AI 模型設定 (AI Configuration)** 分頁：

### ITierRouter 四層模型設定 (v8.x)

| 設定鍵 | 說明 | 範例值 |
| :--- | :--- | :--- |
| `ai_model_nano` | Nano Tier（分類/萃取，最低成本）| `gpt-4o-mini` |
| `ai_model_fast` | Fast Tier（快速掃描、情緒）| `gemini-flash-2.0` |
| `ai_model_smart` | Smart Tier（標準分析）| `gemini-pro-1.5` |
| `ai_model_advanced` | Advanced Tier（深度推理，CIO 最終裁決）| `claude-3-5-sonnet` |
| `source_openrouter_api_key` | OpenRouter API Key | `sk-or-...` |

> [!WARNING]
> **`AI_PROVIDER` 環境變數已廢棄**。直接在 `.env` 設定 `AI_PROVIDER` 可能造成 `ITierRouter` 路由衝突（已知 env leak bug）。請改由 DB 管理模型設定。

---

## 4. 資料源金鑰管理 (Data Source API Keys)

前往 **Settings > 資料來源 (Data Sources)** 分頁：

| 資料源 | 設定鍵 | 狀態 |
| :--- | :--- | :--- |
| Polygon.io | `source_polygon_api_key` | ✅ Active |
| Financial Modeling Prep | `source_fmp_api_key` | ✅ Active |
| FRED (St. Louis Fed) | `source_fred_api_key` | ✅ Active |
| Tavily AI Search | `source_tavily_api_key` | ✅ Active |
| FinancialData.Net | `source_financialdata_api_key` | ✅ **NEW** |
| Groq (Whisper) | `source_groq_api_key` | ✅ **NEW** |

---

## 5. 通知與 Webhook 設定 (Notifications & Webhooks)

### 通道金鑰

| 通道 | 設定鍵 |
| :--- | :--- |
| LINE Bot | `notification_line_token` |
| Telegram Bot | `notification_telegram_bot_token` |
| Email (SMTP) | `smtp_user` / `smtp_password` |

### Webhook 安全金鑰 (NEW v2.0)

| 設定鍵 | 說明 |
| :--- | :--- |
| `webhook_api_key` | **動態個人化 Webhook 路由金鑰**。每位使用者生成唯一金鑰，`WebhookService` 透過此金鑰識別是哪位使用者的回調。存入 DB 不放 `.env`。 |

**設定步驟**:
1. 前往 **Settings > 通道管理 > Webhook**
2. 點擊「生成新金鑰」（自動產生強隨機字串）
3. 複製金鑰，設定於 TradingView 或其他 Webhook 來源的 `X-API-Key` header

---

## 6. Google 身份驗證 (Google Authentication)

憑證讀取邏輯（已修復 top-level import 問題）：

```python
# ✅ lazy-load 修復（google_auth_oauthlib）
def _get_flow(self):
    from google_auth_oauthlib.flow import Flow   # 懶載入，避免 MCP 啟動時 import 失敗
    return Flow.from_client_config(self._client_config)
```

| 設定 | 說明 |
| :--- | :--- |
| **預設路徑** | `secrets/client_secret.json` |
| **環境變數** | `GOOGLE_CLIENT_SECRET_PATH` 可自訂路徑 |
| **Redirect URI** | `http://localhost:8000/api/auth/callback` |

---

## 7. 可觀測性設定 (Observability — SigNoz)

```bash
# .env
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
OTEL_SERVICE_NAME=investment-advisor
```

> 未設定 `OTEL_EXPORTER_OTLP_ENDPOINT` 時，系統僅輸出 JSON 格式日誌至 stdout。

---

## 8. B2C 多租戶設定 (B2C Multi-Tenant — v2.0)

`account_id` 為 B2C SaaS 的核心隔離機制：

| 功能 | account_id 應用 |
| :--- | :--- |
| `daily_snapshots` | PK 包含 `account_id` |
| `settings` | `user_id` + `account_id` 雙層隔離 |
| `BillingService` | 追蹤各 account_id 的 LLM 成本 |

---

## 🔗 Bidirectional Links

- **配置管理架構**: [Configuration Management](系統設定與金鑰管理-System-Configuration)
- **快速啟動**: [Quickstart Guide](快速啟動與操作指南-Quickstart-User-Guide)
- **資安規範**: [Security Standard](資安管理與基礎映像檔規範-Security-and-Base-Image-Standard)
- **LLM 路由**: [LLM Cost Tracking](LLM成本追蹤與模型分層-LLM-Cost-Tracking)
