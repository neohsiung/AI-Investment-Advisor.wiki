# Ollama 本地模型安裝與設定指南

> **適用版本**：投資顧問系統 Phase C（多提供商多模型架構）
> **相關設計文件**：[`docs/architecture/multi_provider_multi_model_design.md`](../architecture/multi_provider_multi_model_design.md)

---

## 1. 安裝 Ollama

### macOS（推薦使用 Homebrew）

```bash
brew install ollama
```

或直接從官網下載安裝包：<https://ollama.com/download>

### 驗證安裝

```bash
ollama --version
# 預期輸出：ollama version 0.x.x
```

---

## 2. 啟動 Ollama 服務

```bash
ollama serve
```

服務預設監聽 `http://localhost:11434`。

> **提示**：若要在背景執行，可使用 `brew services start ollama`（macOS）。

---

## 3. 拉取建議模型

### P0 優先（必裝）

```bash
# Qwen 2.5 7B — 輕量快速，適合 nano/fast tier
ollama pull qwen2.5:7b
```

### P1 選裝（建議）

```bash
# Qwen 2.5 14B — 較強推理能力，適合 smart tier fallback
ollama pull qwen2.5:14b
```

### 驗證已安裝的模型

```bash
ollama list
# 預期輸出：
# NAME              ID              SIZE    MODIFIED
# qwen2.5:7b        ...             4.7 GB  ...
# qwen2.5:14b       ...             9.0 GB  ...
```

---

## 4. 在系統中新增 Ollama Provider

1. 開啟 Next.js 前端：`http://localhost:3000/settings`
2. 點選「AI 引擎」面板 → **Tab A: Providers**
3. 點選「**+ 新增 Provider**」按鈕
4. 填入以下資訊：

   | 欄位 | 值 |
   |------|-----|
   | Provider 類型 | `ollama` |
   | 顯示名稱 | `Ollama (Local)` |
   | Base URL | `http://localhost:11434/v1` |
   | API Key | （留空，Ollama 不需要 API Key） |
   | Enabled | ✓ |

5. 點選「**建立**」

---

## 5. 探索並匯入模型

1. 切換到 **Tab B: Models**
2. 找到「Ollama (Local)」Provider 區塊
3. 點選「**🔄 Discover from this Provider**」
4. 系統會呼叫 `GET http://localhost:11434/api/tags` 列出已安裝的模型
5. 勾選要匯入的模型（`qwen2.5:7b`、`qwen2.5:14b`）
6. 點選「**批次匯入所選**」

---

## 6. 驗證連線（Test Connection）

1. 在 **Tab A: Providers** 找到「Ollama (Local)」卡片
2. 點選「**Test**」按鈕
3. 若連線成功，狀態燈會變為 🟢 並顯示延遲時間（例：`OK (45ms)`）
4. 若失敗，狀態燈會變為 🔴 並顯示錯誤訊息

---

## 7. 設定 Tier 綁定（可選）

1. 切換到 **Tab C: Tier Bindings**
2. 在「Nano」Tier 的 Primary Model 下拉選單中選擇 `ollama / qwen2.5:7b`
3. 在「Fast」Tier 的 Fallback 鏈中加入 `ollama / qwen2.5:7b` 作為備援
4. 點選「**儲存 Tier 綁定**」

---

## 8. 常見問題排解

### 問題：`connection refused to localhost:11434`

**原因**：Ollama 服務未啟動。

**解決**：

```bash
ollama serve
# 或
brew services start ollama
```

### 問題：Discover 後看不到模型

**原因**：模型尚未 pull，或 Ollama 服務未啟動。

**解決**：

```bash
ollama pull qwen2.5:7b
ollama list  # 確認模型已安裝
```

### 問題：模型回應很慢

**原因**：本地硬體資源不足（RAM/GPU）。

**建議**：

- `qwen2.5:7b` 需要至少 8GB RAM
- `qwen2.5:14b` 需要至少 16GB RAM
- 若有 Apple Silicon GPU，Ollama 會自動使用 Metal 加速

### 問題：API Key 欄位顯示錯誤

**原因**：Ollama 不需要 API Key，但某些 UI 欄位可能顯示警告。

**解決**：將 API Key 欄位留空即可，系統會自動跳過認證。

---

## 9. 進階設定

### 自訂 Ollama 監聽位址

若需要讓其他機器存取 Ollama（例如 GPU 伺服器）：

```bash
OLLAMA_HOST=0.0.0.0:11434 ollama serve
```

然後在系統的 Provider 設定中，將 Base URL 改為 `http://<server-ip>:11434/v1`。

### 模型記憶體管理

```bash
# 查看目前載入的模型
ollama ps

# 卸載模型（釋放記憶體）
ollama stop qwen2.5:14b
```

---

## 10. 相關文件

- [LLM 設定使用手冊](./llm_settings_user_guide.md)
- [多提供商架構設計](../architecture/multi_provider_multi_model_design.md)
