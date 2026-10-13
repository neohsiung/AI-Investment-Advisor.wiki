# 主力支撐階梯限價吸籌引擎 (Smart Staggered Limit Buying / Intraday Dip Catcher)

## 📌 概述 (Overview)

在量化資產配置與多批次現金部署中，若於美股開盤後（09:30 EST）直接以市價單（Market Order）一次性全額追高建倉，極易遭受開盤集合競價後的日間假突破、流動性黑洞與甩轎洗盤（Stop-Hunt Flush），將建倉成本推至當日最高點。

**主力支撐階梯限價吸籌引擎 (`StaggeredDipBuyingService`)** 徹底翻轉主動追高的被動風險：
1. **錨定主力籌碼成本線**：利用 `SmartMoneySupportService` 動態計算波段起漲錨定成交量加權平均價（AVWAP）、成交量分佈控制點（Volume Profile POC）、價值區低點（Value Area Low, VAL）與結構性關鍵支撐（Key Support）。
2. **3-Tier 階梯吸籌分拆**：將每檔標的的當批預算分拆為 3 道防禦性限價單：
   - **Tier 1 (40% 預算)**：輕度回踩首檔進場點，錨定波段 AVWAP / Volume Profile POC (預設折價 -0.8%)。
   - **Tier 2 (35% 預算)**：結構性主力籌碼支撐，錨定 Value Area Low (VAL) 或 Key Support (預設折價 -2.0%)。
   - **Tier 3 (25% 預算)**：恐慌甩轎與獵殺下殺（Stop-Hunt Flush），捕獲極端深度折價廉價籌碼 (預設折價 -3.8%)。
3. **預算規模彈性折疊 (Budget Folding)**：為恪守券商最低起投額（$10.00 USD），當標的分配預算 < $20 時自動折疊為 1 檔，< $30 時折疊為 2 檔，$\ge$ $30 時展開標準 3 檔。
4. **單調遞減保證**：嚴格強制價格遞減：$P_{\text{tier3}} < P_{\text{tier2}} < P_{\text{tier1}} < P_{\text{current}}$。
5. **中央風控單一真理閘門 (SSOT)**：所有事前交易風控檢查一律強制調用 `UnifiedRiskGatewayService.evaluate_trade_risk`，遵守 BUY 嚴格 Fail-Closed 準則。
6. **收盤前自動安全撤單 (15:55 EST)**：盤中未觸發之限價單於收盤前 5 分鐘自動撤銷，釋放保留現金，杜絕留單過夜與盤後跳空風險。

---

## 🏗️ 架構設計 (Architecture)

```mermaid
flowchart TD
    DEPOSIT["可支配現金 (扣除 20% 剛性防守儲備)"] --> BATCH["BatchCashDeploymentService<br/>當前批次候選標的 (NVDA, TSM, AAPL 等)"]
    BATCH --> CALC["StaggeredDipBuyingService.calculate_staggered_plan_for_ticker"]
    
    CALC --> SUPPORT["SmartMoneySupportService<br/>AVWAP / Volume Profile POC / VAL / KeySupport"]
    SUPPORT --> FOLD{"預算折疊判定<br/>Budget Scaling"}
    
    FOLD -->|< $20| T1_ONLY["單檔回踩 (100% 預算)"]
    FOLD -->|$20 ~ $30| T2_TIERS["雙檔梯隊 (55% / 45%)"]
    FOLD -->|>= $30| T3_TIERS["標準 3 階梯 (40% / 35% / 25%)"]
    
    T1_ONLY & T2_TIERS & T3_TIERS --> GATE["🛡️ UnifiedRiskGatewayService<br/>事前統一風控 (Fail-Closed)"]
    
    GATE -->|放行| DISPATCH["限價掛單下發與 Redis 狀態持久化<br/>staggered_orders:user_id:date"]
    GATE -->|阻斷| LOG_BLOCK["記錄阻斷原因，保護本金安全"]
    
    DISPATCH --> BROKER["BrokerService (LIMIT 單)"]
    
    BROKER -.->|15:55 EST 收盤前| SWEEP["🧹 cancel_all_pending_staggered_orders<br/>自動撤除未成交掛單，釋放資金零過夜風險"]
    DISPATCH -.-> NOTI["推播 Telegram / Email<br/>nl2br 換行 + Inline 按鈕 + 0-LLM 快捷指令"]
```

---

## ⚙️ 核心演算法與參數 (Core Algorithms)

### 1. 主力籌碼錨定與階梯定價
- **Tier 1 限價 ($P_{t1}$)**：
  $$P_{t1} = \min\left(P_{\text{current}} \times (1 - \text{dip}_1), \max(\text{POC}, \text{AVWAP})\right)$$
  若錨點高於市價，則自動回退為市價折價 $\text{dip}_1$（預設 -0.8%）。
- **Tier 2 限價 ($P_{t2}$)**：
  $$P_{t2} = \min\left(P_{t1} \times 0.988, \min(\text{VAL}, \text{KeySupport})\right)$$
  若結構點位異常，強制維持低於 Tier 1 至少 1.2%（預設 -2.0%）。
- **Tier 3 限價 ($P_{t3}$)**：
  $$P_{t3} = \min\left(P_{t2} \times 0.982, \text{VAL} \times 0.985\right)$$
  提供極端下殺甩轎時的深度安全墊（預設 -3.8%）。

### 2. 動態設定鍵 (`config/settings_schema.yaml`)
| 設定鍵 | 型別 | 預設值 | 說明 |
| :--- | :--- | :--- | :--- |
| `enable_staggered_dip_buying` | `bool` | `true` | 主力支撐階梯限價吸籌總開關 |
| `staggered_tier1_allocation_pct` | `float` | `0.40` | Tier 1 資金配置比率 (40%) |
| `staggered_tier2_allocation_pct` | `float` | `0.35` | Tier 2 資金配置比率 (35%) |
| `staggered_tier3_allocation_pct` | `float` | `0.25` | Tier 3 資金配置比率 (25%) |
| `staggered_tier1_dip_pct` | `float` | `0.008` | Tier 1 預設折價幅度 (-0.8%) |
| `staggered_tier2_dip_pct` | `float` | `0.020` | Tier 2 預設折價幅度 (-2.0%) |
| `staggered_tier3_dip_pct` | `float` | `0.038` | Tier 3 預設折價幅度 (-3.8%) |
| `staggered_auto_cancel_at_market_close` | `bool` | `true` | 15:55 EST 收盤前自動撤除掛單開關 |

---

## 📱 0-LLM 快捷指令與互動 (Interactive Commands)

用戶可於 Telegram 或 Web 介面輸入以下指令，零 LLM Token 消耗直通數理引擎：

- `/dipbuy status`（或 `/dipbuy`）：檢視今日階梯掛單之撮合狀態（已成交筆數與金額 vs 待成交掛單與點位）。
- `/dipbuy plan`：即時預覽當前待建倉批次之 3-Tier 限價目標價、折價幅度與資金分配。
- `/dipbuy run`：手動下發當前批次之階梯限價吸籌單。
- `/dipbuy cancel`：手動一鍵全數撤除盤中未成交限價單，即刻釋放現金儲備。

---

## 🕒 定時排程與任務 (Scheduled Tasks)

| 任務名稱 | 排程 (EST) | 說明 |
| :--- | :--- | :--- |
| `staggered-dip-deployment` | 週一至週五 09:35 | 開盤後避開前 5 分鐘極端價差，下發階梯限價吸籌單 |
| `staggered-orders-cleanup` | 週一至週五 15:55 | 收盤前 5 分鐘安全掃蕩撤銷未成交掛單，釋放資金零過夜風險 |
