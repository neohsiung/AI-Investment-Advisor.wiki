# 工作流節點功能整合與重工消除架構 (Workflow Consolidation & Anti-Duplication Pipeline)

> 核心模組：[`BatchCashDeploymentService`](file:///Users/neohsiung/Work/Projects/investment-advisor/src/services/batch_cash_deployment_service.py)、[`StaggeredDipBuyingService`](file:///Users/neohsiung/Work/Projects/investment-advisor/src/services/staggered_dip_buying_service.py) 與 [`UnifiedRiskGatewayService`](file:///Users/neohsiung/Work/Projects/investment-advisor/src/services/unified_risk_gateway_service.py)  
> 上線版本：v9.28 (Phase 50)  
> 設計目標：消除開盤建倉重複下單衝突、整合分散風控檢查點為單一真理閘門 (SSOT)，並建立防禦性解包與 0 調度漂移標準。

---

## 1. 痛點診斷：工作流重工與競爭衝突

在系統快速演化過程中，交易執行與排程管線逐漸累積了重疊的工作流節點：
1. **開盤並發下單衝突**：
   - 美股開盤 09:35 EST 排程了 `staggered-dip-deployment`（下發 3-Tier 主力支撐階梯限價單）。
   - 緊接著 09:36 EST 排程了 `market-open-cash-deployment`（執行批次市價下單）。
   - 兩者同時動用同一筆可支配現金，造成市價單與限價單競搶現金配額，或產生重複超買。
2. **分散且不一致的風控審查**：
   - `BatchCashDeploymentService`、`StaggeredDipBuyingService` 與 `AutomatedTradingService` 各自維護跳躍擴散、價差熔斷、財報日曆與 VPIN 檢查，造成重複計算且邏輯分歧。
3. **物件屬性假設脆弱性**：
   - 部分服務假設 `Position` 為物件 (`p.symbol`)，部分假設為字典 (`p["symbol"]`) 或元組，導致非預期的 `AttributeError` 或 `TypeError`。

---

## 2. 整合消除方案：單一執行管道 (Single Execution Pipeline)

```mermaid
flowchart TD
    subgraph Schedulers["定時排程 (Celery Beat)"]
        T1["09:35 EST: staggered-dip-deployment"]
        T2["09:36 EST: market-open-cash-deployment"]
    end

    subgraph Deduplication["防重工閘門 (Deduplication Gate)"]
        CHK_PENDING{"檢測今日是否有<br/>PENDING 階梯限價單？"}
    end

    subgraph UnifiedExecution["統一委託核心 (SSOT Pipeline)"]
        BATCH_SVC["BatchCashDeploymentService.execute_batch()"]
        DELEGATE{"是否啟用階梯限價？<br/>(enable_staggered_dip_buying)"}
        STAGGER_EXEC["StaggeredDipBuyingService.execute_staggered_dip_deployment()"]
        DIRECT_MKT["直接市價執行 (僅限 DIRECT_MARKET 模式)"]
    end

    subgraph CentralRisk["單一風控真理 (Unified Risk Gateway)"]
        GATEWAY["UnifiedRiskGatewayService.evaluate_trade_risk()"]
        FAIL_CLOSED["BUY 買單: Fail-Closed (任一阻斷即停止)"]
        FAIL_OPEN["SELL 出場: Fail-Open (保障止損停利不受阻)"]
    end

    T1 --> STAGGER_EXEC
    T2 --> CHK_PENDING
    CHK_PENDING -->|已有掛單| SKIP["自動略過 (skipped: staggered_dip_orders_active)"]
    CHK_PENDING -->|無掛單| BATCH_SVC
    
    BATCH_SVC --> DELEGATE
    DELEGATE -->|True| STAGGER_EXEC
    DELEGATE -->|False| DIRECT_MKT

    STAGGER_EXEC --> GATEWAY
    DIRECT_MKT --> GATEWAY
    GATEWAY --> FAIL_CLOSED
    GATEWAY --> FAIL_OPEN
```

---

## 3. 三大收斂技術規範

### 3.1 委託路由收斂 (Adaptive Delegation)
在 `BatchCashDeploymentService.execute_batch` 中實作自適應路由：
- 當 `enable_staggered_dip_buying = True` (預設啟用) 且非明確指定 `DIRECT_MARKET` 時，直接將建倉任務委託予 `StaggeredDipBuyingService.execute_staggered_dip_deployment`。
- 確保所有資金配置邏輯、主力籌碼支撐計算與限價掛單皆收斂至單一真實來源。

### 3.2 排程互鎖保護 (Task Interlocking)
在 Celery 任務 `run_market_open_cash_deployment` 前置檢查：
```python
active_orders = _run_async_safe(staggered_svc.get_active_staggered_orders())
pending_orders = [o for o in (active_orders or []) if o.get("status") == "PENDING"]
if pending_orders:
    logger.info("run_market_open_cash_deployment: %d pending staggered dip orders active. Skipping.", len(pending_orders))
    return {"status": "skipped", "reason": "staggered_dip_orders_active", "success": True}
```
彻底根絕 09:35 與 09:36 雙重觸發導致的重複建倉。

### 3.3 全面防禦性解包 (Defensive Unpacking Protocol)
嚴格落實多型別相容讀取，杜絕任何屬性假設崩潰：
```python
sym = (
    getattr(p, "symbol", None)
    or getattr(p, "ticker", None)
    or (p.get("symbol") if isinstance(p, dict) else None)
    or (p.get("ticker") if isinstance(p, dict) else None)
)
val = float(
    getattr(p, "market_value", 0.0)
    or getattr(p, "amount", 0.0)
    or (p.get("market_value", 0.0) if isinstance(p, dict) else 0.0)
    or (p.get("amount", 0.0) if isinstance(p, dict) else 0.0)
)
```

---

## 4. 效益與維護成效
1. **0 資金競爭衝突**：盤前、開盤與日內限價單完全依序推進，不再有重複扣款或保證金穿透風險。
2. **0 調度漂移**：所有新任務均在 `self_ops_service.py` 的死人開關 (`_DISPATCHER_TO_TASK_MAP`) 中正式登錄。
3. **0 重複代碼維護**：風控單一閘門讓未來新增檢測維度（如流動性空洞、宏觀衝擊）僅需維護一次，所有交易通道同步受惠。

---

## 5. 相關架構鏈結
- [[跨板塊動能注入與HHI集中度自癒引擎-Cross-Sector-Momentum-Funnel|跨板塊動能注入與HHI集中度自癒引擎 (Cross-Sector Momentum Funnel)]]
- [[統一中央風控閘門與自適應熔斷架構-Unified-Risk-Gateway|統一中央風控閘門與自適應熔斷架構 (Unified Risk Gateway)]]
- [[主力支撐階梯限價吸籌引擎-Staggered-Limit-Buying|主力支撐階梯限價吸籌引擎 (Staggered Limit Buying)]]
- [[階梯掛單盤中撮合成交與持倉接管閉環-Staggered-Fill-Lifecycle|階梯掛單盤中撮合成交與持倉接管閉環 (Staggered Fill Lifecycle)]]
- [[Agent開發與防錯指南-Agent-Development-Safeguards|Agent 開發與防錯指南 (Agent Safeguards)]]
