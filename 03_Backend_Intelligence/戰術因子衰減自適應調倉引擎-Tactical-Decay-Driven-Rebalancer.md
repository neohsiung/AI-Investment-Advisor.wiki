# 戰術因子衰減自適應調倉引擎 (Tactical Decay-Driven Portfolio Rebalancer)

## 1. 概述與問題背景 (Context & Problem Statement)
在 Phase 66 建立的 `FactorOrthogonalAttributionService` 中，系統已具備精算各因子一階自相關半衰期 $t_{1/2}$、滾動預測能力 IC、三級健康體制（`ACTIVE_HEALTHY`, `DECAYING_CROWDED`, `EXHAUSTED_INVERTED`）與動態傾斜調節乘數（Tilting Multipliers: $0.0\times \sim 1.25\times$）之能力。

然而，若這些衰減訊號僅作為被動監控看板（Dashboard），交易系統在實際進行資產配置與再平衡時，仍會依照靜態或未經衰減修正的因子權重配置資產：
1. **策略擁擠與風格回撤 (Style Drawdown from Decayed Factors)**：
   * 當某因子（如價值 Value 或動能 Momentum）因資金過度湧入或市場結構轉變，半衰期崩塌至 2 日以下且 IC 轉負（`EXHAUSTED_INVERTED`）時，若投組仍維持原比例配置，將不可避免地承擔嚴重的風格回撤。
2. **缺乏即時閉環調倉機制 (Lack of Closed-Loop Rebalancing)**：
   * 系統需要一個能夠自動將衰減因子權重打折或剔除，並將釋出的資本動態超配至 Alpha 充沛之健康因子，同時結合凸優化（Convex Sharpe Optimization）與微觀手續費摩擦門檻的自適應調倉引擎。

Phase 67 實裝了 **`TacticalDecayRebalancerService`**，以 **0-LLM 數理引擎** 實現衰減自適應因子權重融合、衰減感知凸最優夏普比率求解、部位漂移容差帶過濾與換手率上限保護，並透過 `ConversationRouter` 提供 0-Latency 即時指令 `/rebalance` 與 `/rebalance plan`。

---

## 2. 核心架構與數理模型 (Architecture & Mathematical Formulations)

### 2.1 閉環衰減自適應因子權重融合 (Decay-Adjusted Factor Weight Fusion)
基礎因子權重 $w_k^{\text{base}}$ 來自 `TacticalFactorRotationService` 之市場體制（Early Rebound, Bull Acceleration, Late Cycle Value, Defensive Consolidation）或連續 HMM 濾波。

系統調用 `FactorOrthogonalAttributionService` 取得各因子的即時傾斜乘數 $M_k^{\text{decay}}$：
$$w_k^{\text{decay}} = w_k^{\text{base}} \times M_k^{\text{decay}}$$

**防守重分配與單體歸一化 (Defensive Redistribution & Simplex Normalization)**：
* 若因子為 `EXHAUSTED_INVERTED`，其權重強制歸零 ($w_k^{\text{decay}} = 0$)。
* 扣減之多餘權重優先按比例重分配至 `ACTIVE_HEALTHY` 健康因子；若無健康因子，則回流至低波/品質防禦因子或維持為現金。
* 單體投影歸一化保證總權重收斂至 100%：
  $$w_k^* = \frac{w_k^{\text{decay}}}{\sum_{j=1}^K w_j^{\text{decay}}}$$

```mermaid
flowchart TD
    BaseWeights["市場體制基礎因子權重 w_base"] --> Tilting["因子健康體制 & 傾斜乘數 M_decay"]
    Tilting --> RawAdj["加權打折/超配: w_decay = w_base * M_decay"]
    RawAdj --> CheckExhausted{"是否有因子失效<br>(EXHAUSTED)?"}
    CheckExhausted -- 是 --> ZeroOut["失效因子權重強制歸零 (0.0x)<br>多餘權重重分配至健康因子"]
    CheckExhausted -- 否 --> Simplex["有界單體投影歸一化<br>∑ w_k* = 100%"]
    ZeroOut --> Simplex
    Simplex --> Convex["注入 Convex Sharpe 凸二次規劃引擎"]
```

### 2.2 衰減感知候選標的 Alpha 彈性重定價與凸優化求解 (Convex Sharpe Sizing)
候選標的之預期收益向量 $\mu_i$ 根據衰減調節後的因子權重 $w_k^*$ 重新加權定價：
$$\mu_i = r_f + \beta_i (\mu_{\text{mkt}} - r_f) + \sum_{k=1}^K w_k^* \cdot \text{FactorScore}_{i, k}^{\perp} \times \text{FactorRiskPremium}_k$$

調用 `MultiFactorConvexSharpeOptimizerService` 之有界單體投影梯度上升求解最優切點投組（Tangency Portfolio Max Sharpe Ratio）：
$$\text{Maximize } \text{SR}(w) = \frac{w^T \mu - r_f}{\sqrt{w^T \Sigma_{\text{shrink}} w}}$$
* **約束條件**：
  $$\sum_{i=1}^N w_i = 1.0, \quad 0 \le w_i \le w_{\text{max}} \quad (\text{預設 25% 剛性上限})$$
* **防守現金隔離**：保留 20% 剛性現金儲備，可投資淨值為 $\text{TotalNLV} \times 0.80$。目標權重縮放為 $w_i^{\text{target}} = 0.80 \times w_i^{\text{optimal}}$。

### 2.3 部位漂移檢驗與調倉計畫生成 (Drift & Friction Gate)
1. **部位漂移量計算**：
   $$\Delta w_i = w_i^{\text{target}} - w_i^{\text{current}}$$
2. **容差門檻過濾 (Friction-Aware Gate)**：
   * 若 $|\Delta w_i| < \text{drift\_threshold}$（預設 3.0%），視為微小市場波動，標記為 `HOLD` 不予調倉，節省雙向交易手續費與盤口點差。
   * 若 $|\Delta w_i| \ge 3.0\%$ 且訂單金額 $\ge \$10.00$ USD，標記為 `BUY`（低配增持）或 `SELL`（超配減持）。
3. **換手率硬性上限保護 (Turnover Cap)**：
   $$\text{TotalTurnover} = \frac{1}{2} \sum_{i=1}^N |\Delta w_i|$$
   * 若 $\text{TotalTurnover} > \text{max\_turnover}$（預設 25%），按比例等比縮小各筆訂單調倉規模：
     $$\text{Scale} = \frac{\text{max\_turnover}}{\text{TotalTurnover}}, \quad \Delta w_i \leftarrow \Delta w_i \times \text{Scale}$$
4. **訂單執行順序契約**：賣單 `SELL` 優先撮合成交釋放流動性，買單 `BUY` 自動受限於可用資金與 80% 總投資額度上限。

---

## 3. 0-LLM 即時指令直通 (`ConversationRouter`)

用戶可在 Telegram 或聊天介面直接輸入系統指令，**0 秒延遲、0 Token 消耗** 即時取得調倉決策儀表板與詳細執行計畫：

### 3.1 衰減調倉儀表板 (`/rebalance` 或 `/factor rebalance`)
* **指令**：`/rebalance` 或 `/factor rebalance` 或 `/decay rebalance`
* **回傳卡片範例**：
```text
🔄 戰術因子衰減自適應調倉儀表 (Phase 67)
📊 市場體制: BULL_ACCELERATION | 狀態: 🛡️ 觸發衰減自適應調倉
──────────────────────────────────────────────
💼 投組總淨值: $20,000.00 | 💵 可用現金: $4,000.00
🛡️ 剛性防守現金儲備 (20%): $4,000.00
📈 預估調倉單向換手率: 18.45%
──────────────────────────────────────────────
🧬 因子衰減前後權重對比 (Decay-Adjusted Factor Tilting):
| 因子名稱 | 體制基礎 | 衰減調節 | 半衰期 | 修正後權重 | 權重變動 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| 🟢 動能風格 (Momentum) | 35.0% | 1.05x | 7.3日 | 36.8% | +5.0% |
| 🟢 聰明錢主力 (Smart Money) | 25.0% | 1.10x | 6.0日 | 27.5% | +10.0% |
| 🟢 品質風格 (Quality) | 20.0% | 1.02x | 5.9日 | 20.4% | +2.0% |
| 🟡 價值風格 (Value) | 10.0% | 0.75x | 5.4日 | 7.5% | -25.0% |
| 🟡 流動性溢價 (Liquidity) | 10.0% | 0.75x | 5.0日 | 7.5% | -25.0% |
| 🔴 低波防禦 (Low Vol) | 0.0% | 0.00x | 4.6日 | 0.0% | 0.0% |
──────────────────────────────────────────────
📋 建議調倉操作名冊 (2 檔動作標的):
| 動作 | 標的 | 當前權重 | 目標權重 | 漂移差額 | 預估金額 | 主要驅動因子 |
| :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| 🔴 減碼 | XOM | 36.0% | 7.5% | -28.5% | $5,700.00 | 價值風格 (Value) |
| 🟢 增持 | NVDA | 3.4% | 20.0% | +16.6% | $3,325.00 | 動能風格 (Momentum) |
──────────────────────────────────────────────
💡 調倉總結: 市場體制 [BULL_ACCELERATION]：評估 6 大因子健康度。總淨值 $20,000.00，保留 20% 防守現金 ($4,000.00)。觸發自適應調倉，預估單向換手率 18.45%。
- 💡 提示：輸入 `/rebalance plan` 可檢視包含具體下單股數與詳細摩擦檢驗的執行計畫。
```

### 3.2 詳細執行方案 (`/rebalance plan`)
* **指令**：`/rebalance plan` 或 `/decay plan`
* **回傳方案範例**：
```text
📝 戰術因子衰減調倉執行方案 (Rebalance Execution Plan)
📅 評估時間: 2026-10-15 08:15:00 UTC
──────────────────────────────────────────────
🚀 即將排程執行之調倉訂單:
1. **[SELL 減碼賣出] XOM**
   • 調倉股數: 47.50 股 (現有 60.00 股 ➔ 目標 12.50 股)
   • 現價: $120.00 | 預估成交金額: $5,700.00
   • 權重變動: 36.0% ➔ 7.5% (漂移 -28.5%)
   • 調倉理由: 因 價值風格 (Value) 因子擁擠/衰退或部位超配，建議防守減持

2. **[BUY 增持買入] NVDA**
   • 調倉股數: 24.62 股 (現有 5.00 股 ➔ 目標 29.62 股)
   • 現價: $135.00 | 預估成交金額: $3,325.00
   • 權重變動: 3.4% ➔ 20.0% (漂移 +16.6%)
   • 調倉理由: 因 動能風格 (Momentum) IC 充沛健康且最優夏普加配，建議增持
──────────────────────────────────────────────
🛡️ 微觀摩擦與風控承諾:
- 嚴格執行 50~80 bps 摩擦門檻過濾，杜絕頻繁換倉。
- 賣單 SELL 優先成交以釋放現金，買單 BUY 自動受限於 80% 總投資額度上限。
```

---

## 4. 系統配置參數 (`config/settings_schema.yaml`)

| 配置鍵名 | 型態 | 預設值 | 允許範圍 | 說明 |
| :--- | :---: | :---: | :---: | :--- |
| `enable_tactical_decay_rebalancing` | `bool` | `true` | - | 啟用戰術因子衰減自適應調倉引擎 |
| `decay_rebalance_drift_threshold` | `float` | `0.03` | `0.01` ~ `0.15` | 觸發再平衡換倉之最低目標權重漂移門檻（預設 3%），過濾摩擦損耗 |
| `decay_rebalance_max_turnover` | `float` | `0.25` | `0.05` ~ `0.60` | 單次再平衡週期允許之總單向換手率上限（預設 25%），防範過度交易 |
| `decay_rebalance_enforce_friction_hurdle` | `bool` | `true` | - | 換倉前強制檢驗超額收益是否超越雙向手續費與盤口點差之機會成本門檻 |

---

## 5. 驗證與測試體系 (Verification & Quality Gates)

1. **單元測試套件**：
   * `tests/unit/services/test_tactical_decay_rebalancer_service.py`：涵蓋基礎權重與衰減調節融合、失效因子歸零與防守重分配、凸最優夏普比率求解、部位漂移計算、換手率上限約束、未初始化帳號降級與 Redis 快取持久化（10 測試全數通過）。
   * `tests/unit/core/test_conversation_router_p67.py`：涵蓋 `/rebalance`、`/rebalance plan`、`/factor rebalance`、`/decay rebalance` 與中文自然語言關鍵字（5 測試全數通過）。
2. **本地全量預檢 (`./scripts/pre_push_check.sh`)**：
   * Ruff 作用域掃描：0 警告 / 0 陰影錯誤。
   * Bandit SAST 安全掃描：0 高/中風險漏洞。
   * Wiki 平面鏈結校驗：0 斷鏈。
   * 792 項核心量化與防護測試：**100% 綠燈通過**。
