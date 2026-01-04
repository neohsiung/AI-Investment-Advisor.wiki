# 資料庫設計與代碼規範 (Database & Git Standards)

> **[繁體中文 (Traditional Chinese)](#zh) | [English](#en)**

<a id="zh"></a>

## 🇹🇼 資料庫設計與代碼規範

本文件是 **AI Investment Advisor (v3.1)** 的技術準則，定義了資料庫實體關係、遷移路徑以及 Git 協作規範。

---

### 1. 資料庫架構 (Database Schema)

系統同時支援 **SQLite** (本地端) 與 **PostgreSQL** (雲端/生產環境)。

#### 實體關係圖 (Entity Relationship Diagram - DBML)

```dbml
Table users {
  id text [pk]
  email text [unique, not null]
  name text
  created_at text
}

Table transactions {
  id text [pk]
  user_id text [ref: > users.id]
  ticker text [not null]
  trade_date text [not null]
  action text [not null, note: 'BUY, SELL, DIVIDEND']
  quantity real [not null]
  price real [not null]
  amount real [not null]
  source_file text
}

Table positions {
  user_id text [pk, ref: > users.id]
  ticker text [pk]
  quantity real [not null]
  avg_cost real [not null]
  market_value real
  unrealized_pl real
}

Table daily_snapshots {
  date text [pk]
  user_id text [pk, ref: > users.id]
  total_nlv real
  cash_balance real
  invested_capital real
  leverage_ratio real
}

Table recommendations {
  id text [pk]
  user_id text [ref: > users.id]
  date text [not null]
  agent text [not null]
  ticker text [not null]
  signal text [not null]
  outcome_score integer [default: 0]
}

Table agent_states {
  id text [pk]
  agent_name text
  last_input_hash text
  last_run_time text
  last_output text
}
```

#### 詳細資料定義 (Detailed Table Definitions)

| 資料表 (Table) | 描述 (Description) | 關鍵欄位 (Key Columns) |
| :--- | :--- | :--- |
| **`users`** | 使用者與驗證元資料 | `id` (UUID), `email` (Unique) |
| **`transactions`** | 買賣、股息與入金紀錄 | `action` (BUY/SELL/DIVIDEND), `amount` |
| **`positions`** | 即時持倉與成本基準 | `avg_cost` (加權平均), `unrealized_pl` |
| **`daily_snapshots`** | 每日全量資產快照 (NLV) | `total_nlv`, `leverage_ratio` |
| **`recommendations`** | Agent 訊號與績效追蹤 | `signal` (BUY/SELL/HOLD), `outcome_score` |
| **`agent_states`** | LLM 輸出快取 (智慧新鮮度) | `last_input_hash` (SHA256) |
| **`settings`** | 使用者與系統全域設定 | `key`, `value` (JSON String) |
| **`event_logs`** | 系統匯流排日誌與稽核 | `timestamp`, `level`, `metadata` |
| **`prompt_history`** | Engineer Agent 優化軌跡 | `original_prompt`, `new_prompt`, `reason` |
| **`audit_logs`** | 排程與系統操作歷史 | `job_name`, `status`, `message` |

---

### 2. 資料庫遷移 (Migration)

<details>
<summary><b>🛠️ 點擊查看遷移腳本與工具 (Click for Migration Scripts)</b></summary>

- **本地 -> 雲端 (SQLite to PostgreSQL)**:
    - 使用 `pgloader`。範例：`pgloader sqlite://data/portfolio.db postgresql://user:pass@host/dbname`
    - 注意：Postgres 的 `vector` 型別在 SQLite 中需映射為 `TEXT`。
- **雲端 -> 本地 (PostgreSQL to SQLite)**:
    - 匯出為 CSV 後使用 Dashboard 內建的「數據管理」匯入工具。
- **版本控制**:
    - 所有 Schema 變更必須記錄在 `src/database/migrations/` 中。

</details>

---

### 3. 代碼提交規範 (Git Commit Standard)

本專案採用 **Conventional Commits** 並強制執行 **雙語 (Bilingual)** 說明。

#### 提交格式 (Commit Format)
```text
<type>(<scope>): <English Subject> | <中文主旨>

[English Body]
[中文詳細說明]
```

#### 提交類型 (Commit Types)

| Emoji | Type | Description | 中文說明 |
| :--- | :--- | :--- | :--- |
| ✨ | **feat** | A new feature | 新增功能 |
| 🐛 | **fix** | A bug fix | 修復 Bug |
| 🔨 | **refactor** | Code change (no features/fix) | 重構 (無新功能/無修復) |
| 📚 | **docs** | Documentation only | 僅修改文件 |
| 🚀 | **perf** | Performance improvement | 效能優化 |
| 🚨 | **test** | Adding/fixing tests | 測試相關 |
| 🔧 | **chore** | Maintenance/Misc | 雜項/維護 |

#### 範例 (Example)
`feat(market): implement Fred API | 實作 Fred API 串接`
> Added FredService to fetch macro economic data.
> 新增 FredService 以獲取總體經濟數據。

---

<a id="en"></a>

## 🇺🇸 Database & Git Standards

### 1. Database Schema
Comprehensive source of truth for the **v3.1** data model.

#### Core Tables
- **`users`**: Auth metadata.
- **`transactions`**: Ledger for all financial actions.
- **`positions`**: Real-time holding cost and gain/loss.
- **`daily_snapshots`**: Portfolio history for charting.
- **`recommendations`**: Agent signals with win/loss outcomes.
- **`agent_states`**: Caching layer for token cost optimization.

### 2. Migration Guide
- **Tooling**: `pgloader` for cloud migration.
- **Divergence**: Postgres supports `VECTOR(1536)`, SQLite uses `TEXT`.
- **Strategy**: Schema-first development in SQLite, mirrored to RDS/Cloud SQL.

### 3. Git Commit Standard
- **Bilingual Requirement**: All PRs must have dual-language commit subjects.
- **Imperative Tense**: Use "add", not "added".

## 🔗 See Also
- [環境設定與本地開發 (Environment & Local Dev)](環境設定與本地開發-Environment-Local-Dev)
- [測試與外部服務整合 (Testing & External Services)](測試與外部服務整合-Testing-External-Services)
