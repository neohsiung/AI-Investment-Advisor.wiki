# 環境設定與本地開發 (Environment & Local Dev)

> **[繁體中文 (Traditional Chinese)](#zh) | [English](#en)**

### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-04-06 | v5.0 | **v8.x/v9.0 更新**：Python 3.11 Only（3.10 移除）；Next.js 服務啟動說明（`npm run dev`）；`AI_PROVIDER` env var 廢棄警告；`GROQ_API_KEY` 新增；`FINANCIALDATA_API_KEY` 新增；Ubuntu 24.04 Playwright 依賴說明；`uv` 選用說明；secrets 目錄更新（移除 Futu 憑證）；SQLite 移除（僅 PostgreSQL）。 | Antigravity |
| 2026-02-27 | v4.2 | **Dev Tools Expansion**: Added n8n (automation) and SigNoz (OTel) local access details. | Neo |
| 2026-02-18 | v4.1 | **Security & UUID Sync**: Updated secrets isolation policy and CLI identity resolution examples. | Neo |

---

<a id="zh"></a>

## 🇹🇼 環境設定與本地開發指南 (v5.0)

本文件引導開發者建置符合 v8.x 標準的開發環境：**Python 3.11 Only** + **PostgreSQL + Redis** + **Next.js Dashboard**。

---

## 1. 快速啟動 (Quick Start)

### 1.1 Python 環境 (Python 3.11 Only)

> [!IMPORTANT]
> **v9.0 移除 Python 3.10**。CI matrix 僅保留 `python-version: ["3.11"]`（`ubuntu-24.04`）。本地開發請使用 Python 3.11。

```bash
# 方式 A: Conda（推薦）
conda create -n ai-advisor python=3.11 -y
conda activate ai-advisor
pip install -r requirements.txt

# 方式 B: uv（現代 Python 套件管理，B2C Tech Stack 預備）
uv venv --python 3.11 .venv
source .venv/bin/activate
uv pip install -r requirements.txt
```

### 1.2 Docker Compose 啟動（全服務）

```bash
# 啟動所有服務（PostgreSQL + Redis + SigNoz + MCP Server + Streamlit）
./start.sh

# 或個別啟動
docker compose up -d postgres redis
docker compose up -d mcp_server streamlit
```

**服務入口**:

| 服務 | URL | 說明 |
| :--- | :--- | :--- |
| **Next.js Dashboard** | `http://localhost:3000` | B2C 主前端（需另啟動，見 §1.3）|
| **Streamlit Dashboard** | `http://localhost:8501` | 開發者工具、Admin UI |
| **FastAPI / MCP Server** | `http://localhost:8000` | API 後端、Webhook 端點 |
| **通知微服務** | `http://localhost:8001` | 多通道通知（內部）|
| **n8n (自動化)** | `http://localhost:5678` | RSS 橋接、Workflow 觸發 |
| **SigNoz (OTel)** | `http://localhost:3301` | 分散式追蹤、可觀測性 |

### 1.3 Next.js Dashboard 本地啟動

```bash
cd services/dashboard
npm install
npm run dev          # Turbopack dev server → http://localhost:3000
# npm run build      # 僅於驗證 production build 時使用
```

> ⚠️ CI 中 `npm run build` 使用標準 Webpack（非 Turbopack）。`next-pwa` 已於 v5.x 移除。

---

## 2. 環境變數與憑證管理 (Secrets Management)

依據 **Rule #11 (Managed-Security-Base)**，所有機敏資產必須隔離：

- **`.env`**: 本地開發非核心配置（不提交 Git）。
- **`secrets/`**: 強制隔離目錄，存放 OAuth JSON、Broker 憑證。
- **禁止提交**: 私有金鑰、測試連線腳本（`test_conn.py`, `debug_secrets.py`）。

### 2.1 必要環境變數

| 變數名稱 | 類型 | 說明 |
| :--- | :--- | :--- |
| `DB_URL` 或 `DB_HOST/USER/PASS/NAME` | URI | PostgreSQL 連線（**唯一 DB，無 SQLite**）|
| `REDIS_URL` | URI | `redis://localhost:6379/0`（選填，有 Redis 才需要）|
| `OPENROUTER_API_KEY` | Secret | LLM 推論主鍵 |
| `TAVILY_API_KEY` | Secret | Tavily AI 搜尋 |
| `POLYGON_API_KEY` | Secret | Polygon.io 行情 |
| `FMP_API_KEY` | Secret | Financial Modeling Prep |
| `GOOGLE_CLIENT_SECRET_JSON` | Secret | Google OAuth |

### 2.2 新增變數 (v8.x)

| 變數名稱 | 說明 |
| :--- | :--- |
| `GROQ_API_KEY` | Groq Whisper 語音轉文字 **[NEW]** |
| `FINANCIALDATA_API_KEY` | FinancialData.Net Insider 資料 **[NEW]** |

### 2.3 廢棄變數 (Deprecated)

| 廢棄變數 | 替代方案 |
| :--- | :--- |
| ~~`AI_PROVIDER`~~ | DB 設定（`SettingsService`）管理，env 版本有 leak 風險 |
| ~~`AI_MODEL_SMART`~~ / ~~`AI_MODEL_FAST`~~ | DB 設定 `ai_model_*` |

> [!WARNING]
> 在 `.env` 中設定 `AI_PROVIDER` 會導致 `ITierRouter` 路由衝突（已知 env leak bug）。CI 使用 `monkeypatch.delenv("AI_PROVIDER")` 自動消除。

---

## 3. CLI 指令手冊 (CLI Handbook)

`src/cli.py` 封裝所有自動化任務：

| 指令模式 | 參數示例 | 說明 |
| :--- | :--- | :--- |
| **Daily Workflow** | `--mode daily --user_id <UUID_or_Email>` | 每日收盤後非同步 Agent Swarm |
| **Weekly Workflow** | `--mode weekly --user_id <UUID_or_Email>` | 全週期深度報告 |
| **Scheduler** | `--mode scheduler` | 啟動 APScheduler 守護進程 |
| **Backtest** | `--mode backtest --ticker AAPL` | 30 天歷史回測 |

---

## 4. 自動化腳本 (Automation Scripts)

| 腳本 | 說明 |
| :--- | :--- |
| `scripts/run_daily_check.sh` | 封裝 CLI，供 Cron Job 使用 |
| `scripts/deploy_k8s.sh` | K8s 部署自動化（`kubectl apply`）|
| `scripts/seed_user.py` | 初始化使用者與 DB 設定 |
| `scripts/inspect_db.py` | 診斷 `transactions` / `daily_snapshots` 一致性 |

---

## 5. Playwright 與 Ubuntu 24.04

CI 使用 `ubuntu-24.04`，Playwright 需手動安裝系統依賴：

```bash
sudo apt-get install -y libnss3 libatk-bridge2.0-0 libdrm2 libxkbcommon0 libgbm1 libasound2t64
python -m playwright install chromium
```

---

## 6. 疑難排解 (Troubleshooting)

| 問題 | 可能原因 | 解決方法 |
| :--- | :--- | :--- |
| `SSL Certificate Error` | macOS 預設證書失效 | `/Applications/Python 3.11/Install Certificates.command` |
| `ModuleNotFoundError` | 虛擬環境未啟動 | `export PYTHONPATH=$PYTHONPATH:$(pwd)` |
| `google_auth_oauthlib ImportError` | top-level import at MCP startup | 已修復為 lazy-load，請更新到最新版 |
| `AI_PROVIDER 路由衝突` | env leak | 從 `.env` 移除 `AI_PROVIDER`，改用 DB 設定 |
| `litellm compatibility error` | 版本不匹配 | 確認 `litellm==1.83.3`（requirements.txt 鎖定）|
| Next.js `build failed` | `next-pwa` 殘留 | 確認 `next.config.ts` 使用標準 Next.js（無 PWA wrapper）|

---

<a id="en"></a>

## 🇺🇸 Environment & Local Dev (v5.0)

### Key v5.0 Changes

| Change | Detail |
|:---|:---|
| Python 3.11 only | 3.10 removed from CI matrix |
| `AI_PROVIDER` | Deprecated; remove from `.env` — use DB settings |
| `GROQ_API_KEY` | New env var for Groq Whisper |
| `FINANCIALDATA_API_KEY` | New env var for FinancialData.Net |
| Next.js dev server | `cd services/dashboard && npm run dev` |
| No SQLite | PostgreSQL only (local via Docker Compose) |
| Playwright | Requires additional system packages on Ubuntu 24.04 |

### Quick Start

```bash
# 1. Python env
conda create -n ai-advisor python=3.11 -y && conda activate ai-advisor
pip install -r requirements.txt

# 2. Infrastructure
docker compose up -d postgres redis

# 3. Backend
python -m uvicorn src.mcp_service.mcp_server:app --port 8000 --reload

# 4. Frontend (optional)
cd services/dashboard && npm run dev
```

## 🔗 Bidirectional Links

- **Standards**: [Database & Git Standards](資料庫設計與代碼規範-Database-Git-Standards)
- **Config**: [Configuration Management](配置管理架構-Configuration-Management)
- **Deployment**: [Cloud Deployment](雲端部署-Deployment-GCP-CloudRun)
- **Quickstart**: [Quickstart Guide](快速啟動與操作指南-Quickstart-User-Guide)
