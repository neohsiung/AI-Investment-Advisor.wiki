# 樣板方法模式 (Template Method Pattern)

### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-04-06 | v5.0 | **v8.x async 更新**：`BaseWorkflow.run()` 全面改為 `async def`；`user_id` + `account_id` 必須傳入一層；`synthesize_results()` 掌管 Progressive Debate 與 Map-Reduce；`ActionExtractorAgent` 平行撷取使用 `asyncio.gather`。 | Antigravity |
| 2026-02-20 | v4.5 | Document audit and history alignment | Neo |

> **[繁體中文 (Traditional Chinese)](#zh) | [English](#en)**

---

<a id="zh"></a>

## 🇹🇼 樣板方法 (Behavioral Pattern — v5.0 Async)

本手冊依據 [文件框架定義](文件框架定義-Document-Frameworks) 編寫，闡述如何透過 Template Method 統一 Daily / Weekly / Monthly 工作流的演算法骨架。

### 1. 願景與設計動機 (Problem & Goals - ADR-005)

- **挑戰**: DailyWorkflow 與 WeeklyWorkflow 存在 >60% 的重複程式碼（初始化、報告發送、日誌記錄等）。
- **決策**: 在 `BaseWorkflow` 中定義 `async run()` 方法作為樣板。
- **目標**: 確保所有非同步任務具備一致的 [可觀測性與錯誤處理機制](測試與外部服務整合-Testing-External-Services)。

### 2. 情境對比 (Good vs. Bad)

````carousel
```python
# ❌ Before: 邏輯複製 + 同步阻塞 (Code Cloning)
class DailyWorkflow:
    def run(self):
        # 初始化、資料抓取、報告發送 (與 Weekly 重複)
        pass
```
<!-- slide -->
```python
# ✅ After: 非同步樣板繼承 (詳見 src/services/workflow_service.py)
class BaseWorkflow:
    async def run(self, user_id: str, account_id: str) -> dict:
        """Async template: prepare → execute → synthesize → report"""
        ctx = await self.prepare(user_id, account_id)
        raw = await self.execute_specific(ctx)      # 子類別實作
        synthesis = await self.synthesize_results(ctx, raw)  # e.g. Progressive Debate
        return await self.report(ctx, synthesis)

    async def _assemble_integrated_report(self, cio_output, debate_transcript, agent):
        # 統一處理 Map-Reduce / 辯論注入邏輯
        pass
```
<!-- slide -->
> [!IMPORTANT]
> **v5.0 Async 強制要求**:
> 任何新的工作流（如每月報告）必須繼承 `BaseWorkflow`，且 `run()` **必須為 `async def`**，以確保：
> 1. `user_id` + `account_id` 從入口邊界傳入，不在內部從 env 或 global state 讀取。
> 2. 日誌與錯誤處理一致性（`@trace_external_call` 標記所有外部 API 調用）。
> 3. `_assemble_integrated_report` 植入詳細的 Map-Reduce 或辯論過程。
````

### 3. 非功能性要求 (Workflow NFR — v5.0)

- **彈性 (Resilience)**: 核心樣板必須包含 Retry 機制，詳見 [底層通信協議](底層通信協議-Agent-Mesh-Protocols)。
- **可觀測性 (Observability)**: 每個樣板步驟必須自動產生結構化日誌（Trace ID 流轉）。
- **多租戶 (Multi-tenancy)**: `user_id` + `account_id` 必須是所有子類別 `run()` 的必填參數。
- **SettingsService**: 工作流設定（排程頻率、模型選擇）必須從 `SettingsService` 讀取，不從 env。

---

<a id="en"></a>

## 🇺🇸 Template Method Pattern (v5.0)

### Key v5.0 Changes

- `BaseWorkflow.run()` is now `async def run(self, user_id: str, account_id: str)`
- `synthesize_results()` abstract method handles Progressive Debate & Map-Reduce
- `ActionExtractorAgent` parallel extraction via `asyncio.gather`
- `SettingsService` for all workflow config (not env vars)

### 1. Vision & Goals (ADR-005)
Standardize the "skeleton" of automated workflows while allowing Daily/Weekly variations in analysis logic.

### 2. Good vs. Bad Comparison
- **Bad**: Cloning boilerplate code across multiple workflow scripts, leading to maintenance debt.
- **Good**: Inheriting from `BaseWorkflow` ensures all tasks share the same robust async error-handling and telemetry.

### 3. Workflow NFR
- **Async-First**: All `run()` methods must be `async def`.
- **Reliability**: Auto-retry logic embedded in the base template.
- **Telemetry**: Mandatory step-level logging for all subclasses.
- **Tenant isolation**: `user_id` + `account_id` required in all `run()` signatures.

## 🔗 Bidirectional Links

- **Agent Protocol**: [代理人戰略協定-Agent-Swarm-Protocol]
- **PM Specs**: [核心系統規格-Core-System-Specs]
- **Dev Guide**: [環境設定與本地開發-Environment-Local-Dev]
- **Service Layer**: [服務層開發指南-Service-Layer-Blueprints]
