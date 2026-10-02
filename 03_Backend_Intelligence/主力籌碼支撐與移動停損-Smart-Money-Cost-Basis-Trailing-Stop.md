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
| 2026-10-02 | v1.1.0 | 新增非線性分段動態移動停損（Tiered TSL: Initial / Breakeven / Trailing / Harvest 四階）與 Redis 高水位持久化追蹤。 | Antigravity |
| 2026-10-02 | v1.0.0 | 初版。整合 Anchored VWAP 與 Volume Profile POC 主力成本支撐，解鎖 eToro 現貨原生 TSL，建立雙層獲利鎖定防護網。 | Antigravity |

---

## 🇹🇼 繁體中文

### 1. 為什麼需要

在過往的量化與自動化交易架構中，停損通常依賴固定百分比（如固定 6.0% 或 8.0%），存在兩大痛點：
1. **忽略主力機構籌碼結構**：
   - 停損若設在籌碼密集區之上，容易在主力洗盤或正常日內雜訊中被掃出場（Stop Hunt）；
   - 停損若設在主要支撐過遠處，則在破位時承擔不必要的超額虧損。
2. **缺乏動態分段與券商原生移動鎖利聯動**：
   - 固定趴數的移動停損在初期（獲利 1%~3%）容易因正常波動被過早洗出場；而在後期（獲利 > 20%）又因回檔距離過寬導致大幅利潤回吐；
   - 容器重啟或多 worker 運作時，若無持久化的高水位追蹤，持倉峰值將會遺失。

本模組的核心目標：**找出主力買入的平均價格（Smart Money Institutional Cost Basis）確立關鍵支撐價格（Support Price），並藉由「非線性分段動態移動停損（Tiered TSL）+ 主力防守底線 + eToro 原生移動停損」全面鎖住獲利。**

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

### 3. 非線性分段動態移動停損體系 (Tiered TSL Model)

系統透過 [`compute_dynamic_atr_exit`](file:///Users/neohsiung/Work/Projects/investment-advisor/src/services/exit_compositor_service.py) 與 [`SentinelService`](file:///Users/neohsiung/Work/Projects/investment-advisor/src/services/sentinel_service.py) 提供四階利潤鎖定階梯：

```mermaid
flowchart LR
    T0["Tier 0: INITIAL\n(Peak < +5%)\n寬鬆呼吸空間\n1.5~2.5x ATR"] --> T1["Tier 1: BREAKEVEN\n(Peak >= +5%)\n成本保本防線\nEntry * 1.005"]
    T1 --> T2["Tier 2: TRAILING\n(Peak >= +15%)\n動態追蹤停利\n鎖定 >= 40% 峰值利潤"]
    T2 --> T3["Tier 3: HARVEST\n(Peak >= +25%)\n極窄收割停利\n1.2x ATR / 鎖定 >= 65%"]
```

| 階梯 | 觸發條件 (Peak PnL) | 停損定價公式 | 階段名稱 (`ratchet_stage`) | 核心目標 |
| :--- | :--- | :--- | :--- | :--- |
| **Tier 0** | $< +5.0\%$ | $\max(\text{Entry} - \text{mult} \times \text{ATR}, P_{\text{support}} \times 0.992)$ | `INITIAL` | 給予呼吸空間（牛市 2.5x ATR，中性 2.0x ATR），防範早盤噪音洗盤。 |
| **Tier 1** | $\ge +5.0\%$ | $\max(\text{Active Stop}, \text{Entry} \times 1.005, P_{\text{support}} \times 0.992)$ | `BREAKEVEN` 或 `SUPPORT_LOCKED` | 立即上推至損益兩平點上方（50 bps 覆蓋手續費），立於不敗之地。 |
| **Tier 2** | $\ge +15.0\%$ | $\max(\text{Active Stop}, \text{Peak} - 2.0 \times \text{ATR}, \text{Entry} + 0.40 \times \Delta_{\text{peak}})$ | `TRAILING` | 啟動移動追蹤停利，並設定最低保證獲利底線（40% 峰值利潤）。 |
| **Tier 3** | $\ge +25.0\%$ | $\max(\text{Active Stop}, \text{Peak} - 1.2 \times \text{ATR}, \text{Entry} + 0.65 \times \Delta_{\text{peak}})$ | `HARVEST` | 極度收緊追蹤距離（1.2x ATR，熊市 0.8x ATR），鎖定至少 65% 利潤，拒絕大幅回吐。 |

* **單調遞增特性**：$\text{Stop}_t \ge \text{Stop}_{t-1}$，停損線只升不降。
* **Redis 高水位持久化**：以 `sentinel:peak:{user_id}:{ticker}` 儲存歷史最高價（TTL 60 天），配合行程內快取，確保 worker 重啟或排程調度時峰值不遺失。

---

### 4. 模組職責與程式碼對應

- **核心演算法服務**：[`src/services/smart_money_support_service.py`](file:///Users/neohsiung/Work/Projects/investment-advisor/src/services/smart_money_support_service.py)
  - 封裝 `calculate_anchored_vwap`、`calculate_volume_profile` 及 `calculate_institutional_support`。
- **券商下單介面**：[`src/services/etoro_service.py`](file:///Users/neohsiung/Work/Projects/investment-advisor/src/services/etoro_service.py)
  - 在 `execute_order` 中開放現貨（X1）附加 `IsTrailingStopLoss: True` 與 `StopLossRate`。
- **風控決策服務**：[`src/services/leverage_policy_service.py`](file:///Users/neohsiung/Work/Projects/investment-advisor/src/services/leverage_policy_service.py)
  - 現貨與 X2 槓桿開倉時，自動調用主力籌碼服務錨定關鍵支撐。
- **動態出場棘輪**：[`src/services/exit_compositor_service.py`](file:///Users/neohsiung/Work/Projects/investment-advisor/src/services/exit_compositor_service.py)
  - 實作 `compute_dynamic_atr_exit` 四階動態棘輪計算（Initial, Breakeven, Trailing, Harvest）。
- **哨兵風控監控**：[`src/services/sentinel_service.py`](file:///Users/neohsiung/Work/Projects/investment-advisor/src/services/sentinel_service.py)
  - 實作 `_resolve_and_update_peak` 進行高水位持久化追蹤，盤中巡檢調用 Tiered TSL 與主力支撐檢驗，即時鎖利平倉。

---

### 5. 測試驗證

單元測試全數通過：
- `tests/unit/services/test_smart_money_support_service.py` (6 passed)
- `tests/unit/core/test_etoro_integration.py` (11 passed)
- `tests/unit/services/test_exit_compositor.py` (23 passed，含 Harvest 與分段階梯測試)
- `tests/unit/services/test_sentinel_position_exits.py` (16 passed，含 Harvest 出場、Redis 峰值讀寫與信心評分)
- `tests/unit/services/test_leverage_policy_service.py` (9 passed)
