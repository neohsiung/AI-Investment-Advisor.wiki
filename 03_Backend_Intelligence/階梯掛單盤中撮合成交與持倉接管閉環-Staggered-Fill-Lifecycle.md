# 階梯掛單盤中撮合成交與持倉接管閉環 (Staggered Fill Lifecycle & Onboarding)

## 1. 核心定位與設計理念

在完成「主力支撐階梯限價吸籌」後，系統必須具備盤中自動撮合偵測與持倉無縫交接能力。

若部位成交後未及時納入風控，將處於「無停損保護之裸奔狀態」；若未發送捷報，投資者將失去盤中折價捕獲的即時感知。

本機制實現了：
1. **盤中定時撮合對帳**：美股交易時段內（09:45-15:45 EST）每 15 分鐘定時輪詢今日 `PENDING` 階梯限價單，比對盤中最低價與券商委託狀態。
2. **持倉自動交接 (Position Onboarding)**：成交瞬間自動計算動態 ATR 防守保護停損點（確保至少 4.5% 緩衝），並登錄至 Redis 移交 `SentinelService` 輪詢守護。
3. **雙渠道即時捷報**：發送 Telegram HTML 與 Email 捷報，清楚標註吸籌折價幅度與自動掛載之停損價。

---

## 2. 運作流程與架構拓撲

```mermaid
flowchart TD
    DISPATCH["StaggeredDipBuyingService 階梯掛單"] --> REDIS["Redis 今日掛單隊列<br/>staggered_orders:user_id:date"]
    
    TICK["定時排程 (每 15 分鐘)<br/>run_staggered_fills_reconciliation"] --> READ["讀取 PENDING 狀態之階梯掛單"]
    READ --> QUOTE["MarketDataService 獲取標的即時報價與當日低點 Low"]
    QUOTE --> CHECK{"Low <= 限價 Target Price<br/>或 Broker 回報 FILLED？"}
    
    CHECK -->|否| WAIT["維持 PENDING 繼續監控"]
    CHECK -->|是| FILL["標記 FILLED 並記錄成交價與時間"]
    
    FILL --> EXEC{"券商是否需要市價補單？"}
    EXEC -->|模擬限價單模式| BROKER["向券商下發市價 BUY 訂單補單"]
    EXEC -->|實盤已成交| ONBOARD["持倉自動交接 Position Onboarding"]
    
    BROKER --> ONBOARD
    ONBOARD --> ATR["ExitCompositorService 精算動態 ATR 停損"]
    ATR --> SENTINEL["寫入 Redis 最高價與停損線<br/>移交 SentinelService 輪詢守護"]
    SENTINEL --> NOTIFY["推播雙渠道吸籌成交捷報<br/>(折價比率、成交價、自動掛載保護停損)"]
```

---

## 3. 防守保護與停損掛載規則

部位成交後，依循以下規則建立初始保護停損：
* **ATR 波動緩衝**：依據近 14 日真實波幅 (ATR) 計算 $\text{Stop Discount} = \max(1.5 \times \text{ATR}_{\%}, 4.5\%)$。
* **單調遞增防護**：最高價浮水印與停損點持久化寫入 Redis：
  - `sentinel:highest_price:{user_id}:{ticker}`
  - `sentinel:trailing_stop:{user_id}:{ticker}`
* **Sentinel 接管**：`SentinelService` 在常態 10 分鐘 Tick 巡檢中自動讀取該停損點，若盤中跌破強制止損，若順勢上漲則依五階移動棘輪向上單調鎖定利潤。

---

## 4. 0-LLM 指令與排程

* **手動撮合查詢**：`/dipbuy reconcile`（或 `/dipbuy check`）即時盤中觸發撮合對帳。
* **定時任務**：Celery Beat 註冊 `staggered-fills-reconciliation`，平日 09:45-15:45 EST 每 15 分鐘自動運行。

---

## 5. 相關文檔與相依
* [[主力支撐階梯限價吸籌引擎-Staggered-Limit-Buying]]
* [[實時淨Alpha歸因與現金拖累量化引擎-Net-Alpha-Attribution]]
* [[統一中央風控閘門與自適應熔斷架構-Unified-Risk-Gateway]]
