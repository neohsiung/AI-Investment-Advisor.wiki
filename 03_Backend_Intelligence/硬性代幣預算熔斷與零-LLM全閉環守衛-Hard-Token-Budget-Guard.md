# 硬性代幣預算熔斷與零-LLM全閉環守衛 (Hard Token Budget Guard & Zero-LLM Fallback)

> 核心模組：[`HardTokenBudgetGuardService`](file:///Users/neohsiung/Work/Projects/investment-advisor/src/services/hard_token_budget_guard_service.py) 與 [`DeterministicCouncilService`](file:///Users/neohsiung/Work/Projects/investment-advisor/src/services/deterministic_council_service.py)  
> 上線版本：v9.27 (Phase 47 - 方案 A)  
> 設計目標：在 ~$1,700 USD 小型投組中，強制封頂每日與每月 LLM 推理花費，消除每週高達 $15~$20 USD 的隱性代幣磨損，守衛年化淨超額超越大盤 +10% 財務目標。

---

## 1. 財務邊界現實與設計動機

小型資本帳戶（~$1,700 USD）面對高頻多 Agent 系統時，最嚴峻的威脅並非市場波動，而是**模型推理成本折損率（Cost Drag）**：
- **年化目標超額 (+10%)**：約為 $170 USD/年（折合每月約 $14 USD）。
- **舊版無控燃燒現況**：Sentinel 每 10 分鐘巡航調用 LLM、每日新聞摘要與背景定時議會辯論，每月消耗可達 $15 ~ $30 USD。過去 30 天累積花費達 **$154.33 USD (-9.02% 總本金折損)**，直接抵銷所有 Alpha！
- **解法**：建立硬性斷路器，將月度 AI 總預算限制在 **$2.50 USD** 以內（佔本金 < 1.5%/年），日常監控與例行調倉 100% 轉由數理引擎替代。

---

## 2. 雙層硬性預算斷路器架構

```mermaid
flowchart TD
    REQ["LLM 調用請求 (Sentinel / Council / Chat)"] --> CHK{"HardTokenBudgetGuardService"}
    CHK -->|任務為 Sentinel 巡航| Z_SENT["強制 0-LLM 數理巡航 (0 Token)"]
    CHK -->|任務為例行再平衡/吸籌| Z_COUNC["DeterministicCouncilService (0 Token)"]
    CHK -->|當日花費 >= $0.10 或 當月 >= $2.50| LOCK["觸發硬性熔斷 (HARD_LOCKOUT)"]
    
    LOCK -->|使用者直接對話 (TG/LINE)| ALLOW_CHAT["放行直連對話 (例外保障體驗)"]
    LOCK -->|背景定時任務| BLOCK["阻斷 LLM 並回退 0-LLM 數理計算"]
    
    CHK -->|預算正常且為必要任務| PIPELINE["ResilientLLMPipeline 正常調用"]
```

### 預算參數標準

| 配置鍵 | 預設值 | 說明 |
| :--- | :--- | :--- |
| `enable_hard_token_budget_guard` | `true` | 全域硬性預算斷路器總開關 |
| `daily_llm_budget_usd` | `0.10` | 每日 LLM 推理費用上限 (USD) |
| `monthly_llm_budget_usd` | `2.50` | 每月 LLM 總預算上限 (USD) |
| `enable_sentinel_zero_llm_mode` | `true` | Sentinel 巡航強制 0-LLM 數理化 |
| `enable_deterministic_council_fallback` | `true` | 例行再平衡強制由數理議會替代 |

---

## 3. 確定性數理議會 (Deterministic Council)

當處於預算熔斷或例行小額建倉時，[`DeterministicCouncilService`](file:///Users/neohsiung/Work/Projects/investment-advisor/src/services/deterministic_council_service.py) 透過純量化算子合成決策，免除 LLM 呼叫：
1. **連續體制機率**：調用 `BayesianHMMFactorService` 獲取四大體制後驗分佈。
2. **動能與品質因子**：計算 20 日價格動能、SMA20 支撐與 ATR 波動懲罰。
3. **合成評分公式**：
   $$\text{Composite Score} = 0.45 \times \text{Momentum} + 0.40 \times \text{Quality} + 0.15 \times \text{Regime Conf} - \text{Vol Penalty}$$
4. **輸出標準化決策**：`BUY` / `HOLD` / `TRIM` / `SELL`，附帶數理決策依據，響應時間 `< 5ms`，Token 消耗精確為 0。

---

## 4. 0-LLM 操作指令

- `/budget`：檢視今日/本月代幣消耗、預算水位與 0-LLM 守衛狀態。
- `/budget reset`：手動重設今日消耗偏移量並解除熔斷。

---

## 5. 相關文檔

- [[實時淨Alpha歸因與現金拖累量化引擎-Net-Alpha-Attribution]]
- [[推理成本收益門檻閘門-Inference-Hurdle-Gate]]
- [[隱馬爾可夫連續體制動態配置-Bayesian-HMM-Regime]]
