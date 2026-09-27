# 前端架構與 UX 層 (Frontend & UX Layer)

> **[繁體中文 (Traditional Chinese)](#zh) | [English](#en)**

### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-04-06 | v5.0 | **Next.js TypeScript 主線確立**：`next-pwa` 移除；Turbopack 開發伺服器啟用（App Router 相容修復）；WebSocket real-time dashboard；B2C 多租戶 `account_id` UI 隔離；`X-API-Key` 標準化；前端容器化（K8s Pod）；SSE stream UI；TypeScript Strict 模式。 | Antigravity |
| 2026-02-26 | v4.3 | **Unified Theme System**: OS auto-detection, 22 design tokens, WCAG AA dark mode. | Antigravity |
| 2026-02-21 | v4.2 | **Page & Tab Census Update**: 11 settings tabs, BasePage refresh. | Antigravity |
| 2026-02-14 | v3.5 | Full rewrite — 6 pages, 9 settings tabs, BasePage pattern. | Neo |

---

<a id="zh"></a>

## 🇹🇼 前端架構概覽 (v5.0 — Next.js TypeScript)

### 雙前端架構 (Dual Frontend — v5.0)

v5.0 系統維護雙前端，各有職責：

| 前端 | 技術 | 路徑 | 用途 |
| :--- | :--- | :--- | :--- |
| **Next.js Dashboard** | Next.js 14 + TypeScript | `services/dashboard/` | B2C SaaS 主前端；WebSocket 即時面板；生產就緒 |
| **Streamlit Pages** | Python Streamlit | `src/pages/` | 開發者工具、Agent 沙盒、資料管理、設定 UI |

> [!IMPORTANT]
> **遷移方向**：Next.js Dashboard 是長期主線（B2C SaaS），Streamlit 保留為開發者/管理工具。

---

## 1. Next.js Dashboard 架構 (v5.0)

### 1.1 技術棧

```
services/dashboard/
├── src/
│   ├── app/           # Next.js App Router (RSC + Client Components)
│   │   ├── layout.tsx
│   │   ├── page.tsx   # Portfolio Overview
│   │   ├── api/       # Route Handlers (API proxy to FastAPI)
│   │   └── (routes)/  # B2C 各功能頁面
│   ├── components/    # UI 元件庫
│   ├── hooks/         # Custom hooks (useWebSocket, usePortfolio)
│   └── lib/           # API clients, auth utils
├── next.config.ts     # Turbopack 設定（開發）
├── tsconfig.json      # strict: true
└── Dockerfile
```

### 1.2 重大技術決策 (v5.0)

**next-pwa 移除**:
```
# ❌ 舊版 next.config.js（v4.x）
const withPWA = require("next-pwa")(...);
module.exports = withPWA({ ... });

# ✅ 新版 next.config.ts（v5.0）— 標準 Next.js，無 PWA wrapper
const config: NextConfig = {
  experimental: { turbopack: true },  // 開發用 Turbopack
};
export default config;
```

**TypeScript Strict**:
```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true
  }
}
```

### 1.3 WebSocket Real-time Dashboard

```typescript
// src/hooks/useWebSocket.ts
export function usePortfolioStream(userId: string) {
  const ws = useWebSocket(`wss://api.domain.com/ws/portfolio/${userId}`);
  
  return {
    nlv: ws.data?.nlv,
    leverage: ws.data?.leverage,
    isConnected: ws.readyState === WebSocket.OPEN,
  };
}
```

**SSE (Server-Sent Events) Stream UI**:
LLM 分析結果透過 SSE 串流顯示，避免 LLM 長時間等待 UI 凍結：

```typescript
// components/AnalysisStream.tsx
const [chunks, setChunks] = useState<string[]>([]);

useEffect(() => {
  const sse = new EventSource(`/api/analyze?ticker=${ticker}`);
  sse.onmessage = (e) => setChunks(prev => [...prev, e.data]);
  return () => sse.close();
}, [ticker]);
```

### 1.4 認證與 API 通訊 (X-API-Key)

```typescript
// lib/apiClient.ts — 標準化 X-API-Key header
export const apiClient = {
  async fetch(path: string, options = {}) {
    return fetch(`${process.env.NEXT_PUBLIC_API_URL}${path}`, {
      headers: {
        "X-API-Key": process.env.API_KEY!,
        "Content-Type": "application/json",
      },
      ...options,
    });
  },
};
```

---

## 2. Streamlit 頁面架構 (Developer Tools — v4.3)

### 2.1 View-Service 分層

```mermaid
graph TD
    Page["UI View Layer\n(Streamlit Pages)]]]]"] --> Service["Service Layer\n(Orchestration)]]]]"]
    Service --> Repo["Repository Layer\n(Data Access)]]]]"]
    Service --> Ext["External APIs / Agents]]]]"]
    Service --> Calc["Domain Logic\n(Calculators)]]]]"]
```

### 2.2 BasePage 樣板方法 (Template Method)

所有頁面繼承 `BasePage` (`src/utils/page_base.py`)：

```mermaid
graph LR
    Init["__init__()]]]]"] --> Config["set_page_config()]]]]"]
    Config --> Auth["check_auth()]]]]"]
    Auth --> Run["run()]]]]"]
    Run --> Render["render() — 子類覆寫]]]]"]
```

### 2.3 頁面清單 (Page Registry)

| 頁面 | 檔案 | 功能 |
| :--- | :--- | :--- |
| 總覽 | `app.py` | NLV、Cash、Leverage、ROI、持倉 |
| 績效追蹤 | `pages/02_Portfolio_Performance.py` | 歷史淨值走勢 |
| 分析報告 | `pages/03_Analysis_Reports.py` | 日報/週報瀏覽 |
| 顧問對話 | `pages/04_Advisor_Chat.py` | CIO Agent Swarm 互動 |
| 資料管理 | `pages/05_Data_Management.py` | CSV 匯入、交易記錄 |
| 系統設定 | `pages/06_Settings.py` | 12 Tab 設定中心 |
| UI 風格指南 | `pages/07_UI_Styleguide.py` | 設計系統展示 |

### 2.4 設定頁 Tab 架構 (12 Tabs — v5.0)

| Tab | 功能 | v5.0 說明 |
| :--- | :--- | :--- |
| 交易與風控 | Broker 選擇、Kill Switch | eToro + IBKR（Futu 移除）|
| AI 設定 | LLM 模型選擇 | ITierRouter 四層設定 |
| 排程 | Cron 排程 | Daily/Weekly 自動化 |
| 報告試跑 | 單次報告不寄送 | — |
| Agent 沙盒 | 單一 Agent 測試 | — |
| Prompt 管理 | 查看/編輯 Prompt | — |
| HR 協議 | 360° 互評 | — |
| 外觀 | Dark/Light 主題 | OS 自動偵測（`prefers-color-scheme`）|
| 儲存 | DB 路徑、備份 | — |
| 通道管理 | LINE/Telegram/Email 設定 | Async fix 完成 |
| 資料來源 | API Key 管理 | FinancialData.Net、Groq 新增 |
| 風險關鍵字 | Sentinel CRUD | — |

---

## 3. 主題系統 (Theme System — v4.3)

**ThemeService**: 22 個 CSS Design Tokens（語意色彩、陰影、漸層）動態注入。
- **OS 自動偵測**: `prefers-color-scheme` + 手動切換優先機制。
- **Dark Mode**: WCAG AA 對比度優化色彩。

---

## 4. 期望效益 (Expected Outcomes)

- **B2C SaaS**: Next.js TypeScript Dashboard 提供機構等級的投資組合監控體驗，支援多租戶 `account_id` 隔離。
- **效能**: Turbopack 開發伺服器 + production Webpack；P99 Tab 切換 < 2s。
- **即時性**: WebSocket + SSE 串流，LLM 分析結果即時顯示，無 UI 凍結。

---

<a id="en"></a>

## 🇺🇸 Frontend Architecture (v5.0)

### Dual Frontend Strategy

| Frontend | Tech | Purpose |
|:---|:---|:---|
| **Next.js Dashboard** | Next.js 14 + TypeScript | B2C SaaS main frontend; production-ready |
| **Streamlit Pages** | Python Streamlit | Developer tools, admin UI, Agent sandbox |

### Key v5.0 Changes

| Change | Detail |
|:---|:---|
| `next-pwa` removed | App Router incompatibility; standard Next.js config |
| Turbopack enabled | Dev server only (`experimental.turbopack: true`) |
| TypeScript strict | `strict: true`, `noUncheckedIndexedAccess: true` |
| WebSocket | Real-time portfolio NLV/leverage stream |
| SSE stream | LLM analysis streamed to UI without blocking |
| `X-API-Key` header | Standardized auth header across all API calls |
| Futu removed | Only eToro + IBKR (skeleton) in broker settings |

## 🔗 Bidirectional Links

- **Architecture**: [System Landscape](系統全景圖-System-Landscape)
- **Service Layer**: [Service Layer Blueprints](服務層開發指南-Service-Layer-Blueprints)
- **Data Layer**: [Data Domain Models](資料與領域模型-Data-Domain-Models)
- **BasePage Pattern**: [Template Method Pattern](設計模式全集-Design-Patterns-Compendium)
- **Deployment**: [Cloud Deployment](雲端部署-Deployment-GCP-CloudRun)
