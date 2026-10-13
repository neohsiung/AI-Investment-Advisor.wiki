# 跨板塊動能注入與 HHI 集中度自癒引擎 (Cross-Sector Momentum Funnel & Portfolio HHI De-concentration)

> 核心模組：[`SectorDriftGuardService`](file:///Users/neohsiung/Work/Projects/investment-advisor/src/services/sector_drift_guard_service.py) 與 [`BatchCashDeploymentService`](file:///Users/neohsiung/Work/Projects/investment-advisor/src/services/batch_cash_deployment_service.py)  
> 上線版本：v9.28 (Phase 51-52)  
> 設計目標：在小型資本帳戶 (~$1,700 USD) 科技股佔比過度擁擠 (HHI > 0.45, Tech > 85% 股票市值) 的現實下，動態探測非科技龍頭，於開盤建倉自動劃撥 35% 配額注入低配板塊，並支援財報避開自動輪替與 0-LLM `/sector` 儀表。

---

## 1. 痛點剖析：標的池擴展但實盤無感之割裂

先前標的池生命週期服務 (`UniverseLifecycleService`) 雖已擴展儲備 30 檔跨板塊龍頭候選股（金融、能源、醫療、必需消費等），但在實盤執行端存在結構性斷鏈：
1. **建倉清單靜態寫死科技股**：`BatchCashDeploymentService` 批次清單主要由 NVDA, TSM, AAPL, MSFT, MU, AMD 等科技巨頭組成。
2. **實盤持倉極度過度集中**：實盤持倉 100% 為科技股，股票市值 \$627 USD 科技佔比高達 85%~100%，實盤板塊 HHI 指數高達 0.467 ~ 0.745（遠超 0.250 安全線）。
3. **擴展池未流向資金**：即使候選池每週擴展，缺乏將低配板塊優質標的主動注入開盤建倉資金漏斗的機制，導致「標的庫已擴展，但實盤無法自動分散」的割裂。

---

## 2. 跨板塊動能注入與 HHI 自癒架構

```mermaid
flowchart TD
    POS["券商真實持倉 (Positions)"] --> ANALYZE["SectorDriftGuardService.analyze_portfolio_holdings()"]
    ANALYZE --> CALC_HHI["計算板塊市值、股票權重、NLV 佔比與 HHI 指數"]
    
    CALC_HHI --> CHK{"是否觸發集中度超標？<br/>(HHI >= 0.25 或 科技股 >= 30% NLV / 50% 股票)"}
    
    CHK -->|否 (BALANCED)| NORM["維持原科技動能建倉配額"]
    CHK -->|是 (DRIFT_BREACH)| SCOUT["SectorDriftGuardService.discover_cross_sector_injection_contender()"]
    
    SCOUT --> FILTER["探測欠配板塊非科技龍頭 (金融/能源/醫療/消費/工業)"]
    FILTER --> BLACKOUT_CHK{"候選標的是否落入財報避開？<br/>(CalendarBlackoutService)"}
    
    BLACKOUT_CHK -->|是 (如 JPM 財報倒數)| ROTATE["排除並遞歸輪替下一檔龍頭 (如 V, COP, ECL)"]
    ROTATE --> BLACKOUT_CHK
    
    BLACKOUT_CHK -->|否 (安全)| INJECT["注入建倉計畫 (Batch Plan)"]
    INJECT --> SCALE["原批次科技股等比縮放 (x 65%)<br/>跨板塊 Contender 分配 35% 配額"]
    
    SCALE --> STAGGER["StaggeredDipBuyingService 產出 3-Tier 限價吸籌掛單"]
```

---

## 3. 核心指標與自癒演算法

### 3.1 實盤板塊 HHI 指數 (Herfindahl-Hirschman Index)
以實盤持倉股票市值為權重基準：
$$\text{HHI} = \sum_{i=1}^{M} w_i^2, \quad w_i = \frac{\text{MarketValue}_i}{\sum_{j} \text{MarketValue}_j}$$

- **安全平衡區間 ($\text{HHI} \le 0.18$)**：組合多角化健康，標的分佈均勻。
- **預警關注區間 ($0.18 < \text{HHI} \le 0.25$)**：呈現中度集中，標記 `DRIFT_WARNING`。
- **超標自癒觸發 ($\text{HHI} > 0.25$ 或單一板塊 $> 30\%$ NLV)**：判定為 `DRIFT_BREACH`，即刻啟動跨板塊注入自癒引擎。

### 3.2 財報避開與自動候選輪替 (Blackout-Aware Rotation)
注入非科技龍頭時，必須嚴格服從中央風控閘門：
1. 探測到的首選龍頭標的（例如金融龍頭 `JPM`）若落入財報前 48 小時避開視窗，系統不會直接放棄注入，而是自動將其加入排除集合 (`excluded_tickers`)。
2. 系統進行最多 5 次快速迭代，依序向次選優質龍頭（如 Visa `V`、ConocoPhillips `COP`、Ecolab `ECL`）輪替。
3. 確保注入的標的 100% 具備清白風控條件，消滅因避開而導致建倉額度落空的缺陷。

### 3.3 盤中追單改價與尾盤 MOC 動能接管之跨板塊優先權 (Stalking & MOC Cross-Sector Prioritization)
為確保跨板塊自癒標的（如 `V`）在下發 3-Tier 階梯單後，不會因日間未踩到極深折價點位而流單，系統於盤中與尾盤提供高優先級吸籌保障：
1. **14:00 EST 盤中追單改價 (`stalk_and_reprice_pending_orders`)**：
   - 優先挑選 `is_cross_sector_injected=True` 的掛單進行評估。
   - 放寬強勢判定門檻至 `current_price >= open_price * 0.990`（常規標的為 0.995），並將折價幅度適應性收緊 45%（`new_disc = max(0.004, old_disc * 0.55)`），主動向上貼近日內均價與 VWAP，大幅提升撮合率。
2. **15:50 EST 尾盤動能接管 (`convert_unfilled_dip_orders_to_moc`)**：
   - 若尾盤仍有未成交階梯單，優先級排序器 (`_moc_priority_key`) 將 `is_cross_sector_injected=True` 標的排在最前順位進行 MOC 接管。
   - 於收盤前強制撮合成交並自動交接持倉風控 (`_onboard_filled_position`)，掛載動態 ATR 保護停損點。
   - 確保在收盤結算前將閒置現金轉換為非科技板塊龍頭部位，迅速降低 HHI 並消滅隔夜現金拖累。

---

## 4. 0-LLM 快速診斷指令 (`/sector`)

提供零模型調用成本之實時板塊集中度與 HHI 儀表：
- **指令別名**：`/sector`, `/drift`, `/hhi`, `板塊`, `行業`, `集中度`, `板塊漂移`, `板塊自癒`
- **戰報輸出標準**：嚴格遵循《[[訊息與通知排版規範-Notification-Formatting-Guide|訊息與通知排版規範]]》五段式結構：
  1. 標題與整體狀態 Badge（🟢 `BALANCED` / 🟡 `DRIFT_WARNING` / 🔴 `DRIFT_BREACH`）
  2. 實盤板塊 HHI 指數與安全基準對比
  3. 各大行業主題視覺進度條（`▓▓▓▓▓░░░░░`）與持倉市值/佔比
  4. 過度集中與欠配板塊清單
  5. 跨板塊自癒配額與推薦注入標的，附帶 `/batch` 與 `/dipbuy` 快捷引導。

---

## 5. 相關架構鏈結
- [[工作流節點功能整合與重工消除架構-Workflow-Consolidation|工作流節點功能整合與重工消除架構 (Workflow Consolidation)]]
- [[統一中央風控閘門與自適應熔斷架構-Unified-Risk-Gateway|統一中央風控閘門與自適應熔斷架構 (Unified Risk Gateway)]]
- [[主力支撐階梯限價吸籌引擎-Staggered-Limit-Buying|主力支撐階梯限價吸籌引擎 (Staggered Limit Buying)]]
- [[階梯掛單盤中撮合成交與持倉接管閉環-Staggered-Fill-Lifecycle|階梯掛單盤中撮合成交與持倉接管閉環 (Staggered Fill Lifecycle)]]
- [[標的池動能剪枝與換血機制-Universe-Momentum-Pruning|標的池動能剪枝與換血機制 (Universe Momentum Pruning)]]
- [[訊息與通知排版規範-Notification-Formatting-Guide|訊息與通知排版規範 (Notification Formatting Guide)]]
