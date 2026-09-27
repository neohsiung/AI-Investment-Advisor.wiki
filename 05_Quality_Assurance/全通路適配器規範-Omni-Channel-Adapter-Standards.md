# 全通路適配器規範 (Omni-Channel Adapter Standards)

### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-04-06 | v5.0 | **v8.x async 全落地**：`TelegramAdapter` HTML parse mode（避免 MarkdownV2 解析失敗）；`LineAdapter` Markdown strip；`EmailAdapter` aiosmtplib TLS/STARTTLS；`asyncio.gather` 強制並行；`InteractionService` 全局回覆匹配（approval → verification fallback）；`X-API-Key` 通知 API 認證；`SecretRedactor` 管道憑證脫敏；`InterestBasedFilter` 通知類型過濾；`WebhookService` 動態 `account_id` 路由。 | Antigravity |
| 2026-03-07 | v4.6 | **Bidirectional Interaction**: 引入 `BaseChannelAdapter` 統一回呼機制，支援委派至 `VerificationService`。 | Antigravity |
| 2026-02-20 | v4.5 | Document audit and history alignment | Neo |

---

## 1. 設計哲學 (Design Philosophy)

**適配器模式 (Adapter Pattern)**：將核心業務邏輯（`SentinelService`/`WorkflowService`）與通訊平台（LINE, Telegram, Email, Web, Slack）完全解耦。

核心目標：
- **穩定內核**: 核心服務不感知具體 API 格式或協議。
- **熱插拔管道**: 新增通知渠道只需實作介面，無需改動核心。
- **並行發送**: `asyncio.gather` 同時推送至所有啟用管道。
- **全局回覆匹配**: `InteractionService` 統一處理所有管道的使用者回覆。

## 2. 架構核心 (Core Architecture — v5.0)

```mermaid
graph TB
    Core["WorkflowService / SentinelService\n(async)]]]]"] --> NS["NotificationService\n(asyncio.gather)]]]]"]
    NS --> Filter["InterestBasedFilter\n(skip if category not enabled)]]]]"]
    Filter --> CF["ChannelFactory]]]]"]
    CF --> LINE["LineAdapter\n(strip Markdown **→ plain text)]]]]"]
    CF --> TG["TelegramAdapter\n(HTML parse mode)]]]]"]
    CF --> EMAIL["EmailAdapter\n(aiosmtplib async)]]]]"]
    CF --> WEB["WebAdapter\n(event_logs DB)]]]]"]
    CF --> SLACK["SlackAdapter\n(httpx async)]]]]"]

    TGIn["Telegram/LINE 使用者回覆]]]]"] --> IS["InteractionService]]]]"]
    IS -->|"1. 檢查 pending approval"| ATS["AutoTradingService]]]]"]
    IS -->|"2. fallback"| VS["VerificationService]]]]"]
```

### 介面定義 (IChannelAdapter)

```python
class IChannelAdapter(ABC):
    @abstractmethod
    async def send_alert(
        self,
        user_id: str,
        title: str,
        content: str,
        actions: List[Dict[str, str]] = None,
        **kwargs
    ) -> bool:
        """非同步發送警報，支援 UUID 身分解析"""
        pass
    
    @abstractmethod
    async def send_interactive(
        self,
        user_id: str,
        message: str,
        buttons: List[Dict]
    ) -> bool:
        """發送含操作按鈕的互動訊息（審批請求）"""
        pass
```

### 統一基底類別 (`BaseChannelAdapter`)

繼承自 `src.infrastructure.channels.base_adapter.BaseChannelAdapter`：

- **回呼機制**: `on_text_response(user_id, text)` 觸發 `InteractionService`。
- **憑證讀取**: 從 `SettingsService.get(user_id, "notification_{channel}_token")` 讀取（不讀 env var）。
- **日誌脫敏**: 輸出前通過 `SecretRedactor.redact()` 過濾。

## 3. 現有管道實作 (Implementations — v5.0)

| 管道 | 類別 | 格式處理 | 狀態 |
| :--- | :--- | :--- | :--- |
| **LINE** | `LineBotAdapter` | Strip `**`/`__`（Flex Message 不支援 Markdown）| ✅ Async |
| **Telegram** | `TelegramAdapter` | `**text**` → `<b>text</b>`（HTML parse mode，避免 MarkdownV2 特殊字符崩潰）| ✅ Async (v8.x 修復) |
| **Email** | `EmailAdapter` | Markdown → HTML 轉換；`aiosmtplib` 支援 TLS(465)/STARTTLS(587) | ✅ Async |
| **Web** | `WebAdapter` | 寫入 `event_logs` 資料表 | ✅ Async |
| **Slack** | `SlackAdapter` | `httpx` 非同步推播 | ✅ Async |

### Telegram async handler 修復 (v8.x)

> [!IMPORTANT]
> **v8.x 關鍵修復**: Telegram handler 舊版使用同步調用 LLM gateway，導致憑證讀取失敗（config mismatch 404）。已全面改為 `async def` + `await`。

```python
# ✅ v5.0 正確模式
class TelegramAdapter(BaseChannelAdapter):
    async def handle_update(self, update: dict):
        user_id = await self._resolve_user_id(update)
        response = await self.interaction_service.handle_reply(
            user_id, update["message"]["text"], channel="telegram"
        )
        await self._send_html(user_id, response)
```

## 4. InterestBasedFilter — 興趣過濾器

| 條件 | 結果 |
| :--- | :--- |
| `category == "system"` | 永遠發送（核心警報） |
| 無 `SettingsService` | 永遠發送（Fallback）|
| 使用者設定包含 category | 發送 |
| 否則 | 過濾跳過 |

**設定鍵格式**: `channel_{adapter_type}_interests`（e.g., `channel_line_interests = "sentinel,approval"`）

## 5. InteractionService 全局回覆匹配 (v5.0)

```python
# ✅ 全局匹配：先審批，後驗證
async def handle_reply(self, user_id: str, text: str, channel: str):
    # 1. 檢查是否為待審批交易回覆
    if pending := await self.approval_repo.get_pending(user_id):
        if self._is_approval(text):
            return await self._process_approval(pending, text)
    # 2. fallback → VerificationService（全通道）
    return await self.verification_service.verify_any_reply(user_id, text)
```

## 6. 最佳實踐 (Best Practices — v5.0)

1. **強制非同步並行**: `notify_all()` 中使用 `asyncio.gather(*[a.send_alert(...) for a in adapters])`，嚴禁同步迴圈。
2. **身分解析**: 核心服務僅傳入 UUID；`NotificationService._resolve_channel_id()` 轉換為管道 ID。
3. **Markdown 降級**: `content` 使用標準 Markdown，各適配器自行降級（LINE → plain, Telegram → HTML, Email → HTML）。
4. **憑證正確來源**: 從 `SettingsService` 讀取 token，不讀 env var（env leak bug 根源）。
5. **雙向應答**: 適配器捕獲使用者輸入 → `InteractionService.handle_reply()` → 匹配 approval 或 verification。
6. **行動按鈕 (actions)**: 格式 `[{"label": "執行", "data": "approve"}]`；各適配器轉化為按鈕/連結。

## 7. 擴充指引 (How to Add a Channel)

1. `src/infrastructure/channels/` 建立新適配器。
2. 繼承 `BaseChannelAdapter`，實作 `send_alert()` 與 `handle_update()`。
3. 在 `ChannelFactory.create_adapters()` 根據配置實例化。
4. 新增對應設定鍵至 `Settings > 通道管理` UI Tab。

---

## 🔗 Bidirectional Links

- **User Guide**: [互動頻道設定](互動頻道設定-Channel-Setup)
- **Notification Architecture**: [通知微服務架構](排程與通知系統-Scheduler-Notification)
- **Service Layer**: [Service Layer Blueprints](服務層開發指南-Service-Layer-Blueprints)
- **Agent Mesh**: [底層通信協議](智能體調度與通訊規範-Agentic-Orchestration-Specs)
- **Testing**: [Testing & External Services](測試與外部服務整合-Testing-External-Services)
