# 服務層開發指南 (Service Layer Blueprints)

> **[繁體中文 (Traditional Chinese)](#zh) | [English](#en)**

### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-04-18 | v6.1 | **Comprehensive Sync (The Great Sync)**: 補齊 `ThemeService`, `MCPInstallationGuard`, `CompetitorService`, `RefinementService` 等服務；更新 `SentinelService` 說明（改用 `extract_actions` Skill）。 | Antigravity |
| 2026-04-06 | v6.0 | **全非同步化 (v8.x)**：`WorkflowService` 修復 `await` 缺失；`SentinelService` v5.4 ActionExtractorAgent 整合；`BudgetAwareModelRouter` 遷移至 infra；`SettingsService` 重構（MCP Server 穩定）；`IntelligenceService` 修復；`MemoryDistillationService` / `RiskKeywordService` 透過 `ThreadPoolExecutor` bridge async；`CognitiveMemoryManager` 正式引入。 | Antigravity |
| 2026-03-22 | v5.3 | **Security Hardening**: `SentinelService` redact_secrets 日誌安全。 | Antigravity |
| 2026-03-19 | v5.2 | **Dynamic Architect**: `EtoroService` 動態標的解析；`BaseWorkflow` 統一解析邏輯。 | Antigravity |
| 2026-03-11 | v4.8 | **B2C SaaS Evolution**: `WebhookService` API Key 動態路由；`SchedulerService` 用戶隔離。 | Antigravity |
| 2024-01-04 | v1.0 | Initial Release (3 services). | Neo |

---

<a id="zh"></a>

## 🇹🇼 服務層開發指南 (v6.0 — Async-First)

本文件依據 [文件框架定義](文件規範-Wiki-Standard) 編寫，詳解 `src/services/` 下核心業務邏輯的實作規範。

### 1. 架構概覽 (Overview)

服務層作為「領域邏輯」的承載者，負責協調 Repository 與外部 API。

- **非同步優先 (Async-First)**: v8.x 起所有 Agent 相關服務均為 `async def`。
- **無狀態設計 (Stateless)**: 不持有用戶狀態，透過 Repository 或參數傳入。
- **故障轉移 (Failover)**: `MarketDataService` 具備多層級 Provider 退避策略。
- **依賴注入 (DI)**: Service 接受 Repository 介面注入。詳見 [DI Pattern](設計模式全集-Design-Patterns-Compendium)。
- **`SettingsService` 為唯一設定存取層**: `MCP Server` 中所有設定讀取須透過 `SettingsService`，不可直接使用 `SettingsRepository`。

### 2. 服務總覽 (Service Registry — v6.0, 40+ Services)

#### 2.1 數據與市場 (Data & Market)

| 服務 | 檔案 | 核心職責 |
| :--- | :--- | :--- |
| `MarketDataService` | `market_data_service.py` | 聚合 Polygon/FMP/YFinance，含退避策略與 TTL=300s 快取。 |
| `FredService` | `fred_service.py` | FRED 總經指標 (利率/CPI/GDP)。 |
| `SearchService` | `search_service.py` | Tavily (主) + DuckDuckGo (備)。Tavily enabled 讀自 DB str("True") 比較。 |
| `CompetitorService` | `competitor_service.py` | 個股競爭對手與同行業績比對。 |
| `BrowserService` | `browser_service.py` | 網頁內容擷取與解析。 |
| `SupplyChainService` | `supply_chain_service.py` | CoWoS/HBM 供應鏈知識圖譜與短缺溢價估算。 |
| `IntelligenceService` | `intelligence_service.py` | **[v6.0 重構]** 使用 `SettingsService` 讀取設定（非 `SettingsRepository`）。 |

**退避策略 (Failover Strategy)**:

```mermaid
graph TD
    Start["請求報價]]]]"] --> P1{"Polygon API}}}}"}
    P1 -->|失敗| P2{"FMP API}}}}"}
    P2 -->|失敗| P3{"YFinance}}}}"}
    P3 -->|最終失敗| Err["返回空值 + 日誌]]]]"]
    P1 -->|成功| Success["返回數據]]]]"]
    P2 -->|成功| Success
```

#### 2.2 多券商與風控 (Multi-Broker & Risk)

| 服務 | 檔案 | 核心職責 |
| :--- | :--- | :--- |
| `BrokerFactory` | `broker_factory.py` | 依 `preferred_broker` 設定建立 `IBroker` 實例。**[v6.0]** 測試中修復快取殘留 (cache persistence)。 |
| `EtoroService` | `etoro_service.py` | Etoro Bridge API — 帳戶/持倉/下單/歷史。**[v5.2]** 動態標的解析；現金同步 NameError 修復；單元感知去重。 |
| `IbkrService` | `ibkr_service.py` | IBKR ib_insync 骨架 — 多資產交易 (Planned)。 |
| `AutomatedTradingService` | `automated_trading_service.py` | 自動化交易 — AI 信心分數 + 用戶閾值觸發。**[v6.0]** Pending Orders guard；Position Sizing Guard；Post-Trade Sync。 |
| `PortfolioAggregatorService` | `portfolio_aggregator_service.py` | 跨券商統一持倉、NLV 與資產配置。 |

#### 2.3 Agent 引擎 (Agent Engine)

| 服務 | 檔案 | 核心職責 |
| :--- | :--- | :--- |
| `WorkflowService` | `workflow_service.py` | **[v6.0 async]** 主循環引擎。**修復**: 缺失 `await translator._call_real_llm`。`BaseWorkflow._parse_actionable_orders` 統一解析。 |
| `CognitiveMemoryManager` | `cognitive_memory_manager.py` | **[NEW v6.0]** 三層記憶管理，async bridge via `ThreadPoolExecutor`。 |
| `MemoryDistillationService` | `memory_distillation_service.py` | **[v6.0]** sync context 中透過 `ThreadPoolExecutor` bridge async `chat()` 調用。 |
| `TaskPlanningService` | `task_planning_service.py` | DAG 任務分解、複雜度評分、動態模型路由。 |
| `HRService` | `hr_service.py` | 360° 互評、Zombie Agent 偵測、績效追蹤。 |
| `EvaluationService` | `evaluation_service.py` | Agent 產出品質評估。 |
| `AttributionAnalyzer` | `attribution_analyzer.py` | 自動歸因與動態權重校準 — Raw SQL 掃描歷史推薦、計算勝率與 Alpha。 |
| `ExperienceReplayService` | `experience_replay_service.py` | **[v6.0 async]** 復盤服務 — 分析警報歷史，動態調整 SNR 閾值。 |
| `RefinementService` | `refinement_service.py` | **[NEW]** 投資論述優化與自我修訂服務。 |
| `InvestmentSkillLearningService` | `investment_skill_learning_service.py` | **[NEW]** Skill 學習引擎；`_auto_discover_content()` fallback；`extract_skill_from_content` 使用 `_call_real_llm`（非 `Engineer.run()`）。 |

#### 2.4 監控與仲裁 (Monitoring & Arbitration)

| 服務 | 檔案 | 核心職責 |
| :--- | :--- | :--- |
| `SentinelService` | `sentinel_service.py` | **[v5.4]** 7×24 市場監聽；`extract_actions` Skill 整合；P1-P5 優先級智慧分流；日誌脫敏 (`redact_secrets`)。 |
| `CouncilService` | `council_service.py` | **[v6.0 async]** 碎形辯論；`CouncilAgentAdapter.run()` 完整 async；`ITierRouter` 注入。 |
| `MCPInstallationGuard` | `mcp_installation_guard.py` | **[Safety]** 監控並攔截不安全的 MCP Server 安裝請求。 |
| `VerificationService` | `verification_service.py` | Challenge-Response 驗證；非同步驗證碼；全局回覆匹配。 |

#### 2.5 持久化與記憶 (Persistence & Memory)

| 服務 | 檔案 | 核心職責 |
| :--- | :--- | :--- |
| `MemoryService` | `memory_service.py` | 統一記憶讀寫介面，支援對話/分析上下文。 |
| `MemoryFactory` | `memory_factory.py` | 依環境自動選擇 Redis (生產) 或 SQLite (本地) 後端。 |
| `RiskKeywordService` | `risk_keyword_service.py` | **[v6.0]** 動態關鍵字探索；sync context 中透過 `ThreadPoolExecutor` bridge async `chat()`。 |
| `RiskKeywordRepository` | `risk_keyword_repository.py` | 關鍵字 CRUD + 命中追蹤 + UPSERT 探索 (Raw SQL)。 |
| `SettingsService` | `settings_service.py` | **[v6.0 重要]** 系統設定 CRUD；MCP Server 中所有設定讀取的唯一合法入口。 |

#### 2.6 Dashboard & UI 支援

| 服務 | 檔案 | 核心職責 |
| :--- | :--- | :--- |
| `AnalyticsService` | `analytics_service.py` | NLV / Leverage / P&L 計算 (0% 幻覺)；`account_id` 多帳號隔離。 |
| `DashboardService` | `dashboard_service.py` | Dashboard 數據聚合與即時指標。 |
| `PerformanceService` | `performance_service.py` | **[v5.2]** 自動轉型 `MarketDataService` 字典格式 (`close` → `Close`)；`account_id` 隔離；修復 DataFrame type explosion。 |
| `BillingService` | `billing_service.py` | B2C 計費追蹤 (LLM cost + API calls)。 |
| `ThemeService` | `theme_service.py` | **[UI]** 處理多租戶自定義 Theme 與配色方案。 |
| `BacktestService` | `backtest_service.py` | 策略回測引擎。 |

#### 2.7 互動與通知 (Interaction & Notifications)

| 服務 | 檔案 | 核心職責 |
| :--- | :--- | :--- |
| `InteractionService` | `interaction_service.py` | **[Async]** 雙向互動 (Approvals)；LINE/Telegram Webhook 路由；未匹配訊息委派至 `VerificationService`。 |
| `SchedulerService` | `scheduler_service.py` | **[Isolated]** Cron 排程器；強制 `user_id` 實例化，B2C 橫向擴展標準。 |
| `NotificationService` | `notification_service.py` | **[Async]** 非同步警報推送；UUID 多通路映射。**[v6.0]** 修復 Telegram/LINE async handler 與 LLM gateway config mismatch。 |
| `ReportingService` | `reporting_service.py` | Agent Markdown → 機構級 HTML (Email/Web)。 |
| `WebhookService` | `webhook_service.py` | **[v4.8+]** 動態路由；`X-API-Key` → `user_id`；動態啟動 `EventAnalysisWorkflow`。注：n8n template 啟動時 `start.sh` 自動注入 `webhook_api_key`。 |
| `UserFocusService` | `user_focus_service.py` | 使用者投資焦點提取 — eToro 觀察名單板塊偏好。 |

### 3. 代理人執行引擎 (Async Agent Execution Engine — v6.0)

#### 3.1 非同步 ReAct 思考機制

實現於 `BaseAgent.run_tool_loop`（`async def`）：

1. **Regex 解析**: 解析 `CALL: tool_name({"arg": "val"})` 或 `SEARCH: "query"`。
2. **McpServer 調度**: 優先搜尋 Local Skills，無則調用 Remote MCP。
3. **上下文拼接**: 工具輸出封裝為 `System: [Tool Output]` 並重新注入 LLM 歷史。

#### 3.2 A2A 非同步實體化路徑

```mermaid
sequenceDiagram
    participant Trigger
    participant WF as WorkflowService (async)
    participant AF as AgentFactory
    participant Agent as Specific Agent (async run)
    participant LLM as LoggingLLMGateway (async chat)

    Trigger->>WF: "await wf.run_daily_workflow(user_id)"
    WF->>AF: "create_agent(name, tier)"
    AF-->>WF: Agent instance
    WF->>Agent: "await agent.run(context)"
    Agent->>LLM: "await gateway.chat(messages, config)"
    LLM-->>Agent: Response
    Agent-->>WF: Report (Markdown)
    WF->>WF: "await translator._call_real_llm()"  # 修復缺失 await
    WF-->>Trigger: Final Report
```

#### 3.3 ThreadPoolExecutor Bridge Pattern

適用於需在 **同步 context 中調用 async 函數** 的場景：

```python
import asyncio
from concurrent.futures import ThreadPoolExecutor

def sync_method_calling_async(self, prompt: str) -> str:
    """在同步 context (e.g., 排程器) 中調用 async LLM """
    def _run():
        loop = asyncio.new_event_loop()
        asyncio.set_event_loop(loop)
        try:
            return loop.run_until_complete(
                self.gateway.chat(messages, config)
            )
        finally:
            loop.close()

    with ThreadPoolExecutor(max_workers=1) as executor:
        future = executor.submit(_run)
        return future.result(timeout=60)
```

> **使用場景**: `MemoryDistillationService`、`RiskKeywordService`（兩者均已於 v8.x 採用此模式）。

### 4. 槓桿引擎 (Leverage Engine)

位於 `AnalyticsService → LeverageCalculator`：

- **TNV**: $\sum |Position \times Price|$ (含多頭與空頭絕對值)
- **NLV**: Cash Balance + Portfolio Value
- **Leverage Ratio**: TNV / NLV (NLV ≤ 0 則為 $\infty$)
- **account_id 隔離**: 所有計算必須傳入 `account_id`，確保 B2C 多租戶資料隔離。

### 5. NFR

- **響應時間**: P95 本地延遲 < 500ms（不含 LLM）。
- **並發**: `asyncio.gather` 支援 50+ 標的並行分析。
- **測試標準**: 964 tests / 0 failures (v8.x milestone)；覆蓋率 ≥ 65%。

---

<a id="en"></a>

## 🇺🇸 Service Layer Blueprints (v6.0)

### v8.x Async Migration Key Changes

| Service | Change |
|:---|:---|
| `WorkflowService` | Fixed missing `await` on `translator._call_real_llm` |
| `SentinelService` | v5.4: integrated `ActionExtractorAgent`; async event loop |
| `CouncilService` | `CouncilAgentAdapter.run()` fully async |
| `MemoryDistillationService` | `ThreadPoolExecutor` bridge for sync→async |
| `RiskKeywordService` | `ThreadPoolExecutor` bridge for sync→async |
| `IntelligenceService` | Refactored to use `SettingsService` (not `SettingsRepository`) |
| `BudgetAwareModelRouter` | Moved to `src/infrastructure/llm/` |
| `CognitiveMemoryManager` | New service for Phase 7 3-tier memory |
| `NotificationService` | Fixed async handlers for Telegram/LINE |

### Service Categories (40+ Services)
- **Data & Market** (6): MarketData, Fred, Search, Browser, SupplyChain, Intelligence
- **Multi-Broker & Trading** (5): BrokerFactory, Etoro, IBKR, PortfolioAggregator, AutomatedTrading
- **Agent Engine** (9): Workflow, CognitiveMemory, MemoryDistillation, TaskPlanning, HR, Evaluation, Attribution, ExperienceReplay, InvestmentSkillLearning
- **Monitoring & Verification** (3): Sentinel (v5.4), Council (async), Verification
- **Persistence & Memory** (5): Memory, MemoryFactory, RiskKeyword, Settings, **SettingsService (single auth source)**
- **UI Support** (5): Analytics, Dashboard, Performance, Billing, Backtest
- **Interaction & Notifications** (6): Interaction, Scheduler, Notification, Reporting, Webhook, UserFocus

## 🔗 Bidirectional Links

- **Architect View**: [System Landscape](系統全景圖-System-Landscape)
- **Agent Swarm**: [Agent Swarm Protocol](代理人戰略協定-Agent-Swarm-Protocol)
- **LLM Routing**: [LLM Cost Tracking & Model Tiering](LLM成本追蹤與模型分層-LLM-Cost-Tracking)
- **Dev Guide**: [Local Dev Setup](環境設定與本地開發-Environment-Local-Dev)
- **Patterns**: [Design Patterns Intro](設計模式全集-Design-Patterns-Compendium)
- **Repository Layer**: [Repository Layer Guide](Repository層指南-Repository-Layer-Guide)
