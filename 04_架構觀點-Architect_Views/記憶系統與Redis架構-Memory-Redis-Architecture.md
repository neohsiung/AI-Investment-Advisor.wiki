# 記憶系統與 Redis 架構 (Memory System & Redis Architecture)

### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-04-06 | v6.0 | **Phase 7 認知治理**：引入 `CognitiveMemoryManager` 三層認知記憶架構（Working/Episodic/Semantic）；`MemoryDistillationService` async bridge（ThreadPoolExecutor 模式）；WAL Protocol 防 Context Overflow；`RiskConsistencyGuard` 跨記憶週期一致性驗證；全系統記憶 async 遷移完成。 | Antigravity |
| 2026-03-20 | v5.0 | **Phase 5 重構**：三層記憶介面（`IWorkingMemory`/`ISessionStorage`/`ILongTermMemory`）+ `ThreeTierMemory` + `HybridMemoryAdapter`。 | Antigravity |
| 2026-02-21 | v4.6 | Unified version, confirmed PostgreSQL primary & AgentLLMProvider integration. | Neo |
| 2026-02-19 | v4.2 | Three-tier memory architecture (Hot/Warm/Cold) established. | Neo |

> **[繁體中文 (Traditional Chinese)](#zh) | [English](#en)**

---

<a id="zh"></a>

## 1. 概述 (Overview — v6.0 Cognitive)

v6.0 在 v5.0 的三層儲存架構（Hot/Warm/Cold）之上，新增了 **Phase 7 認知治理**的第四個維度：**認知層 (Cognitive Tier)**。系統現在維護三種平行的記憶形式：

| 記憶維度 | 組件 | 說明 |
| :--- | :--- | :--- |
| **儲存層 (Storage)** | Hot (Redis) / Warm (PostgreSQL) / Cold (Files) | 技術性快取與持久層 |
| **認知層 (Cognitive)** | CognitiveMemoryManager | Agent 的「大腦」：Working / Episodic / Semantic |

## 2. 架構設計 (Architecture Design)

### 2.1 四層記憶架構 (4-Tier Memory Architecture — v6.0)

```mermaid
graph TB
    subgraph "Cognitive Tier (Phase 7)"
        CM["CognitiveMemoryManager"]
        WM["Working Memory\n(短期工作狀態)"]
        EM["Episodic Memory\n(情節記憶，中期)"]
        SM["Semantic Memory\n(語意知識，長期 pgvector)"]
        MDS["MemoryDistillationService\n(async bridge)"]
        WAL["WAL Protocol\n(Context Overflow Guard)"]
    end

    subgraph "Storage Tier (v5.0)"
        HOT["🚀 Hot — Redis\nResponseCache, Session (TTL 24h-7d)"]
        WARM["🧠 Warm — PostgreSQL + pgvector\nRAG, Reranking, Preferences"]
        COLD["❄️ Cold — Raw Files / CSV\nIngestion Sources"]
    end

    CM --> WM & EM & SM
    WM -->|"壓縮 (async bridge)"| MDS
    MDS -->|ThreadPoolExecutor| WARM
    SM --> WARM
    WAL -->|"STATE.md flush"| WARM
    HOT -..->|Cache Miss| WARM
    WARM -..->|Initial Ingest| COLD
```

### 2.2 認知記憶管理器 (CognitiveMemoryManager — NEW v6.0)

**位置**: `src/services/cognitive_memory_manager.py`

三層認知記憶，模擬人類的短→中→長期記憶流：

| 層次 | 容量 | 衰減 | 說明 |
| :--- | :--- | :--- | :--- |
| **Working Memory** | < 4K tokens | ~24h | 當前 Agent 工作狀態，Context Window 使用中 |
| **Episodic Memory** | 7-30 天 | 漸進壓縮 | 有時序的情節紀錄（交易決策、Agent 對話） |
| **Semantic Memory** | 永久 | 向量搜尋 | 主題/策略/知識的語意嵌入（pgvector）|

### 2.3 async Bridge 模式 (ThreadPoolExecutor — Phase 7)

> [!IMPORTANT]
> **v8.x 禁止使用 `asyncio.to_thread`**（Python 3.9+ only）。`MemoryDistillationService` 改為 `ThreadPoolExecutor` 橋接，在 sync context 中安全調用 async `chat()`。

```python
# src/services/memory_distillation_service.py

class MemoryDistillationService:
    def distill(self, raw_memory: str) -> str:
        """在 sync context 中執行 async LLM 壓縮"""
        loop = asyncio.new_event_loop()
        executor = ThreadPoolExecutor(max_workers=1)
        
        async def _async_distill():
            return await self._llm_gateway.chat(
                messages=[{"role": "user", "content": raw_memory}]
            )
        
        future = executor.submit(asyncio.run, _async_distill())
        return future.result(timeout=30)
```

### 2.4 WAL Protocol (Context Overflow Guard)

**觸發條件**: Context Window 達模型上限 80% 或剩餘 < 4000 tokens。

```mermaid
sequenceDiagram
    participant GW as Gateway/Workflow
    participant CM as CognitiveMemoryManager
    participant WAL as WAL Protocol
    participant DB as PostgreSQL

    GW->>CM: 檢查 Context 使用量
    alt 接近上限 (>80%)
        CM->>WAL: 觸發靜默沖洗
        WAL->>DB: 儲存 STATE.md 快照
        WAL->>CM: 截斷歷史 (保留最近 20%)
        CM-->>GW: 回傳 NO_REPLY
    end
```

### 2.5 儲存層核心組件 (Storage Components — v5.0)

**MemoryService** (`src/services/memory_service.py`):
- 統一介面：`get_context`、`store_report`、`check_contradictions`
- 透過 `IMemoryRepository` 介面解耦（定義於 `src/domain/interfaces.py`）
- **Adaptive Compression**: 根據模型 Token 上限 20% 自動壓縮歷史

**HybridMemory** (`src/infrastructure/memory/memory_manager.py`):
- PostgreSQL + pgvector，支援向量嵌入搜尋與 FTS/BM25
- **Weighted Score Fusion**: `0.7 × Cosine + 0.3 × BM25`（捨棄 RRF，保留絕對信號梯度）

**MemoryFactory** (`src/services/memory_factory.py`):
- 透過 `MEMORY_BACKEND` 環境變數選擇：`alchemy`（預設）或 `redis`
- 不再支援 SQLite 切換（僅測試環境保留相容）

### 2.6 矛盾偵測 (Conflict Detection — Phase 7)

透過 `RiskConsistencyGuard` 在第一次使用 RiskAgent 之前：
1. 檢索最近 3 天歷史記憶（Episodic）
2. 比對今日觀點（Bearish/Bullish）vs 昨日
3. 若衝突 → 注入 `Consistency Warning`，強制 Agent 解釋轉折原因

```python
# Phase 7 RiskConsistencyGuard 整合模式
class RiskConsistencyGuard:
    async def check(self, user_id: str, current_view: str) -> Optional[str]:
        history = await self.memory_repo.get_recent_reports(user_id, "risk", limit=3)
        if self._detect_conflict(current_view, history):
            return f"⚠️ Consistency Warning: Previous view was {history[0].content[:100]}..."
        return None
```

## 3. 基礎設施 (Infrastructure)

### 3.1 Redis 部署

| 項目 | 值 |
| :--- | :--- |
| **映像** | `redis:7-alpine` |
| **Port** | 6379 |
| **持久化** | RDB/AOF Enabled（Volume: `redis_data`）|
| **本地** | Docker Compose (`investment_advisor_redis`) |
| **生產** | Kubernetes (`k8s/redis-deployment.yaml`) |

### 3.2 環境變數

| 變數 | 用途 | 必填 |
| :--- | :--- | :--- |
| `REDIS_URL` | `redis://redis:6379/0` | ❌（有 Redis 時才需要）|
| `MEMORY_BACKEND` | `alchemy`（預設）或 `redis` | ❌ |

---

<a id="en"></a>

## 🇺🇸 Memory System & Redis Architecture (v6.0)

### Overview

v6.0 extends the 3-tier storage architecture (Hot/Warm/Cold) with a **Phase 7 Cognitive Tier** managed by `CognitiveMemoryManager`. Three parallel memory forms:

| Layer | Components | Key Change |
|:---|:---|:---|
| Hot | Redis ResponseCache (24h-7d TTL) | Unchanged |
| Warm | PostgreSQL + pgvector (permanent) | + `RiskConsistencyGuard` queries |
| Cold | CSV / raw files | Unchanged |
| **Cognitive** | Working / Episodic / Semantic | **NEW v6.0 (Phase 7)** |

### Key v6.0 Additions

| Component | Purpose |
|:---|:---|
| `CognitiveMemoryManager` | 3-level cognitive memory (Working/Episodic/Semantic) |
| `MemoryDistillationService` | `ThreadPoolExecutor` bridge for async LLM in sync context (replaces `asyncio.to_thread`) |
| `WAL Protocol` | Pre-compaction flush to DB; truncate to 20% on context overflow |
| `RiskConsistencyGuard` | Cross-cycle consistency check; injects warnings on view reversal |

### Conflict Detection

Before every `RiskAgent` run: retrieves 3-day episodic history → detects Bearish/Bullish conflicts → injects `Consistency Warning` forcing Agent to explain the pivot.

### ThreadPoolExecutor Bridge (Python 3.11 Safe)

`asyncio.to_thread` removed (Python 3.9+); `MemoryDistillationService.distill()` uses `ThreadPoolExecutor.submit(asyncio.run, ...)` for safe sync→async bridging.

## 🔗 Bidirectional Links

- **Architecture**: [System Landscape](系統全景圖-System-Landscape)
- **Agent Protocol**: [Agent Swarm Protocol](代理人戰略協定-Agent-Swarm-Protocol)
- **Service Layer**: [Service Layer Blueprints](服務層開發指南-Service-Layer-Blueprints)
- **Repository Layer**: [Repository Layer Guide](Repository層指南-Repository-Layer-Guide)
- **Data Model**: [Data Domain Models](資料與領域模型-Data-Domain-Models)
