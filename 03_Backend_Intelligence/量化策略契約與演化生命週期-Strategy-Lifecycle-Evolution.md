---
title: 量化策略契約與演化生命週期 (Strategy Lifecycle & Autonomous Evolution)
description: 通用量化策略契約體系、市場體制感知、認知盲區自我察覺、全歷史網格回測與自動滾動演進排程
tags: [strategy, lifecycle, contract, regime, discovery, evolution, risk-budget, celery]
version: 1.0.0
created: 2026-09-25
updated: 2026-09-25
---

| 日期 (Date) | 版本 (Version) | 變更說明 (Description) | 作者 (Author) |
| :--- | :--- | :--- | :--- |
| 2026-09-25 | v1.0.0 | 建立通用量化策略契約、市場體制總線、認知盲區察覺、36 年回測演進引擎與自動滾動排程。 / Established systemic strategy contracts, market regime bus, cognitive blindspot awareness, 36-year backtesting evolution engine, and automated rolling Celery schedule. | Antigravity |

---

# 🧬 量化策略契約與演化生命週期 (Strategy Lifecycle & Evolution)

> **核心哲學 (Core Philosophy)**：改善系統不是為了特定單一交易策略做特化，而是為了對應各種交易策略，建立系統性流程使得體制事件被發現、契約被準確喚醒、風險被剛性定價，並透過自動化回測自學循環持續演化優化。
> **Core Philosophy**: Improving the system is not about specializing for a single trade idea, but creating systemic pipelines so that market regime events are detected, strategy contracts are accurately dispatched, risk is strictly budgeted, and autonomous rolling cycles continuously backtest and evolve strategies.

---

## 1. 系統全景架構 (System Architecture)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                 通用投資策略閉環生命週期 (Systemic Strategy Lifecycle)          │
└──────────────────────────────────────┬──────────────────────────────────────┘
                                       │
      ┌────────────────────────────────▼────────────────────────────────┐
      │ 1. 發現與感知 (Discovery): 市場體制總線與認知盲區自我察覺           │
      │    • Sentinel 10D 巡檢 ──► 識別體制事件 (MarketRegimeEvent)      │
      │    • 體制包括: VOLATILITY_PIVOT, TREND_ACCEL, LIQUIDITY_SHOCK 等  │
      │    • 盲區察覺 (Cognitive Blindspot): 遇到未知體制立即觸發研究課題  │
      └────────────────────────────────┬────────────────────────────────┘
                                       │
      ┌────────────────────────────────▼────────────────────────────────┐
      │ 2. 契約與註冊 (Contract & Registry): 統一策略合約中心           │
      │    • 策略即契約 (StrategyContract): 宣告進場階梯、槓桿梯、退場梯 │
      │    • 體制路由 (Regime Matching): 依當前市場體制精準喚醒對應合約   │
      │    • 消除 hardcoded 分支：所有策略均透過 StrategyRegistry 管理   │
      └────────────────────────────────┬────────────────────────────────┘
                                       │
      ┌────────────────────────────────▼────────────────────────────────┐
      │ 3. 精準風控 (Risk Budgeting): 停損距離反比定價風控 (Sizer)      │
      │    • 核心公式: 倉位 = (帳戶最大容許虧損) ÷ (停損距離 × 槓桿倍數) │
      │    • 5x 槓桿強置 3.5% 停損，2x 槓桿 6% 停損，單筆風險 <= 1% NLV  │
      │    • 徹底消滅黑天鵝爆倉可能                                     │
      └────────────────────────────────┬────────────────────────────────┘
                                       │
      ┌────────────────────────────────▼────────────────────────────────┐
      │ 4. 自動滾動演進 (Evolution & Continuous Rolling): 排程與事件驅動 │
      │    • Celery Beat 每週日 21:00 (EST) 自動滾動演進 (`strategy-     │
      │      lifecycle-evolution`)                                      │
      │    • 參數網格掃描 ──► ValidationThresholds 實盤門檻 ──► 動態晉升  │
      │    • 三聯式自主通報：自動生成「行動、狀況影響、策略改變行動」報告 │
      └─────────────────────────────────────────────────────────────────┘
```

---

## 2. 核心領域契約 (Domain Contracts)

程式碼位置：`src/domain/strategy_contract.py`

### 2.1 市場體制類型 (`MarketRegimeType`)
系統統一定義 6 種宏觀與波動體制，做為策略路由標準語義：
1. `VOLATILITY_EXTREME`：波動率極端值（如 $VIX \ge 40$）。
2. `VOLATILITY_PIVOT`：波動率極端衝頂後見頂回落（如 $VIX$ 跌破 5MA，恐慌力竭訊號）。
3. `TREND_ACCELERATION`：順勢強動能突破體制。
4. `RANGE_COMPRESSION`：波動率極度收縮（突破變盤前夕）。
5. `LIQUIDITY_SHOCK`：流動性緊縮、利差暴噴黑天鵝體制。
6. `NORMAL`：常態低波動平衡市場。

### 2.2 風險預算契約 (`RiskBudget`)
每個量化策略必須明確宣告其風險預算，杜絕無限制開槓桿：
- `max_stop_loss_pct`：標的停損百分比上限（例如 5x 槓桿強置 $\le 4.0\%$）。
- `trailing_stop_pct`：預設移動停損門檻（例如 6.0%）。
- `max_margin_pct_nlv`：單檔最大保證金佔帳戶淨值（NLV）比例（例如 5x 槓桿 $\le 5\%$，2x 槓桿 $\le 10\%$）。
- `max_leverage`：最高容許槓桿倍數（如 5x）。
- `max_holding_days`：超額持有期限（如 14 天強制平倉），防止槓桿長期損耗與資金沉澱。

### 2.3 策略契約基類 (`StrategyContract`)
抽象策略合約規範三大核心方法：
- `evaluate_entry(market_data) -> StrategyExecutionPlan`：產生階梯分批建倉計劃。
- `evaluate_exit(position, market_data) -> StrategyExecutionPlan`：產生階梯減槓桿或平倉計劃。
- `get_regime_triggers() -> List[MarketRegimeType]`：宣告該策略訂閱之體制事件。

---

## 3. 策略註冊中心與盲區察覺 (Strategy Registry & Blindspot Awareness)

程式碼位置：`src/services/strategy_registry.py`

### 3.1 集中式動態註冊
`StrategyRegistry` 統一維護系統中已取得實盤授權的量化策略：
- **體制事件路由 (`match_regimes`)**：當哨兵發出 `MarketRegimeEvent` 時，毫秒級篩選出訂閱該體制的策略合約。
- **安全控制分類 (`is_safety_control`)**：統一判斷是否屬於資本保護操作（停損、階梯鎖利、緊急避險），供執行層無縫決定自動執行權限。

### 3.2 認知盲區自我察覺 (Cognitive Blindspot Detection)
當市場 Sentinel 檢測到極端事件（例如 $VIX \ge 50$ 或 $VIX \ge 60$ 的超級金融海嘯體制，或殖利率曲線深度倒掛）：
```python
blindspots = registry.check_cognitive_blindspots(regime_event)
```
1. **察覺無可用策略**：若系統在該極端體制下無註冊對應策略，自動辨識為「認知盲區」。
2. **引發技能不足反思**：自動向 SRE 與投資大腦日誌發出盲區警告（`Blindspot Warning`）。
3. **建立研究課題並觸發演進**：Sentinel 自動觸發非同步策略探索任務，啟動歷史極值回測與新策略研發。

---

## 4. 停損反比風控與金字塔階梯定價

程式碼位置：`src/services/leverage_policy_service.py`

### 4.1 停損反比定價風控公式 (Stop-Loss Inverse Position Sizing)
為徹底避免高槓桿遭遇跳空或連續跌停導致穿倉，系統實裝以波動度與停損距離反比的資金定價公式：

$$\text{Position Margin USD} = \frac{\text{Account NLV} \times \text{Max Risk Percentage}}{\text{Stop Loss Distance} \times \text{Leverage}}$$

- **單筆最大容許風險**：預設為帳戶淨值的 $1.0\%$（由 `max_risk_pct` 控制）。
- **數值示範**：
  - 帳戶淨值 \$10,000，使用 5x 槓桿，設定 3.5% 停損：
    $$\text{Margin} = \frac{\$10,000 \times 1\%}{3.5\% \times 5} = \frac{\$100}{0.175} = \$571.43$$
    名義倉位為 $\$571.43 \times 5 = \$2,857.15$。若不幸觸發 3.5% 停損，最大虧損為 $\$2,857.15 \times 3.5\% = \$100.00$（剛好等於 1% NLV）。
  - 使用 2x 槓桿，設定 6.0% 停損：
    $$\text{Margin} = \frac{\$10,000 \times 1\%}{6.0\% \times 2} = \frac{\$100}{0.12} = \$833.33$$
    若觸發停損，虧損亦剛好為 \$100.00。

### 4.2 金字塔階梯槓桿約束 (Pyramid Scaling Rules)
| 槓桿層級 | 進場門檻 | 標的停損上限 | 單檔保證金上限 | 角色與退場機制 |
| :---: | :---: | :---: | :---: | :---: |
| **5x 槓桿** | $VIX \ge 40$ 且跌破 5MA | **$\le 3.5\%$** | **$\le 5.0\%$ NLV** | 短線急襲部隊。VIX 回落至 30 或獲利 $+10\%$ 時立即階梯減槓桿。 |
| **2x 槓桿** | $VIX \ge 40$ 或 $30 \le VIX < 40$ | **$\le 6.0\%$** | **$\le 10.0\%$ NLV** | 中期修復主力。VIX 回落至 25 以下時轉為 1x 原型持倉。 |
| **總投組上限** | 全天候風控 | 全局最大槓桿率 $\le 1.30\text{x}$ | 現金儲備 $\ge 20\%$ | 任何時刻均杜絕過度槓桿化。 |

---

## 5. 自動化探索、演進與評審關卡

程式碼位置：`src/services/strategy_discovery_service.py`

### 5.1 全歷史網格回測 (Grid Parameter Sweep)
探索引擎基於標普 500 與 VIX 1990 年至 2026 年（跨越 36 年，經歷 1990 海灣戰爭、1997 亞洲金融風暴、1998 LTCM、2000 網路泡沫、2008 次貸海嘯、2011 美債降評、2015 人民幣重貶、2018 波動率崩盤、2020 新冠崩跌與 2024 日圓套利踩踏）全歷史數據進行多參數網格掃描：
- 進場 VIX 門檻：30, 35, 40, 45, 50
- 出場 VIX 門檻：20, 25, 30
- 槓桿倍數：1x, 2x, 3x, 5x
- 停損距離：3.5%, 5.0%, 7.0%, 10.0%

### 5.2 實盤晉升驗證門檻 (`ValidationThresholds`)
候選策略必須無一例外通過 5 大硬性指標：
1. **夏普比率 (Sharpe Ratio)**：$\ge 0.80$
2. **最大回撤 (Max Drawdown)**：$\le 20.0\%$
3. **淨累計報酬 (Net Return)**：$> 0.0\%$
4. **跑贏基準 (Beat Buy-and-Hold)**：淨回報率顯著高於標普買入持有
5. **歷史樣本充足度**：總觸發次數 $\ge 10$ 次

### 5.3 自動滾動演進排程 (Celery Beat Loop)
- **排程定義**：每週日 21:00 EST 自動執行 `strategy-lifecycle-evolution`。
- **任務名稱**：`src.infrastructure.tasks.dispatch_strategy_evolution` 派發 `run_strategy_evolution`。
- **派發通報**：每次演進完成自動發出結構化報告（包含執行的回測網格、通過門檻晉升之策略契約、已移除或淘汰之過時參數）。

### 5.4 每日報告自學成果展示
每日美股收盤總結報告（`DailyPortfolioSummaryService`）第五節正式納入高信噪比自學清單：
- 恪守格式：**標題約 10 字，描述小於 30 字**。
- 範例：
  ```markdown
  ### 5. 系統自學與自我演化成果 (Self-Learning & Evolution)
  - **🧠 恐慌逆勢階梯策略**：完成 36 年回測驗證，實裝 5x/2x 階梯防爆倉調度。
  - **🛡️ 停損反比風控定價**：保證金依波動動態定價，單筆損失嚴格錨定 1% NLV。
  - **🎯 標的池動態汰劣換優**：依宏觀體制每週巡檢評分，自動剔除體質惡化標的。
  - **📚 投資技能動態萃取**：自動萃取新投資技能並完成向量收斂。
  ```

---

## 6. 自研因子自動晉升排程與階梯權重釋放 (Factor Auto-Promotion & Tiered Weight Release)

程式碼位置：`src/services/canary_shadow_runner.py`、`src/services/confidence_compositor_service.py`

### 6.1 條件式漸進自動核准流水線
系統針對沙盒微服務（Code Synthesis Sandbox）所合成出的自研量化因子，建立全自動化條件審查與晉升排程，消除人工審批卡關導致的研究機會成本流失：
1. **自動灰度註冊 (`auto_enroll_verified_artifacts`)**：
   - 離線演化排程（Celery `run_autonomous_evolution`）或 API 觸發時，自動掃描處於 `VERIFIED` 狀態之合格因子。
   - 自動將其註冊納入 14 天金絲雀影子考覈期（狀態轉為 `PROVISIONAL`，`shadow_days_remaining = 14`）。
2. **統計健壯性與即時跟蹤門檻 (`evaluate_auto_promotion`)**：
   - **回測剛性門檻**：$Sharpe \ge 1.0$、$MaxDD \le 25.0\%$、$WFE \ge 0.70$、蒙地卡羅勝率 $\ge 75\%$。
   - **影子期穩定度**：考覈期滿 14 天（或具備極高 WFE / 蒙地卡羅且平穩滿 7 天之快速通道），且在影子期內**未出現任何單日虧損 $\le -5.0\%$ 之極端異況**。
   - 通過檢核者，狀態自動由 `PROVISIONAL` 躍遷至 `ACTIVE`，並即時透過 Telegram/Slack 發送多通道通知。

### 6.2 階梯式釋放實盤權重 (Tiered Weight Release)
為防止自動晉升因子對核心交易決策產生非預期震盪，實施平穩階梯權重控管：
- **階段一（初始階梯 5%）**：新晉升之因子初始有效權重上限鎖定在 5%（`initial_weight_cap = 0.05`）。
- **階段二（滿額釋放 15%）**：在實盤在線平穩運行滿 7 個交易日後，系統自動將其權重上限放寬至 15%（`max_weight_cap = 0.15`）。
- **置信度評分層歸一化整合**：在 `ConfidenceCompositorService` 中，自研因子池合計權重上限為 15%，基礎 4 代理人（基本面、動能、情緒、風控）等比縮放至 85%，兼顧前沿因子 Alpha 捕捉與基礎盤剛性護欄。
- **安全熔斷機制**：操作員仍保留隨時一鍵熔斷 (`KILLED`) 與下線回退能力。

---

## 7. 相關文件與架構索引 (Related Docs)

- [[交易服務-Trading-Services|交易服務架構 (Trading Services)]]
- [[哨兵與風控服務-Sentinel-Risk-Services|哨兵與風控服務 (Sentinel & Risk Services)]]
- [[回測驗證關卡-Backtest-Validation-Gate|回測驗證關卡 (Backtest Validation Gate)]]
- [[外部服務配額守衛-External-Quota-Governor|外部服務配額守衛 (External Quota Governor)]]
- [[靜默失敗防治-Fail-Silent-Prevention|靜默失敗防治 (Fail-Silent Prevention)]]
