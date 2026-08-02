# 動態模型分層路由 (Dynamic Model Tier Routing)

### 版本紀錄 (Version History)
| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-07-19 | v7.0 | 新增動態模型分層路由說明文件 (Added Dynamic Model Tier Routing doc) | Antigravity |

---

## 🇹🇼 繁體中文

### 1. 系統概觀
為達到每週 $30 的硬性費用上限 (Hard Limit)，系統引入了動態模型分層路由機制（Dynamic Model Tier Routing）。此機制基於市場波動度（Market Volatility）、任務複雜度與用戶偏好設定，動態分流至不同的 LLM Model Tiers，確保算力花在刀口上。

### 2. 模型分層 (Model Tiers)
系統定義了四種標準分層 (`TierSpec`)：
1. **nano**：極小模型（如 `gemini-2.5-flash-lite` 或本地 `qwen2.5:0.5b`），用於大量低風險的基礎文本處理、記憶壓縮或初步過濾，價格最低。
2. **fast**：快速且低成本模型（如 `gemini-2.5-flash` 或 `gpt-4o-mini`），用於並行的 10 個 Debate 代理人，兼顧速度與基本推理。
3. **smart**：高性價比的中大型模型（如 `claude-3.5-sonnet` 或 `gemini-1.5-pro`），用於 CIO Draft 與 Final 決策，執行複雜的對抗性思維與資訊綜合。
4. **advanced**：頂級推理模型（如 `o1` 系列），僅在極端市場波動（VIX 爆發、持股暴跌）且 user 開啟 Advanced Mode 時觸發。

### 3. 動態路由組件
- **`CouncilTierRouter`**：
  - 根據 input parameters（如 `market_volatility`、議會議程輪次、標的敏感度）動態決定當前議程的 `consensus_tier`。
  - 當市場波動度低於臨界點時，將 CIO 的路由自動由 `advanced` 降級為 `smart`，甚至在常規回測中降至 `fast`。
- **`SettingsAwareModelRouter`**：
  - 讀取資料庫中 `AlchemySettingsRepository` 的多租戶設定。
  - 尊重用戶自行配置的 LLM Providers (OpenRouter, DeepSeek, local Ollama) 與費率限制，覆寫預設路由。
- **`AgentNode` 整合**：
  - DAG 執行期間，`AgentNode` 可讀取 `context.get("consensus_tier")`。如果 context 中存在對應的 override，則會自動替換原定靜態 tier，實現動態升降級。

---

## 🇺🇸 English

### 1. System Overview
To adhere to the strict $30/week cost cap, the system implements a Dynamic Model Tier Routing mechanism. Based on market volatility, task complexity, and user settings, tasks are dynamically routed to different LLM model tiers to maximize efficiency and cost-effectiveness.

### 2. Model Tiers
The system defines four standardized tiers (`TierSpec`):
1. **nano**: Extremely small models (e.g., `gemini-2.5-flash-lite` or local `qwen2.5:0.5b`) for low-risk bulk operations like text pre-filtering and memory compaction.
2. **fast**: High-speed, low-cost models (e.g., `gemini-2.5-flash` or `gpt-4o-mini`) used by the 10 parallel debate agents.
3. **smart**: Highly capable mid-to-large models (e.g., `claude-3.5-sonnet` or `gemini-1.5-pro`) used by the CIO for drafts and final synthesis.
4. **advanced**: State-of-the-art reasoning models (e.g., `o1` series) reserved only for extreme market volatility (VIX spikes, portfolio crashes) when the user enables Advanced Mode.

### 3. Dynamic Routing Components
- **`CouncilTierRouter`**:
  - Dynamically determines the `consensus_tier` based on inputs such as `market_volatility`, debate rounds, and ticker sensitivity.
  - Automatically downgrades the CIO's tier from `advanced` to `smart` when volatility is low, or even to `fast` for routine testing.
- **`SettingsAwareModelRouter`**:
  - Interacts with tenant settings from the `AlchemySettingsRepository`.
  - Respects tenant-configured API keys, providers (OpenRouter, DeepSeek, local Ollama), and custom budget boundaries, overriding default paths.
- **`AgentNode` Integration**:
  - During DAG execution, `AgentNode` reads overrides like `context.get("consensus_tier")`. If present, it swaps the static default tier with the dynamic runtime selection.
