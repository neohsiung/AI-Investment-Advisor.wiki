---
title: 賣出信心評分 (Exit Confidence Scoring)
description: ExitCompositorService 四因子加權、與買進側的差異、權重來源說明
tags: [trading, scoring, exit, risk]
version: 1.0.0
created: 2026-08-12
updated: 2026-08-12
---

# 📉 賣出信心評分 (Exit Confidence Scoring)

### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-08-12 | v1.0.0 | 初版。記錄 `ExitCompositorService` 取代六處寫死常數。 | Claude Opus 5 |
| 2026-09-28 | v1.3.0 | 整合 EventImpactService 個經事件量化偏置閉環，注入利空新聞解除快徑豁免，並設立風險評分下限。 | Antigravity |
| 2026-09-27 | v1.2.0 | 集中度因子對獲利奔跑者（Winning Runners）軟化脫敏，配合 LongTermWinnerService 杜絕機械式砍贏家。 | Antigravity |
| 2026-09-21 | v1.1.0 | 長期投資模式升級：廢除固定停損停利、平滑正常回檔、新增機會成本換庫與集中度再平衡。 | Antigravity |

---

## 🇹🇼 繁體中文

### 1. 為什麼需要

買進側早就有完整的多代理人評分（`CompositorService`，四個代理人加權為 0-10 並附
分項）。**賣出側則完全沒有**——2026-08-11 之前，系統中每一筆賣出都帶著寫死的數字：

| 賣出路徑 | 檔案 | 原本的分數 |
| :--- | :--- | :--- |
| 集中度再平衡 | `sentinel_service.py` | **100** |
| 緊急清倉 / 自動對沖 | `sentinel_service.py` | `emergency_score` / `hedge_score` 常數 |
| LLM 訊號 | `sentinel_service.py` | `signal['score']`（LLM 自評，無結構） |
| 手動 WebSocket | `socket_manager.py` | **10** |
| 確信度再平衡 | `confidence_rebalance_service.py` | **8** |

而這些常數又和「有實際評分」的買單比對**同一個自動執行門檻**。等於**由字面常數決定
真錢是否移動**，且無從追問理由。

### 1.1 長期投資轉型：廢除固定 -8% / +20% 機械式停損停利 (2026-09-21)

在 2026-09-21 升級中，系統針對長期投資核心方針進行了徹底重構：
- **廢除固定數值停損停利（預設 `enable_fixed_stops=False`）**：
  - 固定 -8% 停損會將長期優質複利標的在正常的 10%~15% 市場健康回檔中誤殺於低點；
  - 固定 +20% 停利則截斷長期贏家部位（Let winners compound）。
- **機會成本換庫驅動 (Capital Rotation)**：
  - 只有在市場出現品質顯著更高的新機會（$S_{\text{new}} \ge 7.0$），且領先最弱持倉留存確信度達指定門檻（$S_{\text{new}} - C_{\text{hold}} \ge 2.0$）時，才主動觸發部位換庫賣出並自動將資金投入新標的。
- **風險分散再平衡 (Rebalance Diversification)**：
  - 當持倉權重超過單一部位上限（預設 25%）時，依 `rebalance_risk_diversification_enabled` 主動調節超額部位，分散非系統性風險。

### 2. 因子與權重

出場與進場是不同的問題，因此因子不同。基本面品質週與週之間變化極小，是很差的
出場觸發器；真正要問的是「部位相對進場價在哪裡」與「論點是否正在破裂」。

| 因子 | 權重 | 資料來源 | 是否用 LLM |
| :--- | :--- | :--- | :--- |
| 未實現損益 / 停損距離 | 0.30 | `position_lots.open_price` vs 現價 | ❌ 純計算 |
| 集中度超標 | 0.25 | 權重 vs `max_single_position_weight` | ❌ 純計算 |
| 動能反轉 | 0.25 | OHLCV 對 20MA（與買進側 Momentum 同一資料源） | ❌ 純計算 |
| 風險 / 新聞事件 | 0.20 | 既有 Risk 代理人 | ✅ |

**四項中三項是純算術**，因此賣出分數比買進分數更不依賴 LLM 可用性。

#### 各因子的判斷邏輯

- **未實現損益（長期投資平滑評分）**：
  - 若 `enable_fixed_stops=False`（長期投資預設）：獲利部位給予低分（1.0 ~ 2.5 分），鼓勵長抱；正常市場回檔（0% ~ -15%）視為雜訊（維持在 3.0 ~ 4.5 分不觸發賣出）；僅在重度回檔（-30% 以上）伴隨論點劣化時才拉高分數。
  - 若 `enable_fixed_stops=True`（用戶強制開啟固定停損）：觸及 `stop_loss_pct` 給 10。
- **集中度（獲利奔跑者軟化脫敏）**：若未受保護，觸及上限給 ~9，超越越多越飽和；但在 2026-09-27 升級後，若啟用贏家保護（`protect_winning_compounders=True`）且部位處於獲利走強狀態，集中度評分強制軟化箝制於 $\le 4.0$ 分（標記 `winner_protected=True`），即使部位高達 45% 亦不被單純權重比例強平，全額保護標的複利奔跑。單靠集中度無法達到 6.0 的賣出門檻。
- **動能反轉**：跌破 20MA 5% 以上給 9；高於 20MA 10% 以上給 1。
- **風險（事件量化偏置閉環，2026-09-28 升級）**：
  - 整合 `EventImpactService`：當標的遭遇生效中之個經利空事件（如券商降評、財務預警等，$Impact_{micro} < 0$），系統自動將具體新聞標題注入 `reason_hint`，**解除快徑豁免（Fast Path Exemption）**。
  - 強制設立風險因子評分下限：$Score_{risk} \ge \min(10.0, 5.0 + |Impact_{micro}| \times 2.0)$（例如降評衝擊 -1.5，風險分保底 8.0 分，標記 `event_bias_floor_applied=True`），顯著推升平倉急迫度。
  - 無事件且 LLM 失敗時給**中性 5.0 而非 10**——把供應商中斷當成「高風險」會造成假性全組合清倉。

### 3. 輸出結構

刻意與買進側 `CompositorService._build_decision()` 一致（`composite_score` /
`breakdown` / `rationale`），讓決策卡與執行路徑**不必依方向分岔**。

### 4. ⚠️ 權重的性質：人訂先驗，不是校準結果

**這些權重沒有經過任何歷史擬合。** `decision_outcomes` 目前沒有足夠已結算的歷史
可供校準。因此：

> **分數 9.0 不代表這類出場有九成正確。**
> 它只是四項具名輸入的可稽核加權彙總——這是它唯一的主張。

要讓分數具備統計意義，必須先累積足夠的 `decision_outcomes` 已結算樣本再回頭校準。
那是本輪之後的工作。

### 5. 不拋例外的保證

`score_exit()` 對每個因子做隔離：任一因子拋例外時以中性 5.0 代入並**標記**
（`_insufficient_data` / `評分不可用`），其餘三項仍有意義。理由是——在再平衡路徑上，
讓整個評分失敗等於「某個本該被考慮停損的部位根本沒被看過」。

代換值一律帶標記，且決策卡會把它顯示出來。見
[靜默失敗防治](../05_Quality_Assurance/靜默失敗防治-Fail-Silent-Prevention.md)。

---

## 🇬🇧 English

### Why

The buy side already had a four-agent weighted ensemble. The sell side had
nothing: every sell in the system carried a hardcoded number — 100 in the
rebalance path, 10 in the manual path, 8 in confidence-rebalance. Those
constants were compared against the same auto-execute threshold as a genuinely
scored buy, so a literal decided whether real money moved, with no way to ask
why.

### Factors

Opening and closing a position are different questions, so the factor set
differs. Fundamental quality barely moves week to week and makes a poor exit
trigger; where the position sits relative to entry, and whether the thesis is
breaking, are what matter.

Unrealized P&L 0.30, concentration 0.25, momentum reversal 0.25, risk/news
0.20. **Three of the four are arithmetic** over `position_lots` and OHLCV, so
exit scoring depends far less on LLM availability than entry scoring does.

Concentration alone cannot reach the 6.0 SELL bar — deliberately. A position
over the ceiling whose thesis is intact should ask, not auto-liquidate. A
gain is not a reason to sell; that is how a system gives away its winners. And
an LLM failure scores a neutral 5.0, not 10, because scoring it 10 would turn
every provider outage into a portfolio-wide liquidation.

### The weights are a prior, not a calibration

Nothing here has been fitted to outcomes, because `decision_outcomes` has no
resolved history yet. **A 9.0 does not mean 90% of such exits are correct.**
The number is an auditable weighted summary of four stated inputs — that is
all it claims to be until there is enough history to calibrate against.

---

## 🔗 相關頁面 (Related)

- [決策卡與核准流程](決策卡與核准流程-Decision-Card-Approval)
- [交易服務](../01_System_Architecture/交易服務-Trading-Services.md)
- [哨兵與風控服務](../01_System_Architecture/哨兵與風控服務-Sentinel-Risk-Services.md)
