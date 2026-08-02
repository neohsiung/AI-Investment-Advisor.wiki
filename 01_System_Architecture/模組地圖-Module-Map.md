### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-05-03 | v1.0 | 基於原始碼目錄掃描的完整模組地圖。 | Hermes |

---

# 模組地圖 (Module Map)

> [繁體中文 (Traditional Chinese)](#zh) | [English](#en)

---

<a id="zh"></a>

## 🇹🇼 完整目錄結構與模組邊界

```
src/
├── __init__.py
├── agents/                    # 🤖 12 核心 Agents + 20 Skills
│   ├── base_agent.py         # BaseAgent 抽象類
│   ├── factory.py            # AgentFactory
│   ├── settings_aware_model_router.py
│   ├── skill_router.py
│   ├── context.py
│   ├── agent_loop.py
│   ├── cio.py                # 首席投資官
│   ├── engineer.py           # 工程師 Agent
│   ├── council_adapter.py    # Council 適配
│   ├── evaluator_agent.py    # 評估 Agent
│   ├── sensory_agent.py      # 感應 Agent
│   ├── conversation_agent.py # 對話 Agent
│   ├── conversation_task_decomposer.py
│   ├── dspy_modules.py       # DSPy 模組
│   ├── macro.py              # 總經分析
│   ├── sentiment.py          # 情緒分析
│   ├── momentum.py           # 動量分析
│   ├── fundamental.py        # 基本面分析
│   ├── thematic.py           # 主題分析
│   ├── risk.py               # 風險評估
│   ├── sentinel.py           # 哨兵 Agent
│   ├── system_engineer_agent.py
│   ├── meta_prompt_agent.py
│   ├── wal_protocol.py       # WAL (Write-Ahead Log)
│   ├── persona/              # 人格系統
│   │   ├── __init__.py
│   │   ├── persona_provider.py
│   │   └── channel_tone_adapter.py
│   ├── swarm/                # Swarm 系統
│   │   ├── __init__.py
│   │   ├── swarm_orchestrator.py
│   │   ├── role_swarm_base.py
│   │   ├── role_swarm.py
│   │   ├── momentum_swarm.py
│   │   ├── fundamental_swarm.py
│   │   ├── sentiment_swarm.py
│   │   └── strategies.py
│   └── skills/               # 20 Skills
│       ├── etoro_trade/      # eToro 交易
│       ├── position_sizing/  # 倉位計算
│       ├── extract_actions/  # 行為提取
│       ├── evaluate_trade/   # 交易評估
│       ├── cash_deployment/  # 現金部署
│       ├── run_momentum_analysis/
│       ├── run_sentinel_check/
│       ├── get_market_data/
│       ├── get_macro_summary/
│       ├── get_portfolio/
│       ├── get_user_holdings/
│       ├── get_historical_report/
│       ├── financial_modeling_prep/
│       ├── ticker_discovery/
│       ├── event_research/
│       ├── distill_insight/
│       ├── knowledge_vault/
│       ├── investment_skill/
│       ├── gap_detector.py
│       ├── mcp_discovery/
│       ├── auto_discover_learning/
│       └── skill_scaffolder.py + skill_loader.py
│
├── services/                  # 🛠️ ~50 服務
│   ├── __init__.py
│   ├── automated_trading_service.py   # 自動交易
│   ├── broker_factory.py              # 券商工廠
│   ├── etoro_service.py               # eToro 具體實作
│   ├── ibkr_service.py                # IBKR 具體實作
│   ├── portfolio_aggregator_service.py # 投資組合匯總
│   ├── portfolio_guard.py -> domain/portfolio_guard.py
│   ├── council_service.py             # Agent 辯論
│   ├── sentinel_service.py            # 哨兵服務
│   ├── risk_keyword_service.py        # 風控關鍵字
│   ├── performance_service.py         # 績效
│   ├── market_data_service.py         # 行情資料
│   ├── interaction_service.py         # 用戶互動
│   ├── intelligence_service.py        # 智慧分析
│   ├── workflow_service.py            # 工作流
│   ├── scheduler_service.py           # 排程
│   ├── notification_service.py        # 通知
│   ├── notification_filters.py
│   ├── notification_settings_manager.py
│   ├── webhook_service.py             # Webhook
│   ├── dashboard_service.py
│   ├── dashboard_router.py
│   ├── conversation_router.py
│   ├── settings_service.py
│   ├── billing_service.py
│   ├── memory_service.py
│   ├── unified_memory_service.py
│   ├── cognitive_memory_manager.py
│   ├── memory_factory.py
│   ├── memory_distillation_service.py
│   ├── experience_replay_service.py
│   ├── llm_model_service.py
│   ├── llm_provider_service.py
│   ├── llm_tier_binding_service.py
│   ├── llm_agent_override_service.py
│   ├── llm_onboarding_service.py
│   ├── llm_usages_service.py
│   ├── llm_credential_cipher.py
│   ├── llm_settings_errors.py
│   ├── evaluation_service.py
│   ├── verification_service.py
│   ├── reporting_service.py
│   ├── search_service.py
│   ├── browser_service.py
│   ├── theme_service.py
│   ├── supply_chain_service.py
│   ├── analytics_service.py
│   ├── attribution_analyzer.py
│   ├── transaction_service.py
│   ├── backtest_service.py
│   ├── backtesting_engine.py
│   ├── refinement_service.py
│   ├── reflection_manager.py
│   ├── user_focus_service.py
│   ├── task_planning_service.py
│   ├── fred_service.py
│   ├── readwise_service.py
│   ├── ingestion_service.py
│   ├── transcription_service.py
│   ├── token_logger_service.py
│   ├── investment_skill_learning_service.py
│   ├── competitor_service.py
│   ├── hr_service.py
│   ├── mc_installation_guard.py
│   ├── evolution_metrics.py
│   ├── socket_manager.py
│   └── weekly_cost_report_service.py
│
├── data/                      # 💾 資料層
│   ├── __init__.py
│   ├── database.py            # DB 連線管理
│   ├── models.py              # ~30+ ORM 模型
│   ├── ingestor.py
│   ├── feedback_store.py
│   ├── ingestors/
│   └── providers/             # 10 資料提供商
│
├── repositories/              # 📂 21 Repositories
│
├── domain/                    # 📐 領域層 (Clean Architecture)
│   ├── broker.py              # 券商抽象
│   ├── entities.py            # 領域實體
│   ├── interfaces.py          # 介面定義
│   ├── interaction.py         # 互動領域
│   ├── portfolio_guard.py     # 投資組合守衛
│   └── trading.py             # 交易領域
│
├── infrastructure/            # 🔌 基礎設施層
│   ├── llm/                   # LLM 路由 (18 files)
│   ├── memory/                # 記憶系統 (5 files)
│   ├── channels/              # 通知通道 (9 files)
│   ├── mcp/                   # MCP 工具載入
│   ├── messaging/
│   ├── queue/
│   ├── nlp/
│   ├── scheduler/
│   ├── streams/
│   ├── workflow/              # DAG 引擎基礎設施
│   │   ├── base.py            # Node 基底與 AgentNode/CodeNode
│   │   ├── cache.py           # 三層快取 (Memory -> Redis -> SQLite)
│   │   ├── executor.py        # 拓撲排序與分層並行執行器
│   │   ├── portfolio_dag.py   # Portfolio/SingleTicker/Opportunity DAGs
│   │   └── stages.py          # Legacy 非同步管線階段
│   ├── celery_app.py
│   ├── streaming_scheduler.py
│   ├── lane_manager.py
│   ├── llm_router.py
│   ├── risk_manager.py
│   ├── redis_sentinel_buffer.py
│   ├── tasks.py
│   └── agent_llm_provider.py
│
├── api/                       # 🌐 API 端點
│   ├── v1/
│   │   ├── router.py
│   │   ├── exceptions.py
│   │   ├── endpoints/
│   │   │   ├── auth.py
│   │   │   ├── chat.py
│   │   │   ├── dashboard.py
│   │   │   ├── llm_settings.py
│   │   │   ├── settings.py
│   │   │   ├── transactions.py
│   │   │   ├── backtest.py
│   │   │   ├── council.py
│   │   │   ├── loop_health.py
│   │   │   └── ticker_universe.py
│   │   └── schemas/
│   └── cost_dashboard_api.py
│
├── tools/                     # 🛠️ 工具層
│   ├── mcp_server.py
│   ├── mcp_sse_router.py
│   └── mcp_client_adapter.py
│
├── workflow/                  # ⚙️ 工作流
│   ├── __init__.py
│   └── optimizer.py
│
├── utils/                     # 🔧 工具函數 (~20 files)
│   ├── security.py            # 安全/加密
│   ├── crypto_utils.py
│   ├── jwt_utils.py
│   ├── auth_guard.py
│   ├── google_auth.py
│   ├── cache.py
│   ├── circuit_breaker.py
│   ├── rate_limit.py
│   ├── rate_limiter.py
│   ├── logger.py
│   ├── tracing.py
│   ├── time_utils.py
│   ├── market_clock.py
│   ├── json_utils.py
│   ├── format_utils.py
│   ├── prompt_utils.py
│   ├── async_utils.py
│   ├── components.py
│   ├── ui.py
│   └── page_base.py
│
├── config/                    # ⚙️ 配置
│   ├── data_source_matrix_config.py
│   └── rss_config.py
│
├── alerts/                    # 🚨 告警
│   └── cost_alert_system.py
│
├── tracking/                  # 📊 追蹤
│   └── per_user_cost_tracker.py
│
├── scheduler/                 # ⏰ 排程
│   ├── weekly_cost_review.py
│   └── weekly_cost_review_db.py
│
├── prompts/                   # 📝 Prompt 模板
│   └── reflection_prompt.py
│
├── scripts/                   # 📜 腳本
│   └── show_evolution.py
│
├── scratch/                   # 📓 暫存 (TODO: clarify)
│   ├── check_logs.py
│   ├── verify_compliance.py
│   └── verify_prompts.py
│
├── auth.py                    # 🔐 認證模組
├── notifier.py                # 🔔 通知器
├── refinement.py              # 🔄 精煉器
│
└── refactor/                  # 🔨 重構過渡代碼
    ├── domain/
    │   ├── model_mapping.py
    │   ├── model_mapping_repository.py
    │   └── model_mapping_service.py
    ├── infrastructure/
    │   ├── config_file_model_mapping_repository.py
    │   ├── database_model_mapping_repository.py
    │   └── container.py
    └── tests/
        ├── test_database_repository.py
        └── test_model_mapping_service.py
```

## 服務目錄 (services/)

```
services/
├── mcp_server/       # FastAPI MCP Server (Port 8000)
│   └── src/app/
│       ├── main.py   # FastAPI 入口
│       └── state.py  # 應用狀態
├── dashboard/        # Streamlit Dashboard (Port 8501)
│   └── src/
│       ├── app.py    # Streamlit 入口
│       └── pages/    # 6 頁面 + 9 settings tab
├── notification/     # 通知微服務 (Port 8001)
│   └── src/app/
│       └── main.py
└── scheduler/        # Celery Scheduler 入口
    └── src/
        └── app.py
```

## 統計摘要 (File Counts)

| 目錄 | 檔案數 | 說明 |
|:---|:---|:---|
| src/agents/ | 31 | 12 Agent files + 4 swarm + 3 persona + 20 skills |
| src/services/ | ~55 | 核心服務 |
| src/repositories/ | 21 | 資料存取 |
| src/data/ | 16 | ORM + Providers + Ingestors |
| src/infrastructure/ | 40+ | LLM/Memory/Channels 等 |
| src/api/ | 10 | API Endpoints + Schemas |
| src/domain/ | 6 | Clean Architecture 領域層 |
| src/utils/ | 20 | 工具函數 |
| services/ | 10 | 微服務入口 |
| **Total** | **~230+** | **全專案原始碼** |

---

<a id="en"></a>

## 🇺🇸 Module Map — Summary

The project has ~230+ Python files organized in a Clean Architecture monorepo:

- **domain/**: Business entities and interfaces (6 files)
- **data/**: ORM models, data providers (10), ingestors
- **repositories/**: 21 data access objects
- **agents/**: 12 core agents + 20 skills + swarm system
- **services/**: ~55 business services
- **infrastructure/**: LLM routing (18), memory (5), channels (9), Celery, MCP
- **api/**: FastAPI v1 endpoints + schemas
- **utils/**: 20 utility modules

External microservices: MCP Server (8000), Streamlit Dashboard (8501), Notification (8001)