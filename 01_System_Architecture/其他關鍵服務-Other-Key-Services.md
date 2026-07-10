---
title: 其他關鍵服務 (Other Key Services)
description: P3.5 — 服務層剩餘 ~30 個未分類的核心業務服務，涵蓋工作流、議會、儀表板、設定、學習、研究與記憶等領域
tags: [service, architecture, p3.5]
---

# 其他關鍵服務 (Other Key Services)

> P3.5 — 覆蓋交易、風控、LLM、排程通知四大類以外的剩餘服務，計約 30+ 個檔案

## 檔案位置

- `src/services/` — 所有業務服務邏輯
- `services/` — 容器化微服務入口

## 服務分類

### 🏛️ 1. 工作流與議會 (Workflow & Council)

| 服務 | 檔案 | 行數 | 主要職責 |
|:-----|:----|:----:|:--------|
| **WorkflowService** | `workflow_service.py` | 1404 | 模板方法模式投資工作流：數據收集→分析→綜合→報告→交易執行 |
| **CouncilService** | `council_service.py` | 369 | Agent 議會協作 Map-Reduce (Momentum+Fundamental 平行分析) |
| **ConversationRouter** | `conversation_router.py` | 200 | 頻道訊息三級管線：驗證→審批→自由對話 |

**WorkflowService 核心設計：**
- `BaseWorkflow` (抽象類別) 定義步驟骨架
- `collect_data()` → `execute_analysis()` → `synthesize_results()` → `distribute_report()`
- 自動 parse CIO 的 Actionable Orders table，透過 `AutomatedTradingService` 執行交易
- 支援中英文報告翻譯 (透過 ResilientLLMPipeline)
- 支援 `debate_snippet` 注入議會思辨上下文

**CouncilService 核心設計：**
- 標準會議 + Portfolio Map-Reduce 兩種模式
- Portfolio 模式：每檔股票跑 Momentum + Fundamental 平行 sub-agent 分析
- Scout Agents 尋找買入機會
- `LaneManager` + 10 秒 batch 超時

### 📊 2. 投資組合分析與儀表板 (Portfolio Analytics & Dashboard)

| 服務 | 檔案 | 行數 | 主要職責 |
|:-----|:----|:----:|:--------|
| **AnalyticsService** | `analytics_service.py` | 466 | 核心組合數學：LeverageCalculator, ROIEngine, PnLCalculator |
| **PerformanceService** | `performance_service.py` | 313 | 績效數據、歷史重構、Agent 推薦追蹤 |
| **DashboardService** | `dashboard_service.py` | 196 | 儀表板指標彙總，觸發 NLV/ROI 更新 |
| **DashboardRouter** | `dashboard_router.py` | 835 | FastAPI ~30 端點：儀表板、設定、對話、智慧簡報、交易管理 |
| **PortfolioAggregatorService** | `portfolio_aggregator_service.py` | 112 | 跨券商部位整合 (加權平均價格) |
| **TransactionService** | `transaction_service.py` | 209 | 交易 CRUD、手動交易、Holdings Map |

**AnalyticsService 關鍵方法：**
- `LeverageCalculator`: 計算 TNV (Total Net Value) / NLV (Net Liquid Value) / 槓桿率
- `ROIEngine`: 多種 ROI 公式
- `PnLCalculator`: 已實現/未實現損益 (FIFO avg_cost via position_lots)
- `update_daily_snapshot`: 每日快照更新

**DashboardRouter 端點分類 (~30)：**
- 儀表板：組合指標、持倉、帳戶總覽
- 設定：Settings CRUD
- 智慧簡報：Intelligence briefing
- 檔案：上傳/下載
- 績效：Performance reporting
- 交易：Transaction CRUD + 快照

### ⚙️ 3. 設定與配置 (Settings & Configuration)

| 服務 | 檔案 | 行數 | 主要職責 |
|:-----|:----|:----:|:--------|
| **SettingsService** | `settings_service.py` | 324 | 中央設定倉儲 CRUD，JSON 解析，型別推導 (bool/float/int/JSON) |
| **ThemeService** | `theme_service.py` | 254 | Streamlit UI 主題 (深色/淺色/Plotly 模板/CSS 變數) |

### 🔔 4. 通知與互動 (Notification & Interaction)

| 服務 | 檔案 | 行數 | 主要職責 |
|:-----|:----|:----:|:--------|
| **NotificationSettingsManager** | `notification_settings_manager.py` | 397 | 使用者自訂通知頻道與報告類型設定 |
| **InteractionService** | `interaction_service.py` | 379 | 多通道雙向使用者互動 (審批流程、帳號驗證) |
| **VerificationService** | `verification_service.py` | 227 | 帳號綁定 OTP 驗證 |
| **ConnectionManager** | `socket_manager.py` | - | WebSocket 連線生命週期與即時狀態同步管理 |

### 🧠 5. 學習與記憶 (Learning & Memory)

| 服務 | 檔案 | 行數 | 主要職責 |
|:-----|:----|:----:|:--------|
| **InvestmentSkillLearningService** | `investment_skill_learning_service.py` | 880 | 每日從文章/Podcast 萃取投資技能 (timeframe/industry/technique/conditions) |
| **ExperienceReplayService** | `experience_replay_service.py` | 336 | Sentinel 警報回顧分析：SNR、誤報、VIX 閾值最佳化 |
| **CognitiveMemoryManager** | `cognitive_memory_manager.py` | 420 | 三層記憶架構：短期(Redis)→中期(PostgreSQL)→長期(檔案) |
| **MemoryService** | `memory_service.py` | 121 | 記憶 CRUD |
| **UnifiedMemoryService** | `unified_memory_service.py` | 103 | 抽象化記憶介面 |
| **MemoryDistillationService** | `memory_distillation_service.py` | 152 | 記憶壓縮/蒸餾 |
| **MemoryFactory** | `memory_factory.py` | 41 | 記憶後端工廠 |
| **ReflectionManager** | `reflection_manager.py` | 118 | Agent 後設認知/自省 |
| **EvolutionMetrics** | `evolution_metrics.py` | 100 | Agent 演化指標追蹤 |

**CognitiveMemoryManager 記憶層級：**
| 層級 | 儲存 | 用途 |
|:---:|:----|:-----|
| 短期 | Redis / in-memory | ticks, events, 即時狀態 |
| 中期 | PostgreSQL | insights, convictions, 結構化記憶 |
| 長期 | 檔案系統 | 歸檔記錄 (含 SQL→File fallback) |

### 🔬 6. 研究與情報 (Research & Intelligence)

| 服務 | 檔案 | 行數 | 主要職責 |
|:-----|:----|:----:|:--------|
| **IntelligenceService** | `intelligence_service.py` | 223 | 市場情報：Tavily 搜尋 + LLM 摘要，分層模型路由 |
| **ReadwiseService** | `readwise_service.py` | 188 | Readwise 畫線處理：LLM 判斷投資相關性 |
| **MarketDataService** | `market_data_service.py` | 513 | 8 家行情供應商統一存取，優先級自動降級 |
| **SearchService** | `search_service.py` | 172 | 網路搜尋 (Tavily 主、DuckDuckGo 備援) |
| **FredService** | `fred_service.py` | 103 | FRED 經濟數據整合 |
| **SupplyChainService** | `supply_chain_service.py` | 182 | 供應鏈數據分析 |
| **CompetitorService** | `competitor_service.py` | 62 | 競品分析 |
| **EventAggregator** | `event_aggregator.py` | - | 彙整來自不同事件源的新聞與情報，並管理 `EventQueue` 隊列資料型態 |
| **TranscriptionService** | `transcription_service.py` | - | 負責音訊/Podcast/Youtube 轉譯為逐字稿，用於進階語意研究 |
| **ResearchAutomationService** | `research_automation_service.py` | - | 自動化研報撰寫與定時主題研究管線服務 |

**MarketDataService 供應商降級鏈：**
> Polygon → Tiingo → Finnhub → Financial Modeling Prep → Alpha Vantage → Yahoo Finance (含 provider enablement check)

### 🧩 7. 領域特定服務 (Domain-Specific)

| 服務 | 檔案 | 行數 | 主要職責 |
|:-----|:----|:----:|:--------|
| **BillingService** | `billing_service.py` | 99 | 使用者帳單/訂閱管理 |
| **HRService** | `hr_service.py` | 115 | HR/組織管理 (多租戶) |
| **BacktestService** | `backtest_service.py` | 201 | 回測引擎介面 |
| **BacktestingEngine** | `backtesting_engine.py` | 61 | 核心回測演算法 |
| **ReportingService** | `reporting_service.py` | 83 | 報告生成 |
| **WeeklyCostReportService** | `weekly_cost_report_service.py` | 273 | LLM Token 成本週報 |
| **TaskPlanningService** | `task_planning_service.py` | 166 | Agent 任務規劃/分解 |

## 🔗 依賴關係

```mermaid
graph TD
    WS[WorkflowService] --> ATS[AutomatedTradingService]
    WS --> CS[CouncilService]
    WS --> LLM[LLM Gateway]
    CS --> AA[Analysis Agents]
    CS --> LLM
    IS[IntelligenceService] --> LLM
    IS --> SW[Tavily Search]
    SK[SkillLearningService] --> LLM
    MDS[MarketDataService] --> DP[Data Providers x8]
    MDS --> MEM[Memory Layer]
    AG[PortfolioAggregator] --> BF[BrokerFactory]
    AG[PortfolioAggregator] 
    NS[NtfSettingsManager] --> SET[SettingsService]
    INT[InteractionService] --> CA[Channel Adapters]
    INT --> CR[ConversationRouter]
    CM[CognitiveMemory] --> REDIS[Redis/Short-term]
    CM --> PG[PostgreSQL/Medium-term]
    CM --> FS[File/Long-term]
    ER[ExperienceReplayService] --> SEN[SentinelService]
```

## 關鍵設計模式

1. **模板方法模式** (WorkflowService)：`BaseWorkflow` 定義不可變步驟順序，具體工作流實作各步驟
2. **Map-Reduce** (CouncilService)：平行 sub-agent 分析後彙整結果
3. **供應商降級鏈** (MarketDataService)：8 providers 按優先級依序嘗試
4. **三層記憶** (CognitiveMemoryManager)：Redis → PostgreSQL → 檔案，層層 fallback
5. **工廠模式** (MemoryFactory, BrokerFactory)：根據配置回傳對應實作
6. **策略模式** (NotificationSettingsManager)：根據使用者設定選擇發送策略
7. **優先級管線** (ConversationRouter)：Verification → Approval → Conversation

## ❓ 待釐清事項

1. **DashboardRouter vs DashboardService**：Router (~30 endpoints) 部分邏輯在 Service 層 — 確認端點到服務的完整映射
2. **InvestmentSkillLearningService vs ExperienceReplayService**：兩者都有學習/重放目標 — 確認邊界不重疊
3. **記憶層級混淆**：CognitiveMemoryManager (3-layer)、MemoryService、UnifiedMemoryService 三者中，何為 Agent 的主要存取介面？
4. **WorkflowService vs CouncilService 的 LLM 呼叫重複**：`_call_agent_llm` 實作幾乎相同，建議抽取共用 util
5. **IntelligenceService 是否活躍使用**：功能可能已被 CouncilService 或 CIOCouncilAgent 取代