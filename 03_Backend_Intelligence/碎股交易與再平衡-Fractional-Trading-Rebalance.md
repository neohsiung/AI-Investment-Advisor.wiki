---
title: 碎股交易與狀態驅動再平衡 (Fractional Trading & State-Driven Rebalance)
description: 雙軌再平衡架構、中長期贏家深研保護、短期機會成本動態防線與智慧資金再部署
tags: [trading, rebalance, fractional, etoro, risk, portfolio, winner-protection]
version: 3.0.0
created: 2026-08-15
updated: 2026-09-27
---

# ⚖️ 碎股交易與狀態驅動再平衡 (Fractional Trading & State-Driven Rebalance)

### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-08-15 | v1.0.0 | 初版。記錄碎股交易與基礎再平衡架構。 | Claude Opus 5 |
| 2026-09-24 | v2.0.0 | 雙軌再平衡機制與主動資本置換架構實裝。 | Antigravity |
| 2026-09-27 | v3.0.0 | 狀態驅動全面重構：中長期結構贏家深研認證（LongTermWinnerService）、短期機會成本防線（OpportunityCostService）、先賣後買智慧資金再部署閉環（0% Cash Drag）與開盤時鐘（MarketClock）休市硬防護。 | Antigravity |

---

## 一、 架構核心原則：狀態決定買賣，機會成本導向

傳統機械式再平衡存在「**獲利砍贏家、資金留死錢**」的結構缺陷（例如持倉因上漲佔比達 46%，系統機械式強平砍倉，截斷優質企業長線複利；或清退非核心持倉後資金閒置造成高達 48% 的 Cash Drag）。

本系統在 2026-09-27 完成核心重構，確立兩大底層哲學：
1. **集中權重損害高，但相對報酬也較高**：買賣決策必須由「**標的當下內在狀態**」決定，而非由單純的「**靜態持倉比例**」決定。
2. **買賣與機會成本有關**：只有當留存標的之邊際期望收益顯著低於外部標的（扣除摩擦成本），或長線結構破壞時才賣出；長線結構性贏家給予全額複利保護，但若短線動能停滯且外部有顯著良機，則戰術調節超額部分，杜絕「死錢 (Dead Money)」拖累。

---

## 二、 雙軌再平衡與贏家保護架構 (Dual-Track Architecture)

```mermaid
flowchart TD
    subgraph Track1["軌道一：哨兵集中度即時防禦 (Sentinel Real-Time Drift)]"]
        Tick["Sentinel 15分鐘巡檢]"] --> DriftCheck{"單一部位 > max_single_position_weight (25%)？}"}
        DriftCheck -- "是" --> RunnerCheck{"是否為獲利且走強之奔跑贏家 (Runner)？}"}
        RunnerCheck -- "是" --> Soften["脫敏軟化評分 (<= 4.0 分)<br/>維持持倉，不觸發強平]"]
        RunnerCheck -- "否" --> Trim["調節過重部位至 0.9*max_weight<br/>(防禦性減碼，防止黑天鵝)]"]
        DriftCheck -- "否" --> Healthy["維持部位]"]
    end

    subgraph Track2["軌道二：置信度驅動自主再平衡 (Weekly Confidence Rebalance)]"]
        Beat["Celery Beat 每週一 09:35 EST 排程<br/>weekly-confidence-rebalance]"] --> MClock{"MarketClock 開盤時鐘校驗<br/>是否為美股常規交易時段？}"}
        MClock -- "否 (休市/週末)" --> BlockClosed["攔截送單 (market_closed)<br/>規避跳空滑點與券商拒單]"]
        MClock -- "是 (開盤 5 分鐘後)" --> Opt["計算目標池置信度與目標權重]"]
        
        Opt --> Weights["_get_current_weights()<br/>以真實總淨值 raw_total 為分母 (加總恆為 100%)]"]
        Weights --> Plan["ConfidenceRebalanceService.get_rebalance_plan()]"]
        
        Plan --> WinnerEval{"超額持倉逐檔深研審查<br/>(LongTermWinnerService)}"}
        WinnerEval -- "中長期結構贏家 + 短期動能強" --> FullProtect["FULL_PROTECT_COMPOUNDING<br/>100% 全額保護，賣單為 0]"]
        WinnerEval -- "中長期贏家但短線動能受阻/有機會成本" --> TrimExcess["TRIM_EXCESS_FOR_OPPORTUNITY<br/>保護核心底倉，僅調節超額部位消滅死錢]"]
        WinnerEval -- "破 200MA 或品質劣化" --> NoProtect["NO_PROTECTION_REBALANCE<br/>無特權，常規再平衡賣出]"]

        Plan --> SellsFirst["步驟 1：先賣 (Sells First)<br/>- 100% 清退 0 評分之非核心死資本<br/>- 執行戰術調節賣單]"]
        SellsFirst --> FreedCash["釋放流動性現金 (例如 $595.07 USD)]"]
        
        FreedCash --> SmartDeploy["步驟 2：後買 (Smart Cash Deployment)<br/>按需依比例智慧縮放，將資金全額分配至<br/>欠配額之高確信目標加碼買單 (>= $10 USD)]"]
        SmartDeploy --> ZeroDrag["零現金拖累 (Cash Drag = 0%)<br/>賣出金額對稱滿足買入金額]"]
    end
```

---

## 三、 核心模組實作細節

### 1. 中長期贏家深研服務 (`LongTermWinnerService`)
針對所有佔比超出目標基準之持倉，不再進行機械式強平，而是執行多維深研驗證：
- **中長期結構指標**：
  - 股價穩健運行於 200 日多頭生命線（SMA200）之上；
  - 中期均線呈多頭排列（SMA50 $\ge$ SMA200）；
  - `QualityGateService` 基本面財務指標（ROE、負債比、流動比率）綜合評分 $\ge 6.0$；
  - 歷史確信度評分 $\ge 0.60$。
- **短期動能與機會成本動態防線**：
  - 檢測 20 日短均線（SMA20）、RSI 及 MACD 柱狀體健康度；
  - 對比目標池內候選加碼標的，評估是否存在顯著機會成本差額（$\Delta \ge 2.5$）。
- **三級防禦狀態**：
  1. `FULL_PROTECT_COMPOUNDING`：結構贏家且動能強勁 $\to$ 100% 全額保護，不砍贏家。
  2. `TRIM_EXCESS_FOR_OPPORTUNITY`：結構雖好但短線破線或外部有高動能良機 $\to$ 保留核心目標基準（底倉一股不砍），戰術調節超出之浮動超額部位，轉投高邊際效用標的，杜絕短線死錢拖累。
  3. `NO_PROTECTION_REBALANCE`：未通過長線深研（破 200MA 或品質不達標） $\to$ 無特權，按標準權重再平衡賣出。

### 2. 智慧資金再部署閉環 (`Smart Cash Deployment`)
- **分母修復**：持倉權重計算基準統一為帳戶真實總淨值 `raw_total = total_equity + total_cash`，徹底解決過去受資本上限截斷導致權重虛胖至 240% 的歷史缺陷。
- **閉環流動性對稱分配**：
  - 11 檔非核心死資本全額平倉，精準釋放 \$595.07 USD 現金；
  - 資金全額注入 7 檔優質目標股加碼買單（每筆 \$77 ~ \$94 USD，大幅高於券商 \$10 門檻）；
  - 現金閒置率（Cash Drag）降至 **0.00%**。

### 3. 機會成本換庫引擎 (`OpportunityCostService`)
在 `evaluate_swap()` 中考量：
- 扣除雙向手續費與滑點之摩擦門檻（Friction Hurdle）；
- 持倉未實現損益（虧損標的若論點破壞果斷停損；獲利標的給予長線複利寬容）；
- 奔跑贏家（Runner）保護乘數：處於 `FULL_PROTECT_COMPOUNDING` 之標的，換庫門檻自適應拉高至 1.75 倍，防止頻繁換倉損耗 Alpha。

### 4. 買賣擇時與開盤時鐘防線 (`MarketClock`)
- **日曆避險視窗**：美股開盤前 5 分鐘（09:30~09:35 EST）因開盤競價撮合點差極寬，系統將自主調倉排程鎖定於 **每週一 09:35 EST**（台北時間週一 21:35）。
- **休市硬阻斷**：在 `ConfidenceRebalanceService.execute_rebalance(enforce_market_hours=True)` 與 API 端點中，強制校驗 `MarketClock.is_market_open()`。若遇週末或休市，主動攔截送單並返回 `market_closed`，杜絕休市掛單滑點與券商拒單。

---

## 四、 配置設定 (Configuration Registry)

相關參數儲存於 `settings` 表中，可透過 [系統設定操作手冊](LLM系統設定操作手冊-LLM-Settings-User-Guide) 調整：

| 參數鍵名 | 建議預設值 | 說明 |
| :--- | :---: | :--- |
| `protect_winning_compounders` | `True` | 啟用狀態驅動贏家保護，禁止對健康贏家進行機械式強平 |
| `rebalance_risk_diversification_enabled` | `True` | 啟用風險分散與超額利潤戰術調節 |
| `opportunity_swap_min_delta` | `2.0` | 盤中主動換庫最低機會成本差額門檻 |
| `min_trade_amount` | `10.0` | 券商美股現貨最低下單金額門檻（美元） |
| `preferred_broker` | `etoro` | 設定券商驅動核心（支援碎股與市價/限價模式） |

---

## 五、 實盤調倉預覽工具

量化操作員與使用者可隨時執行離線乾跑（Dry-Run）工具，檢驗最新組合狀態與調倉指令：

```bash
# 執行實盤自主再平衡預覽 (包含市場時鐘與贏家深研狀態)
python scripts/preview_rebalance.py
```

---

## 🔗 相關頁面 (Related)

- [交易服務](交易服務-Trading-Services)
- [賣出信心評分](賣出信心評分-Exit-Confidence-Scoring)
- [標的池品質把關與生命週期](標的池品質把關與生命週期-Ticker-Universe-Lifecycle)
- [哨兵與風控服務](哨兵與風控服務-Sentinel-Risk-Services)
- [資本上限政策](資本上限政策-Capital-Policy)
