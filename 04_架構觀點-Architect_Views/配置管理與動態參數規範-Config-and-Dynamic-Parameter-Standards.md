# 配置管理與動態參數規範 (Configuration & Dynamic Parameter Standards)

> **[繁體中文 (Traditional Chinese)](#zh) | [English](#en)**

### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-04-06 | v3.0 | **P2 重整合併**：將「配置管理架構」、「配置管理與動態演化」、「動態參數規範」三份文件合併為統一規格；對齊 v9.0 SettingsService-only 原則與 account_id 多租戶強制。 | Antigravity |
| 2026-04-06 | v2.0 | v8.x 整合更新：SettingsService 唯一入口；webhook_api_key 新增；litellm 依賴鎖定 | Antigravity |
| 2026-03-08 | v1.4 | 命名規範：`source_{id}_{field}` 強制格式 | Antigravity |
| 2026-02-14 | v1.0 | Initial Release | Neo |

---

<a id="zh"></a>

## 🇹🇼 核心設計原則 (Core Principles)

> [!IMPORTANT]
> **v9.0 唯一入口原則**：所有服務（包含 MCP Server）必須透過 `SettingsService` 存取設定，**禁止直接注入或調用 `SettingsRepository`**。違反此原則是 MCP Server ImportError 的歷史根因。

| 原則 | 說明 |
| :--- | :--- |
| **動態性** | 設定修改後即時生效（Hot-Reload），無需重啟容器 |
| **安全性** | API Key 不明文存於 Git；日誌強制 `SecretRedactor.redact()` |
| **多租戶隔離** | `account_id` 強制隔離所有跨租戶設定讀寫 |
| **非硬編碼** | 所有影響決策的數值門檻必須存於 DB，Agent 有権動態調整 |
| **唯一入口** | `SettingsService` 是所有設定讀取的唯一合法通道 |

---

## 1. 架構設計 (Architecture)

### 1.1 資料庫 Schema

```sql
CREATE TABLE settings (
    user_id     TEXT NOT NULL,
    key         TEXT NOT NULL,
    value       TEXT,
    account_id  TEXT,
    updated_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (user_id, key)
);
```

### 1.2 SettingsService — 唯一合法存取層

```python
# src/services/settings_service.py
class SettingsService:
    """v9.0 唯一設定入口 — 封裝 SettingsRepository，提供快取與多租戶隔離"""

    async def get(self, user_id: str, key: str, account_id: str, default=None) -> str:
        """DB → ENV → Default 三層降級"""

    async def set(self, user_id: str, key: str, value: str, account_id: str) -> None: ...

    async def get_all(self, user_id: str, account_id: str) -> dict[str, str]: ...

    async def find_user_by_webhook_secret(self, secret: str) -> str | None: ...
```

### 1.3 設定優先順序

```mermaid
graph LR
    A["Service Init]"] --> B{"SettingsService.get()}"}
    B -- DB 找到 --> E["Apply Config]"]
    B -- 未找到 --> C{"Environment Variable}"}
    C -- 找到 --> E
    C -- 未找到 --> D["Hardcoded Default]"]
    D --> E
```

**Priority**: `DB Settings (SettingsService)` > `Environment Variables` > `Hardcoded Defaults`

---

## 2. 金鑰命名規範 (Key Naming Standards — v1.4)

### 2.1 數據源金鑰（格式：`source_{provider_id}_{field_name}`）

| 金鑰 | 說明 |
| :--- | :--- |
| `source_polygon_api_key` | Polygon.io 市場數據 |
| `source_openrouter_api_key` | OpenRouter LLM Gateway |
| `source_financialdata_api_key` | FinancialData.Net |
| `source_groq_api_key` | Groq Whisper 語音 |
| `source_tavily_api_key` | Tavily AI Search |
| `source_fmp_api_key` | Financial Modeling Prep |

> ⚠️ **嚴禁** 在 DB 中使用 `UPPERCASE_KEYS` 或 `camelCaseKeys`，大寫保留給 `.env` 本地環境。

### 2.2 功能設定金鑰

| 金鑰 | 說明 | 版本 |
| :--- | :--- | :--- |
| `notification_line_token` | LINE Bot Access Token | v1.0 |
| `notification_telegram_bot_token` | Telegram Bot Token | v1.0 |
| `trading_risk_profile` | 風控設定（conservative/balanced/aggressive）| v1.3 |
| `target_cash_ratio` | 目標現金比例（0.0–1.0）| v1.3 |
| `auto_trade_threshold` | 自動交易信心門檻（1–10）| v1.0 |
| `max_single_position_pct` | 單一標的最大持倉比例 | v1.0 |
| `webhook_api_key` | 動態 Webhook 路由金鑰 | v2.0 |

---

## 3. 動態參數規範 (Rule #8: Dynamic Variables)

### 3.1 核心哲學

系統嚴禁使用固定常數作為決策門檻，所有數值必須是「活的指標」：

| 原則 | 說明 |
| :--- | :--- |
| **非硬編碼** | 除初始預設值外，所有影響決策的數值門檻必須存在 DB |
| **Agent 擁有變更權** | `RiskAgent`、`EngineerAgent` 有權根據 ROI 與復盤結果動態修改 |
| **可追溯性** | 每次變更必須記錄：變更者 (Role)、原因 (Rationale)、預期效果 |

### 3.2 動態化參數範疇

| 類型 | 範例 |
| :--- | :--- |
| **預警門檻** | VIX 觸發值、股價異動百分比 |
| **風險權重** | `RiskKeyword` 評分權重 |
| **算力分配** | 不同情境對應的模型層級（Advanced/Smart/Fast）|

### 3.3 統計校準引擎 (Statistical Calibration)

`SentinelService` 定期執行 `_calibrate_thresholds()`：

- **百分位基準**：VIX 警報門檻 = 過去 252 交易日的 P90（High）與 P97.5（Extreme）
- **自適應 Sigma**：使用價格波動標準差（Z-Score）取代固定百分比

### 3.4 復盤優化機制 (Experience Replay — Rule #8)

```mermaid
sequenceDiagram
    participant S as SentinelService
    participant M as MarketData
    participant R as SentinelRepo
    participant ER as ExperienceReplay

    S->>M: 獲取 252d 歷史數據
    M-->>S: 波動率與成交量數據
    S->>S: 計算分位數閾值
    S->>R: 更新 System-Stats 建議門檻

    Note over ER: 每週定期執行
    ER->>ER: 分析警報密度與 ROI 關聯
    ER->>R: 更新優化後門檻
```

- **噪訊抑制**：若指標觸發頻率 > 10 次/7天，系統自動縮緊閾值 (+5%)
- **ROI 導向校準**：警報訊號與後續收益率關聯後，自動優化低效指標權重

---

## 4. 安全性 (Security — v2.0)

| 機制 | 說明 |
| :--- | :--- |
| **API Key 遮蔽** | 前端輸入框 `type="password"` |
| **日誌脫敏** | `SecretRedactor.redact()` 在所有 logger 調用前強制執行 |
| **SHA256 強制** | 內部識別碼（如 `signal_id`）強制 SHA256（禁止 MD5） |
| **Webhook 路由** | `webhook_api_key` 透過 `SettingsService.find_user_by_webhook_secret()` 解析 |
| **X-API-Key** | 所有 MCP 端點使用 `X-API-Key` header 認證 |
| **帳號隔離** | `account_id` 強制隔離多帳戶設定 |

---

## 5. 環境變數參考 (Env Var Reference)

### 5.1 必要環境變數

| 變數 | 說明 |
| :--- | :--- |
| `DB_URL` 或 `DB_HOST/USER/PASS/NAME` | PostgreSQL 連線 |
| `OPENROUTER_API_KEY` | LLM 推論（可由 DB 覆蓋）|
| `GOOGLE_CLIENT_SECRET_JSON` | Google OAuth JSON |

### 5.2 已廢棄環境變數

| 廢棄變數 | 替代方案 |
| :--- | :--- |
| `AI_PROVIDER` | DB 設定 `ai_provider_preference`（env 版本有 leak 風險）|
| `AI_MODEL_SMART` / `AI_MODEL_FAST` | DB 設定 `ai_model_smart` / `ai_model_fast` |

---

## 6. 依賴版本鎖定 (Dependency Locks)

| 套件 | 鎖定版本 | 原因 |
| :--- | :--- | :--- |
| `litellm` | `==1.83.3` | SDK 介面穩定性（v9.0 驗證）|
| `httpx` | `>=0.27.0,<0.29.0` | litellm 相容性 |
| `python-dotenv` | `>=1.0.0` | env 解析一致性 |
| `google-auth` | `>=2.29.0` | OAuth 安全漏洞修復 |

---

<a id="en"></a>

## 🇺🇸 Configuration & Dynamic Parameter Standards (Summary)

### 1. DB-Driven Configuration

Ensures hot-reloadable updates without container restarts.
**Priority Stack**: DB (SettingsService) > ENV > Defaults.

### 2. Rule #8: Dynamic Thresholds

No hardcoded limits. All sentinel triggers derived from:
- **Statistical Percentiles**: P90/P97.5 based on 1-year historical data.
- **Experience Replay**: Automated threshold tightening based on alert density + ROI analysis.

### 3. Key Principles

- `SettingsService` is the only legal entry point — never directly inject `SettingsRepository`
- All DB keys must use `snake_case` format (`source_{provider}_{field}`)
- All changes to thresholds must include Role + Rationale + ROI expectation

## 🔗 Bidirectional Links

- **使用者手冊**: [系統設定與金鑰管理](系統設定與金鑰管理-System-Configuration)
- **資安規範**: [安全強化指南](安全強化指南-Security-Hardening-Guide)
- **Repository 層**: [Repository層指南](Repository層指南-Repository-Layer-Guide)
- **哨兵架構**: [哨兵與評議會架構](哨兵與評議會架構-Sentinel-Council-Architecture)
- **設計模式**: [設計模式全集](設計模式全集-Design-Patterns-Compendium)
