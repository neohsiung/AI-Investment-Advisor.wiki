# eToro 憑證設定 (eToro Credentials Setup)

### 版本紀錄 (Version History)
| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-08-02 | v1.0 | 新增文件：補齊 eToro 雙金鑰對應、`etoro_mode` 交易模式開關、kill switch 型別坑（2026-08-02 事故稽核發現的文件缺口）。 | Hermes Agent |

---

## 🇹🇼 繁體中文

### 1. 為什麼需要這份文件
[系統設定與金鑰管理](系統設定與金鑰管理-System-Configuration) 只描述單數的「API Key」，[交易服務](../01_System_Architecture/交易服務-Trading-Services) 也未說明兩個 eToro 欄位分別對應哪個 header。這份缺口曾在 2026-08-02 造成真實憑證被誤判為假資料而清空、進而觸發自我迴圈防護。以下內容全部是打 eToro 正式 API 實測驗證，不是文件推論。

### 2. 兩個金鑰欄位 ≠ 隨便填

`EtoroService._get_headers()`（`src/services/etoro_service.py:170`）固定送出兩個 header：

```python
headers["x-api-key"] = self.api_key    # 來自設定 etoro_api_key
headers["x-user-key"] = self.user_key  # 來自設定 etoro_user_key
```

實測結果（Settings UI 兩個欄位的內容 ↔ eToro 回應）：

| `etoro_api_key`（送至 `x-api-key`） | `etoro_user_key`（送至 `x-user-key`） | eToro 回應 |
| :--- | :--- | :--- |
| JWT，260 字元，`eyJ...` 開頭 | opaque，63 字元 | **401 Unauthorized** |
| opaque，63 字元 | JWT，260 字元，`eyJ...` 開頭 | **HTTP 200**，回傳真實持倉（13,597 bytes） |

> [!IMPORTANT]
> **`etoro_api_key` 欄位要填短的 opaque key**（如 `sdgdskld...` 開頭，63 字元）；**`etoro_user_key` 欄位要填長的 JWT**（`eyJ...` 開頭，260 字元）。舊版 `implementation_plan.md` 的對應表是反的，切勿依它填寫。

> [!WARNING]
> **`sdgdskld` 開頭不是假資料 (mock) 標記**，是使用者真實 opaque key 的開頭。程式碼曾經硬編碼這個前綴當作「偵測到 mock 值」的規則，一比對就把真實憑證清空，導致服務退化到 `localhost:8000` 並撞上自我迴圈防護（self-loopback deadlock check，見 [交易服務 §3.2](../01_System_Architecture/交易服務-Trading-Services#32-etoroservice-srcserviceseloro_servicepy-1253-行)）。**該硬編碼判斷已移除，任何地方都不應再用金鑰前綴猜真假。**

### 3. Demo 模式：這把 key 沒有權限

`/trading/info/demo/portfolio` 對這把金鑰回 `403 InsufficientPermissions`，只有 real（正式）端點可用。若要 demo/虛擬帳戶：

1. 前往 eToro Portal 申請虛擬帳戶（Practice/Demo）API 權限。
2. 取得專屬的 demo 憑證後，同樣依上表對應填入 `etoro_api_key` / `etoro_user_key`。

### 4. 交易模式的控制面：`etoro_mode`，不是 `TRADING_MODE`

系統有兩層開關，刻意分工避免互相覆蓋（使用者明確決定的設計）：

| 層級 | 變數 | 說明 |
| :--- | :--- | :--- |
| 環境變數（全域，選填） | `TRADING_MODE` | 僅接受 `paper`/`live`。**刻意維持未設定**，避免與下方 per-user 設定形成兩套覆寫邏輯。設為 `paper` 時會強制覆蓋所有使用者的 `etoro_mode` 為 `demo`（見 `broker_factory.py:22-28`, `:117-122`）。 |
| DB 設定（per-user，實際開關） | `etoro_mode` | 值為 `demo` 或 `real`。**這才是日常切換交易模式的地方**。`BrokerFactory.get_broker()`（`src/services/broker_factory.py:116`）讀取此值；缺漏時**預設 `demo`**（2026-08-02 前預設是 `real`，已修正為 fail-safe）。 |

### 5. Kill Switch：`ai_trading_enabled` 必須存字串

`settings.value` 是 JSON 欄位，可能被存成 JSON boolean（例如 Streamlit 分頁直接寫入 Python `bool`）。`RiskManager.check_constraints()`（`src/infrastructure/risk_manager.py:104-105`）用 `str(enabled).lower()` 讀取，容忍 boolean 或字串兩種型別；但**新的寫入路徑仍應一律送字串** `"true"` / `"false"`，不要送 JSON boolean，維持與既有讀取路徑一致的假設。

### 6. Broker 快取與憑證變更

`BrokerFactory` 會依 `{api_key, user_key, mode, base_url}` 算出設定指紋（fingerprint），設定一變更就自動重建 broker 實例，不需要重啟服務。細節見 [交易服務 §3.3](../01_System_Architecture/交易服務-Trading-Services#33-brokerfactory-srcservicesbroker_factorypy-197-行)。

---

## 🇺🇸 English

### 1. Why this page exists
[System Configuration](系統設定與金鑰管理-System-Configuration) only describes a singular "API Key," and [Trading Services](../01_System_Architecture/交易服務-Trading-Services) never explained which of the two eToro fields maps to which header. That gap caused a real 2026-08-02 incident: genuine credentials were misclassified as mock data and wiped, degrading the service to `localhost:8000` and tripping the self-loopback guard. Everything below was verified against eToro's live API, not inferred from docs.

### 2. Two key fields — order matters

`EtoroService._get_headers()` (`src/services/etoro_service.py:170`) always sends two headers:

```python
headers["x-api-key"] = self.api_key    # from setting etoro_api_key
headers["x-user-key"] = self.user_key  # from setting etoro_user_key
```

Verified against eToro's live API:

| `etoro_api_key` (sent as `x-api-key`) | `etoro_user_key` (sent as `x-user-key`) | eToro response |
| :--- | :--- | :--- |
| JWT, 260 chars, starts `eyJ...` | opaque, 63 chars | **401 Unauthorized** |
| opaque, 63 chars | JWT, 260 chars, starts `eyJ...` | **HTTP 200**, real holdings (13,597 bytes) |

> [!IMPORTANT]
> **`etoro_api_key` takes the short opaque key** (e.g. starts `sdgdskld...`, 63 chars); **`etoro_user_key` takes the long JWT** (starts `eyJ...`, 260 chars). The old `implementation_plan.md` mapping table has this backwards — do not follow it.

> [!WARNING]
> **The `sdgdskld` prefix is not a mock-data marker** — it's the start of the user's real opaque key. Code once hardcoded that prefix to detect "this looks like a mock value," which wiped the real credential on match and degraded the service to `localhost:8000`, tripping the self-loopback deadlock check (see [Trading Services §3.2](../01_System_Architecture/交易服務-Trading-Services#32-etoroservice-srcserviceseloro_servicepy-1253-行)). **That hardcoded check has been removed; never infer credential validity from a key prefix.**

### 3. Demo mode: this key has no permission

`/trading/info/demo/portfolio` returns `403 InsufficientPermissions` for this credential — only real endpoints work. To use demo/practice:

1. Request virtual-account (Practice/Demo) API access via the eToro Portal.
2. Fill the resulting demo credentials into `etoro_api_key` / `etoro_user_key` using the same mapping above.

### 4. Trading-mode control plane: `etoro_mode`, not `TRADING_MODE`

Two deliberately separate layers, to avoid two overlapping override paths:

| Layer | Variable | Notes |
| :--- | :--- | :--- |
| Env var (global, optional) | `TRADING_MODE` | Only `paper`/`live`. **Deliberately left unset** to avoid a second override layer on top of the per-user setting below. When `paper`, forces every user's `etoro_mode` to `demo` (`broker_factory.py:22-28`, `:117-122`). |
| DB setting (per-user, the actual switch) | `etoro_mode` | `demo` or `real`. **This is the day-to-day switch.** Read by `BrokerFactory.get_broker()` (`src/services/broker_factory.py:116`); defaults to **`demo`** when unset (was `real` before 2026-08-02 — fixed to fail-safe). |

### 5. Kill switch: `ai_trading_enabled` must be a string

`settings.value` is a JSON column and may hold a JSON boolean (e.g. a Streamlit tab writing a Python `bool` directly). `RiskManager.check_constraints()` (`src/infrastructure/risk_manager.py:104-105`) reads it via `str(enabled).lower()`, which tolerates either type — but **new write paths should still always send the string** `"true"` / `"false"`, not a JSON boolean, to stay consistent with existing readers.

### 6. Broker caching and credential changes

`BrokerFactory` fingerprints `{api_key, user_key, mode, base_url}` and rebuilds the broker instance automatically whenever it changes — no restart needed. See [Trading Services §3.3](../01_System_Architecture/交易服務-Trading-Services#33-brokerfactory-srcservicesbroker_factorypy-197-行).
