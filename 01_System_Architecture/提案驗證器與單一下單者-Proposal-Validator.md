---
title: 提案驗證器與單一下單者 (Proposal Validator & Single Executor)
description: 「LLM 只提案、確定性程式定案、只有 executor 能下單」的設計；提案生命週期、失效模式與切換順序（設計中，尚未上線）
tags: [design, proposal, validator, executor, risk, sentinel]
version: 0.1.0
created: 2026-10-17
updated: 2026-10-17
---

# 提案驗證器與單一下單者 (Proposal Validator & Single Executor)

> **狀態（2026-10-17）：** WP1／WP2／WP3／WP5b 已上線；WP4（驗證器）與 WP5（影子模式）已合併但**尚未部署**；WP6（強制模式）尚未開始。規格在專案內 `docs/plans/p3b_p3c_spec.md`（該目錄不進 git）。設計中的圖與失效模式表仍是目標狀態。

### 版本紀錄 (Version History)

| Date | Version | 這一版換掉了哪個想法 | Author |
| :--- | :--- | :--- | :--- |
| 2026-10-17 | v0.1 | 初版設計。以前 LLM 輸出的數量與信心分數會直接進下單服務（抽取失敗時用數量 1.0、信心 7 靜默補值）；新設計讓 LLM 只能填方向、理由與證據，金額與分數一律由確定性驗證器決定。 | Claude（Opus 設計） |

> **English summary.** Today the Sentinel Council path can pass LLM-chosen quantity and confidence straight to the executor, and its emergency protocol can liquidate every holding and buy SQQQ from LLM text. The design: the LLM only proposes (direction, rationale, evidence); a pure validator composes mission bounds, capital policy, a fresh research score, sell-pairing and the risk gateway; the executor accepts only approved proposals read back from the database. Nothing here is live yet except the legacy-evolution gates.

## 架構與資料流

```mermaid
flowchart LR
  subgraph LLM["LLM（只能提案）"]
    C["Council 共識"] --> X["extract_actions<br/>只取 ticker／方向／理由／證據"]
  end
  X --> P[("trade_proposals<br/>status=proposed")]
  P --> V{{"proposal_validator<br/>純函式"}}
  V -- 讀 --> M["mission.yaml 凍結"]
  V -- 讀 --> CP["capital_policy"]
  V -- 讀 --> RS["ticker_research 最新＋時效"]
  V -- 讀 --> GP["gate_policy（決策時計算）"]
  V -- 讀 --> WD["看門狗最新結果"]
  V -- 呼叫 --> GW["UnifiedRiskGateway"]
  V -->|approved| EX["executor.execute_proposal<br/>從 DB 重讀"]
  V -->|rejected| CF[("decision_outcomes<br/>is_counterfactual")]
  EX --> BR["eToro"]
  EX --> DO[("decision_outcomes<br/>proposal_id")]
```

讀這張圖：LLM 只出現在左上角；中間的驗證器不含任何 LLM 呼叫；executor 不接受外部傳入的數量或分數。

## 時序與狀態

```mermaid
sequenceDiagram
  participant S as Sentinel
  participant V as Validator
  participant G as Gateway
  participant E as Executor
  participant L as Ledger(DB)
  S->>L: INSERT proposal（idempotency_key 唯一）
  S->>V: validate(proposal_id)
  V->>G: evaluate_trade_risk
  G-->>V: allowed / degraded / error
  V->>L: UPDATE approved|rejected、金額、分數、理由
  alt rejected
    V->>L: 反事實結果列（5d、63d）
  else approved
    S->>E: execute_proposal(id)
    E->>L: CAS approved→submitting
    E->>G: 下單前再檢查（gateway 錯誤＝買賣皆擋）
    E->>L: executed | exec_failed
  end
```

```mermaid
stateDiagram-v2
  [*] --> proposed
  proposed --> rejected: schema／分數／資本／配對／gateway 失敗
  proposed --> approved: 全部通過
  approved --> submitting: CAS 防重複送單
  submitting --> executed
  submitting --> exec_failed
  approved --> expired: 超過 TTL
  rejected --> scored_cf: 5d／63d 反事實
  executed --> scored: 5d／63d 實際
```

## 驗證器的檢查順序

1. **Schema**：只接受 BUY／SELL；保留字標的拒絕；LLM 若帶 `quantity`／`score`／`confidence` 一律拒絕（`llm_supplied_size`）。
2. **使命與資本**：`load_mission()` 的上下界；`capital_policy.tradable_capital` 為 0 即拒絕。
3. **確定性分數**：用 `ticker_research` 最新一筆，沿用既有時效；缺或過期就拒絕，絕不用 LLM 評分。
4. **賣單配對**：`rebalance_guard.evaluate_sells`；沒有配對買單的主觀賣出，自動配一筆等額 SPY 買單且必須走 `execute_benchmark_parking`，做不到就拒絕（`no_replacement_plan`）。
5. **買單大小**：固定規則，上限為 `max_initial_live_weight_pct` 與單筆上限的較小者。
6. **風控閘門**：`UnifiedRiskGateway`；只要有降級護欄（`_degraded_guards`）就拒絕。

可跳過配對的真正安全出場只有凍結名單：`stop_loss`、`trailing_stop_loss`、`trailing_stop`、`emergency_exit`、`macro_volatility_hedge`；它們仍會寫提案列並計入 K3。

## 失效模式

| 失效 | 行為（fail-closed） | 抓它的測試 |
| :--- | :--- | :--- |
| 驗證器例外 | 影子模式記 warning 並維持舊行為；強制模式拒絕且不呼叫 executor | `test_enforce_validator_raises_no_executor_call` |
| 研究分數過期或缺失 | 拒絕 `stale_score`／`missing_score` | `test_reject_stale_research_score` |
| 閘門停擺或有降級護欄 | 驗證器拒絕；`execute_proposal` 對買賣都擋 | `test_gateway_degraded_rejects` |
| 分數為 None 進入 executor | 驗證器核准時分數必為數值；`execute_proposal` 見 None 即拒絕 | `test_approved_score_always_numeric` |
| 重複送單 | 唯一鍵＋approved→submitting 的 CAS | `test_execute_proposal_cas_once` |
| 抓不到價格時的數量備援 1.0 | 改為拒絕下單 | `test_no_quantity_fallback_on_sell_without_price` |

以上測試名稱是**規劃中的測試**，尚未存在；實作時先寫。

## 切換順序與對真實下單的影響

| 步驟 | 內容 | 是否改變真實下單 |
| :--- | :--- | :--- |
| WP1、WP2 | 舊演化任務閘門、不變量擴大 | 已上線；移除一個買進觸發來源 |
| WP3 | 遷移 027：`trade_proposals`、`decision_outcomes` 欄位 | 否 |
| WP5b | 緊急協定改為只通知，移除 SQQQ 自動買單 | 是：移除一個全清倉來源 |
| WP4 | 驗證器與閘門政策（未接線） | 否 |
| WP5 | 事件路徑影子模式（下單參數與現在完全相同） | 否，只多寫資料庫 |
| WP6 | 事件路徑強制模式 | **是**，需 ADR-003 與人核准 |

## 已知風險（程式碼已確認）

- Sentinel 的 Council 路徑沒有讀 `event_llm_mode`；歷史上 0 筆成交，但路徑是活的。
- `sentinel_service.py` 的緊急協定在 CRITICAL／VIX>35 且共識文字含關鍵字時，會對每一檔持倉下賣單並買 SQQQ，且兩筆都沒有帶 `strategy_name`。
- executor 內有 `quantity = 1.0` 的備援（賣單取不到價格時會變成賣 1 股）。

驗證：`grep -n "Emergency" src/services/sentinel_service.py` 與 `grep -n "quantity = 1.0" src/services/automated_trading_service.py`（行號以 2026-10-17 的程式碼為準）。
