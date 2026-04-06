# 配置管理架構 (Configuration Management Architecture)

### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-04-06 | v2.0 | **v8.x 整合更新**：`SettingsService` 成為唯一設定入口（取代直接使用 `SettingsRepository`）；MCP Server 健康檢查修復（`google_auth_oauthlib` lazy-load）；`litellm 1.83.3` 依賴鎖定；`webhook_api_key` / `GROQ_API_KEY` 新增；`AI_PROVIDER` env leak 修復；`account_id` 多租戶隔離規範落地。 | Antigravity |
| 2026-03-08 | v1.4 | **Standardization**: 強制 `source_{id}_{field}` 命名慣例。 | Antigravity |
| 2026-03-08 | v1.3 | **Risk Configs**: 新增 `risk_profile`、`target_cash_ratio`。 | Antigravity |
| 2026-02-21 | v1.2 | **DB Migration**: 從 SQLite 全面遷移至 PostgreSQL。 | Antigravity |
| 2026-02-14 | v1.0 | Initial Release: DB-based Config & Security. | Neo |

---

## 1. 核心概念 (Core Concepts)

為解決環境變數（`.env`）管理不便且需重啟容器的問題，系統實現了 **資料庫驅動的配置管理系統 (DB-Driven Configuration System)**。

> [!IMPORTANT]
> **v8.x 唯一入口原則**：所有服務（包含 MCP Server）必須透過 `SettingsService` 存取設定，**禁止直接注入或調用 `SettingsRepository`**。`SettingsService` 負責快取、多租戶隔離與鍵名正規化。

### 1.1 設計目標

- **動態性 (Dynamism)**: 修改設定後即時生效（Hot-Reload），無需重啟容器。
- **安全性 (Security)**: API Key 等敏感資訊不明文存於 Git 或 Dockerfile；日誌輸出前強制 `redact_secrets()`。
- **使用者隔離 (User Isolation)**: 支援多租戶 (`account_id`) 的個人化設定。
- **唯一入口 (Single Entry)**: `SettingsService` 是所有設定讀取的唯一合法通道。

## 2. 架構設計 (Architecture Design)

### 2.1 資料庫 Schema

所有設定儲存於 PostgreSQL `settings` 資料表：

```sql
CREATE TABLE settings (
    user_id TEXT NOT NULL,
    key TEXT NOT NULL,
    value TEXT,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (user_id, key)
);
```

### 2.2 存取層 (SettingsService — v8.x 唯一入口)

**位置**: `src/services/settings_service.py`

```python
class SettingsService:
    """v8.x 唯一設定入口 — 封裝 SettingsRepository，提供快取與隔離"""
    
    def get(self, user_id: str, key: str, default=None) -> str: ...
    def set(self, user_id: str, key: str, value: str) -> None: ...
    def get_all(self, user_id: str) -> Dict[str, str]: ...
    def find_user_by_webhook_secret(self, secret: str) -> Optional[str]: ...
```

> [!WARNING]
> **禁止模式**：MCP Server 或任何 Service 中直接實例化 `SettingsRepository` 是違規的，會導致 health check 失敗（`google_auth_oauthlib` top-level import issue 已修復為 lazy-load，但路徑仍需通過 `SettingsService`）。

### 2.3 注入策略與優先順序

```mermaid
graph LR
    A["Service Init"] --> B{"SettingsService.get()"}
    B -- DB 找到 --> E["Apply Config"]
    B -- 未找到 --> C{"Environment Variable"}
    C -- 找到 --> E
    C -- 未找到 --> D["Hardcoded Default"]
    D --> E
```

**Priority**: `DB Settings (SettingsService)` > `Environment Variables` > `Hardcoded Defaults`

## 3. 金鑰命名規範 (Key Naming Standards — v1.4)

### 3.1 數據源金鑰

格式：`source_{provider_id}_{field_name}`

| 金鑰 | 說明 |
| :--- | :--- |
| `source_polygon_api_key` | Polygon.io |
| `source_openrouter_api_key` | OpenRouter LLM Gateway |
| `source_financialdata_api_key` | FinancialData.Net（new）|
| `source_groq_api_key` | Groq Whisper（new）|
| `source_tavily_api_key` | Tavily AI Search |
| `source_fmp_api_key` | Financial Modeling Prep |

### 3.2 功能設定金鑰

| 金鑰 | 說明 | 版本 |
| :--- | :--- | :--- |
| `notification_line_token` | LINE Bot Access Token | v1.0 |
| `notification_telegram_bot_token` | Telegram Bot Token | v1.0 |
| `trading_risk_profile` | 風控設定（conservative/balanced/aggressive）| v1.3 |
| `target_cash_ratio` | 目標現金比例（0.0–1.0）| v1.3 |
| `auto_trade_threshold` | 自動交易信心門檻（1–10）| v1.0 |
| `max_single_position_pct` | 單一標的最大持倉比例 | v1.0 |
| `webhook_api_key` | 動態 Webhook 路由金鑰 **[NEW v8.x]** | v2.0 |

> ⚠️ **禁令**: 嚴禁在資料庫中使用 `UPPERCASE_KEYS` 或 `camelCaseKeys`。大寫命名僅用於 `.env` 本地開發環境。

## 4. 安全性 (Security — v2.0)

| 機制 | 說明 |
| :--- | :--- |
| **API Key 遮蔽** | 前端輸入框使用 `type="password"` |
| **日誌脫敏** | 所有日誌輸出前通過 `redact_secrets()`（`src/utils/secret_redactor.py`）|
| **AI_PROVIDER 洩漏防護** | CI 測試中使用 `monkeypatch.delenv("AI_PROVIDER")` 自動清除 env leak |
| **Webhook 路由金鑰** | `webhook_api_key` 透過 `SettingsRepository.find_user_by_webhook_secret()` 動態解析使用者 |
| **X-API-Key Header** | MCP Server 所有端點標準化使用 `X-API-Key` header 認證 |
| **傳輸安全** | 生產環境搭配 HTTPS；本地開發僅允許 `http://localhost` |
| **帳號隔離** | `account_id` 參數強制隔離多帳戶設定，防止跨租戶讀寫 |

## 5. 環境變數對照 (Env Var Reference — v2.0)

### 5.1 必要環境變數

| 變數 | 說明 |
| :--- | :--- |
| `DB_URL` 或 `DB_HOST/USER/PASS/NAME` | PostgreSQL 連線 |
| `OPENROUTER_API_KEY` | LLM 推論（可由 DB 覆蓋）|
| `GOOGLE_CLIENT_SECRET_JSON` | Google OAuth JSON |

### 5.2 新增環境變數 (v8.x)

| 變數 | 說明 |
| :--- | :--- |
| `GROQ_API_KEY` | Groq Whisper 語音服務 **[NEW]** |
| `WEBHOOK_SECRET` | 外部 Webhook 預設金鑰（TradingView 等）|

### 5.3 已廢棄環境變數

| 廢棄變數 | 替代方案 |
| :--- | :--- |
| `AI_PROVIDER` | DB 設定 `ai_provider_preference`（env 版本已有 leak 風險）|
| `AI_MODEL_SMART` / `AI_MODEL_FAST` | DB 設定 `ai_model_smart` / `ai_model_fast` |

## 6. 依賴版本鎖定 (Dependency Locks — v2.0)

為防止 `litellm` 的 breaking changes 影響 `ITierRouter`：

| 套件 | 鎖定版本 | 原因 |
| :--- | :--- | :--- |
| `litellm` | `==1.83.3` | SDK 介面穩定性（v9.0 驗證）|
| `httpx` | `>=0.27.0,<0.29.0` | `litellm` 相容性 |
| `python-dotenv` | `>=1.0.0` | env 解析一致性 |
| `google-auth` | `>=2.29.0` | OAuth 安全漏洞修復 |

## 🔗 Bidirectional Links

- **使用者手冊**: [系統設定與金鑰管理](系統設定與金鑰管理-System-Configuration)
- **資安規範**: [Security and Base Image Standard](資安管理與基礎映像檔規範-Security-and-Base-Image-Standard)
- **Repository 層**: [Repository Layer Guide](Repository層指南-Repository-Layer-Guide)
- **LLM 路由**: [LLM Cost Tracking & Model Tiering](LLM成本追蹤與模型分層-LLM-Cost-Tracking)
