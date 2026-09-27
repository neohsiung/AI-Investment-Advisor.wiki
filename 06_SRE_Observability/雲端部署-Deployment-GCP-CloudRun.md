# GCP Cloud Run 部署指南 (Deployment Guide)

### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-04-06 | v5.0 | **v8.x/v9.0 更新**：Python 3.11 Only CI matrix；Ubuntu 24.04 Playwright 修復；`AI_PROVIDER` env var 移除（由 DB 管理）；MCP Server 容器化；多容器 K8s 部署拓撲；`GROQ_API_KEY` 新增；GitHub Secrets 完整對照表更新；next-pwa 移除說明。 | Antigravity |
| 2026-02-20 | v4.5 | Document audit and history alignment. | Neo |

> **[繁體中文 (Traditional Chinese)](#zh) | [English](#en)**

---

<a id="zh"></a>

## 🇹🇼 GCP Cloud Run / K8s 部署指南 (v5.0)

### 目標 (Goal)

將系統部署至 Google Cloud Platform (GCP) 的 Cloud Run 服務（或 Kubernetes），實現高可用、自動擴展且安全的運作環境。

### 部署拓撲圖 (Deployment Topology — v5.0)

```mermaid
graph TD
    subgraph "GitHub CI/CD"
        Code["Source Code]]]]"] -->|"Python 3.11 matrix\nmanual trigger"| Actions["GitHub Actions\n(ci.yml / ci-cd.yml)]]]]"]
        Secrets["GitHub Secrets]]]]"] -.-> Actions
    end

    subgraph "GCP / K8s Cluster"
        Actions -->|"Docker Build & Push"| Registry["Artifact Registry]]]]"]
        Registry -->|"Deploy"| Main["主應用 Pod\n("FastAPI + Streamlit :8501)))")]]]]"]
        Registry -->|"Deploy"| MCP["MCP Server Pod\n(":8000)))")]]]]"]
        Registry -->|"Deploy"| Notif["通知微服務 Pod\n(":8001)))")]]]]"]
        Registry -->|"Deploy"| Sched["排程器 Pod\n(Celery / APScheduler)]]]]"]
        Main & MCP & Notif & Sched --> SQL["Cloud SQL\n(PostgreSQL + pgvector)]]]]"]
        Main & MCP --> Redis["Redis\n(":6379)))")]]]]"]
    end

    subgraph "External"
        SQL -.- PG["pgvector extension]]]]"]
    end
```

---

## 1. CI/CD 流程 (CI/CD Pipeline)

### 1.1 Python 版本矩陣 (Python CI Matrix — v9.0)

> [!IMPORTANT]
> **v9.0 移除 Python 3.10**，CI matrix 僅保留 Python 3.11。

```yaml
# .github/workflows/ci.yml
strategy:
  matrix:
    python-version: ["3.11"]   # 3.10 已於 v9.0 移除
    os: [ubuntu-24.04]         # Ubuntu 24.04 (Playwright 修復後)
```

### 1.2 Playwright Ubuntu 24.04 修復

Ubuntu 24.04 上 Playwright 安裝失敗（缺少 `libnss3`），已透過以下方式修復：

```yaml
- name: Install Playwright Dependencies
  run: |
    sudo apt-get update
    sudo apt-get install -y libnss3 libatk-bridge2.0-0 libdrm2 libxkbcommon0 \
      libgbm1 libasound2t64
    python -m playwright install chromium
```

### 1.3 零成本預設 CI/CD (Zero-Cost by Default)

- `git push` **不會**自動觸發部署，只執行測試。
- 部署需手動至 **Actions > CI/CD Pipeline > Run workflow > 勾選 "Deploy to GCP (Prd)?"**。

---

## 2. GitHub Secrets 環境變數完整對照 (Secrets Reference — v5.0)

以下變數由 `ci-cd.yml` 自動注入 Cloud Run，請在 **GitHub Repository Secrets** 中設定：

### 2.1 AI / LLM

| 變數 | 說明 | 備注 |
| :--- | :--- | :--- |
| `OPENROUTER_API_KEY` | OpenRouter LLM Gateway | 主要 LLM |
| `GROQ_API_KEY` | Groq Whisper 語音服務 | **NEW v5.0** |
| ~~`AI_PROVIDER`~~ | ~~AI 提供者~~  | ⛔ **已移除**（由 DB 管理）|
| ~~`AI_MODEL_SMART`~~ / ~~`AI_MODEL_FAST`~~ | ~~模型設定~~ | ⛔ **已移除**（由 DB 管理）|

### 2.2 資料庫

| 變數 | 說明 |
| :--- | :--- |
| `DB_HOST` | Cloud SQL IP |
| `DB_USER` | PostgreSQL 使用者 |
| `DB_PASS` | PostgreSQL 密碼 |
| `DB_NAME` | 資料庫名稱（e.g., `portfolio`）|

### 2.3 認證 / Webhook

| 變數 | 說明 |
| :--- | :--- |
| `GOOGLE_CLIENT_SECRET_JSON` | Google OAuth `client_secret.json` 內容 |
| `REDIRECT_URI` | Cloud Run 服務完整 URL |
| `WEBHOOK_SECRET` | 外部 Webhook 預設金鑰（TradingView 等）|

### 2.4 外部服務

| 變數 | 說明 |
| :--- | :--- |
| `TAVILY_API_KEY` | AI 搜尋引擎 |
| `POLYGON_API_KEY` | 股票行情 |
| `FINANCIALDATA_API_KEY` | Insider 交易資料（NEW）|
| `LINE_CHANNEL_ACCESS_TOKEN` | LINE Bot |
| `TELEGRAM_BOT_TOKEN` | Telegram Bot |
| `SMTP_PASSWORD` | Email 通知 |

## 3. 部署步驟 (Deployment Steps)

### 3.1 GCP 初始化

```bash
gcloud auth login
gcloud config set project [YOUR_PROJECT_ID]
gcloud services enable run.googleapis.com sqladmin.googleapis.com
```

### 3.2 主應用部署 (FastAPI + MCP Server)

```bash
# 主應用容器（包含 Streamlit Dashboard）
gcloud run deploy investment-dashboard \
    --source . \
    --platform managed \
    --region asia-east1 \
    --allow-unauthenticated \
    --set-env-vars "DB_HOST=${DB_HOST},DB_USER=${DB_USER}" \
    --set-secrets "DB_PASS=db-pass:latest,OPENROUTER_API_KEY=openrouter-key:latest"
```

> ⚠️ 注意：**不要傳入 `AI_PROVIDER`**。`ITierRouter` 透過 `SettingsService`（DB）動態讀取模型設定。

### 3.3 資源清理 (Teardown)

```bash
./scripts/gcp_teardown.sh
```

此腳本刪除：Cloud Run Service、Cloud Run Jobs (`daily-check`, `weekly-report`, `monthly-refinement`)。

**注意**：不會自動刪除 Cloud SQL 與 Artifact Registry 映像（防止資料遺失）。

## 4. 前端建置說明 (Next.js Frontend — v5.0)

> [!NOTE]
> **next-pwa 已於 v5.x 移除**（與 App Router 不相容）。Next.js Dashboard 使用 Turbopack 開發伺服器，但 production build 仍使用標準 Webpack。

```yaml
# services/dashboard/Dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build  # next build (Webpack, not Turbopack)

FROM node:20-alpine AS runner
COPY --from=builder /app/.next/standalone ./
CMD ["node", "server.js"]
```

**TypeScript Strict 模式**: `tsconfig.json` 啟用 `strict: true`，所有 API 回應必須型別化。

---

<a id="en"></a>

## 🇺🇸 Deployment Guide (v5.0)

### Key v5.0 Changes

| Change | Detail |
|:---|:---|
| Python matrix | 3.11 only (3.10 removed) |
| Ubuntu | 24.04 with Playwright dependencies fix |
| `AI_PROVIDER` env | Removed; managed via DB / SettingsService |
| `GROQ_API_KEY` | New secret for Groq Whisper |
| MCP Server | Containerized as separate pod |
| Next.js | `next-pwa` removed; TypeScript strict |
| K8s topology | 4 pods: Main, MCP, Notification, Scheduler |

### Security

- Never pass `AI_PROVIDER` as env var — leaked env var creates `ITierRouter` routing conflicts (CI test `env_reset` fixture clears it).
- All secrets via GitHub Repository Secrets → injected to Cloud Run via `--set-secrets`.

## 🔗 Bidirectional Links

- **CI Testing**: [Testing & External Services](測試與外部服務整合-Testing-External-Services)
- **Security**: [Security and Base Image Standard](資安管理與基礎映像檔規範-Security-and-Base-Image-Standard)
- **Config**: [Configuration Management](系統設定與金鑰管理-System-Configuration)
- **Frontend**: [Frontend & UX Layer](前端架構與UX層-Frontend-UX-Layer)
- **System**: [System Landscape](系統全景圖-System-Landscape)
