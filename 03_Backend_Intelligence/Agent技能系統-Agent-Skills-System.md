# Agent 技能系統 (Agent Skills System)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-05-01 | v4.3 | **Agent Consolidation (Phase 3)**: 合併 `macro_agent` 至 `macro_scout_agent`，移除 `fundamental_scout_agent.txt` 與 `momentum_scout_agent.txt` 冗餘 prompt。 | Antigravity |
| 2026-04-18 | v4.2 | **Comprehensive Sync (The Great Sync)**: 補齊 `etoro_trade`, `financial_modeling_prep`, `mcp_discovery`, `extract_actions` 等新進技能；移除非正式維護的 `search_web`。 | Antigravity |
| 2026-04-17 | v4.1 | **Sentinel Action Pipeline Skillification**: 新增 `event_research` (事件研究分析) 與 `distill_insight` (重點萃取寫入記憶)，解決硬編碼問題並提升重用性。 | Antigravity |
| 2026-04-10 | v4.0 | **純動態載入架構 (Phase 4)**：徹底移除 `registry.py`，採用完全基於 `SKILL.md` 的 YAML 解析，強制使用 `cli.py` 隔離執行入口。 |
| 2026-04-06 | v3.0 | **技能目錄擴充至 15+ Skills**：新增 `auto_discover_learning`、`investment_skill`、`cash_deployment`、`evaluate_trade`、`get_macro_summary`、`get_user_holdings`、`run_momentum_analysis`、`run_sentinel_check`、`ticker_discovery`、`knowledge_vault`；`impl.py` 自動掃描機制；Runtime / Agent Dev Skill 分類正式確立；`ci-test` Agent Dev Skill 新增。 | Antigravity |
| 2026-03-21 | v2.3 | 新增 `strategic_envisioning`、`attacker_lens_validation`、`alpha_judgment_synthesis` 分析框架 Skills。 | Antigravity |
| 2026-03-21 | v2.2 | 新增 `get_historical_report` Runtime Skill。 | Antigravity |
| 2026-03-21 | v2.1 | 新增 `position_sizing` Runtime Skill。 | Antigravity |
| 2026-03-20 | v2.0 | Phase 3 重構：3-Tier Progressive Disclosure SkillLoader、動態 SkillRegistry、metadata.json 標準。 | Antigravity |
| 2026-02-21 | v1.0 | 初版：SkillLoader、Registry、SKILL.md 規範。 | Antigravity |

---

## 🇹🇼 概述

Agent 技能系統（OpenClaw Skill System）是一套**宣告式的工具擴展框架**，允許開發者透過撰寫 `SKILL.md` 與 `metadata.json` 來定義新的 Agent 能力，無需修改核心 Agent 程式碼。

> [!IMPORTANT]
> **技能分類原則 (v3.0)**：系統現分為兩大類別：
> - **Runtime Skills** (`src/agents/skills/`)：Agent 運行時可呼叫的 MCP Tool，供 LLM 透過 `CALL:` 指令調用。
> - **Agent Dev Skills** (`.agent/skills/`)：開發者層工具包，用於規範 Agent 行為、CI 流程、資安等跨關切事項。

| 元件 | 檔案 | 職責 |
| :--- | :--- | :--- |
| **SkillLoader** | `src/agents/skills/skill_loader.py` | **3-Tier 漸進式載入**：Layer 1 (`metadata.json`) → Layer 2 (SKILL.md frontmatter) → Layer 3 (SKILL.md body) |
| **CLI Entrypoint** | `src/agents/skills/*/cli.py` | **隔離執行環境**：各 Skill 做為獨立 Python 進程執行，防止沙箱逃逸。 |
| **metadata.json** | 各 Skill 目錄下 | Layer 1 輕量元資料：`name`、`version`、`input/output schema`、`category`、`tier`、`tags` |
| **SKILL.md** | 各 Skill 目錄下 | Layer 2+3 宣告式 Skill 定義（YAML Frontmatter + Markdown） |

### 設計理念

1. **三層漸進式揭露 (Progressive Disclosure)**：`discover_skills()` 只讀 `metadata.json` 提供輕量發現；`load_skills()` 完整載入 SKILL.md。
2. **動態讀取 (Dynamic Loader)**：新增的 Skill 目錄只要包含 `SKILL.md`，運行時就會自動被 `SkillLoader` 解析與載入，完全移除舊式程式碼綁定。
3. **執行隔離 (CLI Isolation)**：所有 Runtime 技能透過 `base_agent.run_script()` 以子進程呼叫 `cli.py` 進行，確保進程隔離與平行安全。
4. **關注點分離**：Skill 定義（SKILL.md）與實作（cli.py / main.py）分離。

---

## 架構總覽 (Architecture Overview — v3.0)

```mermaid
graph TB
    subgraph "Skill Definitions (src/agents/skills/)"
        SM1["search_web/SKILL.md]]]]"]
        SM2["market_data/SKILL.md]]]]"]
        SM3["position_sizing/SKILL.md]]]]"]
        SM4["auto_discover_learning/SKILL.md]]]]"]
        SMMORE["...15+ more skills]]]]"]
    end

    subgraph "Skill System"
        SL["SkillLoader\n(YAML + SKILL.md 解析)]]]]"]
        CLI["CLI Entrypoint\n(cli.py subprocess)]]]]"]
    end

    subgraph "Agent System"
        BA["BaseAgent\n(async run)]]]]"]
        MCP["McpServer]]]]"]
    end

    subgraph "Service Layer"
        SS["SearchService]]]]"]
        MDS["MarketDataService]]]]"]
        TR["TransactionRepository]]]]"]
        BF["BrokerFactory]]]]"]
    end

    SM1 & SM2 & SM3 & SM4 & SMMORE --> SL
    SL --> BA
    BA -->|run_script| CLI
    CLI --> SS & MDS & TR & BF
    BA --> MCP
```

---

## 核心元件詳解

### 1. SkillLoader — Skill 載入器

**檔案位置**：`src/agents/skills/skill_loader.py`

負責掃描 `src/agents/skills/` 目錄，解析所有 `SKILL.md` 檔案並建立 `Skill` 資料物件。

#### Skill 資料結構

```python
@dataclass
class Skill:
    name: str                    # 工具名稱（唯一識別符）
    description: str             # 工具描述（供 LLM 理解）
    metadata: Dict[str, Any]     # 元資料（含 OpenClaw 設定）
    instruction: str             # Markdown 指令（注入 System Prompt）
    code_path: Optional[str]     # SKILL.md 所在目錄路徑
```

#### 載入流程（3-Tier）

```mermaid
flowchart TD
    START["load_skills()]]]]"] --> WALK["os.walk 遞迴掃描]]]]"]
    WALK --> META{"找到 metadata.json?}}}}"}
    META -->|Layer 1| LIGHT["輕量發現\n(name, version, schema, tags)]]]]"]
    LIGHT --> SKILL_MD{"找到 SKILL.md?}}}}"}
    SKILL_MD -->|Layer 2| FRONT["解析 YAML Frontmatter\n(name, description, metadata)]]]]"]
    FRONT -->|Layer 3| BODY["讀取 Markdown Body\n(instruction, examples)]]]]"]
    BODY --> OS["OS 限制檢查]]]]"]
    OS -->|符合| CREATE["建立 Skill 物件]]]]"]
    OS -->|不符合| SKIP["跳過]]]]"]
    CREATE --> REGISTER["加入 self.skills]]]]"]
```

---

### 2. 子進程執行與隔離 (Subprocess Execution)

所有技能皆廢棄舊有 `impl.py` 函式綁定，改為於 `base_agent.py` 中利用 `run_script` 引發隔離的 `cli.py` 執行。

#### 核心 Runtime Skills清單

| Skill 名稱 | 函式 | 依賴服務 | 所在目錄 |
| :--- | :--- | :--- | :--- |
| `get_market_data` | `_get_market_data(user_id, ticker)` | `MarketDataService` | `market_data/` |
| `get_portfolio` | `_get_portfolio(user_id)` | `AlchemyTransactionRepository` | `portfolio/` |
| `etoro_trade` | `_etoro_trade(user_id, action, ...)` | `BrokerFactory` | `etoro_trade/` |
| `financial_modeling_prep` | `_financial_modeling_prep(action, ticker)` | `FMPService` | `financial_modeling_prep/` |
| `investment_skill` | `_investment_skill(...)` | `IntelligenceService` | `investment_skill/` |
| `position_sizing` | `_position_sizing(user_id, ticker, action, intent)` | `BrokerFactory`, `AlchemySettingsRepository` | `position_sizing/` |
| `auto_discover_learning` | `_auto_discover_learning(user_id)` | `InvestmentSkillLearningService` | `auto_discover_learning/` |
| `get_historical_report` | `_get_historical_report(user_id, report_type, weeks_ago)` | `AlchemyReportRepository` | `historical_report/` |
| `strategic_envisioning` | `_strategic_envisioning()` | — (Markdown framework) | `strategic_envisioning/` |
| `attacker_lens_validation` | `_attacker_lens_validation()` | — (Markdown framework) | `attacker_lens_validation/` |
| `alpha_judgment_synthesis` | `_alpha_judgment_synthesis()` | — (Markdown framework) | `alpha_judgment_synthesis/` |

#### 動態探索 Skills

以下 Skill 目錄包含 `cli.py`，由 SkillLoader 自動掃描注冊，並可動態使用：

| Skill 目錄 | 功能摘要 |
| :--- | :--- |
| `cash_deployment/` | 現金部署策略計算 |
| `evaluate_trade/` | 交易評估（信心分數驗證）|
| `event_research/` | **[NEW]** 事件導向深度研究 (EventAnalysisWorkflow) |
| `distill_insight/` | **[NEW]** 萃取決策洞察並寫入 `cognitive_memories` |
| `extract_actions/` | **[NEW]** 結構化交易指令解析 (取代遺留 Agent) |
| `mcp_discovery/` | **[NEW]** 外部 MCP Server 能力探索 |
| `get_macro_summary/` | 總经概況摘取 |
| `get_user_holdings/` | 用戶持倉詳細摘取 |
| `run_momentum_analysis/` | 動量分析執行 |
| `run_sentinel_check/` | Sentinel 即時檢查 |
| `ticker_discovery/` | 標的探索（主題相關股） |
| `knowledge_vault/` | 知識庫查詢 |
| `macro-data-ingestion/` | **[Guideline]** 總經數據擷取與清洗規範 |
| `portfolio-data-verification/` | **[Guideline]** 投資組合數據對帳與校準 SOP |
| `investment-skill-learning/` | **[Manual]** 每日投資技能學習系統操作指南 |



### 3. SKILL.md — Skill 定義規範

#### 檔案格式

```markdown
---
name: tool_name
description: 工具的自然語言描述（供 LLM 理解何時使用）
metadata:
  openclaw:
    os: [linux, darwin]
---
## Instruction
給 Agent 的詳細使用指令（Markdown 格式）

### Examples
User: 使用者問題範例
Assistant: <tool_code>tool_name(param="value")</tool_code>
```

#### 欄位說明

| 欄位 | 必填 | 說明 |
| :--- | :--- | :--- |
| `name` | ✅ | 工具的唯一名稱，與目錄名稱對應 |
| `description` | ✅ | 工具描述，供 LLM 理解何時呼叫 |
| `metadata.openclaw.os` | ❌ | 支援的作業系統（`linux`, `darwin`），空則不限制 |
| `## Instruction` | ✅ | Markdown 指令，注入 Agent System Prompt |
| `### Examples` | 建議 | 使用範例，幫助 LLM 學習正確呼叫方式 |

---

## 現有 Runtime Skills 完整清單 (v3.0)

### 核心數據 (Data & Research)

| Skill | 目錄 | 參數 | 回傳 |
| :--- | :--- | :--- | :--- |
| `get_market_data` | `market_data/` | `ticker: str` | 價格 + RSI + MACD + 均線 |
| `get_user_holdings` | `get_user_holdings/` | `user_id: str` | 持倉清單與損益 |
| `get_portfolio` | `portfolio/` | `user_id: str` | 槓桿率 + NLV + 持倉摘要 |
| `get_macro_summary` | `get_macro_summary/` | — | FRED 最新總經指標摘要 |
| `run_momentum_analysis` | `run_momentum_analysis/` | `ticker: str` | RSI/MACD 動量分析報告 |
| `get_historical_report` | `historical_report/` | `user_id, report_type, weeks_ago` | 過去 N 週投資報告文字 |
| `ticker_discovery` | `ticker_discovery/` | `theme: str` | 主題相關股票列表 |
| `knowledge_vault` | `knowledge_vault/` | `query: str` | 知識庫查詢結果 |
| `financial_modeling_prep` | `financial_modeling_prep/` | `action, ticker` | FMP 財務數據、同行比對、公司概況 |
| `mcp_discovery` | `mcp_discovery/` | `user_id, query` | 外部 MCP 推薦列表 |

### 交易執行 (Trading & Execution)

| Skill | 目錄 | 參數 | 回傳 |
| :--- | :--- | :--- | :--- |
| `position_sizing` | `position_sizing/` | `user_id, ticker, action (BUY/SELL), intent` | JSON: `recommended_quantity, cash_ratio_before, reason` |
| `evaluate_trade` | `evaluate_trade/` | `user_id, ticker, action, confidence` | 交易評估結果 JSON |
| `etoro_trade` | `etoro_trade/` | `user_id, action, ticker, ...` | eToro 交易執行結果或狀態 |
| `cash_deployment` | `cash_deployment/` | `user_id` | 現金部署建議 (VIX-aware) |
| `run_sentinel_check` | `run_sentinel_check/` | `user_id` | 即時 Sentinel 事件掃描結果 |
| `extract_actions` | `extract_actions/` | — | 從文本中萃取的結構化交易指令 |

### 分析框架 (Analysis Frameworks — LLM-injected)

| Skill | 目錄 | 說明 |
| :--- | :--- | :--- |
| `strategic_envisioning` | `strategic_envisioning/` | 遠見與推演分析框架，評估未來上行空間 |
| `attacker_lens_validation` | `attacker_lens_validation/` | 攻擊者視角，尋找現有論述漏洞 |
| `alpha_judgment_synthesis` | `alpha_judgment_synthesis/` | Alpha 觀點淬鍊，最終主觀投資判斷框架 |

### 學習與演化 (Learning & Evolution)

| Skill | 目錄 | 說明 |
| :--- | :--- | :--- |
| `auto_discover_learning` | `auto_discover_learning/` | 自動探索內容，觸發 `InvestmentSkillLearningService` |
| `investment_skill` | `investment_skill/` | 從歷史操作中提取並持久化投資技能 |

---

## Agent Dev Skills — 開發者技能包 (`.agent/skills/`)

Agent Dev Skills 是開發者層工具包，管理 Agent 的開發規範、CI 流程與資安。

| Skill 目錄 | 用途 | 觸發時機 |
| :--- | :--- | :--- |
| `wiki-maintainer` | Wiki 文檔維護、連結標準化、Mermaid 語法審計 | Wiki 大規模更新前後 |
| `ci-test` | **[NEW v3.0]** 預提交 CI 檢查：覆蓋率、安全掃描、Wiki 完整性、授權合規 | 任何 `git commit` 前；重構 import 後 |
| `trunk-based-commit` | Trunk-based Development 原則，高頻次原子化 Commit | 日常開發 |
| `dependency-management` | 升級/移除 pip 套件前的安全審計 | `requirements.txt` 異動時 |
| `environment-doctor` | 本地環境問題診斷（Python 版本、ABI 兼容性） | 環境不穩定時 |
| `agent-secret-redaction` | API Key / Bearer Token 脫敏規則 | 任何日誌持久化前 |
| `postgres-raw-sql` | 強制 Raw SQL + 參數化查詢規範 | 撰寫 Repository 查詢時 |
| `data-source-integration` | 新數據源整合 SOP | 新增外部 API 時 |
| `swarm-orchestration-pattern` | Async Swarm 架構與 asyncio 實作模式 | 修改 SwarmOrchestrator 時 |
| `skill-scaffolding` | 快速建立新 Runtime Skill 的標準化流程 | 新增 Skill 時 |
| `feature-implementation-preflight` | 全局架構掃描 + UI/UX 確認 | 任何新功能開發前 |
| `troubleshooting-isolated-mcp` | 用戶隔離與 MCP 服務疑難排解 | MCP 異常時 |

---

## 如何新增自定義 Runtime Skill

### 方法 A：快速 CLI 結構建立（推薦）

```bash
# Step 1: 建立目錄
mkdir -p src/agents/skills/<skill_name>

# Step 2: 建立 metadata.json
cat > src/agents/skills/<skill_name>/metadata.json << 'EOF'
{
  "name": "<skill_name>",
  "version": "1.0.0",
  "description": "Skill 用途描述",
  "category": "research|market|portfolio|analysis",
  "tier": "fast|smart|advanced",
  "input_schema": {
    "type": "object",
    "properties": {
      "param1": {"type": "string", "description": "說明"}
    },
    "required": ["param1"]
  },
  "output_schema": {"type": "string", "description": "回傳說明"},
  "platform": ["linux", "darwin"],
  "tags": ["tag1"]
}
EOF

# Step 3: 建立 SKILL.md
# Step 4: 建立 cli.py（獨立執行入口）
```

#### cli.py 範本

```python
# src/agents/skills/<skill_name>/cli.py
import argparse
import asyncio

async def main(user_id, param1):
    from src.services.<module> import <Service>
    svc = <Service>(user_id=user_id)
    return await svc.<method>(param1)

if __name__ == __main__:
    parser = argparse.ArgumentParser()
    parser.add_argument(--user_id, required=True)
    parser.add_argument(--param1, required=True)
    args = parser.parse_args()
    result = asyncio.run(main(args.user_id, args.param1))
    print(result)
```

> [!TIP]
> `cli.py` 將自動被 `run_script` 呼叫執行。必須確保可以使用 `python src/agents/skills/<skill_name>/cli.py` 成功運行。

### 驗證

```bash
# 驗證 Skill 已載入
python -c "
from src.agents.skills.skill_loader import SkillLoader
loader = SkillLoader()
skills = loader.load_skills()
print(f'Loaded {len(skills)} skills:', list(skills.keys()))
"

# 執行測試
python -m pytest tests/ -k skill --tb=short
```

---

## System Prompt 注入機制

`SkillLoader.get_skill_registry_xml()` 產生的 XML 注入到 Agent System Prompt：

```xml
<tools>
  <tool name="search_web">
    <description>Search the internet for financial news, reports, and data.</description>
    <instruction>
      Use this tool to search for real-time information...
    </instruction>
  </tool>
  <tool name="position_sizing">
    <description>Calculate portfolio-aware trade quantity.</description>
    <instruction>...</instruction>
  </tool>
</tools>
```

LLM 透過 `CALL: tool_name({"arg": "val"})` 語法觸發 Skill 調用，`BaseAgent.run_tool_loop()` 解析並執行。

---

## 🇺🇸 Summary (English)

The **Agent Skills System** (OpenClaw Skill System) is a declarative tool extension framework:

- **SkillLoader** (`skill_loader.py`): 3-tier progressive loading (`metadata.json` → SKILL.md frontmatter → SKILL.md body). OS-based filtering supported.
- **CLI Execution**: Subprocess isolation. Tool payloads are directed to `cli.py` scripts inside distinct skill directories for maximum security.
- **SKILL.md**: Declarative definition injected as XML into Agent System Prompts via `get_skill_registry_xml()`.

**Current Runtime Skills (v4.2, 23+ skills)**:

| Category | Skills |
|:---|:---|
| Data & Research | `get_market_data`, `get_user_holdings`, `get_portfolio`, `get_macro_summary`, `run_momentum_analysis`, `get_historical_report`, `ticker_discovery`, `knowledge_vault`, `event_research`, `financial_modeling_prep`, `mcp_discovery` |
| Trading | `position_sizing`, `evaluate_trade`, `cash_deployment`, `run_sentinel_check`, `etoro_trade`, `extract_actions` |
| Analysis Frameworks | `strategic_envisioning`, `attacker_lens_validation`, `alpha_judgment_synthesis` |
| Learning & Memory | `auto_discover_learning`, `investment_skill`, `distill_insight`, `investment-skill-learning` |

**Agent Dev Skills** (`.agent/skills/`): `wiki-maintainer`, `ci-test` (NEW), `trunk-based-commit`, `dependency-management`, `environment-doctor`, `agent-secret-redaction`, `postgres-raw-sql`, `data-source-integration`, `swarm-orchestration-pattern`, `skill-scaffolding`, `feature-implementation-preflight`, `troubleshooting-isolated-mcp`.

## 🔗 Bidirectional Links

- **Agent Protocol**: [代理人戰略協定-Agent-Swarm-Protocol](代理人戰略協定-Agent-Swarm-Protocol)
- **Skill Scaffolding Guide**: `.agent/skills/skill-scaffolding/SKILL.md`
- **Service Layer**: [服務層開發指南-Service-Layer-Blueprints](服務層開發指南-Service-Layer-Blueprints)
- **Tools Layer**: [工具層指南-Tools-Layer-Guide](Agent技能系統-Agent-Skills-System)
- **Intent Classification**: [意圖分類與NLP引擎-Intent-Classification-NLP-Engine](意圖分類與NLP引擎-Intent-Classification-NLP-Engine)
- **Sentinel**: [哨兵與評議會架構-Sentinel-Council-Architecture](哨兵與評議會架構-Sentinel-Council-Architecture)

---

## Agent 功能矩陣 v2 (Agent Function Matrix v2)

為了降低維護成本與架構複雜度，系統已將重複功能的 Agent 進行整合與正規化。

### 1. 核心決策層 (Core Decision Layer)

| Agent | 原有檔案 | 整合後檔案 | 模式切換 (Mode) | 說明 |
| :--- | :--- | :--- | :--- | :--- |
| **CIO (投資長)** | `cio_daily.txt`, `cio_weekly.txt`, `cio_sentinel.txt` | `cio_agent.txt` | `Daily Tactical`, `Weekly Strategic` | 最終決策者，整合所有團隊成員輸入，產出結構化交易指令。 |

### 2. 宏觀與主題層 (Macro & Thematic Layer)

| Agent | 原有檔案 | 整合後檔案 | 模式切換 (Mode) | 說明 |
| :--- | :--- | :--- | :--- | :--- |
| **Macro Scout (總經偵查)** | `macro_agent.txt`, `macro_scout_agent.txt` | `macro_scout_agent.txt` | `Cycle Architect`, `Theme Scout` | 判斷經濟週期、板塊輪動，並尋找受惠於宏觀主題的具體標的。 |
| **Thematic (主題分析)** | `thematic_agent.txt` | `thematic_agent.txt` | — | 專注於特定技術主題（如 AI 能源、實體 AI）的深度挖掘。 |

### 3. 戰術分析層 (Tactical Analysis Layer)

| Agent | 原有檔案 | 整合後檔案 | 模式切換 (Mode) | 說明 |
| :--- | :--- | :--- | :--- | :--- |
| **Momentum (動能)** | `momentum_agent.txt`, `momentum_scout_agent.txt` | `momentum_agent.txt` | `Signal Check`, `Trend Scout` | 提供技術面分析與動能回測。 |
| **Fundamental (基本面)** | `fundamental_agent.txt`, `fundamental_scout_agent.txt` | `fundamental_agent.txt` | `Health Check`, `Alpha Discovery` | 提供企業估值與成長性分析。 |

### 4. 系統保障層 (System Assurance Layer)

| Agent | 原有檔案 | 整合後檔案 | 說明 |
| :--- | :--- | :--- | :--- |
| **Sentinel (哨兵)** | `sentinel_agent.txt` | `sentinel_agent.txt` | 監控市場突發事件與系統異常。 |
| **Risk (風險)** | `risk_agent.txt` | `risk_agent.txt` | 槓桿控管與集中度風險評估。 |
| **Evaluator (評估者)** | — (Code-based) | `evaluator_agent.py` | 最終報告合規性與一致性檢查。 |

---

