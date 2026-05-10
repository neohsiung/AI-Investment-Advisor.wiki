# T8 — CouncilService vs SwarmOrchestrator 整併方案

> **設計方案** | 2026-05-10 | Slot 2 (Design)

## 背景

兩者都負責多 Agent 協調，但分別進化自不同的代碼世代：

- **CouncilService** (`src/services/council_service.py`): 源自「委員會/議會」模式，強調 **辯論-共識** 流程
- **SwarmOrchestrator** (`src/agents/orchestration/swarm_orchestrator.py`): 源自 v7.0「3-Tier 並行」模式，強調 **分層並行 + 結果融合**

## 職責對比

| 面向 | CouncilService | SwarmOrchestrator |
|------|---------------|-------------------|
| **位置** | `src/services/` | `src/agents/orchestration/` |
| **核心模式** | 辯論式 → CIO 共識 | 3-Tier 並行 → 策略融合 |
| **LLM 調用** | 透過 `_call_agent_llm()` → `ResilientLLMPipeline` | 透過 `BaseAgent.run()` |
| **Map-Reduce** | 內建 `_run_map_reduce_portfolio()` | 內建 `map_reduce()`（泛型） |
| **記憶/向量** | `AlchemyVectorRepository`（經驗回放） | 無 |
| **路由策略** | `CouncilTierRouter` / `ITierRouter` 注入 | 無（直接 tier 參數） |
| **用戶焦點** | `UserFocusService` + `CompetitorService` | 無 |
| **結果融合** | CIO Agent 最終共識 | `fuse_results()` + 策略模式（weighted_vote / majority） |
| **子任務依賴** | 無 | `run_subtasks()` + 拓撲排序 |
| **性能追蹤** | 無 | `update_performance()` + Agent Repository |

## 重疊分析

**高度重疊的功能：**
1. **Map-Reduce 執行** — 兩者都有自己實作，但 CouncilService 是投資組合專用（holdings filtering + scout agents），SwarmOrchestrator 是泛型
2. **並行 Agent 調度** — 兩者都用 `asyncio.gather` 進行並行調用
3. **最終統整/融合** — CouncilService 用 CIO Agent，SwarmOrchestrator 用策略模式

**獨特功能（各自不可取代）：**
- CouncilService 獨有：經驗回放（VectorRepository）、用戶焦點注入、競爭者分析、辯論流程（多輪 stances + 結構化降溫規則）
- SwarmOrchestrator 獨有：3-Tier 權重融合策略、子任務拓撲排序依賴、Agent 性能權重追蹤、泛型 Map-Reduce（callable-based）

## 整併方案：保持分離 + 介面統一（推薦）

**不建議合併為一個類別**，因為兩者的使用場景差異太大：

- CouncilService = **高階投資決策流程**（辯論 + 共識 + 記憶回放）
- SwarmOrchestrator = **通用 Agent 調度引擎**（3-Tier 並行 + 策略融合）

### 建議：統一介面 + 明確職責邊界

```python
# 共同介面 (src/agents/orchestration/interfaces.py)
class IAgentOrchestrator(ABC):
    """共同的 Agent 編排介面"""
    async def run_session(self, task: str, context: Dict) -> Dict[str, Any]: ...
    async def map_reduce(self, items: List, map_func, reduce_func) -> str: ...
```

| 實作 | 用途 |
|------|------|
| `CouncilService(IAgentOrchestrator)` | 投資分析辯論、Portfolio map-reduce |
| `SwarmOrchestrator(IAgentOrchestrator)` | 通用 3-Tier 並行、子任務圖 |

### 具體行動項目

1. **建立介面** `src/agents/orchestration/interfaces.py` — `IAgentOrchestrator` 抽象類別
2. **CouncilService 加入介面繼承**（簽名相容，無需改內部邏輯）
3. **SwarmOrchestrator 加入介面繼承**（同上）
4. **CouncilService 移除重複的 map_reduce 邏輯** → 改呼叫 SwarmOrchestrator.map_reduce() 並以 callable 注入 CouncilService 專用流程
5. **CouncilAdapter 保持不變** — 它只是適配器

### 不建議的方案

| 方案 | 原因 |
|------|------|
| 完全合併成一個類別 | 兩者領域語意不同，合併會導致職責混亂、難以測試 |
| 刪除其中一個 | 兩者都有獨特功能，刪除會丟失核心能力 |
| CouncilService 繼承 SwarmOrchestrator | 語意不合理（議會不是一種 swarm） |

## Migration Plan

1. Phase 1: 建立 `IAgentOrchestrator` 介面 + 兩者實現它（無行為改變）
2. Phase 2: CouncilService 的 `_run_map_reduce_portfolio` 改為調用 SwarmOrchestrator 的泛型 map_reduce
3. Phase 3: 新增 `CouncilService.reduce_to_cio()` 共識方法，獨立於 map-reduce
4. Phase 4: 清理重複的 `asyncio.gather` 邏輯，共享並行執行工具函數