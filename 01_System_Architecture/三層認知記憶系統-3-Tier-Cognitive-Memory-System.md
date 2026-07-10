---
title: 三層認知記憶系統 (3-Tier Cognitive Memory System)
description: PAD 的 DIKW 蒸餾管線 — 感知緩衝 → 情節編碼 → 語意鞏固的 3+1 層記憶架構
tags: [pad, memory, infrastructure, cognitive]
---

# 三層認知記憶系統 (3-Tier Cognitive Memory System)

> PAD 的認知記憶系統模擬人類記憶的三層結構，結合 DIKW (Data→Information→Knowledge→Wisdom) 蒸餾管線。
> 支援跨通道上下文聚合、向量語意搜尋、與 Agent 自主反射。

---

## 架構總覽 (Architecture Overview)

```mermaid
graph TB
    subgraph "Tier 1: Working Memory (運作記憶)"
        WM[InMemoryWorkingMemory] --> MSG[Message History]
        WM --> SCR[Scratchpad / Key-Value]
    end

    subgraph "Tier 2: Session Storage (會話儲存)"
        SS[FileSessionStorage] -->|WAL| WAL[STATE.md]
        SS -->|Checkpoint| CP[CHECKPOINT_*.json]
    end

    subgraph "Tier 3: Long-Term Memory (長期記憶)"
        subgraph "pgvector"
            VM[memory_embeddings] -->|Cosine Similarity| Search[向量搜尋]
        end
        subgraph "CognitiveMemory DB"
            COG[cognitive_memories] -->|insight/conviction/lesson/summary| DIKW[DIKW 蒸餾]
        end
    end

    subgraph "Tier 3+: Wisdom (智慧金庫)"
        WV[WisdomVault] -->|Risk Profile| RP[risk_profile.md]
        WV -->|Market Patterns| MP[market_patterns.md]
        WV -->|Ticker Insights| TI[ticker_insights.md]
    end

    subgraph "Channel Memory (頻道記憶)"
        STM[RedisSTMStore] -->|Short-Term| RL[Redis List + TTL]
        CMM[ChannelMemoryManager] -->|Compaction| LTM[pgvector]
    end

    ThreeTierMemory --> WM
    ThreeTierMemory --> SS
    ThreeTierMemory --> VM
    ThreeTierMemory --> WV
    CMM --> STM
```

### DIKW 蒸餾管線

| Phase | 輸入 | 輸出 | 壓縮比 | LLM Tier | 觸發條件 |
|:---|:---|:---|:---:|:---|:---|
| **D→I (Data→Information)** | 20 raw messages | 1 structured episodic summary | ~20:1 | fast | 每滿 20 條訊息 |
| **I→K (Information→Knowledge)** | 50 episodes | 5-10 knowledge fragments | ~10:1 | smart | 每累積 50 個 Episode |
| **K→W (Knowledge→Wisdom)** | N knowledge fragments | 1 wisdom principle | ~5:1 | smart | 每累積 10 個 Knowledge |

---

## 核心元件 (Core Components)

### 基礎設施層 (`src/infrastructure/memory/`)

> [!NOTE]
> 以下為**新架構** — Clean Architecture 的領域介面 + 基礎設施轉接器模式。

| 檔案 | 行數 | 職責 |
|:---|:---:|:---|
| **three_tier_memory.py** | 307 | 領域介面 (`IWorkingMemory`, `ISessionStorage`, `ILongTermMemory`) + 門面 (`ThreeTierMemory`) + 轉接器 |
| **channel_memory_manager.py** | 494 | 頻道基於對話記憶：Redis STM 短期儲存 + pgvector LTM 長期壓縮 |
| **cognitive_memory.py** | 545 | DIKW 協調器 — STM→Episodic→Knowledge→Wisdom 管線 |
| **wisdom_vault.py** | 476 | 檔案式語意冷存儲 — YAML frontmatter + Markdown 主體 |
| **memory_manager.py** | 148 | HybridMemory — pgvector 統一記憶入口 |

### 服務層 (`src/services/`)

> [!NOTE]
> 以下為**舊架構** — 直接使用 Repository 的傳統 CRUD 服務，部分功能與架構層重疊。

| 檔案 | 行數 | 職責 |
|:---|:---:|:---|
| **cognitive_memory_manager.py** | 420 | 認知記憶 CRUD — DB 操作 + File fallback |
| **memory_service.py** | 121 | 適應性上下文檢索 (MemoryContext, 20% token limit) |
| **unified_memory_service.py** | 103 | 跨通道上下文聚合 (LINE + Telegram) |
| **memory_distillation_service.py** | 152 | 每日原始日誌 → 結構化記憶蒸餾 |
| **memory_factory.py** | 41 | 後端選擇工廠 (alchemy / redis) |
| **reflection_manager.py** | 118 | Agent 自主錯誤反射與自癒 |
| **llama_index_service.py** | - | 基於 LlamaIndex 的 RAG 檢索與外部知識庫文件索引服務 |


### 儲存庫層 (`src/repositories/`)

| 檔案 | 行數 | 職責 |
|:---|:---:|:---|
| **memory_repository.py** | 70 | `AlchemyMemoryRepository` — reports 表 CRUD |
| **redis_memory_repository.py** | 98 | `RedisMemoryRepository` — Redis 記憶 |
| **vector_repository.py** | 251 | `AlchemyVectorRepository` — pgvector 向量檢索 (memory_embeddings + council_minutes) |

### ORM 表 (`src/data/models.py`)

| 表 | 用途 |
|:---|:---|
| `memory_embeddings` | 統一向量記憶儲存 (pgvector) |
| `cognitive_memories` | 四類認知記憶: insight / conviction / lesson / summary |
| `council_minutes` | Agent 議會會議記錄 (含向量) |
| `investment_skills` | 學會的投資技能 (含版本) |

---

## 重要設計決策 (Key Design Decisions)

1. **Clean Architecture 介面**: `three_tier_memory.py` 定義 `IWorkingMemory`, `ISessionStorage`, `ILongTermMemory` 三個抽象介面，Concrete Adapter 在相同檔案實作。
2. **WAL 模式**: Agent 狀態透過 Write-Ahead Log (STATE.md) 持久化，支援上下文刷新後恢復。
3. **Redis 降級**: `RedisSTMStore` 在 Redis 不可用時自動降級為 in-process dict，不中斷服務。
4. **SQLite/PG 雙重相容**: `HybridMemory` 自動檢測資料庫類型，SQLite 使用 JSON 字串 / Keyword LIKE，PostgreSQL 使用 pgvector。
5. **DIKW 蒸餾分層**: 三階段蒸餾使用不同 LLM Tier (fast→smart)，平衡成本與品質。
6. **WisdomVault 檔案系統**: 智慧原則儲存為 YAML frontmatter Markdown 檔案，Agent 可直接讀取。

---

## 待釐清事項

1. **CognitiveMemoryManager 雙版本**: `src/infrastructure/memory/cognitive_memory.py` (新 DIKW 協調器) vs `src/services/cognitive_memory_manager.py` (舊 DB+File) — 遷移狀態不明？
2. **三種記憶入口**: `MemoryService`, `UnifiedMemoryService`, `ThreeTierMemory` 的職責邊界為何？
3. **Wisdom 雙路徑**: `ThreeTierMemory` 的選用 wisdom 參數 vs `CognitiveMemoryManager` (DIKW) 獨立管理 WisdomVault — 可能衝突？
4. **MemoryFactory vs ThreeTierMemory**: Factory 是傳統 CRUD 後端選擇，ThreeTierMemory 是 WAL-aware 新架構 — 未來是否統一？

---

> **版本歷史**: v1.0 (2026-05-05) — 初始建立，基於 P4.2 源碼掃描