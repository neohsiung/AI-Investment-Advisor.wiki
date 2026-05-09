# Wiki Update Plan - V9 Release

This document outlines the required updates to the project Wiki based on the changes in the V9 release and insights extracted from transitional reports.

## 1. System Architecture & Standards (01_System_Architecture)
### Compliance Standards
Extract from `HRM_COMPLIANCE_REPORT_*.md`:
- **Architecture Compliance Checks**:
    - [x] Hardcoded model names strictly prohibited.
    - [x] `os.getenv()` fallbacks must be avoided in favor of `SettingsAwareModelRouter`.
    - [x] DB-first pattern for configuration.
    - [x] Standardized exception handling for LLM calls.
- **New Infrastructure**:
    - Document `enterprise_router.py` for tier-based routing logic.
    - Document the structure of `src/infrastructure/` (queue, scheduler, workflow).

## 2. Frontend & UX (02_Frontend_UX)
- Update **LLM Settings UI** documentation to reflect the new `channel_tab.py`.
- Document the new model selection types in the frontend.

## 3. Backend Intelligence (03_Backend_Intelligence)
### Readwise Integration
Extract from `MIGRATION_READWISE_PAD2.md`:
- **Pattern**: Migrated from `AgentFactory` to `SettingsAwareModelRouter` + `OpenRouterGateway`.
- **Async-First**: Canonical implementation is now async (`analyze_highlight_async`).
- **Tier-Based Routing**: Defaulted to `fast` tier for cost optimization.
- **Reference**: Follows the same pattern as `CouncilService` and `SentinelService`.

### Intelligence Services
- Update documentation for `council_service.py` and `sentinel_service.py` to reflect V9 enhancements in consensus logic and risk keyword detection.

## 4. Data Storage (04_Data_Storage)
- Document the new Alembic migrations:
    - `003_add_report_jobs_tables`: Schema for background reporting jobs.
    - `004_add_enterprise_tables`: Schema for enterprise-level configurations.

## 5. Quality Assurance (05_Quality_Assurance)
### Integration Testing
Extract from `INTEGRATION_TEST_REPORT_20260422.md`:
- **Verification Flow**: Real LLM traffic routing via `SettingsAwareModelRouter` -> `settings_repo` -> `OpenRouter`.
- **Health Checks**: Standardized health check endpoints (`/health`) including database and redis status.
- **Token Logging**: Token usage and cost attribution tracking is now integrated into the flow.

## 6. SRE & Deployment (06_SRE_Observability)
- Update `DEPLOYMENT_GUIDE.md`:
    - New `start.sh` commands (`prod`, `dev`, `migrate`).
    - New worker startup scripts: `scripts/start_workers.sh`.
    - Monitoring LLM traffic with `monitor_llm_traffic.sh`.
- Update `docker-compose.prod.yml` documentation for enterprise service stack.
