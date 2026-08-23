### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-08-23 | v6.0 | **新增 §1.2 Migration 鏈與 ORM parity**：記錄 prod 是 `create_all()` + stamp 起家、`alembic upgrade head` 從未對空資料庫跑過的事實，以及 `019_fresh_install_parity` 與 `alembic check` 41 diff → 0 的收斂過程。 | Claude Opus 5 |
| 2026-04-06 | v5.0 | **v8.x 規範更新**：Rule #10 Safe-SQL-Only 正式強制（CI 驗證）；`NUMERIC(18,8)` 強制要求；新增 `channel_verifications`、`llm_usage_logs`、`cognitive_memories` 表說明；`SettingsService` Gateway 規則補充；Trunk-based Commit 說明；`litellm==1.83.3` 依賴鎖定；Async-First (v4.1 → v5.0) 全面落地確認（964 tests/0 failures）。 | Antigravity |
| 2026-02-18 | v4.1.0 | **UUID Multi-Identity & Async**: Standardized on UUID identities and non-blocking I/O patterns. | Neo |
| 2026-02-17 | v4.0.0 | **Full Migration to PostgreSQL**: pgvector, NUMERIC, and Hybrid ORM strategy. | Neo |
| 2026-02-14 | v3.1.0 | Added "Safe-SQL-Only" principle and hybrid strategy. | Neo |

---

<a id="zh"></a>

## 🇹🇼 資料庫設計與代碼規範 (v5.0)

本文件定義系統持久層的物理設計、代碼風格與協作規範。v4.0 由 SQLite 全面遷移至 PostgreSQL；v5.0 落地 v8.x async 全面驗證（964 tests）與 `SettingsService` Gateway 規則。

### 1. 資料庫物理設計 (Database Design)

#### 1.1 核心資料表與優化類型

| 資料表 | 欄位 | 類型與約束 | 描述 |
| :--- | :--- | :--- | :--- |
| **`users`** | `id` | `UUID` (PK) | 系統唯一識別碼，不使用 Email 作為主鍵。|
| | `preferences` | `JSONB` | 支援 Indexable 的偏好設定儲存。 |
| **`user_identities`** | `user_id` | `UUID` (FK) | 映射 Email, LINE, Telegram 等外部標識至 UUID。 |
| **`transactions`** | `quantity`, `price` | `NUMERIC(18, 8)` | **強制**——確保金融計算 100% 精度，避免 FLOAT 誤差。 |
| | `raw_data` | `JSONB` | 儲存原始 API 回傳，帶 GIN 索引。 |
| | `trade_date` | `DATE` | 交易執行日期，非文字格式。 |
| **`daily_snapshots`** | PK | `(date, user_id, account_id)` | `account_id` 支援 B2C 多帳號歷史追蹤。 |
| **`settings`** | `(user_id, key)` | TEXT PK | KV 設定；v8.x 由 `SettingsService` 統一存取。 |
| **`memory_embeddings`** | `embedding` | `vector(1536)` | **pgvector** 原生向量嵌入。 |
| **`llm_usage_logs`** | `model`, `total_cost_usd` | TEXT, NUMERIC | **[NEW v5.0]** LLM 成本追蹤（Phase 7 Rule #8）。 |
| **`cognitive_memories`** | `memory_type`, `content` | TEXT, JSONB | **[NEW v5.0]** 認知記憶持久化（CognitiveMemoryManager）。 |
| **`channel_verifications`** | `channel`, `code`, `expires_at` | TEXT, TIMESTAMPTZ | **[NEW v5.0]** 多通道身分驗證流程。 |

#### 1.2 混合儲存策略 (Hybrid Strategy)

- **ORM Admin 層**: 針對 *Entities*（Users, Settings, Logs）使用 SQLAlchemy ORM。
- **Raw SQL Performance 層**: 針對 *Data Tracks*（Transactions, Memory, pgvector）使用 Raw SQL / Core。

#### 1.3 非功能性要求 (NFR)

- **Rule #10 (Safe-SQL-Only)**: 所有 Raw SQL **強制**使用 **參數化查詢**（`sqlalchemy.text()` + 命名參數 `:user_id`）。嚴禁 f-strings 或字串拼接。CI `bandit` 掃描 0 注入。
  - 正確範例：`conn.execute(text("... WHERE id = :id"), {"id": val})`
- **SettingsService Gateway**: 所有設定讀寫必須透過 `SettingsService`，禁止直接注入 `SettingsRepository`（MCP Server 歷史 bug 根因）。
- **事務一致性**: 所有 Batch Import 必須 ACID，失敗即 Full Rollback。
- **備份策略**: Cloud SQL 自動備份 + `pg_dump` 本地快照。

### 1.2 Migration 鏈與 ORM parity (2026-08-20)

> [!IMPORTANT]
> **`alembic upgrade head` 在 2026-08-20 之前從未對空資料庫成功跑過。**
> 目前的 prod 是用 `create_all()` 建表、再 `stamp` 成「已完成 migration」起家的 ——
> `scripts/init_db.py` 的 docstring 早就寫明了這個變通法。後果有兩個：
> CI 新增的 alembic 步驟不可能通過，而全新的 self-host 安裝也不可能成功。

用拋棄式 pgvector 容器反覆實跑後，`f9861a2caa12` 裡挖出四類失敗：

| 類別 | 內容 |
| :--- | :--- |
| 物件不存在卻被 alter | 3 個 |
| `op.add_column` 加的是 baseline 已有的欄位 | 17 個 |
| drop 的對象只存在於當初那個漂移的資料庫 | 7 個 |
| `USING` 子句對已是 JSONB 的欄位套文字正規表示式 | 2 個 |

**就地修改該 migration 檔是安全的**：prod 的 `alembic_version` 停在 `018`，而 alembic 只向前走，
那個檔案永遠不會再被執行。

**ORM parity**：`alembic check` 對 prod 從 **41 個 diff 收斂到 0**，做法是
補上十一張原本以 raw SQL 建立的表的純宣告式 ORM model（順帶修好 `scripts/init_db.py` 的缺口 ——
全新 prod 部署原本會漏建這十一張表，然後被 stamp 成「已完整 migrate」）、
修正三處漂移的宣告，並為五張 runtime 才建立的表加上 `include_name` 排除。

新增的 `019_fresh_install_parity` 對現行 prod 是**逐項驗證過的 no-op**
（表已存在、零個 jsonb 欄位需要轉換、約束已不存在），只會把 `alembic_version` 往前推。

> **維護規則**：任何時候都應該能對一個空的 pgvector 容器跑完
> `alembic upgrade head` 再跑 `alembic check` 且輸出 `No new upgrade operations`。
> 這是 CI 的一道關卡，也是「全新安裝能不能裝起來」的唯一證據 ——
> `create_all()` + stamp 不是證據，它正是這一整輪問題的成因。

---

### 2. 代碼規範 (Coding Standards — v5.0)

本專案遵循 **Google Python Style Guide**：

- **型別標註**: 所有函式定義強制 Type Hints（包含 `async def`）。
- **雙語 Docstrings**: 英文在上，中文在下（CI 未強制，但強烈建議）。
- **縮進**: 4 個空格。
- **Async-First (Mandatory v5.0)**:
  - 所有網路 I/O（API、DB、Notification）必須 `async/await`。
  - **禁止**在 async context 中使用同步阻塞（`requests`、`time.sleep`）。
  - 優先選用：`httpx`、`aiosmtplib`、`asyncpg`。
  - **ThreadPoolExecutor bridge**：需在 sync context 調用 async LLM 時（`MemoryDistillationService`），使用 `ThreadPoolExecutor.submit(asyncio.run, ...)` 替代 `asyncio.to_thread`（Python 3.9+ only）。
- **依賴版本鎖定**:

  | 套件 | 鎖定版本 | 原因 |
  | :--- | :--- | :--- |
  | `litellm` | `==1.83.3` | ITierRouter SDK 穩定性 |
  | `httpx` | `>=0.27.0,<0.29.0` | litellm 相容性 |

### 3. Git 協作與提交 (Git & Commit Standards)

- **提交規範**: 遵循 [Conventional Commits](https://www.conventionalcommits.org/)。
- **Trunk-based Development**: 遵循 `.agent/skills/trunk-based-commit/` 指南：
  - 高頻次、小單位的原子化 Commit。
  - 每次 Commit 代表一個完整且可部署的單位。
  - 禁止長期存在的 feature branch（超過 3 天視為 smell）。
- **雙語 Subject** (推薦格式):
  ```
  docs(wiki): update memory architecture to v6.0 | 更新記憶架構文件至 v6.0
  ```
- **Commit 類型**: `feat`、`fix`、`docs`、`refactor`、`test`、`chore`、`ci`。

---

<a id="en"></a>

## 🇺🇸 Database & Git Standards (v5.0)

### Key v5.0 Changes

| Rule | Detail |
|:---|:---|
| Rule #10 (enforced) | All Raw SQL via `text()` + named params; no f-strings; CI bandit scans |
| SettingsService gateway | Never inject `SettingsRepository` directly; always use `SettingsService` |
| New tables | `llm_usage_logs`, `cognitive_memories`, `channel_verifications` |
| `litellm==1.83.3` | Pinned in `requirements.txt` |
| Thread bridge | Use `ThreadPoolExecutor.submit(asyncio.run, ...)` not `asyncio.to_thread` |
| Trunk-based | Small, atomic commits; no long-lived branches |

### Database NFR

- Mandatory `NUMERIC(18, 8)` for all financial values.
- `daily_snapshots` PK: `(date, user_id, account_id)` for multi-account B2C tracking.
- All joins/filters by `account_id` must be parameterized.

## 🔗 Bidirectional Links

- **Architecture**: [System Landscape](系統全景圖-System-Landscape)
- **Dev Guide**: [Environment Setup](環境設定與本地開發-Environment-Local-Dev)
- **Repository Layer**: [Repository Layer Guide](Repository層指南-Repository-Layer-Guide)
- **Handbook**: [Repository Pattern](設計模式全集-Design-Patterns-Compendium)
