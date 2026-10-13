# 盤中動態追單與尾盤動能吸籌接管 (Adaptive Order Stalking & MOC Conversion)

> 核心模組：[`StaggeredDipBuyingService`](file:///Users/neohsiung/Work/Projects/investment-advisor/src/services/staggered_dip_buying_service.py)  
> 上線版本：v9.27 (Phase 48 - 方案 B)  
> 設計目標：消滅投組中超額閒置現金 ($721 USD / 62.8%) 帶來的 -3.53% 現金機會成本拖累，提升掛單撮合率並在尾盤紀律性建倉。

---

## 1. 痛點背景與量化需求

在單邊上漲或強勢震盪行情中，早盤 09:35 EST 掛出的 3-Tier 階梯限價單（Tier 1: -1.5%, Tier 2: -4.0%, Tier 3: -7.0%）可能全天未回踩成交。若於 15:55 EST 全部撤銷，資金原封不動退回現金，導致帳戶持續承受巨大現金拖累（`[EXCESS_DRAG_WARNING]`）。

---

## 2. 雙階段消滅現金拖累機制

```mermaid
flowchart TD
    PENDING["今日 PENDING 階梯限價單"] --> S1["階段一: 14:00 EST 盤中動態追單改價"]
    S1 -->|個股強勢且站穩日內均價| REPRICE["微調 Tier 1/2 限價 (貼近 VWAP 35%)"]
    S1 -->|走勢疲軟或大盤暴跌| KEEP["保持原限價或維持深度保護"]

    REPRICE --> S2["階段二: 15:50 EST 尾盤動能接管"]
    S2 -->|現金仍高於 35% 且多頭格局確立| MOC["強制轉為 MOC/市價撮合成交"]
    MOC --> ONBOARD["Position Onboarding: 掛載 ATR 停損點"]
    ONBOARD --> SENTINEL["移交 Sentinel 10分鐘動態守護"]
    
    S2 -->|現金已健康 <= 25%| CLEANUP["15:55 EST 正常撤銷未成交單"]
```

### 機制細節

1. **盤中動態追單 (Adaptive Order Stalking - 14:00 EST)**：
   - 檢測 `PENDING` 訂單標的的即時走勢。
   - 若 `current_price >= open_price * 0.995`（多頭強勁向上震盪）：
     - 縮窄折價空間：`new_discount = max(0.005, old_discount * 0.65)`。
     - 向上修正限價：`new_limit_price = current_price * (1.0 - new_discount)`。
     - 深度 Tier 3 折價單嚴格維持不動，保留黑天鵝極端保護。
2. **尾盤動能接管 (MOC Conversion - 15:50 EST)**：
   - 在 15:55 EST 清理撤單前 5 分鐘觸發。
   - 若總現金佔比仍 $> 35\%$，挑選當日多頭強勁之 Top 1/2 標的，將其 Tier 1 限價單轉為 Market-On-Close (MOC) 成交。
   - 成交後立即計算 ATR 動態停損點並寫入 Redis，由 Sentinel 接管。

---

## 3. 定時調度與風控

| 任務名稱 | 排程頻率 (EST) | 責任模組 |
| :--- | :--- | :--- |
| `staggered-orders-stalking` | 週一至週五 14:00 | `dispatch_staggered_orders_stalking` |
| `staggered-orders-moc-conversion` | 週一至週五 15:50 | `dispatch_staggered_orders_moc_conversion` |
| `staggered-orders-cleanup` | 週一至週五 15:55 | `dispatch_staggered_orders_cleanup` |

---

## 4. 0-LLM 操作指令

- `/dipbuy stalk`：盤中手動觸發動態追單改價。
- `/dipbuy moc`：尾盤手動觸發動能接管吸籌。
- `/dipbuy status`：檢視所有改價與已撮合訂單狀態。

---

## 5. 相關文檔

- [[主力支撐階梯限價吸籌引擎-Staggered-Limit-Buying]]
- [[階梯掛單盤中撮合成交與持倉接管閉環-Staggered-Fill-Lifecycle]]
- [[實時淨Alpha歸因與現金拖累量化引擎-Net-Alpha-Attribution]]
