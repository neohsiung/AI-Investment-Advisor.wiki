---
title: 排程與通知系統 (Scheduler + Notification System)
description: PAD 的排程微服務與多通道通知系統架構 — Scheduler Service + Notification Microservice + 7 Channel Adapters
tags: [pad, scheduler, notification, service-layer, hermes]
version: 1.0.0
created: 2026-05-05
---

| 日期 (Date) | 版本 (Version) | 變更說明 (Description) | 作者 (Author) |
| :--- | :--- | :--- | :--- |
| 2026-06-20 | v1.1.0 | 迭代 Telegram 適配器說明，加入 HTML 格式保留與安全轉義邏輯。 / Updated Telegram adapter docs with HTML formatting preservation and safe escaping logic. | Antigravity |

---

# 排程與通知系統 (Scheduler + Notification System)

## 架構總覽 (System Overview)

```mermaid
graph TD
    subgraph "Scheduler 子系統"
        S_CLI[CLI Entry<br/>services/scheduler/src/app.py] --> SM[SchedulerService<br/>src/services/scheduler_service.py]
        SM --> |schedule library| J1[Daily Check]
        SM --> |schedule library| J2[Weekly Report]
        SM --> |schedule library| J3[Etoro Sync / 4h]
        SM --> |schedule library| J4[Sentinel Tick / min]
        SM --> |schedule library| J5[Keyword Refine / wk]
        SM --> |schedule library| J6[Memory Distillation / d]
    end

    subgraph "Notification 子系統"
        N_API[Notification API<br/>services/notification/] --> NS[NotificationService<br/>src/services/notification_service.py]
        NS --> CF[ChannelFactory<br/>src/infrastructure/channels/]
        CF --> L[LineBotAdapter]
        CF --> T[TelegramAdapter]
        CF --> E[EmailAdapter]
        CF --> S[SlackAdapter]
        CF --> M[MessengerAdapter]
        CF --> G[GoogleChatAdapter]
        CF --> W[WebAdapter]
        NS --> IF[InterestBasedFilter<br/>notification_filters.py]
    end

    S_CLI --> N_API
    SM --> WS[WorkflowService]
    WS --> CS[CouncilService]
```

## Scheduler 子系統 (Scheduler Subsystem)

### 部署架構

- **獨立微服務**: `services/scheduler/`，Docker 容器化 (`python:3.11-slim-bookworm`)
- **無 HTTP 服務**: CLI-based，透過 `argparse` 解析執行模式
- **多租戶**: `--user_id` 參數隔離，或從 `AlchemyUserRepository` 動態發現所有啟用使用者

### 執行模式

| 模式 | 指令 | 用途 |
|:---|:---|:---|
| `daily` | `--mode daily` | 一次性執行日報工作流 |
| `weekly` | `--mode weekly` | 一次性執行週報工作流 |
| `scheduler` | `--mode scheduler --user_id xxx` | 多租戶排程守護行程 |
| `scheduler --task daily` | `--mode scheduler --task daily` | 觸發特定任務 (用於手動/測試) |
| `worker` | `--mode worker --concurrency 4` | 企業版 Worker Pool (消費佇列) |
| `backtest` | `--mode backtest --ticker AAPL` | 回測特定標的 |
| `optimize` | `--mode optimize` | 優化 Agent 參數 |

### SchedulerService (`src/services/scheduler_service.py`, 426 行)

**核心職責:**
- 使用 `schedule` 函式庫管理定時任務
- 每個 `SchedulerService` 實例對應一個使用者 (多租戶隔離)
- 從 `SystemEngineerAgent.get_schedule_config()` 讀取排程設定
- 支援時區轉換 (`convert_user_time_to_system_time`)
- 每 10 秒檢查 `scheduler_reload_signal` 以支援熱重載

**排程任務一覽:**

| 任務方法 | 頻率 | 說明 |
|:---|:---|:---|
| `job_daily_check()` | 週間每日 (設定時間) | 執行日工作流，週末跳過 |
| `job_weekly_report()` | 每週 (設定時間) | 執行週工作流 |
| `job_etoro_sync()` | 每 4 小時 | 同步 Broker 交易歷史 (async) |
| `job_minutely_tick()` | 每分鐘 | Sentinel 心跳，掃描市場異常 |
| `job_weekly_validation()` | 手動 | 回測 AAPL/TSLA/NVDA/SPY |
| `job_experience_replay()` | 週期性 | 優化 Sentinel 閾值 |
| `job_monthly_refinement()` | 每月第一天 | 執行 `src/refinement.py` |
| `job_memory_distillation()` | 每日 | 認知記憶蒸餾 (Rule #8) |
| `job_keyword_refine()` | 每週 | 3 來源關鍵字探索 + 權重調整 |

**重要設計決策:**
- `run_loop()` 已棄用 (v10.0)，標記為「任務遷移至 Celery」(但 `--mode scheduler` 仍使用 `schedule` 函式庫的 while 迴圈)
- 執行日誌寫入 `scheduler_logs` 資料表
- `_ensure_engineer()` 懶初始化 `SystemEngineerAgent`

---

## Notification 子系統 (Notification Subsystem)

### 部署架構

- **獨立微服務**: `services/notification/`，FastAPI port 8001
- **非同步處理**: `POST /api/v1/notify` 返回 202 Accepted，背景任務處理派送
- **OpenTelemetry 可觀測性**: 使用 `FastAPIInstrumentor`
- **端點**: `GET /health` (健康檢查)，`POST /api/v1/notify` (通知發送)

### NotificationService (`src/services/notification_service.py`, 184 行)

**策略模式 + 依賴注入:**
```python
NotificationService(
    adapters: List[IChannelAdapter],   # 已啟用的適配器列表
    notification_filter: INotificationFilter,  # 興趣過濾器
    user_repo  # 使用者身分解析
)
```

**`notify_all()` 流程:**
1. **通道過濾**: 若指定 `channels`，只發送匹配的適配器
2. **興趣過濾**: `InterestBasedFilter.should_notify()` 檢查類別權限
3. **身分解析**: `_resolve_channel_id()` 將 UUID → 平台特定 ID (LINE User ID、Telegram Chat ID 等)
4. **並行發送**: `asyncio.gather()` 同時發送所有通道

**`create_with_settings()` 工廠方法:**
- 從 `SettingsService` 讀取使用者設定
- 透過 `ChannelFactory` 建立適配器
- 建立 `InterestBasedFilter`

### Channel Adapters (`src/infrastructure/channels/`)

| 適配器 | 檔案大小 | 通道 | 設定鍵 |
|:---|:---:|:---|:---|
| `LineBotAdapter` | 13.1K | LINE Messaging API | `channel_line_enabled`, `channel_line_access_token` |
| `TelegramAdapter` | 12.7K | Telegram Bot API | `channel_telegram_enabled`, `channel_telegram_bot_token` |
| `EmailAdapter` | 2.8K | SMTP 郵件 | `channel_email_enabled`, `channel_email_smtp_server` |
| `SlackAdapter` | 7.2K | Slack Web API | `channel_slack_enabled`, `channel_slack_bot_token` |
| `MessengerAdapter` | 6.9K | Facebook Messenger | `channel_messenger_enabled`, `channel_messenger_page_token` |
| `GoogleChatAdapter` | 2.3K | Google Chat Webhook | `channel_google_chat_enabled`, `channel_google_chat_webhook_url` |
| `WebAdapter` | 3.1K | Web 事件日誌 | 永遠啟用 |

#### TelegramAdapter HTML 格式保留說明 (TelegramAdapter HTML Formatting)
- **繁體中文 (Traditional Chinese)**: `TelegramAdapter` 內建 `_TelegramHTMLFormatter(HTMLParser)`，會自動解析完整 HTML 報告並轉換為 Telegram 支援的安全 HTML 片段。它會保留重要的格式標籤（例如 `<b>`, `<i>`, `<u>`, `<a>`, `<code>`, `<pre>`），對其餘非標記的原始文字內容進行 HTML 安全轉義，以避免 Telegram API 因為非法標籤而報錯。
- **English**: `TelegramAdapter` integrates `_TelegramHTMLFormatter(HTMLParser)` which processes raw HTML reports to produce Telegram-friendly safe HTML blocks. It retains key styling tags (such as `<b>`, `<i>`, `<u>`, `<a>`, `<code>`, `<pre>`) while encoding plain text elements to prevent Telegram API request errors caused by illegal tags.

### ChannelFactory (`src/infrastructure/channels/channel_factory.py`)

- 根據 `channel_{name}_enabled` 設定建立對應適配器
- 支援 `_parse_setting()` 智慧型別解析 (字串/布林/JSON)
- `WebAdapter` 永遠包含在列表中 (做為後備)

### InterestBasedFilter (`src/services/notification_filters.py`)

- 過濾邏輯: 檢查 `channel_{name}_interests` 設定中是否包含該類別
- 預設值: `sentinel,report,approval`
- 系統類別 (`system`) 永遠通過
- 支援 JSONB `notification_routing` — 每個類別可設定不同接收人

### WebhookService (`src/services/webhook_service.py`, 514 行)

- FastAPI Router 而非獨立服務
- 支援多種外部訊號解析器:
  - `MktRecapParser` — 市場突發警報
  - `TradingViewParser` — 技術信號
  - `RssBridgeParser` — RSS 新聞
  - `FinnhubParser` — Finnhub 事件

---

## 待釐清事項 (Open Questions)

1. **Celery 遷移狀態**: `run_loop()` 已棄用並標記「任務遷移至 Celery」，但 `--mode scheduler` 仍使用 `schedule` 函式庫的 while 迴圈 — 這是過渡期還是 Celery 未完成？
2. **Worker Mode 實作狀態**: 需確認 `src/infrastructure/scheduler/job_worker.py` 是否已實作
3. **WebhookService 部署方式**: 作為 FastAPI Router 而非獨立服務 — 是掛在 MCP Server 還是 Dashboard Service 下？
4. **Notification microservice 獨立性**: 核心 `src/` 庫被複製進 Docker image，若核心庫變更，兩者需同步重構
5. **NotificationSettingsManager 的完整功能**: 是否覆蓋所有通道的 CRUD 操作？

---

## 相關鏈接 (Related Links)

- [全局知識圖譜](全局知識圖譜-Knowledge-Graph)
- [服務層主頁 (GBrain)](gbrain://pad-service-layer)
- [Scheduler + Notification KG (GBrain)](gbrain://pad-scheduler-notification-system)
- [哨兵與風控服務](01_System_Architecture/哨兵與風控服務-Sentinel-Risk-Services)
- [交易服務](01_System_Architecture/交易服務-Trading-Services)
- [Agent 骨架](Agent骨架-Agent-Skeleton)