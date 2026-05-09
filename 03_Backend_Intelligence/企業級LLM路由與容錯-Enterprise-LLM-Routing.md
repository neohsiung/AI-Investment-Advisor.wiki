# 企業級 LLM 路由與容錯 (Enterprise LLM Routing & Fallback)

**版本**: 1.0.0
**核心組件**: `src/infrastructure/llm/enterprise_router.py`
**狀態**: ✅ Implemented

---

## 📋 概覽

在生產環境中，LLM 提供商（如 OpenAI, Anthropic, Gemini）可能會遇到速率限制 (Rate Limits)、服務中斷或響應超時。為了確保報告生成的 100% 成功率，系統實現了基於分層級的模型路由與自動降級策略。

## 📊 模型分層 (Model Tiers)

系統將模型分為三個層級，每個層級定義了不同的能力預期與超時限制：

| 層級 (Tier) | 預設模型 (示例) | 超時 | 適用場景 |
| :--- | :--- | :--- | :--- |
| **Smart** | `gemini-2.0-pro-exp` | 120s | 複雜的市場分析、週報合成、深度策略建議。 |
| **Fast** | `claude-3-5-sonnet` | 90s | 日報生成、標準市場摘要、投資組合解讀。 |
| **Nano** | `claude-3-haiku` | 60s | 意圖識別、簡單摘要、備用緊急生成。 |

---

## 🔄 自動降級策略 (Automatic Fallback)

當發起 LLM 調用時，系統會執行以下鏈式邏輯：

1. **首選嘗試**: 根據用戶設置中的 `llm_tier`（默認 Smart）選擇起始模型。
2. **超時/錯誤捕獲**: 若調用超過該層級的超時限制或返回 5xx 錯誤。
3. **逐級降級**: 
   - Smart 失敗 → 降級至 **Fast**
   - Fast 失敗 → 降級至 **Nano**
   - Nano 失敗 → 拋出最終異常並記錄至 DLQ (Dead Letter Queue)。
4. **成本追蹤**: 每一層級的嘗試都會記錄 Token 消耗與實際使用的模型，確保帳單透明。

---

## 🧠 決策邏輯 (`ModelFallbackStrategy`)

並非所有的錯誤都會導致降級，系統具備細粒度的重試邏輯：

- **Timeout (超時)**: 立即降級，因為超時通常意味著該模型當前負載過高。
- **Rate Limit (限流)**: 執行指數退避 (Exponential Backoff) 重試 2 次後再降級。
- **Quota Exceeded (配額不足)**: 立即切換至下一層級模型。
- **Transient Error (暫時性錯誤)**: 重試最多 3 次後降級。

---

## 🛠️ 開發參考 (Developer Reference)

### 調用接口
```python
router = EnterpriseModelRouter()
response, model, meta = await router.call_llm_with_auto_fallback(
    user_id=user_id,
    messages=messages,
    initial_tier='smart'
)
```

### 用戶偏好設置
用戶可以在「設置 (Settings)」中自定義其首選層級，路由引擎會自動解析該設置。

---

## 🧪 認知分層路由 (Cognitive Layer Routing)

Phase 6 新增了 `SemanticComplexityDetector` (V1) 和 `SemanticComplexityDetectorV2` (V2) 雙引擎認知分層系統：

| 認知層 (Layer) | 對應 Tier | 觸發條件 |
| :--- | :--- | :--- |
| **REFLEXIVE** | nano | 字數 < 40，無領域關鍵字 |
| **FAST_THINK** | fast | 字數 40–150，簡單列表/摘要 |
| **MEMORY_DIG** | smart | 字數 150–500，含時間/數值分析 |
| **DEEP_RESEARCH** | advanced | 字數 > 500 或含 strategy/allocation/decide 等高權重關鍵字 |

### 核心檔案
- V1: `src/infrastructure/llm/complexity_detector.py`
- V2: `src/infrastructure/llm/semantic_complexity_detector_v2.py`

### 信心度備援 (Confidence Fallback)
當分類信心度 < 0.4 時，系統自動將 Tier 回退至 `smart`，避免低信心度的極端分類。

---

## 🔗 相關連結
- [五階段非同步管線](五階段非同步管線-5-Stage-Pipeline)
- [多模型多提供商設計](多模型多提供商設計-Multi-Provider-Multi-Model-Design)
