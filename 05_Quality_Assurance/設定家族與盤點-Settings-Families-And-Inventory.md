---
title: 設定家族與盤點 (Settings Families & Inventory)
description: 開關、模式、上限類設定如何分家族、誰是正式鍵、彼此的優先序與耦合；以及防止重複開關再出現的棘輪測試
tags: [settings, governance, switches, caps, ratchet]
version: 1.0.0
created: 2026-10-17
updated: 2026-10-17
---

# 設定家族與盤點 (Settings Families & Inventory)

### 版本紀錄 (Version History)

| Date | Version | 這一版換掉了哪個想法 | Author |
| :--- | :--- | :--- | :--- |
| 2026-10-17 | v1.0 | 初版。以前每個工作包各自新增開關，沒有人對照既有設定，結果出現兩個管同一件事的開關、三套互不相干的「模式」寫法、散落的單筆上限；這一版把它們登記成家族，寫明正式鍵與關係，並用測試讓新的重複無法靜默加入。 | Claude |

> **English summary.** About 500 settings had grown switch-by-switch with overlapping intent. `config/settings_families.yaml` now registers the switch/mode/cap families (purpose, canonical key, members, relationships, order-cap precedence), `order_cap_policy` is the single reader of the per-order cap, and a ratchet test fails when a new switch/mode/cap-like key is added without being registered. Production values are never inferred from schema defaults — query them.

## 家族總覽

```mermaid
flowchart LR
  subgraph EV["evolution_gate（演化閘門）"]
    E0["enable_autonomous_evolution_beat<br/>正式閘門，預設關"] --> E1["enable_factor_genetic_evolution"]
    E0 --> E2["enable_tactical_factor_replay_tuning"]
    E0 --> E3["allow_synthesized_factor_live_exec"]
  end
  subgraph EA["event_analysis（事件分析）"]
    A0["event_llm_mode<br/>off｜held_only｜on"] --> A1["event_analysis_daily_cap"]
    A0 -.->|"off 時閒置"| A2["finnhub_poll_enabled"]
  end
  subgraph PV["proposal_validator"]
    P0["trade_proposal_mode<br/>off｜shadow｜enforce（enforce 保留，行為同 shadow）"]
  end
  subgraph EM["emergency_protocol"]
    M0["sentinel_emergency_protocol_mode<br/>notify｜legacy"]
  end
```

讀這張圖：實線是「正式鍵管下游」，虛線是「上游關閉時下游閒置」的隱性耦合——這類耦合現在寫進設定說明與日誌，不再靠猜。

## 單筆與資本上限的優先序

```mermaid
flowchart TB
  M["mission 上下界（R3，凍結）"] --> C1["tradable_capital_pct<br/>0＝禁止交易"]
  C1 --> C2["tradable_capital_usd<br/>0＝不另設美元上限，百分比仍生效"]
  C2 --> C3["單筆上限 batch_deploy_max_order_usd<br/>唯一讀取點 order_cap_policy"]
  C3 -.->|"文件化例外"| C4["benchmark_parking_max_order_usd<br/>刻意較大（人工核准）"]
```

## 盤點表（節錄：已登記家族的鍵；完整表由腳本產生）

| 鍵 | 家族 | 預設 | 讀取它的 src 檔數 |
| :--- | :--- | :--- | :--- |
| `ai_trading_enabled` | capital | False | 9 |
| `sentinel_emergency_protocol_mode` | emergency_protocol | `'notify'` | 1 |
| `event_llm_mode` | event_analysis | `'off'` | 2 |
| `event_analysis_daily_cap` | event_analysis | 8 | 1 |
| `finnhub_poll_enabled` | event_analysis | False | 2 |
| `enable_autonomous_evolution_beat` | evolution_gate | False | 3 |
| `enable_factor_genetic_evolution` | evolution_gate | False | 2 |
| `enable_tactical_factor_replay_tuning` | evolution_gate | False | 2 |
| `allow_synthesized_factor_live_exec` | evolution_gate | False | 1 |
| `batch_deploy_max_order_usd` | order_caps | 100.0 | 1（經 `order_cap_policy`） |
| `batch_deploy_max_tickers` | order_caps | 3 | 2 |
| `benchmark_parking_enabled` | parking | False | 3 |
| `benchmark_parking_max_order_usd` | parking | 250.0 | 2 |
| `trade_proposal_mode` | proposal_validator | `'shadow'` | 2 |
| `capital_rotation_enabled` | rotation | True | 1 |
| `rotation_min_holding_days` | rotation | 5 | 1 |
| `rotation_roundtrip_friction_pct` | rotation | 1.0 | 1 |
| `rotation_friction_multiplier` | rotation | 2.5 | 2 |

另有 117 個符合模式但尚未登記的設定，列在 `tests/invariants/test_settings_families.py` 的 `KNOWN_UNREGISTERED` 基準中，只能縮小、不能增加。

## 行為與驗證指令

| 行為 | 驗證指令 |
| :--- | :--- |
| 產生最新盤點表 | `.venv/bin/python scripts/settings_inventory.py`（2026-10-17 實跑，約 0.5 秒、離線） |
| 新增未登記的開關／模式／上限類設定會讓測試失敗 | `.venv/bin/python -m pytest tests/invariants/test_settings_families.py -q` |
| 演化家族所有成員預設都是 off | 同上（測試 iv） |
| `strategy_evolution_enabled` 已不存在於 schema 與 src | 同上（測試 iii）；舊的 DB 值保留但無作用 |
| 單筆上限讀不到或非法時回 schema 預設並警告，不會變大 | `.venv/bin/python -m pytest tests/invariants/test_settings_families.py -q -k order_cap` |
| `force=True` 不能繞過演化閘門 | `.venv/bin/python -m pytest tests/unit/services/test_strategy_discovery_service.py tests/unit/test_phase0_synthetic_evolution_gates.py -q` |

## 已知未決與限制

- 設定檔預設值不等於正式環境狀態：`ai_trading_enabled` 的預設是 False，正式環境由操作者設為 True；`tradable_capital_usd` 的預設是 100，但 0 代表不另設美元上限。**查實際值**：在 worker 容器內用 `SettingsService(...).get_setting(...)`。
- 註冊表只是文件加測試輸入，執行期不讀它；它不能阻止人直接改資料庫的值。
- 117 個未登記設定尚未分家族，之後逐步縮小。
