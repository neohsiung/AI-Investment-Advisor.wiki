---
title: 治理與成本總結 (Governance & Cost Summary)
description: 2026-10 這一輪健檢到修復的因果鏈、已上線的護欄與成本改動、以及每一項的驗證指令
tags: [governance, cost, incident, summary, verification]
version: 1.0.0
created: 2026-10-17
updated: 2026-10-17
---

# 治理與成本總結 (Governance & Cost Summary)

### 版本紀錄 (Version History)

| Date | Version | 這一版換掉了哪個想法 | Author |
| :--- | :--- | :--- | :--- |
| 2026-10-17 | v1.0 | 初版。以前把「賣光」當成單點 bug 處理；這一版改為結構性問題：出場有多個觸發器、入場只有一條脆弱管線、且沒有「賣出必有換入」的約束，所以修法是加機制（護欄、不變量、看門狗），不是修某一行。 | Claude |

> **English summary.** After the 9/28–9/29 liquidation the system was audited and fixed in layers: mission-as-code and invariant tests, a rebalance guard, a pre-deploy gate, real LLM cost accounting, a single cash anchor, event analysis off by default, rotation fixes, and benchmark parking (SPY). Net excess return versus SPY is **not demonstrated**; this page records what is live and how to re-verify each claim.

## 一張圖看因果鏈與修復

```mermaid
flowchart TB
  A["9/28–9/29 ConfidenceRebalance<br/>一次賣 11 檔（寫死分數 8.5）"] --> B["Sentinel 雜訊警報<br/>（維基百科頁面當成崩盤）"]
  B --> C["10/13–10/14 反覆買賣同批標的 flip-flop"]
  C --> D["全部賣出後所有買入路徑被擋<br/>（模擬階梯單、24h 鎖、趨勢鎖）"]
  A --> E["帳本與券商分岔<br/>（現金差 $1,711）"]
  D --> F["閒置 100% 現金<br/>每天對 SPY 負超額"]
  subgraph Fix["已上線的修復"]
    G["再平衡護欄：真分數、換入計畫、≤2 檔/日"]
    H["使命檔與不變量測試、部署前閘門"]
    I["現金錨點（單列）"]
    J["事件分析預設關閉、每日上限"]
    K["換倉：持有期、同尺度分數、單筆上限、摩擦 1.0%"]
    L["SPY 基準停泊（買入、有上限）"]
  end
  A -.-> G
  C -.-> H
  E -.-> I
  D -.-> K
  F -.-> L
  B -.-> J
```

讀這張圖：實線是事故的因果，虛線指向對應的修復。沒有任何一個修復單獨解決問題；看門狗（K1–K7）負責在它們失效時發出警報。

## 已上線的改動與驗證指令

| 改動 | 行為 | 驗證指令（可重跑） |
| :--- | :--- | :--- |
| 使命檔與不變量 | 規則由 `config/mission.yaml` 單一來源；違規讓測試失敗 | `.venv/bin/python -m pytest tests/invariants tests/unit/config -q` |
| 部署前閘門 | 非 main、髒工作樹、YAML 壞掉時拒絕部署 | `scripts/predeploy_gate.sh`（見 [部署與 CI 本機關卡](部署與CI本機關卡-Deploy-And-CI-Gates)） |
| 看門狗 K1–K7 | 每日評估；無法量測者標示 `not_measurable` | `curl -s localhost:8088/api/v1/mission/status` |
| 現金錨點 | 本地帳本現金等於券商現金（K2 = ok） | 見 [現金錨點與帳本對帳](現金錨點與帳本對帳-Cash-Anchor-Reconciliation) |
| `event_llm_mode`（預設 off） | 通過免費篩選的新聞事件不呼叫 LLM、不寫影響值、不下單 | `docker exec advisor_prod_worker python -c "from src.services.settings_service import SettingsService; from src.config.owner import active_user_ids; print(SettingsService(user_id=active_user_ids()[0]).get_setting('event_llm_mode'))"` |
| 舊演化任務閘門 | `force=True` 也只回 `skipped` | 在 worker 內呼叫 `tasks.run_strategy_evolution(user_id=..., force=True)` 應回 `{'status': 'skipped', ...}`（2026-10-17 已實跑） |
| 換倉修正 | 持有滿 `rotation_min_holding_days`（預設 5）才可被換出；持倉與候選以研究分數同尺度比較；買單不超過 `batch_deploy_max_order_usd`；來回摩擦預設 1.0% | `.venv/bin/python -m pytest tests/unit/services/test_rotation_min_hold_and_cap.py tests/unit/services/test_rotation_like_for_like_scores.py -q` |
| SPY 基準停泊 | 閒置現金分批買 SPY（只買不賣、有單筆上限、每日 09:50 ET 平日） | `curl -s localhost:8088/api/v1/mission/parking-plan` |

## 目前仍紅燈與原因

| 項目 | 狀態 | 為什麼，之後怎麼辦 |
| :--- | :--- | :--- |
| K1 成本率 | 紅 | 真實花費約年化 $117（淨值 7%）；關閉事件分析後需跑滿一天再看 `llm_real_cost_daily` |
| K3 單日賣出、K4 換手 | 紅 | 9/29–10/14 的歷史事件仍在 30 天窗口內；看門狗備註會標明解除日（約 2026-11-13） |
| K5、K6、K7 | 不可量測 | 需 252 個券商錨定日；K6 目前只靠靜態測試；策略實驗室尚未產生試驗 |

## 2026-10-17 後續：已合併與已上線的差異

| 項目 | 狀態 |
| :--- | :--- |
| WP1/WP2 舊演化任務閘門、不變量擴大 | 已合併、已上線（`force=True` 驗證為 `skipped`） |
| WP3a/WP3 遷移 027、`signed_alpha`、反事實欄位 | 已合併、已上線（遷移已套用，`trade_proposals` 16 欄） |
| WP5b 緊急協定預設只通知 | 已合併、已上線（`sentinel_emergency_protocol_mode=notify`） |
| WP4 純函式驗證器與閘門政策 | 已合併；尚未接線 |
| WP5 影子模式（`trade_proposal_mode=shadow`） | 已合併；**尚未部署** |
| 設定整合（單一閘門、單一單筆上限、家族登記） | 已合併；**尚未部署**（見 [設定家族與盤點](設定家族與盤點-Settings-Families-And-Inventory)） |

教訓：疊在別的分支上的 PR，在底層 PR 以 squash 合併後會合進舊分支而不是 `main`（#177 就是如此，後以 #178 補上）；之後每個 PR 都直接指向 `main`。

## 還沒做的事（誠實清單）

- 超額報酬**沒有被證明**：動能傾斜在真實資料上 DSR 0.89（N=1）／0.32（N=12），未達晉升門檻。
- Sentinel 的緊急協定仍可由 LLM 文字觸發全清倉並買 SQQQ（歷史 0 次觸發，但程式碼是活的）；修法與提案驗證器見 [提案驗證器與單一下單者](提案驗證器與單一下單者-Proposal-Validator)。
- 映像尚未重建：合併後的 lockfile（starlette 1.x、mcp 2.x）還沒進正式環境容器。
