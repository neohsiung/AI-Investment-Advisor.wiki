---
title: 自治章程 ADR-003 (Autonomy Charter)
description: 操作者簽一次的章程：登錄檔內的門檻由引擎依五條件檢定自動調整，憲法與判斷機制本身不可自動放寬；停機狀態獨立於 ai_trading_enabled。合併即簽署，G11 前不生效。
tags: [adr, charter, governance, r3, autonomy, halt]
version: 1.0.0
created: 2026-10-19
updated: 2026-10-19
---

# 自治章程 ADR-003 (Autonomy Charter)

> **English summary.** ADR-003 is the one human signature that lets the system change its own judgment thresholds. Registered keys in `config/parameter_registry.yaml` may be tightened on one trigger and loosened only when five code-checked conditions hold (confidence sequence at 0.05/N_cum, 21-day and 63-day window agreement, at least 30 settled marginal decisions, regime stability). A constitution and the class-D "judge" parameters can never be loosened by automation; halts use a separate `charter_state`, never `ai_trading_enabled`. Merging the PR is the signature; nothing changes behaviour until milestone G11 criteria hold. Expect zero to one loosening per year (estimate).

### 版本紀錄 (Version History)

| Date | Version | 這一版換掉了哪個想法 | Author |
| :--- | :--- | :--- | :--- |
| 2026-10-19 | v1.0.0 | 初版。把「放寬一律需人核准」換成「簽一次章程，登錄範圍內由引擎自動、其餘不變」。 | Claude Sonnet 5.5 |

## 這份章程決定什麼

操作者只簽這一次。簽了之後：登錄檔內的參數變更自動執行，取代原本 `danger:true` 參數的逐筆人工確認，改由週報加即時通知；人只剩五件事：簽章程、管券商憑證與入金、緊急停止、解除自己按下的停止、讀週報。**合併 ADR-003 的 PR 就是簽署**；實際生效要等 G11 的啟用條件全部成立（見下）。修改登錄檔或章程本身仍屬 R3。

## charter_state 狀態機

```mermaid
stateDiagram-v2
  [*] --> dry_run
  dry_run --> apply: G11 六項條件成立（程式判定）
  apply --> tighten_only: 最近 4 次放寬有 2 次回滾
  apply --> frozen: K1 / K3 / K4 違規
  tighten_only --> frozen: K1 / K3 / K4 違規
  frozen --> apply: 到 clears_on 自動恢復
  frozen --> tighten_only: 恢復但引擎已降級
  apply --> human_stop: 人按緊急停止
  tighten_only --> human_stop: 人按緊急停止
  frozen --> human_stop: 人按緊急停止
  dry_run --> human_stop: 人按緊急停止
  human_stop --> dry_run: 只有人能解除
```

讀這張圖：`frozen` 只停非安全的新單，不自動清倉；恢復後由 parking 在預算內補齊。`human_stop` 優先於一切，且人工的 `/resume`、`reset_lockout` 不得清除它。停機狀態獨立存放，因為 `ai_trading_enabled` 會被一鍵寫回 true。

## 誰決定什麼

| 事項 | 決定者 | 備註 |
| :--- | :--- | :--- |
| 簽章程、改登錄檔或章程 | 人（R3） | 合併 PR 即簽署 |
| 登錄範圍內 A／B 類參數的收緊 | 引擎 | 單一觸發：CUSUM 報警、任一 K 違規、gate_policy 負證據 |
| 登錄範圍內 A／B 類參數的放寬 | 引擎 | 五條件全部成立 |
| D 類（DSR／t 門檻、預算、K1–K7、結算期間） | 引擎只能收緊 | 評審者不能放寬自己 |
| 憲法（單一執行器、LLM 只提案、不 exec 生成碼、fail-closed 與約束 0、券商權限範圍、`mission.objective`、檢定方法與 N_cum 算法） | 無人自動化 | 改動需人與 ADR；`single_order_executor`、`min_deflated_sharpe` 另由測試釘住 |
| 停機與恢復 | 程式（K1/K3/K4）、人（緊急停止） | 人的停止優先 |
| 每週讀報 | 人 | 即時通知只有：套用、回滾、停機、恢復、降級 |

## 放寬的五條件與節制規則

五條全部成立才放寬（程式判定）：

1. 任意時點有效的信賴下界（常態混合信賴序列，截尾 ±20%）> 0，顯著水準 0.05／N_cum（N_cum 含策略實驗室試驗）。
2. 連續 ≥3 個互不重疊的 21 日窗口點估計為正，累計和單調，單一窗口占比 ≤50%。
3. ≥2 個互不重疊的 63 日窗口為正。
4. 每個期間 ≥30 筆已結算的邊際決策，另做 2 倍成本壓力測試。
5. 證據期間體制未翻轉，或證據橫跨 ≥2 個體制格。

節制：每次只動一格；全系統同時最多 1 個放寬進行中、每季最多套用 1 次；每個挑戰值扣一次季試驗額度；變更後冷卻 max(63 交易日, 證據期間)；放寬後持續 CUSUM 監控，報警即回滾並冷卻兩季；最近 4 次放寬有 2 次回滾，引擎降為 `tighten_only`。

## K 與停機的對應

| 條件 | 結果 |
| :--- | :--- |
| K1／K3／K4 違規 | `frozen`；到 `clears_on` 自動恢復。取代 mission 舊寫法「轉 100% 基準」 |
| K5／K6 | 程式寫死 `not_measurable`；建好之前不阻擋放寬 |
| K7 | 只凍結策略晉升 |
| K2 | ADR 未規定停機對應（C6 追蹤天數建好後再議） |

## G11 啟用條件

ADR 已合併；`dry_run` ≥90 天且完成至少一輪完整判定；零效應模擬的誤放寬率 ≤ α；停機演練通過；週報連續 8 週；近 30 天無 K 違規。

## 誠實的極限

以下數字皆為**估計**，不是量測：IR=0.5 時 `years_to_significance` 達 t=3 約 36 年、t=2 約 16 年；每次邊際區間放寬約需 120–450 筆獨立決策（假設 σ 3–5%、δ 1%、N_cum 10–40，σ 與每月訊號量為 UNVERIFIED），再加 63 日一致要求，最快約 6 個月。因此預期全系統一年 0–1 次放寬，常態 0。看到「不動」與「收緊」是設計結果。能測的只有研究時效、單筆上限、事件／LLM 成本，以及記錄器建好後的信心門檻、換倉分數差、賣出門檻；停損停利、緊急清倉、資本比例、保護冷卻、日交易數維持 `tighten_only`。

## 驗證指令

```bash
.venv/bin/python -m pytest tests/invariants tests/unit/config -q
.venv/bin/python -c "from src.config.mission import load_mission as l; m=l(); print([a.id for a in m.adr], m.invariants.single_order_executor, m.promotion.min_deflated_sharpe)"
```

## 相關頁面

[參數登錄檔](../03_Backend_Intelligence/參數登錄檔-Parameter-Registry.md)、[參數儲存與讀取點](../03_Backend_Intelligence/參數儲存與讀取點-Parameter-Store.md)、[序列證據統計與放寬條件](./序列證據統計與放寬條件-Sequential-Evidence-Tests.md)、[登錄鍵寫入棘輪](./登錄鍵寫入棘輪-Registered-Key-Writer-Ratchet.md)、[使命與不變量](./使命與不變量-Mission-and-Invariants.md)。
