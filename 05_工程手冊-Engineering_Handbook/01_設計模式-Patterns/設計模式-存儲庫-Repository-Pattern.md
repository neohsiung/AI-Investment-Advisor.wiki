# 存儲庫模式 (Repository Pattern)

### 版本紀錄 (Version History)
| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-04-06 | v5.0 | **v8.x 更新**：SettingsService 唯一入口規則（禁止直接注入 SettingsRepository）；AsyncBaseRepository health-check mock 說明；Rule #10 Safe-SQL-Only 強制確認；SQLite 移除（PostgreSQL Only）。 | Antigravity |
| 2026-02-20 | v4.5 | Document audit and history alignment | Neo |


> **[繁體中文 (Traditional Chinese)](#zh) | [English](#en)**

---

<a id="zh"></a>

## 🇹🇼 存儲庫模式 (Persistence Pattern)

本文件依據 [文件框架定義](文件框架定義-Document-Frameworks) 編寫，闡述如何透過 Repository 徹底隔離資料庫方言與業務邏輯。

### 1. 願景與設計動機 (Problem & Goals - ADR-001)
- **挑戰**: 業務邏輯中夾雜大量 SQL 語句，導致難以進行單元測試，且無法在 SQLite 與 PostgreSQL 間無縫切換。
- **決策**: 建立一個抽象介面（Abstract Base Class），定義 `get/save` 行為。
- **目標**: 支援「模型優先」開發，讓 Agent 視資料庫為記憶體中的集合。

### 2. 情境對比 (Good vs. Bad)

````carousel
```python
# ❌ Before: 直接耦合 SQL
def get_config(self):
    return self.db.execute("SELECT * FROM settings").fetchone()
```
<!-- slide -->
```python
# ✅ After: 透過介面隔離 (詳見 src/repositories/settings_repository.py)
config = self.repo.get_setting("api_key")
```
<!-- slide -->
> [!NOTE]
> **架構價值**: 
> 業務邏輯對「如何儲存」完全無知，這使得我們可以在單元測試中使用 `InMemoryRepository` 替代實體資料庫。
````

### 3. 非功能性要求 (Persistence NFR — v5.0)
- **Rule #10 (Safe-SQL-Only)**: 所有 Raw SQL 強制使用 `sqlalchemy.text()` + 命名參數（`:user_id`）。嚴禁 f-string 或字串拼接。CI `bandit` 掃描 0 注入。
- **SettingsService 唯一入口**: 禁止直接注入 `SettingsRepository`（會繞過快取與多租戶隔離，是 MCP Server ImportError 的歷史根因）。
- **AsyncBaseRepository Mock**: CI 環境中 health-check 不得 top-level import DB 連線；使用 `mocker.patch("src.infrastructure.database.check_db_connection", return_value=True)`。
- **PostgreSQL Only**: SQLite 支援已移除（v4.2）。不再有 SQLite fallback；本地開發使用 Docker Compose PostgreSQL。
- **ACID 規範**: 複雜批次匯入必須透過 Repository Session 封裝，失敗即 Full Rollback。

---

<a id="en"></a>

## 🇺🇸 Repository Pattern

### 1. Vision & Goals (ADR-001)
Hide the details of SQL/NoSQL storage behind a "Collection-oriented" interface. This enables seamless switching between SQLite and PostgreSQL.

### 2. Good vs. Bad Comparison
- **Bad**: SQL strings mixed with business reasoning, preventing effective unit testing.
- **Good**: Type-hinted methods returning Pydantic models, decoupling the domain from the DB.

### 3. Persistence NFR
- **Atomic Operations**: Mandatory transaction wrapping for bulk imports.
- **Mockability**: Interfaces must allow 100% memory-based testing.

## 🔗 Bidirectional Links
- **Standards**: [Database & Git Standards](資料庫設計與代碼規範-Database-Git-Standards)
- **Architect View**: [System Landscape](系統全景圖-System-Landscape)
- **DI Pattern**: [Dependency Injection](設計模式-依賴注入-DI-Pattern)
