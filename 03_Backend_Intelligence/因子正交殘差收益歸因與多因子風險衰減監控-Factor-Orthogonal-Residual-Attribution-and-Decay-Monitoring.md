# 因子正交殘差收益歸因與多因子風險衰減監控 (Factor Orthogonal Residual Attribution & Decay Monitoring)

## 1. 概述與問題背景 (Context & Problem Statement)
在現代跨市場多因子量化交易系統中，投資組合每日的淨值變動往往是個多重力量交織的「黑盒子」：
1. **因子多重共線性與收益混淆 (Factor Confounding)**：
   * 名義上的動能因子 (Momentum) 往往隱含大量的大盤科技 Beta；名義上的低波因子 (Low Vol) 往往只是空頭成長股。
   * 若未經循序正交化拆解，投資人無法判斷超額收益究竟來自真正的個股挑選能力（特異超額 Alpha $\alpha$），抑或只是承擔了未被察覺的市場系統性風險。
2. **因子擁擠與經驗半衰期急速塌陷 (Factor Crowding & Decay)**：
   * 任何量化風格因子隨著市場資金湧入，其預測能力（資訊係數, Information Coefficient, IC）都會隨時間鈍化。
   * 當因子一階自相關半衰期崩塌至 3 日以下或 IC 轉為負值時，若系統仍維持原權重滿額配置，將導致嚴重的風格回撤（Style Drawdown）。

Phase 66 實裝了 **`FactorOrthogonalAttributionService`**，以 **0-LLM 數理引擎** 實現每日/多期多因子正交殘差收益歸因、一階自相關半衰期精算、三級因子健康體制分類與衰減自適應權重傾斜，並透過 `ConversationRouter` 提供 0-Latency 即時指令 `/attribution` 與 `/decay`。

---

## 2. 核心架構與數理模型 (Architecture & Mathematical Formulations)

### 2.1 施密特循序正交收益分解 (Sequential Gram-Schmidt Decomposition)
投資組合每日超額收益被精確分解為五大層次：
$$R_{p, t} = \alpha_{\text{idiosyncratic}} + \beta_{\text{mkt}} R_{\text{mkt}, t} + \sum_{k=1}^K \beta_k F_{k, t}^{\perp} + \beta_{\text{exec}} F_{\text{exec}, t} + \beta_{\text{fx}} F_{\text{fx}, t} + \epsilon_t$$

各收益成分定義如下：
1. **基準大盤 Beta 貢獻 (Market Systematic Beta)**：$\beta_{\text{mkt}} R_{\text{mkt}, t}$，反映 S&P 500 等系統性宏觀漲跌。
2. **5 大正交風格因子 (Orthogonal Style Factors)**：
   * **動能風格 (Momentum $\perp$)**
   * **價值風格 (Value $\perp$)**
   * **品質風格 (Quality $\perp$)**
   * **低波防禦 (Low Vol $\perp$)**
   * **流動性溢價 (Liquidity Premium $\perp$)**
3. **微觀造市利差與執行 Alpha (Execution Spread Alpha)**：$\beta_{\text{exec}} F_{\text{exec}, t}$，包含做市商摩擦抵消與主力支撐階梯吸籌省下之衝擊成本。
4. **跨市場外匯匯差損益 (Currency FX Drag/Gain)**：$\beta_{\text{fx}} F_{\text{fx}, t}$，反映美元兌本幣（如 TWD、EUR、JPY）走勢對結算淨值之匯率拖累與對沖損益。
5. **純特異超額 Alpha (Idiosyncratic Alpha $\alpha$)**：無法被上述所有已知因子解釋之純個股精選與擇時 Alpha。

```mermaid
flowchart TD
    RawRet["投資組合總收益 R_p"] --> Decompose["施密特循序正交投影引擎 (Gram-Schmidt)"]
    Decompose --> Mkt["1. 市場大盤 Beta (S&P 500)"]
    Decompose --> Style["2. 正交風格因子群 (Mom⟂, Val⟂, Qual⟂, LowVol⟂, Liq⟂)"]
    Decompose --> Exec["3. 微觀造市利差 (Spread Alpha)"]
    Decompose --> FX["4. 跨市場匯差損益 (Currency FX)"]
    Decompose --> Alpha["5. 純特異超額 Alpha (Idiosyncratic α)"]
    Decompose --> Residual["6. 殘差噪聲 ε (Model R² 解釋度)"]
```

### 2.2 正交化幾何投影與方差可加總性 (Variance Additivity)
針對去中心化之因子收益向量 $\tilde{x}_0, \tilde{x}_1, \dots, \tilde{x}_K$（其中 $\tilde{x}_0$ 為市場基準），依經濟學優先順序逐次剔除共線性投影分量：
$$u_0 = \tilde{x}_0$$
$$u_k = \tilde{x}_k - \sum_{j=0}^{k-1} \frac{\langle \tilde{x}_k, u_j \rangle}{\langle u_j, u_j \rangle + \epsilon} u_j \quad (k = 1, \dots, K)$$

由於基底向量相互正交（$\langle u_i, u_j \rangle = 0, \forall i \ne j$），回歸係數與方差具有嚴格獨立可加總性：
$$\beta_j = \frac{\langle \tilde{y}, u_j \rangle}{\|u_j\|^2 + \epsilon}$$
$$\text{Var}(R_p) = \sum_{j=0}^K \beta_j^2 \text{Var}(u_j) + \text{Var}(\epsilon)$$
$$\text{Marginal } R_j^2 = \frac{\beta_j^2 \text{Var}(u_j)}{\text{Var}(R_p)}, \quad R^2 = \sum_{j=0}^K \text{Marginal } R_j^2$$

### 2.3 因子風險衰減與半衰期精算 (Decay & Half-Life Modeling)
系統計算各因子之滾動預測能力與自相關半衰期：
1. **滾動資訊係數 (Rolling IC & IC_IR)**：
   $$\text{IC}_t = \text{Corr}(F_{k, t}, R_{p, t+1})$$
   $$\text{IC\_IR} = \frac{\mu_{\text{IC}}}{\sigma_{\text{IC}} + 1e-6}$$
2. **一階自相關係數 $\rho_1$ 與半衰期 $t_{1/2}$**：
   $$\rho_1 = \text{Corr}(F_{k, t}, F_{k, t-1})$$
   $$t_{1/2} = -\frac{\ln 2}{\ln \max(0.05, \min(0.98, |\rho_1|))}$$

### 2.4 三級健康體制分類與動態權重傾斜 (Health Regimes & Tilting)

| 健康體制 | 判斷條件 | 權重調節乘數 (Tilting) | 處置行動與建議 |
| :--- | :--- | :---: | :--- |
| **`ACTIVE_HEALTHY`** (綠燈充沛) | $\text{IC} > 0.035 \text{ 且 } t_{1/2} \ge 5\text{日 且 } \text{IC\_IR} \ge 0.5$ | **$1.00 \sim 1.25\times$** | Alpha 充沛健康，依 IC 彈性超配放大 |
| **`DECAYING_CROWDED`** (黃燈擁擠) | $0.02 \le \text{IC} \le 0.035 \text{ 或 } 2\text{日} \le t_{1/2} < 5\text{日}$ | **$0.50 \sim 0.75\times$** | 因子擁擠鈍化，依半衰期比例打折防守 |
| **`EXHAUSTED_INVERTED`** (紅燈失效) | $\text{IC} < 0.02 \text{ 或 } t_{1/2} < 2\text{日}$ | **$0.00\times$** | 因子失效或反轉，強制剔除歸零 (Haircut 100%) |

---

## 3. 0-LLM 即時指令直通 (`ConversationRouter`)

用戶可在 Telegram 或聊天介面直接輸入系統指令，**0 秒延遲、0 Token 消耗** 即時取得投組歸因與因子衰減看板：

### 3.1 收益歸因指令 (`/attribution` 或 `/factor attribution`)
* **基本查詢**：`/attribution`（預設評估近 60 個交易日）
* **自訂天數**：`/attribution 30` 或 `/attribution 90`
* **回傳卡片範例**：
```text
📊 投組多因子正交殘差收益歸因儀表 (Phase 66)
📅 回測評估區間: 近 60 個交易日 | 模型解釋度 R²: 84.50%
────────────────────────────────────────────
💼 投組總收益: +8.42%
📈 基準大盤收益: +3.48%
🟢 主動超額收益 (Active Return): +4.94%
🟢 純特異超額 Alpha (Idiosyncratic α): +2.70%
────────────────────────────────────────────
🔍 多因子施密特正交分解 (Gram-Schmidt Decomposition):
| 因子維度 | 暴露 Beta | 因子收益 | 收益貢獻 | 風險解釋度 |
| :--- | :---: | :---: | :---: | :---: |
| 市場大盤 (S&P 500) | 1.05 | +3.48% | +3.65% | 45.2% |
| 動能風格 (Momentum ⟂) | 0.25 | +2.10% | +0.52% | 12.4% |
| 品質風格 (Quality ⟂) | 0.18 | +1.56% | +0.28% | 8.1% |
| 價值風格 (Value ⟂) | 0.12 | +1.26% | +0.15% | 5.3% |
| 低波防禦 (Low Vol ⟂) | 0.08 | +0.90% | +0.07% | 3.2% |
| 流動性溢價 (Liquidity ⟂) | 0.14 | +1.44% | +0.20% | 6.0% |
| 微觀造市利差 (Spread Alpha) | 0.90 | +0.72% | +0.65% | 3.5% |
| 跨幣匯差損益 (Currency FX) | 1.00 | -0.30% | -0.30% | 0.8% |
| 純特異超額 Alpha (Idiosyncratic α) | 1.00 | +2.70% | +2.70% | 15.5% |
```

### 3.2 因子衰減監控看板 (`/decay` 或 `/factor decay`)
* **指令**：`/decay` 或 `/factor decay` 或 `/halflife`
* **回傳看板範例**：
```text
⏱️ 量化多因子風險衰減與半衰期監控看板 (Factor Decay Board)
⚡ 0-LLM 數理引擎 | 因子擁擠度、滾動 IC 與自適應權重傾斜
──────────────────────────────────────────────
| 因子名稱 | 滾動 IC | IC_IR | 一階自相關 | 半衰期 | 健康體制 | 權重傾斜 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| 市場大盤 (S&P 500) | +0.052 | 1.20 | 0.940 | 11.2日 | 🟢 充沛 | 1.08x |
| 動能風格 (Momentum ⟂) | +0.046 | 1.15 | 0.910 | 7.4日 | 🟢 充沛 | 1.05x |
| 品質風格 (Quality ⟂) | +0.039 | 0.95 | 0.890 | 6.0日 | 🟢 充沛 | 1.02x |
| 價值風格 (Value ⟂) | +0.034 | 0.82 | 0.880 | 5.4日 | 🟡 擁擠 | 0.77x |
| 低波防禦 (Low Vol ⟂) | +0.028 | 0.65 | 0.860 | 4.6日 | 🟡 擁擠 | 0.73x |
| 流動性溢價 (Liquidity ⟂) | +0.036 | 0.88 | 0.870 | 5.0日 | 🟢 充沛 | 1.00x |
| 微觀造市利差 (Spread Alpha) | +0.021 | 0.55 | 0.720 | 2.1日 | 🟡 擁擠 | 0.61x |
| 跨幣匯差損益 (Currency FX) | +0.012 | 0.35 | 0.830 | 3.7日 | 🔴 失效 | 0.00x |
```

---

## 4. 系統配置參數 (`config/settings_schema.yaml`)

| 配置鍵名 | 型態 | 預設值 | 允許範圍 | 說明 |
| :--- | :---: | :---: | :---: | :--- |
| `enable_factor_orthogonal_attribution` | `bool` | `true` | - | 啟用因子正交殘差收益歸因與風險衰減半衰期監控 |
| `factor_attribution_lookback_days` | `int` | `60` | `10` ~ `252` | 多因子正交收益分解與多元迴歸之滾動歷史回測天數 |
| `factor_decay_haircut_threshold` | `float` | `0.02` | `0.00` ~ `0.20` | 因子滾動資訊係數（IC）低於此門檻時視為失效，權重強制打折歸零 |
| `min_factor_half_life_days` | `int` | `5` | `1` ~ `30` | 因子一階自相關半衰期低於此天數時判定擁擠鈍化，觸發防守權重打折 |

---

## 5. 驗證與測試體系 (Verification & Quality Gates)

1. **單元測試套件**：
   * `tests/unit/services/test_factor_orthogonal_attribution_service.py`：涵蓋一階自相關係數、自相關半衰期精算、健康體制分類、施密特正交收益分解、方差解釋度 $R^2$、先驗降級與 Redis 快取持久化（11 測試全數通過）。
   * `tests/unit/core/test_conversation_router_p66.py`：涵蓋 `/attribution`、`/attribution 30`、`/factor attribution`、`/decay`、`/factor decay` 與中文自然語言關鍵字（6 測試全數通過）。
2. **本地全量預檢 (`./scripts/pre_push_check.sh`)**：
   * Ruff 作用域掃描：0 警告 / 0 陰影錯誤。
   * Bandit SAST 安全掃描：0 高/中風險漏洞。
   * Wiki 平面鏈結校驗：0 斷鏈。
   * 777 項核心量化與防護測試：**100% 綠燈通過**。
