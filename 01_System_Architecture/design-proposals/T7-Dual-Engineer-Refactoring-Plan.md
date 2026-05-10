# T7 — Dual Engineer 重構規劃

> **設計方案** | 2026-05-10 | Slot 2 (Design)

## 背景

`SystemEngineerAgent` 內部身兼兩種職責：

1. **Alpha Discovery**（`_run_alpha_discovery`）— 遺傳演算法產生交易因子，但 `CodeGenerator` 和 `BacktestRunner` 皆為 `random.uniform` stub
2. **Prompt Optimization**（`_run_prompt_optimization`）— 分析 CIO 報告，自動優化 Agent Prompt

此外，`engineer.py` 已是一個空的 backward-compat shim，僅 re-export `SystemEngineerAgent`。所有外部呼叫（`refinement.py`、`refinement_service.py`、`scheduler_service.py`、`factory.py`）都指向 `SystemEngineerAgent`。

## 實際問題

**目前並不存在兩個 Engineer 類別的重疊問題** — 只有一個 `SystemEngineerAgent` 類別承擔兩種職責。真正的問題是：

1. Alpha Discovery 的 `CodeGenerator` / `BacktestRunner` 是純 mock（`random.uniform`），無實際價值卻佔用代碼
2. Prompt Optimization 是真正的 LLM 驅動功能，有實際產出
3. 單一類別違反單一職責原則（SRP）

## 建議方案：拆分為兩個獨立 Agent

### 方案 A（推薦）：提取 PromptOptimizerAgent + 標記 AlphaDiscovery 為遺留

```python
# src/agents/prompt_optimizer_agent.py
class PromptOptimizerAgent(BaseAgent):
    """專注於 Prompt 優化，從 CIO 報告中提取回饋並自動調優 Agent Prompt"""
    # 提取自 SystemEngineerAgent._run_prompt_optimization + analyze_optimization_needs
    
# src/agents/system_engineer_agent.py — 保留但僅做 Alpha Discovery + @deprecated 標記
class SystemEngineerAgent(BaseAgent):
    """@deprecated: Alpha Discovery 功能為 mock stub，待真實實作後啟用"""
```

### 具體行動

| 步驟 | 內容 |
|------|------|
| 1 | 新增 `src/agents/prompt_optimizer_agent.py`，包含 `analyze_optimization_needs` + `_run_prompt_optimization` |
| 2 | `SystemEngineerAgent` 保留 Alpha Discovery 方法，加上 `@deprecated` decorator + warning log |
| 3 | `AgentFactory` (`factory.py`) 新增 `"prompt_optimizer"` 角色 → 返回 `PromptOptimizerAgent` |
| 4 | `refinement_service.py` / `scheduler_service.py` 改用 `PromptOptimizerAgent` |
| 5 | `engineer.py` shim 維持不變（繼續 re-export `SystemEngineerAgent` 以保持相容） |
| 6 | 在 Alpha Discovery 的 stub 上加 `TODO: Replace with real implementation (Issue #...)` |

### 不建議的方案

| 方案 | 原因 |
|------|------|
| 完全刪除 Alpha Discovery | 可能是未來 roadmap 的一部分，應保留骨架 |
| 維持現狀 | 違反 SRP，新開發者難以理解類別用途 |
| 合併為一個更大型類別 | 相反方向，會讓問題惡化 |

### 涉及檔案

| 檔案 | 變更類型 |
|------|---------|
| `src/agents/system_engineer_agent.py` | 保留 + @deprecated 標記 |
| `src/agents/prompt_optimizer_agent.py` | **新增** |
| `src/agents/factory.py` | 角色註冊 |
| `src/services/refinement_service.py` | 改用新 Agent |
| `src/services/scheduler_service.py` | 改用新 Agent |
| `src/agents/engineer.py` | 無變更（shim 保持相容） |

## 風險

- **低**: 所有現有 import 路徑維持不變（`engineer.py` shim 繼續存在）
- **低**: `refinement_service.py` 和 `scheduler_service.py` 僅需修改 import + role name
- **中**: 需確認 Factory 中 `"engineer"` / `"alpha_engineer"` role mapping 正確更新