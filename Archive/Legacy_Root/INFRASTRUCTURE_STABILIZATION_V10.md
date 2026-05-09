# Infrastructure Stabilization & Dynamic Risk Management (v10.0)

This document summarizes the major architectural changes implemented in May 2026 to stabilize the Investment Advisor platform.

## 1. Telegram & Notification Unification
*   **Key Consolidation**: Unified all database setting keys to use the `channel_telegram_*` prefix (consistent with the Frontend UI and `ChannelFactory`).
*   **Decryption Fix**: Fixed the `TelegramAdapter` to correctly handle `ENC:` prefixed values using the `LLMCredentialCipher`.
*   **Fallback Logic**: Implemented a fallback mechanism to support legacy `notification_telegram_*` keys during transition.

## 2. Dynamic Risk Management (Sentinel)
*   **Algorithm Shift**: Moved away from static `target_allocation` JSON objects which required manual user maintenance.
*   **Concentration Risk Threshold**: Sentinel now monitors **Single Position Weight**.
*   **Default Policy**: A global `max_single_position_weight` (default 25.0%) is used to trigger rebalancing alerts.
*   **Price Fallback**: Improved `SentinelService` to handle missing real-time prices by falling back to historical/last-known prices, preventing "0 value" errors.

## 3. Celery Migration (Scheduler Unification)
*   **Problem**: The legacy `SchedulerService` used unreliable `while` loops and `subprocess` calls, leading to process leaks and high CPU usage.
*   **Solution**: Fully migrated to **Celery + Celery Beat**.
*   **New Architecture**:
    *   `celery beat`: Manages scheduled intervals (minutely ticks, hourly syncs, daily reports).
    *   `celery worker`: Executes tasks in an isolated, multi-process environment.
    *   **Process Isolation**: Used `NullPool` for SQLAlchemy in worker processes to avoid connection pool exhaustion.
*   **Tasks**:
    *   `sentinel_tick`: Periodic risk check.
    *   `sync_broker_positions`: Sync positions with eToro/Interactive Brokers.
    *   `generate_market_intelligence`: High-level market analysis.

## 4. Operational Maintenance
*   **Syncing Code**: Containers now use the latest `src` code.
*   **Logs**: Audit logs are now stored with `created_at` instead of the legacy `timestamp` field (aligned with modern schema).

> [!IMPORTANT]
> To apply changes to the production cluster, always use `docker compose up -d` which will now correctly start Celery instead of the legacy scheduler loop.
