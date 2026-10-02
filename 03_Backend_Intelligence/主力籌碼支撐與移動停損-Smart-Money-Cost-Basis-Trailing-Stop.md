---
title: 主力籌碼支撐與移動停損 (Smart Money Support & Trailing Stop)
description: 結合 Anchored VWAP 與 Volume Profile POC 主力平均成本支撐，搭配 eToro 原生移動停損與 Sentinel 雙層獲利鎖定機制
tags: [trading, smart_money, vwap, volume_profile, trailing_stop, etoro, sentinel, risk]
version: 1.0.0
created: 2026-10-02
updated: 2026-10-02
---

# 🛡️ 主力籌碼支撐與移動停損 (Smart Money Support & Trailing Stop)

### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-10-02 | v1.0.0 | 初版。整合 Anchored VWAP 與 Volume Profile POC 主力成本支撐，解鎖 eToro 現貨原生 TSL，建立雙層獲利鎖定防護網。 | Antigravity |

---

## 🇹🇼 繁體中文

### 1. 為什麼需要

在過往的量化與自動化交易架構中，停損通常依賴固定百分比（如固定 6.0% 或 8.0%），存在兩大痛點：
1. **忽略主力機構籌碼結構**：
   - 停損若設在籌碼密集區之上，容易在主力洗盤或正常日內雜訊中被掃出場（Stop Hunt）；
   - 停損若設在主要支撐過遠處，則在破位時承擔不必要的超額虧損。
2. **缺乏券商即時移動鎖利聯動**：
   - 傳統方式僅依賴本地排程（每 15 分鐘）輪詢行情，若盤中遭遇「衝高暴跌」的極端行情，本地系統反應可能延遲；
   - eToro 券商具備原生 **Trailing Stop Loss (TSL)** 功能，但過去現貨部位（Leverage=1）因防範 min-pip 報錯而略過了止損下發。

本模組的核心目標：**找出主力買入的平均價格（Smart Money Institutional Cost Basis）確立關鍵支撐價格（Support Price），並藉由「主力防守底線 + eToro 原生移動停損」雙重機制牢牢鎖住獲利。**

---

### 2. 演算法架構與量化原理

```
                      [ 當前市價 Current Price ]
                                 │
     ────────────────────────────┼────────────────────────────
     ▲ 獲利拉升區間               │ (eToro 移動停損 TSL 自動向上鎖利)
     ────────────────────────────┼────────────────────────────
                                 ▼
                     ┌───────────────────────┐
                     │   關鍵支撐價 P_support  │ ◄── max(POC, AVWAP)
                     └───────────────────────┘
                                 │ 緩衝距離 Buffer (0.8% ~ 1.2%)
                     ┌───────────────────────┐
                     │   初始移動停損價 SL    │ ◄── P_support * (1 - buffer)
                     └───────────────────────┘
```

#### 2.1 錨定成交量加權平均價 (Anchored VWAP - AVWAP)
主力機構（Smart Money）通常透過演算法（VWAP/TWAP）在特定時間區間內進行密集成交與洗盤吸籌。系統自動識別過去 60～90 個交易日內的波段最低點（Swing Low）作為吸籌起點：
$$\text{AVWAP} = \frac{\sum_{i=\text{anchor}}^N (\text{Typical Price}_i \times \text{Volume}_i)}{\sum_{i=\text{anchor}}^N \text{Volume}_i}$$
其中 $\text{Typical Price}_i = \frac{\text{High}_i + \text{Low}_i + \text{Close}_i}{3}$。
當現價高於 AVWAP 時，表示主力籌碼處於獲利狀態，AVWAP 線成為回測時最重要的動態成本支撐。

#### 2.2 成交量分佈與控制點 (Volume Profile & POC)
系統將近 90 日的價格區間等分為 50 個價格區間（Price Bins），統計每日成交量在各區間的覆蓋分佈：
- **Point of Control (POC)**：累積成交量最大的價格點，代表市場籌碼最密集的共識成本價。
- **Value Area (VAH / VAL)**：圍繞 POC 涵蓋 70% 成交量的價值區邊界。
- **High Volume Nodes (HVN)**：次級成交量密集峰值，形成多重水平籌碼防線。

#### 2.3 關鍵支撐與停損價判定 ($P_{\text{support}}$)
- 當現價 $P_{\text{current}} \ge \text{POC}$ 且 $P_{\text{current}} \ge \text{AVWAP}$：
  $$P_{\text{support}} = \max(\text{POC}, \text{AVWAP})$$
- **建議移動停損價 (Recommended Stop Loss)**：
  $$\text{Stop Loss Rate} = P_{\text{support}} \times (1.0 - 0.008)$$
  （預留 0.8% 安全緩衝區，防範主力盤中洗盤）。
- **安全邊界防護**：
  1. 距現價至少 $1.5\%$（滿足 eToro min-pip 撮合檢核，杜絕 Error 612/613）。
  2. 最大停損幅度限制在 $10.0\%$ 以內（防止極端走勢下承擔過大虧損）。

---

### 3. 雙層獲利鎖定防護網 (Dual-Layer Profit-Locking)

| 機制層級 | 運作主體 | 觸發方式 | 核心效益 |
| :--- | :--- | :--- | :--- |
| **第一層：券商原生移動停損** | eToro Matching Engine | 開倉時下發 `IsTrailingStopLoss=True` 與 `StopLossRate` | 由 eToro 伺服器逐 Tick 即時追蹤市價高點，無需本機連線即可在盤中即時向上推升停損線，回檔即平倉鎖利。 |
| **第二層：本地動態籌碼棘輪** | Sentinel & ExitCompositor | 盤中輪詢與每日結算時動態計算更高階籌碼支撐 | 當標的獲利超過 +8%（保本鎖定）或 +15%（波段追蹤）時，重新計算上方形成的次級主力成本峰（新 HVN），強制停損線單向只升不降。若現價跌破主力防線且在成本上方，提前了結鎖利。 |

---

### 4. 模組職責與程式碼對應

- **核心演算法服務**：[`src/services/smart_money_support_service.py`](file:///Users/neohsiung/Work/Projects/investment-advisor/src/services/smart_money_support_service.py)
  - 封裝 `calculate_anchored_vwap`、`calculate_volume_profile` 及 `calculate_institutional_support`。
- **券商下單介面**：[`src/services/etoro_service.py`](file:///Users/neohsiung/Work/Projects/investment-advisor/src/services/etoro_service.py)
  - 在 `execute_order` 中開放現貨（X1）附加 `IsTrailingStopLoss: True` 與 `StopLossRate`。
- **風控決策服務**：[`src/services/leverage_policy_service.py`](file:///Users/neohsiung/Work/Projects/investment-advisor/src/services/leverage_policy_service.py)
  - 現貨與 X2 槓桿開倉時，自動調用主力籌碼服務錨定關鍵支撐。
- **動態出場棘輪**：[`src/services/exit_compositor_service.py`](file:///Users/neohsiung/Work/Projects/investment-advisor/src/services/exit_compositor_service.py)
  - 在 `compute_dynamic_atr_exit` 增設 `institutional_support_price`，停損線單向只升不降。
- **哨兵風控監控**：[`src/services/sentinel_service.py`](file:///Users/neohsiung/Work/Projects/investment-advisor/src/services/sentinel_service.py)
  - 盤中巡檢持倉若跌破主力籌碼支撐，發出獲利了結平倉信號。

---

### 5. 測試驗證

單元測試涵蓋率 100%（共 48 項測試全數通過）：
- `tests/unit/services/test_smart_money_support_service.py` (6 passed)
- `tests/unit/core/test_etoro_integration.py` (11 passed)
- `tests/unit/services/test_exit_compositor.py` (22 passed)
- `tests/unit/services/test_leverage_policy_service.py` (9 passed)
