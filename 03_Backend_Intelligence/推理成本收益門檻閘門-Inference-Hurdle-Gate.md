# 推理成本收益門檻閘門 (Inference Hurdle Gate)

本模組文檔定義 AI Investment Advisor 系統的「推理成本與超額收益比率門檻閘門」（Inference Cost-to-Alpha Hurdle Gate），旨在從第一性原理保障小型或個人實盤投資組合在扣除大語言模型（LLM）Token 與數據訂閱費用後，淨超額年化報酬仍能穩定超越標竿大盤 +10%（Net Alpha $\ge +10\%$）。

---

## 1. 財務約束現實 (Economic Reality)

在專業機構規模（如管理資金數千萬美元）下，LLM 推理費用僅佔總資產的微小基點；但在小額個人投資組合（如目前實盤資金規模約 $\$1,686.59$ USD）下，模型調用成本將產生致命的「費用拖累效應」（Cost Drag）：

* **年度 Alpha 預期目標**：
  $$\text{Target Gross Alpha} = \$1,686.59 \times 10\% \approx \$168.66 \text{ USD / 年}$$
  換算至**每月超額利潤僅約 $\$14.05$ USD**。
* **無節制調用 LLM 的反噬風險**：
  若常態性小額再平衡或每日批次建倉動用多 Agent 評議會（Multi-Agent Council，如 Claude 3.5 Sonnet / GPT-4o），單次辯論約消耗 $\$0.08 \sim \$0.15$ USD。若每日調用 5~10 次，每月 Token 帳單將飆升至 $\$15 \sim \$30$ USD，**完全超過策略創造的所有 Alpha**，直接使淨年化報酬落入負數！

---

## 2. 核心數學模型 (Mathematical Formulation)

系統定義剛性門檻比率（Hurdle Ratio $\gamma$）：

$$\gamma = \frac{\text{Estimated LLM Cost (USD)}}{\text{Order Capital (USD)}} \le \gamma_{\max} = 0.15\% \quad (15\text{ bps})$$

### 決策分級矩陣 (Routing Matrix)

| 訂單類型 / 金額 | 體制模糊度 ($\mathcal{H}$) | 路由決策 | 執行引擎 | 推理成本 |
| :--- | :--- | :--- | :--- | :--- |
| **小額訂單 ($< \$250$ USD)** | 任意 | `0_LLM_MATH_ENGINE` | 確定性數理引擎（Hamilton 濾波 + Risk Parity） | **$0.00 USD** |
| **例行再平衡 (Routine Rebalance)** | $\mathcal{H} \le 1.25$ | `0_LLM_MATH_ENGINE` | 線性規劃與逆向選擇過濾 | **$0.00 USD** |
| **中型訂單 / 體制轉換臨界點** | $\mathcal{H} > 1.25$ | `SLM_FAST_TIER` | 輕量端側 / 快速模型 (Flash / Haiku) | **~ $0.01 USD** |
| **重大戰略建倉 ($> \$1,000$ USD)** | 任意 | `FULL_LLM_COUNCIL` | 完整多智能體對抗辯論鏈 | **~ $0.08 USD** |

---

## 3. 確定性數理引擎替代層 (Zero-LLM Math Engine)

當訂單被門檻閘門判定為 `0_LLM_MATH_ENGINE` 時，系統無縫切換至 100% 確定性數理管線，完全不產生任何外部 API 成本：
1. **體制判定**：在線連續漢密爾頓貝葉斯濾波器 (`BayesianHMMFactorService`)。
2. **資產配置**：動態波動率倒數與風險平價配置 (`RiskParityCVaRService`)。
3. **執行拆單**：強化學習智慧訂單路由 (`RLExecutionSmartOrderRoutingService`)。
4. **風控驗證**：統一中央風控閘門 (`UnifiedRiskGatewayService`)。

---

## 4. 節省費用追蹤與 Alpha 保留遙測 (Telemetry)

系統利用 Redis 分散式鍵值即時累計節省費用：
* **累計節省**：`inference:savings:{user_id}`（美元）。
* **月度節省**：`inference:savings:{user_id}:{YYYY-MM}`。
* **Alpha 增益貢獻**：
  $$\Delta \alpha_{\text{saved}} = \frac{\text{Saved LLM Cost}}{\text{Order Capital}} \times 10,000 \text{ bps}$$

---

## 5. 動態設定參數 (Settings Schema)

* `inference_cost_hurdle_enabled`：布林值，預設 `true`。
* `small_order_bypass_threshold_usd`：浮點數，預設 `250.00`。
* `max_inference_hurdle_ratio`：浮點數，預設 `0.0015` (15 bps)。
