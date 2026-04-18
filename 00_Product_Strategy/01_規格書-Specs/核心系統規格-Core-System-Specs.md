# 核心系統規格 (Core System Specifications)

### 版本紀錄 (Version History)
| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-04-06 | v6.0 | **v8.x / v9.0 全面更新**：Agent 數量增至 11；全系統非同步化（964 tests/0 failures）；Phase 7 認知治理；`ActionExtractorAgent` 落地；`ITierRouter` + `BudgetAwareModelRouter` infra 遷移；Sentinel v5.4；Futu 移除；Python 3.11 Only；36 安全警報修復；`CognitiveMemoryManager` 引入。 | Antigravity |
| 2026-02-27 | v5.0 | Dynamic Execution Thresholds, 1-10 Confidence Scoring, English Thinking/TC Output. | Antigravity |
| 2026-02-16 | v3.8 | Sentinel Refinement (Deduplication, Buffering) & Channel Verification. | Neo |
| 2026-02-15 | v3.7 | Multi-Tier Agent Architecture (Fast/Smart/Advanced) & Omni-Channel Adapters. | Neo |
| 2026-01-01 | v3.1 | Initial spec with Agent Mesh & Hybrid Engine. | Neo |

> **[繁體中文 (Traditional Chinese)](#zh) | [English](#en)**

---

<a id="zh"></a>

## 🇹🇼 核心系統規格書 (v6.0 — Async-First)

本文件依據 [文件框架定義](文件框架定義-Document-Frameworks) 編寫，反映系統截至 v9.0 最新實作狀態。

### 1. 問題與目標 (Problem & Goals)

**核心痛點**:
1. 傳統投資者面臨海量數據卻難以轉化為有效決策。
2. 財務系統常因「AI 幻覺」導致數據計算錯誤，引發資產風險（如槓桿過高）。
3. 缺乏統一「全局視角」將總經、基本面、技術面與情緒面有機結合。
4. 跨券商帳戶無法統一管理，風控分散。

**業務目標 (Business Goals)**:
- 建立一套 **0% 幻覺風險** 的確定性計算引擎。
- 透過 **ITierRouter** 在節省 Token 的同時維持分析品質（Nano→Fast→Smart→Advanced）。
- 實現 **24/7 自動監控** (Sentinel v5.4) 與 **多角度評議** (Council async)。
- 統一管理多券商 (Etoro / IBKR) 資產與風控。*[Futu 已於 v5.x 移除]*

### 1.1 最終系統效益與成果預期 (Expected Outcomes)

- **商業價值**: 打造一體化的量化策略智庫，將散戶投資人武裝至專業對沖基金等級的 Alpha 擷取能力與絕對防禦（最大回撤控制 <10%）。
- **性能指標**: 透過 4-Tier ITierRouter 架構，達到 100% 錯誤路徑處理與 0 幻覺數學運算，警報觸發至對沖執行延遲 <30 秒。
- **v8.x 里程碑**: 964 tests / 0 failures；覆蓋率 ≥ 65%；36 CodeQL 警報歸零。

---

### 2. 功能描述 (Features & Functionality)

#### 2.1 多專家代理集群 (Agent Swarm — v6.0, 11 Roles)

系統採用 **Role × Multi-Tier Agent** 非同步架構，由 **11 個專業 Agent** 與 1 個評議會組成。所有 `run()` 均為 `async def`，透過 `asyncio.gather` 實現真並行。

**4-Tier 定義 (ITierRouter — v9.0)**:
- **Nano (反射)**: 純分類/萃取任務，最低成本。e.g., `gpt-4o-mini`
- **Fast (快思)**: 高速初篩，情緒摘要。e.g., `gemini-flash-2.0`
- **Smart (慢想)**: 標準分析，多模態理解。e.g., `gemini-pro-1.5`
- **Advanced (深思)**: 深度推理，CoT，最終裁決。e.g., `claude-3-5-sonnet`

**Agent 角色清單 (11 Roles)**:

| Agent | 類別 | 核心職責 | v6.0 異動 |
| :--- | :--- | :--- | :--- |
| `CIOAgent` | 決策層 | 最終投資裁決、權重分配、交叉驗證 | Advanced Tier；async |
| `FundamentalAgent` | 研究層 | 財報分析、估值建模 (DCF/PE) | Smart Tier；async |
| `MomentumAgent` | 研究層 | 技術指標 (RSI/MACD/均線)、趨勢辨識 | Smart Tier；async |
| `MacroAgent` | 研究層 | 總經數據 (FRED)、聯準會政策、殖利率曲線 | Smart Tier；async |
| `SentimentAgent` | 研究層 | 新聞情緒 (Tavily)、社群輿情分析 | Fast Tier；async |
| `RiskAgent` | 風控層 | 持倉風險，`RiskConsistencyGuard` (Phase 7) | Smart Tier；async |
| `ThematicAgent` | 研究層 | 主題最佳化，供應鏈知識圖譜動態更新 | Smart Tier；async |
| `NarrativeDriftAgent` | 審計層 | System 2 Auditor，敘事偏離計算與修正 | Fast Tier (⬇️ v9.0) |
| `SystemEngineerAgent` | 演化層 | 自動重寫 Prompt、績效反省與策略優化 | Smart Tier；async |
| `ActionExtractorAgent` | 翻譯層 | **[NEW v6.0]** 解析評議文本 → 結構化 JSON 交易指令 | Nano Tier |
| `CouncilAgentAdapter` | 仲裁層 | 碎形辯論 (Fractal Debate)，完整 async | Fast→Advanced |

#### 2.2 全非同步專家協作時序圖 (v6.0 Async Workflow)

```mermaid
sequenceDiagram
    participant User
    participant WF as WorkflowService (async)
    participant CIO as CIO Agent (async)
    participant Swarm as "Research Swarm<br/>(asyncio.gather)"
    participant MDS as MarketDataService
    participant ACT as ActionExtractorAgent

    User->>WF: "提交分析請求"
    WF->>MDS: 獲取基礎數據與持倉
    MDS-->>WF: 交易歷史 + 報價
    par 非同步並行研究
        WF->>Swarm: asyncio.gather(dispatch all)
        Swarm->>Swarm: 各 Agent 獨立 async run()
    end
    Swarm-->>CIO: 返回分項報告 (Markdown)
    CIO->>CIO: 交叉驗證 + ITierRouter 路由
    CIO-->>ACT: 最終 CIO 建議文本
    ACT->>ACT: 解析 → JSON 交易指令
    ACT-->>WF: 結構化下單指令
    WF-->>User: 最終報告 + 交易提案
```

#### 2.3 混合計算引擎 (Hybrid Engine — v6.0)

- **確定性計算 (0% 幻覺)**: 數值計算皆由 Python 統計模組執行。
- **LLM 推論 (async)**: 僅用於非數值「判斷」任務；全面 `async def chat()`。
- **A2A 思維鏈**: `asyncio.gather` 並行推理，CIO 整合加權判斷。
- **雙語處理規範**: 所有 Agent 執行 **English Thinking**，最終輸出**繁體中文**。
- **1-10 信心評分系統**:
  - 分數 > `auto_trade_threshold` → 自動執行（`AutomatedTradingService`）
  - 分數 ≤ 門檻 → 觸發互動式審核（LINE/Telegram Challenge-Response）
- **證據導向退場**: 僅在「買入理由消失」時觸發 SELL。

#### 2.4 多券商架構 (Multi-Broker — v6.0)

- **IBroker 介面**: 標準化抽象層。
- **BrokerFactory**: 依設定動態切換。*Futu 已移除 (v5.x)*
- **EtoroService**: 動態標的解析；現金同步修復；單元感知去重。
- **AutomatedTradingService**: Pending Orders Guard；Position Sizing Guard；Post-Trade Sync。

#### 2.5 哨兵與評議會 (Sentinel & Council — v5.4 / async)

**SentinelService v5.4** — 7×24 市場事件監聽:
- **P1–P5 智慧分流**: `SentinelAgent` 作為入口分類器評估優先級。
- **ActionExtractorAgent 整合**: 解析事件文本 → 結構化 JSON 觸發指令。
- **日誌脫敏**: `redact_secrets()` 自動遮蔽 Trace ID 與敏感 Ticker。
- **智能去重**: Content Signature 抑制重複警報。
- **緩衝機制**: 聚合高頻訊號為單一 Cycle 報告。

**CouncilService (async)** — 碎形辯論:
- `CouncilAgentAdapter.run()` 完整 `async def`。
- `CouncilTierRouter` 實作 `ITierRouter.select_tier(context)` 情境感知路由。
- 測試全面遷移至 `@pytest.mark.asyncio` + `AsyncMock`。

#### 2.6 三層記憶系統 (3-Tier Memory — Phase 7)

- **CognitiveMemoryManager**: 工作記憶（短期）→ 情節記憶（中期）→ 語意記憶（長期 pgvector）三層管理。
- **MemoryDistillationService**: 透過 `ThreadPoolExecutor` bridge async `chat()` 於 sync context 中執行記憶壓縮。
- **WAL Protocol**: 觸發 `_perform_silent_flush` 保存 `STATE.md`，截斷歷史防止 Context Overflow。

#### 2.7 混合儲存架構 (Hybrid Strategy)

- **Raw SQL (強制)**: 交易數據、向量搜尋 (`AlchemyVectorRepository`)；嚴格參數化查詢 (防 SQL Injection)。
- **ORM (可選)**: 管理類實體 (UserSettings) 提升維護性。
- **多租戶隔離**: 所有查詢含 `account_id`；`daily_snapshots` PK 含 `account_id`。
- **PostgreSQL (pgvector)**: v4.0+ 唯一資料庫，支援向量運算與高精度計算。

#### 2.8 通道驗證與適配器 (Channel Verification — v5.x+)

- **全通路適配器**: LINE / Telegram / Email，實作 `IChannelAdapter` 標準介面。
- **Challenge-Response 驗證**: `VerificationService` 非同步驗證碼，全局回覆匹配。
- **WebhookService**: `X-API-Key` header 認證標準化；SHA256 簽名驗證。

#### 2.9 Phase 7 認知治理 (Cognitive Governance)

| 組件 | 功能 | 狀態 |
| :--- | :--- | :--- |
| `RiskConsistencyGuard` | 跨週期 Risk Agent 一致性驗證 | ✅ 生產就緒 |
| `Fail-Safe Diagnostics` | 增強根因定位（traceback + context logging） | ✅ 生產就緒 |
| `Trade Approval Flow` | AsyncMock 正確執行，無未 await 協程 | ✅ CI 穩定 |
| `ThreadPoolExecutor Bridge` | 替代 `asyncio.to_thread`（Py 3.8 兼容移除） | ✅ 已修復 |

---

### 3. 用戶體驗 (UX & User Stories)

- **總覽 (Overview)**: 實時 NLV、Cash、Leverage 監控（Next.js TypeScript Dashboard）。
- **資料管理**: 原子化 (Atomic) 交易寫入與 CSV 匯入。
- **顧問對話**: 自然語言驅動的 Async Agent Swarm 協作分析。
- **B2C SaaS**: `account_id` 多租戶隔離；BillingService 追蹤 LLM 成本。

### 4. 成功指標 (Success Metrics — v9.0)

| 指標 | 目標 | 當前狀態 |
| :--- | :--- | :--- |
| **計算幻覺率** | 0% | ✅ 0% |
| **測試通過率** | 100% | ✅ 964/964 |
| **測試覆蓋率** | ≥ 65% | ✅ ≥ 65% |
| **主動警報延遲** | < 2 分鐘 | ✅ < 30s |
| **安全警報數** | 0 Active | ✅ 36 resolved |
| **Python 版本** | 3.11 | ✅ 3.11 only |

---

<a id="en"></a>

## 🇺🇸 Core System Specifications (v6.0)

### 1. Problem & Goals

Providing a **0% hallucination** deterministic engine with unified multi-broker risk management, fully async Agent Swarm analytics, and Phase 7 Cognitive Governance.

### 2. Key v6.0 / v8.x / v9.0 Changes

| Component | Change |
|:---|:---|
| Agent Roles | 9 → **11** (added `ActionExtractorAgent`, formalized `NarrativeDriftAgent`) |
| All Agents | `run()` now `async def`; full `asyncio.gather` dispatch |
| LLM Routing | `ITierRouter` Strategy Pattern; `BudgetAwareModelRouter` moved to `src/infrastructure/llm/` |
| Sentinel | v5.4: `ActionExtractorAgent` integration; P1-P5 dispatch; log redaction |
| Memory | `CognitiveMemoryManager` (3-tier); `MemoryDistillationService` async bridge |
| Security | 36 CodeQL alerts resolved; `SecretRedactor`; `X-API-Key` standardized |
| Futu | **Removed** (v5.x); IBKR skeleton retained as planned |
| CI | Python 3.11 only; 964 tests / 0 failures |

### 3. Features

- **Agent Swarm (11 roles)**: Fully async; `asyncio.gather` parallel dispatch; `ActionExtractorAgent` converts unstructured text → structured trade JSON.
- **4-Tier ITierRouter**: Nano/Fast/Smart/Advanced; pluggable `ITierRouter` interface; `CouncilTierRouter` context-aware routing.
- **Phase 7 Cognitive Governance**: `RiskConsistencyGuard`, Fail-Safe Diagnostics, async Trade Approval Flow.
- **Hybrid Strategy Persistence**: Raw SQL for transactions (anti-injection); `account_id` multi-tenant isolation.
- **Sentinel v5.4 & Council (async)**: Real-time deduplication + Fractal Debate, both fully async.
- **B2C SaaS**: `BillingService`, multi-tenant `account_id`, `WebhookService` dynamic routing.

### 4. Success Metrics

- **Calculation Hallucination**: 0%
- **Test Pass Rate**: 964/964 (v8.x)
- **Test Coverage**: ≥ 65% (CI enforced)
- **P95 Alert Latency**: < 30s
- **Security Alerts**: 0 active

## 🔗 Bidirectional Links

- **Architecture**: [System Landscape](系統全景圖-System-Landscape)
- **Agent Swarm**: [Agent Swarm Protocol](代理人戰略協定-Agent-Swarm-Protocol)
- **LLM Routing**: [LLM Cost Tracking & Model Tiering](LLM成本追蹤與模型分層-LLM-Cost-Tracking)
- **Service Layer**: [Service Layer Blueprints](服務層開發指南-Service-Layer-Blueprints)
- **Database**: [Database Standards](資料庫設計與代碼規範-Database-Git-Standards)
- **Environment**: [Environment Setup](環境設定與本地開發-Environment-Local-Dev)
- **Roadmap**: [Evolutionary Roadmap](產品演進藍圖-Evolutionary-Roadmap)
- **Security**: [Security and Base Image Standard](資安管理與基礎映像檔規範-Security-and-Base-Image-Standard)
