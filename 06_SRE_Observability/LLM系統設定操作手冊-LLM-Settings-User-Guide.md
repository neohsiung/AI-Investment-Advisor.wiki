# LLM 設定使用手冊

> **適用版本**：投資顧問系統 Phase C（多提供商多模型架構 v2.0）
> **相關設計文件**：[`docs/architecture/multi_provider_multi_model_design.md`](../architecture/multi_provider_multi_model_design.md)
> **入口**：Next.js 前端 → `/settings` → 「AI 引擎」面板

---

## 1. 三層脫鉤概念說明

系統採用「**Provider → Model → Tier**」三層完全脫鉤的架構：

```
Provider（供應商）
  └── Model（模型）
        └── Tier Binding（Tier 綁定）
              └── Agent Override（Agent 覆寫，可選）
```

### 為什麼要三層脫鉤？

| 舊架構 | 新架構 |
|--------|--------|
| 1 個 Tier → 1 個模型字串 | 1 個 Tier → 主 Model FK + N 個 fallback Model FK |
| 模型字串硬編碼在環境變數 | Model 為獨立實體，可獨立 CRUD |
| 切換模型需改 code | 透過 UI 動態切換，無需改 code |
| 無 fallback 機制 | 主模型失敗自動切換到下一個候選 |

### 三層說明

1. **Provider（供應商）**：代表一個 LLM 服務的連線設定（API Key、Base URL）。同一個供應商類型（如 OpenRouter）可以有多個 Provider 實例（例如主帳號、備用帳號）。

2. **Model（模型）**：代表一個具體的 LLM 模型，屬於某個 Provider。Model 帶有能力 flag（tool_calling、vision 等）與成本資訊。

3. **Tier Binding（Tier 綁定）**：將 4 個 Tier（nano/fast/smart/advanced）各自綁定到一個主 Model + 最多 4 個 fallback Model 的有序鏈。

4. **Agent Override（Agent 覆寫，可選）**：為特定 Agent（如 CIO）覆寫 Tier 綁定，使用不同的模型鏈。

---

## 2. Tab A：如何新增 Provider

1. 前往 `/settings` → 「AI 引擎」→ **Tab A: Providers**
2. 點選「**+ 新增 Provider**」
3. 填入：
   - **Provider 類型**：從下拉選單選擇（openai / openrouter / gemini / anthropic / ollama / groq）
   - **顯示名稱**：自訂名稱（例：`OpenRouter (Main)`）
   - **Base URL**：留空則使用預設值；Ollama 需填 `http://localhost:11434/v1`
   - **API Key**：填入對應的 API Key（Ollama 不需要）
   - **Enabled**：勾選啟用
4. 點選「**建立**」或「**測試並建立**」

### 測試連線

在 Provider 卡片上點選「**Test**」按鈕，系統會呼叫 `POST /providers/{id}/test` 驗證連線。

- 🟢 OK：連線成功，顯示延遲時間
- 🔴 Error：連線失敗，顯示錯誤訊息

### 刪除 Provider

若 Provider 下仍有 Model，系統會顯示 **409 Conflict** 並列出影響範圍。請先到 Tab B 刪除或停用相關 Model，再刪除 Provider。

---

## 3. Tab B：如何探索/匯入模型

### 方法一：Discover from Provider（推薦）

1. 前往 **Tab B: Models**
2. 找到目標 Provider 的區塊
3. 點選「**🔄 Discover from this Provider**」
4. 系統會呼叫 Provider 的 models API（Ollama 為 `/api/tags`）
5. 在彈出的 Modal 中勾選要匯入的模型
6. 點選「**批次匯入所選**」

> **Ollama 提示**：需先執行 `ollama pull <model>` 再使用 Discover 匯入。詳見 [Ollama 安裝指南](./ollama_setup.md)。

### 方法二：手動新增 Model

1. 點選「**+ 手動新增 Model**」
2. 填入：
   - **Provider**：選擇所屬 Provider
   - **model_code**：模型識別碼（例：`gpt-4.1-nano`、`qwen2.5:7b`）
   - **顯示名稱**：UI 顯示用名稱
   - **能力**：勾選 tool_calling / vision / json_mode / streaming / embeddings
   - **Context Window**：最大 token 數
   - **成本**：Input/Output 每 1K tokens 的 USD 費用（本地模型填 0）
3. 點選「**建立**」

### 刪除 Model

若 Model 被 Tier 或 Agent Override 引用，系統會顯示 **409 Conflict** 並列出引用清單。可選擇：

- 先解除引用（到 Tab C/D 修改）再刪除
- 改為「停用」（`enabled=false`）：停用後不會被 Resilient Pipeline 使用

---

## 4. Tab C：如何設定 Tier 綁定與 Fallback 鏈

### Tier 說明

| Tier | 用途 | 建議模型 |
|------|------|---------|
| **Nano** | 快速分類、意圖識別、路由 | Ollama qwen2.5:7b（本地優先） |
| **Fast** | 一般分析、摘要、快速回應 | Gemini 2.5 Flash |
| **Smart** | 深度推理、複雜分析 | Gemini 2.5 Pro |
| **Advanced** | 最終決策、CIO 決策 | Claude Sonnet 4.5 |

### 設定步驟

1. 前往 **Tab C: Tier Bindings**
2. 對每個 Tier：
   - 在「Primary Model」下拉選單選擇主模型
   - 點選「**+ 新增 Fallback**」加入備援模型（最多 4 個）
   - 拖曳排序 Fallback 鏈的優先順序
3. 點選「**儲存 Tier 綁定**」

> [!IMPORTANT]
> **重要通知 (2026-04-18)**：系統已移除所有後端硬編碼的模型預設值。若未在 Tab C 完成綁定且未執行過 `seed_llm_defaults.py`，系統將無法自動連結到任何模型（可能導致 404 錯誤或 Consensus 失敗）。

### Fallback 鏈運作原理

當主模型失敗時（429 Rate Limit、503 連線失敗等），系統會自動切換到下一個 Fallback 候選：

```
主模型（Gemini 2.5 Pro）
  ↓ 失敗（429）
Fallback 1（Claude Sonnet 4.5）
  ↓ 失敗（503）
Fallback 2（Ollama qwen2.5:14b）
  ↓ 失敗
AllCandidatesFailedError（所有候選均失敗）
```

### 預估日成本

每個 Tier 卡片會顯示「預估日成本」，根據模型的 input/output 成本與預估使用量計算。

---

## 5. Tab D：如何設定 Agent 覆寫

Agent Override 允許特定 Agent 使用不同於 Tier 預設的模型鏈。

### 使用場景

- **CIO Agent**：強制使用雲端頂級模型，禁止 fallback 到本地模型（`forbid_local=true`）
