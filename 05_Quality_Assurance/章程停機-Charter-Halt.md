---
title: 章程停機 (Charter Halt)
description: 自治章程 G7：K1／K3／K4 違規時 charter_state 進入 frozen，風控閘門拒絕非安全的新買單，絕不清倉；人工緊急停止優先，狀態讀不到時 fail-closed
tags: [charter, halt, risk-gateway, fail-closed, governance, r3]
version: 1.0.0
created: 2026-10-20
updated: 2026-10-20
---

# 章程停機 (Charter Halt, G7)

> **狀態（2026-10-20）：已合併並已部署（migration 033）。** 正式環境 `charter_state` 目前為 `dry_run`、無人工停止；因為 K1、K3、K4 本來就在違規，**部署後第一次每日 06:10 判定就會把狀態改成 `frozen`**。

### 版本紀錄 (Version History)

| Date | Version | 這一版換掉了哪個想法 | Author |
| :--- | :--- | :--- | :--- |
| 2026-10-20 | v1.0.0 | 初版。以前看門狗只回報、從不停手，`mission_auto_halt_enabled` 只存在於註解裡；這一版改為獨立的 `charter_state`，由程式在違規時凍結非安全新買單，並且不借用 `ai_trading_enabled`（它會被一鍵寫回 true）。 | Claude |

> **English summary.** A K1, K3 or K4 watchdog breach sets `charter_state.mode` to `frozen`. `UnifiedRiskGatewayService` then refuses NEW non-safety BUY orders (`primary_blocker = CharterHalt`); SELL orders and safety controls (`stop_loss`, `benchmark_parking`, `capital_rotation`, `cash_deployment`) are never blocked and nothing is liquidated. The state is read fail-closed (an unreadable state blocks the BUY), a human stop has priority and is cleared only by a human, and the three manual `ai_trading_enabled = true` paths cannot clear it. The halt is evaluated daily at 06:10 by `apply_charter_halt`. K3 cannot separate safety exits (`transactions` has no strategy column), so false freezes are possible and accepted.

## 1. 狀態轉換

```mermaid
stateDiagram-v2
    [*] --> dry_run
    dry_run --> apply: G11 啟用檢查器（L8）
    apply --> tighten_only: 最近 4 次放寬有 2 次回滾（G9）
    dry_run --> frozen: K1／K3／K4 違規（看門狗，每日 06:10）
    apply --> frozen: K1／K3／K4 違規
    tighten_only --> frozen: K1／K3／K4 違規
    frozen --> dry_run: 不再有違規，回到凍結前模式
    frozen --> apply: 不再有違規，回到凍結前模式
    dry_run --> human_stop: 操作者 POST /charter/stop
    apply --> human_stop: 操作者 POST /charter/stop
    frozen --> human_stop: 操作者 POST /charter/stop
    human_stop --> dry_run: 只有操作者 POST /charter/release
```

- **誰能動它：** 只有每日 06:10 的 `apply_charter_halt` 與操作者的 stop／release 端點。三個手動 `ai_trading_enabled=true` 的路徑（Telegram `/resume`、告警中心 `resume_trading`、保護機制 `reset_lockout`）**都不會**清除它，E2E 測試以真實函式驗證。
- **恢復規則：** 看門狗不再回報 K1／K3／K4 違規就恢復到凍結前的模式；「不可量測」不算違規（否則會出現沒有人能解開的凍結）。
- **`human_stop` 優先：** 看門狗不會清除；解除後模式回到停止前的模式，若違規仍在，下一次判定會再凍結。

## 2. 各模式下，哪些單被拒絕

| 狀態 | 非安全新買單（`BUY`、`STRONG_BUY`、`ADD`、`ACCUMULATE`） | 賣單與安全控制 |
| :--- | :--- | :--- |
| `dry_run`、`apply`、`tighten_only` | 照原有風控 | 放行 |
| `frozen` | **拒絕**，`CharterHalt` | 放行 |
| `human_stop` | **拒絕** | 放行 |
| 狀態讀不到（fail-closed） | **拒絕**，記 WARNING | 放行 |

安全控制名單取自 `StrategyRegistry.is_safety_control`（含 `stop_loss`、`benchmark_parking`、`capital_rotation`、`cash_deployment`）。**批次建倉 `batch_cash_deployment` 不在名單內，凍結期間會被擋。** 凍結不賣出任何持倉。

## 3. 已知限制

- **K3 無法分離安全出場**：`transactions` 沒有策略欄，所以 K3 把停損等安全賣出也算進去，可能比必要更常凍結。ADR-003 已接受。
- **目前就會凍結：** K1（成本比率）、K3、K4 在正式環境本來就是違規，K3 與 K4 預計 11 月中旬解除，K1 要降到 3% 以下才解除。
- `clears_on` 只供顯示；恢復取決於下一次看門狗判定。
- 狀態更新先提交、事件與通知後送；若後者失敗，凍結仍有效，只是 `charter_events` 可能缺一列（記 ERROR）。

## 4. 驗證指令

```bash
# 目前狀態（唯讀）
curl -s http://127.0.0.1:8088/api/v1/mission/charter/state

# 單元與端到端（本機一次性 Postgres 由 scripts/ci_local.sh 啟動）
.venv/bin/python -m pytest tests/unit/services/test_charter_state_service.py tests/unit/services/test_unified_risk_gateway_charter.py -q
scripts/ci_local.sh   # charter_e2e 含 test_g7_halt_pg.py 與 migration 033 升降級往返
```

緊急停止與解除（會改變狀態，請在需要時才用）：`POST /api/v1/mission/charter/stop`、`POST /api/v1/mission/charter/release`。

## 5. 相關頁面

[自治章程 ADR-003](./自治章程-ADR-003-Autonomy-Charter.md)、[章程變更引擎](./章程變更引擎-Charter-Change-Engine.md)、[章程週報](./章程週報-Charter-Weekly-Digest.md)、[靜默失敗防治](./靜默失敗防治-Fail-Silent-Prevention.md)。
