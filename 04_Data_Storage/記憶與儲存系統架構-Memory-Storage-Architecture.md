# 記憶與儲存系統架構 (Memory & Storage System Architecture)

> **[繁體中文 (Traditional Chinese)](#zh) | [English](#en)**

### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-04-06 | v2.0 | **P2 重整合併**：將「記憶系統與Redis架構」、「數據與記憶核心架構」、「混合儲存架構」三份文件合併；移除所有 ORM/SQLite 歷史內容（已廢棄 v4.2），保留 v9.0 asyncpg + Phase 7 Cognitive Tier 規格。 | Antigravity |
| 2026-04-06 | v1.6 | Phase 7 認知治理：CognitiveMemoryManager、WAL Protocol、RiskConsistencyGuard | Antigravity |
| 2026-03-20 | v1.5 | Phase 5 重構：三層記憶介面、HybridMemoryAdapter | Antigravity |
| 2026-02-17 | v1.0 | Initial Release：PostgreSQL + pgvector | Neo |

---

<a id="zh"></a>

## 🇹🇼 記憶系統架構總覽 (Memory Architecture Overview)

v9.0 記憶系統由兩個維度組成：**技術儲存層（4 Tiers）** 與 **認知記憶層（Phase 7）**。

### 架構全景圖

```mermaid
graph TB
    subgraph "Cognitive Tier (Phase 7 — CognitiveMemoryManager)"
        WM["Working Memory<br/>(短期工作狀態, <4K tokens, ~24h)]]]]"]
        EM["Episodic Memory<br/>(情節記憶, 7-30天, 漸進壓縮)]]]]"]
        SM["Semantic Memory<br/>(語意知識, 永久, pgvector)]]]]"]
        RCG["RiskConsistencyGuard<br/>(跨週期觀點一致性驗證)]]]]"]
        WAL["WAL Protocol<br/>(Context Overflow Guard, >80% 觸發)]]]]"]
        MDS["MemoryDistillationService<br/>(ThreadPoolExecutor async bridge)]]]]"]
    end

    subgraph "Storage Tier (v5.0)"
        HOT["🚀 Hot — Redis<br/>ResponseCache, Session (TTL 24h-7d)]]]]"]
        WARM["🧠 Warm — PostgreSQL + pgvector<br/>RAG, Reranking, Preferences, cognitive_memories]]]]"]
        COLD["❄️ Cold — Raw Files / CSV<br/>Ingestion Sources]]]]"]
    end

    WM --> |壓縮 async bridge| MDS
    MDS --> |ThreadPoolExecutor| WARM
    SM --> WARM
    WAL --> |STATE.md flush| WARM
    RCG --> WARM
    HOT -.-> |Cache Miss| WARM
    WARM -.-> |Initial Ingest| COLD
```

---

## 1. 技術儲存層 (Storage Tier)

### 1.1 Hot Tier — Redis

| 項目 | 值 |
| :--- | :--- |
| **映像** | `redis:7-alpine` |
| **Port** | 6379 |
| **持久化** | RDB/AOF Enabled（Volume: `redis_data`）|
| **本地** | Docker Compose (`investment_advisor_redis`) |
| **生產** | Kubernetes (`k8s/redis-deployment.yaml`) |
| **TTL** | ResponseCache 24h；Session Context 7d |

### 1.2 Warm Tier — PostgreSQL + pgvector

主要資料表一覽：

| 資料表 | 用途 |
| :--- | :--- |
| `settings` | SettingsService 設定唯一儲存源 |
| `portfolios` / `positions` | 持倉實體，含 `unrealized_pnl` 內生計算 |
| `transactions` | 原始交易日誌（Single Source of Truth）|
| `cognitive_memories` | Phase 7 精煉後的 LTM（category, content, importance_score）|
| `channel_verifications` | LINE/Telegram OTP 頻道綁定流程 |
| `llm_usage_logs` | LLM API 呼叫成本追蹤（model, tokens, cost_usd）|

**向量搜尋**：Weighted Score Fusion `0.7 × Cosine + 0.3 × BM25`（捨棄 RRF，保留絕對信號梯度）

### 1.3 Cold Tier — Raw Files

策略模式攝取（Strategy Pattern）：`IngestorFactory` 根據券商（Robinhood、IBKR、eToro）動態調度攝取策略，將原始 CSV 轉化統一原子交易批次。

> [!IMPORTANT]
> **v4.2+ 強制規定：ORM 全面廢棄**
> SQLite 回退已移除。所有 Repository 使用 `AsyncBaseRepository` + asyncpg Raw SQL（`$1, $2`）。不再有 SQLAlchemy ORM 的 Session 管理。
> 參見 [設計模式全集 — Repository Pattern](設計模式全集-Design-Patterns-Compendium)。

---

## 2. 認知記憶層 (Cognitive Tier — Phase 7)

### 2.1 三層認知記憶

| 層次 | 容量 | 衰減 | 說明 |
| :--- | :--- | :--- | :--- |
| **Working Memory** | < 4K tokens | ~24h | 當前 Agent 工作狀態，Context Window 使用中 |
| **Episodic Memory** | 7-30 天 | 漸進壓縮 | 有時序的情節紀錄（交易決策、Agent 對話）|
| **Semantic Memory** | 永久 | 向量搜尋 | 主題/策略/知識的語意嵌入（pgvector）|

### 2.2 MemoryDistillationService — async Bridge

> [!WARNING]
> **禁止 `asyncio.to_thread`**（Python 3.9+ only）。改用 `ThreadPoolExecutor` 橋接：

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

### 2.3 WAL Protocol — Context Overflow Guard

**觸發條件**：Context Window 達模型上限 80% 或剩餘 < 4000 tokens。

```mermaid
sequenceDiagram
    participant GW as Workflow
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

### 2.4 RiskConsistencyGuard — 跨週期矛盾偵測

```python
# Phase 7 一致性驗證
class RiskConsistencyGuard:
    async def check(self, user_id: str, current_view: str, account_id: str) -> str | None:
        history = await self.memory_repo.get_recent_reports(user_id, "risk", limit=3)
        if self._detect_conflict(current_view, history):
            return f"⚠️ Consistency Warning: Previous view was {history[0].content[:100]}..."
        return None
```

**觸發流程**：每次 RiskAgent 運行前 → 檢索 3 天 Episodic 記憶 → 比對今日 vs 昨日觀點 → 若衝突注入警告，強制 Agent 解釋轉折

---

## 3. 領域模型 (Domain Models)

```mermaid
graph LR
    U["User Identity<br/>(LINE/Email)]]]]"] --> P(Portfolio)
    P --> |aggregates| POS(Positions)
    P --> |logs| TX(Transactions)
    TX -.-> |Single Source of Truth| POS
    SC["SecurityContext<br/>(Market/Tech/News)]]]]"] --> A{Agent Inference}
    POS --> A
```

- **User / UserIdentity**：多通路（LINE、Email）映射至唯一 UUID
- **Portfolio / Position**：持倉實體，具備內生 `unrealized_pnl` 計算
- **Transaction**：原始交易日誌，所有數據的真實來源
- **SecurityContext**：聚合市場數據、技術指標與財報，作為 Agent 推理上下文

---

## 4. 環境變數

| 變數 | 用途 | 必填 |
| :--- | :--- | :--- |
| `REDIS_URL` | `redis://redis:6379/0` | ❌（有 Redis 時才需）|
| `MEMORY_BACKEND` | `alchemy`（預設）或 `redis` | ❌ |
| `DB_URL` | PostgreSQL 連線 | ✅ |

---

<a id="en"></a>

## 🇺🇸 Memory & Storage System (v9.0 Summary)

### Storage Tiers

| Tier | Backend | TTL | Purpose |
|:---|:---|:---|:---|
| Hot | Redis 7 | 24h-7d | ResponseCache, session context |
| Warm | PostgreSQL + pgvector | Permanent | RAG, embeddings, cognitive_memories |
| Cold | CSV / raw files | n/a | Ingestion inputs |

### Cognitive Tier (Phase 7)

| Component | Purpose |
|:---|:---|
| `CognitiveMemoryManager` | 3-level cognitive memory (Working/Episodic/Semantic) |
| `MemoryDistillationService` | `ThreadPoolExecutor` bridge for async LLM in sync context |
| `WAL Protocol` | Pre-compaction flush to DB; truncate to 20% on context overflow |
| `RiskConsistencyGuard` | Cross-cycle consistency check; injects warnings on view reversal |

### Critical Rules

- ORM + SQLite fully removed since v4.2 — use `AsyncBaseRepository` + asyncpg
- `asyncio.to_thread` banned (Python 3.9+) — use `ThreadPoolExecutor` bridge
- All memory queries must include `account_id` for multi-tenant isolation

## 🔗 Bidirectional Links

- **Architecture**: [系統全景圖](系統全景圖-System-Landscape)
- **Design Patterns**: [設計模式全集](設計模式全集-Design-Patterns-Compendium)
- **Sentinel**: [哨兵與評議會架構](哨兵與評議會架構-Sentinel-Council-Architecture)
- **Data Model**: [資料與領域模型](資料與領域模型-Data-Domain-Models)
- **Repository**: [Repository層指南](Repository層指南-Repository-Layer-Guide)
- **Service Layer**: [服務層開發指南](服務層開發指南-Service-Layer-Blueprints)
- **Async Migration**: [非同步遷移筆記](非同步遷移筆記-Async-Migration-Guide)
