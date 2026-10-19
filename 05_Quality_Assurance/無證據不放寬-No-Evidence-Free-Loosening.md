---
title: 無證據不放寬 (No Evidence-Free Loosening, M-A0)
description: 自治章程 L1：移除規則 14 天自動晉升、標的池影子帳本自動晉升、元學習服務寫死名冊三條無證據放寬路徑
tags: [design, charter, governance, rules, universe, meta-learning]
version: 1.0.0
created: 2026-10-19
updated: 2026-10-19
---

# 無證據不放寬 (No Evidence-Free Loosening, M-A0)

### 版本紀錄 (Version History)

| Date | Version | 這一版換掉了哪個想法 | Author |
| :--- | :--- | :--- | :--- |
| 2026-10-19 | v1.0 | 舊想法：候選規則超過 14 天就當安全閥自動晉升；影子帳本合格即自動畢業；沒有結算資料也用預設名冊與 0.50 勝率算權重。這一版改為：沒有證據就退役、不晉升、不注入。 | Claude |

> **English summary.** M-A0 removes three paths that loosened the system without evidence (ADR-003). Candidate rules older than 14 days are now expired (`status='rejected'`, `gate_status='expired_no_evidence'`) instead of auto-promoted to provisional. The universe lifecycle runs the shadow ledger with `auto_promote=False`. The meta-learning and blindspot services derive the agent roster from settled `decision_outcomes` rows and inject no weights when n=0. R2: changes live behaviour (fewer entry sources and rule injections). Rollback is `git revert`; no migration.

## 移除了什麼
| 路徑 | 之前 | 現在 |
| :--- | :--- | :--- |
| `rule_lifecycle_service.gate_candidate_rules` | candidate 滿 14 天直接升為 active + provisional（30 天 TTL） | 退役：`status='rejected'`、`gate_status='expired_no_evidence'`，統計鍵 `expired` |
| `universe_lifecycle_service.run_lifecycle_cycle` | `batch_step_and_evaluate(auto_promote=True)` 合格即畢業 | `auto_promote=False`，合格者只回報；吞例外的 log 由 debug 升為 warning |
| `adaptive_council_meta_learning_service`、`cognitive_blindspot_service` | 寫死名冊、子字串比對、對不到歸 Fundamental、n=0 仍給權重 | 名冊來自資料中的 `agent_name`；n=0 回 `{}`，prompt 只印「尚無已結算決策，未注入專家權重（n=0）」 |

## 為什麼安全
- 不加新的 status 值：`agent_rules_status_check` 已含 `rejected`，不需遷移。
- 有證據的 provisional 路徑（`_gate_one` 回 provisional）不變。
- `council_service` 讀 `prompt_guidance`，空權重區塊可接受。
- 已知副作用：`auto_promote=False` 也不會自動把影子帳本中破線的部位標為失敗；它們留待 `prune_stale_shadow_positions` 處理。

## 怎麼驗證
```bash
.venv/bin/python -m pytest tests/invariants tests/unit/config tests/unit/services/test_rule_lifecycle_service.py tests/unit/services/test_universe_lifecycle_service.py tests/unit/services/test_adaptive_council_meta_learning.py tests/unit/services/test_cognitive_blindspot_service.py tests/unit/services/test_m_a0_integration.py tests/bdd -q
```
期望 0 failed。

## 相關
[自治章程 ADR-003](./自治章程-ADR-003-Autonomy-Charter.md)、[靜默失敗防治](./靜默失敗防治-Fail-Silent-Prevention.md)。
