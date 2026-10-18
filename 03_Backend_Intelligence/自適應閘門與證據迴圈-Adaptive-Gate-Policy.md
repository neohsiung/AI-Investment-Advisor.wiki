---
title: 自適應閘門與證據迴圈 (Adaptive Gate Policy)
description: 系統如何依實際結果自己調整閘門，但只能更保守、放寬一律由人核准；學習訊號、更新規則與統計力的實話（設計中，尚未上線）
tags: [design, adaptive, gate-policy, learning, evidence, self-evolution]
version: 0.1.0
created: 2026-10-17
updated: 2026-10-17
---

# 自適應閘門與證據迴圈 (Adaptive Gate Policy)

> **2026-10-18 修訂：** 本頁「放寬一律由人核准、系統只能收緊」的設計已被自治章程取代：人只簽一次 ADR-003，範圍內的放寬由引擎在驗證且趨勢成形後自動執行，D 類（判斷變更的機制）仍只能收緊。見 [參數登錄檔](參數登錄檔-Parameter-Registry)。以下內容在章程落地前保留作為背景。

> **狀態：設計中，尚未上線。** 依賴 [提案驗證器與單一下單者](提案驗證器與單一下單者-Proposal-Validator) 先落地（WP3–WP5）。

### 版本紀錄 (Version History)

| Date | Version | 這一版換掉了哪個想法 | Author |
| :--- | :--- | :--- | :--- |
| 2026-10-17 | v0.1 | 初版設計。原本想讓「演化」直接調正式設定；這一版改為：調緊由凍結的 `gate_policy` 在決策當下用證據算出，**不寫任何 live 設定**，放寬只能產生提案列等人核准。 | Claude（Opus 設計） |

> **English summary.** The system should adapt, but automatic adaptation may only make gates stricter; every loosening is a proposal row a human approves. Trust and thresholds are computed at decision time by a frozen `gate_policy` from proposal outcomes (real and counterfactual) using a direction-adjusted alpha, never written to live settings. Statistical power is low at this account size, so "graduation" means a healthy process, not a proven edge.

## 控制迴圈

```mermaid
flowchart TB
  O[("decision_outcomes<br/>實際＋反事實，signed net alpha")] --> GPf["gate_policy.py<br/>決策時計算 k_s、Δ、有效模式"]
  WD["看門狗 K1–K7"] --> GPf
  GPf -->|只能更保守| VAL["proposal_validator"]
  GPf -->|證據夠強| PR[("gate_policy_proposals")]
  PR -.-> H{{"人工核准（R3／ADR）"}}
  H -.-> CFG["人核准的上限"]
  CFG --> GPf
  LAB["strategy_lab._register<br/>family = gate_policy"] --> N["試驗次數 N → DSR"]
  N --> GPf
  classDef human fill:#fde,stroke:#c06;
  class H,CFG human
```

讀這張圖：粉紅色是人工邊界；邊界以內，系統只能往保守方向自己動；每一次調整公式本身都算一次試驗，計入多重檢定。

## 哪些可以自己調、哪些凍結

| 參數 | 自動可調？ | 範圍 |
| :--- | :--- | :--- |
| mission 所有數值、K1–K7、晉升門檻、資本上限、單一下單者、安全出場名單 | **凍結**（R3＋ADR） | — |
| 各來源信任係數 k_s ∈ {0, ½, 1} | 自動只能降 | 升回需人核准 |
| 分數門檻 θ = θ_base + Δ，Δ ∈ [0, +2] | 自動只能升 | 降到 θ_base 以下需人核准 |
| 部位比例 | 自動只能降 | ≤ `max_initial_live_weight_pct` |
| 執行模式 | 自動只能往 `observe`（只記錄、0 下單） | 往 `enforce` 需人核准 |

## 學習訊號與更新規則

- **訊號**：`signed_alpha = alpha × (BUY = +1，SELL = −1)`。目前 `outcome_reflection_service` 的 alpha 沒看訊號方向，對賣單方向是反的，必須先修；`net = signed_alpha − 來回摩擦 − LLM 分攤成本`。
- **樣本**：實際成交與被拒提案的反事實；近 26 週，半衰期 13 週；5 天與 63 天分開看。
- **自動調緊**：n ≥ 10 且 mean + 1·se < 0 → 降一級；K 違規、`validator_error`、7 天內 `exec_failed` ≥ 2 → 立即。
- **放寬提案**：n ≥ 30、5d 與 63d 方向一致且 mean − 2·se > 0、DSR ≥ mission 門檻 → 只寫提案列，每季最多一級。
- **衰減**：近 13 週有效樣本不足時，回到保守先驗；沒有證據就預設保守。

## 風險階梯

```mermaid
stateDiagram-v2
  off --> shadow: 人工設定（WP5）
  shadow --> enforce: ADR-003＋人工（一次）
  enforce --> observe: 自動（讀取時鉗制）
  observe --> enforce: 提案列＋人工一鍵核准
  enforce --> shadow: 只有人工回滾
```

自動降級的目標是 `observe`，**絕不是 `shadow`**：影子模式下 LLM 的數量仍會進 executor，比強制模式更危險。

## 統計力的實話

單股 5 天 alpha 的標準差約 3–4%（估計，未用本專案資料驗證）。要在 t = 2 偵測 +0.5% 的優勢約需 200 筆，t = 3 約 450 筆；以警報頻率要好幾年，63 天結果還落後一季。所以「畢業」只代表流程健康，不代表優勢已證明。

## 尚未驗證

- LLM 每筆決策的實際成本：`llm_real_cost_daily` 以日與 key 記帳，只能用分攤估計。
- K5（β 調整後淨超額）目前不可量測，不能用來驅動自動降級；改用執行期指標 K6r（近 7 天 `validator_error`／`fallback` 筆數，規劃中）。
