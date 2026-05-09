---
title: Agent 骨架 — BaseAgent + Factory
description: PAD Agent 層的基礎骨架介紹 — 包含 BaseAgent 抽象類別、AgentFactory 工廠模式、AgentLoop ReAct 迴圈、ContextAssembler 上下文組裝引擎、WAL Protocol 上下文視窗管理
tags: [pad, agent-layer, architecture]
created: 2026-05-04
updated: 2026-05-04
---

# Agent 骨架 (Agent Skeleton — BaseAgent + Factory)

> 本文件說明 PAD 系統中所有 Agent 的共同基礎架構。

## 架構概覽 (Architecture Overview)

```mermaid
graph BT
    subgraph "Agent Runtime"
        BA[BaseAgent] -->|繼承| FA[AgentFactory]
        FA -->|創建| CI[CIO Agent]
        FA -->|創建| AN[Analysis Agents]
        FA -->|創建| SN[Sentinel/Sensory]
        FA -->|創建| ENG[Engineer Agent]
        FA -->|創建| EV[Evaluator Agent]
        FA -->|創建| CV[Conversation Agent]
    end
    
    subgraph "Composition Components"
        BA --> AL[AgentLoop - ReAct]
        BA --> CA[ContextAssembler]
        BA --> WAL[WAL Protocol]
        BA --> LG[LLM Gateway]
        BA --> SC[SkillLoader]
        BA --> COG[CognitiveMemory]
    end
    
    subgraph "Support System"
        PE[Persona System]
        MS[MCP Tool Server]
        WM[Workspace Manager]
    end
    
    BA --> PE
    BA --> MS
    BA --> WM
```

## BaseAgent (基礎智慧體)

所有 PAD Agent 的抽象基礎類別 (`src/agents/base_agent.py`, ~658 行)。

### 核心特性

- **LLM Gateway 注入** — 透過 ILLMGateway 介面委派 LLM 呼叫，支援 Retry + Logging 裝飾鏈
- **ResponseCache** — 相同 prompt 自動回傳快取結果
- **State Freshness Check** — 避免重複執行相同輸入
- **Agent Mesh** — Agent 間可互相通訊 (`call_agent`, `call_swarm`)
- **Workspace 系統** — 每個 Agent 有專屬工作目錄

### 關鍵方法

| 方法 | 說明 |
|---|---|
| `call_llm(messages)` | 統一 LLM 調用入口 |
| `stream_llm(messages)` | 串流版 LLM 調用 |
| `run(context)` | 抽象方法，子類別須實作 |
| `run_tool_loop(context)` | ReAct 風格工具迴圈 |
| `call_agent(agent_name, msg)` | Agent 間通訊 |
| `call_swarm(agents, msg)` | 平行廣播 |
| `render_system_prompt(ctx)` | 組裝提示詞 |
| `check_freshness(context)` | 狀態新鮮度檢查 |

## AgentFactory (Agent 工廠)

集中管理所有 Agent 實例化 (`src/agents/factory.py`, ~206 行)。

### 支援的 Agent 類型

```
create_agent() — 路由入口
├── momentum  → MomentumSwarm
├── fundamental → FundamentalSwarm
├── sentiment → SentimentSwarm
├── macro     → MacroAgent
├── cio       → CIOAgent
├── engineer  → SystemEngineerAgent
├── risk      → RiskAgent
├── thematic  → ThematicAgent
├── sentinel  → SentinelAgent
└── conversation → CIOAgent (mode=daily)
```

### 設計要點

- **強制 multi-tenant**: 所有方法要求 `user_id`
- **選擇性 DSPy**: 若 DB 中有 API Key 則自動配置 DSPy
- **依賴注入**: 自動注入 FeedbackRepository

## AgentLoop (ReAct 迴圈)

獨立執行引擎 (`src/agents/agent_loop.py`, ~265 行)。

```
LLM Call → Parse Tool CALL: / SEARCH: → Parallel Execute → Inject Observation → Repeat
```

支援特性：
- MCP Tool 與 Legacy SEARCH 雙格式
- 錯誤反射 (ReflectionManager) + 自動重試
- OpenTelemetry 追蹤
- WebSocket 狀態廣播 (PWA)

## ContextAssembler (上下文組裝引擎)

組裝最終系統提示詞 (`src/agents/context.py`, ~168 行)。

注入內容：
1. 當前時間戳
2. MCP Tool 定義 (JSON)
3. Skills XML 註冊表
4. 動態記憶 (HybridMemory + CognitiveMemory)
5. Persona 上下文

## WAL Protocol (上下文視窗管理)

Write-Ahead Logging 協議 (`src/agents/wal_protocol.py`, ~140 行)。

```
偵測溢出 → LLM 壓縮狀態 → 寫入 STATE.md → 截斷歷史
```

## 人格系統 (Persona System)

- `persona_provider.py` — 從檔案載入 Agent 人格定義
- `channel_tone_adapter.py` — 依頻道調整語調 (Telegram/Web/PWA)
- `orchestration/` — SwarmOrchestrator

## 技能系統 (Skills System)

- `skill_loader.py` — 動態載入技能 (20 skills)
- `skill_scaffolder.py` — 技能腳手架
- `gap_detector.py` — 技能缺口檢測
- 技能存放於 `src/agents/skills/`

## 對外接口

```python
# 創建 Agent
agent = AgentFactory.create_agent("cio", user_id="user-123")

# 執行
result = await agent.run({"user_request": "分析 AAPL"})

# Agent 間通訊
response = await agent.call_agent("momentum", "檢查 AAPL 動量")
```

## 依賴關係

- [ORM Models](01_System_Architecture/ORM-Models) — 使用 UserCustomPrompt, AgentState 等資料表
- [Repositories](01_System_Architecture/Repositories) — 使用 SettingsRepository, StateRepository, FeedbackRepository
- [LLM Infrastructure](多提供商LLM架構概覽-Multi-Provider-LLM-Overview) — 使用 ILLMGateway, BudgetAwareModelRouter
- [Memory System](記憶與儲存系統架構-Memory-Storage-Architecture) — 使用 HybridMemory, CognitiveMemoryManager

## ❓ 待釐清事項

1. **SwarmOrchestrator vs CouncilService**: 兩者都負責協調多 Agent，職責區分不明確
2. **WAL Protocol 路徑**: flush 寫入 `Workspace/STATE.md`，但 workspace_map 的路徑對應是否完全正確？
3. **SettingsAwareModelRouter vs BudgetAwareModelRouter**: 兩者都處理模型路由，差異不明