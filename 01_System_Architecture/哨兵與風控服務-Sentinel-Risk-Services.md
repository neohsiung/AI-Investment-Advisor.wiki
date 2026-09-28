---
title: 哨兵與風控服務 (Sentinel & Risk Services)
description: 24/7 多維監控、事件驅動觸發、自動避險與風控執行
tags: [sentinel, risk, monitoring, service-layer]
---

# 🔔 哨兵與風控服務 (Sentinel & Risk Services)

> Sentinel（哨兵）是 PAD 的神經中樞 — 24/7 不間斷監控市場波動、持倉異動、新聞風險和宏觀指標，並自動驅動避險與再平衡決策。

---

## 系統架構概覽

```
                     process_tick() 主動輪詢
                           │
               ┌───────────┼───────────┐
               │           │           │
          VIX Z-Score   Position    Breaking
          (2.5σ 門檻)    Moves       News
               │      (跌>5%/漲>8%)  (Tiingo→Tavily)
               │           │           │
          Macro Shifts    Global      Allocation
          (FRED 25bps)    Events      Drift
               │           │           │
               └───────────┼───────────┘
                           │
                    ┌──────┴──────┐
                    │   Triggers  │
                    │ (P1 ~ P5)   │
                    └──────┬──────┘
                           │
                    ┌──────┴──────┐
                    │ SentinelAgent│─→ Consultation (P1/P2)
                    │ (Priority)   │
                    └──────┬──────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
         Council       Notifications  Emergency
         Service       (LINE/Slack/   Protocol
         (分析 /         Telegram/    (清倉+避險)
          避險)           Web)
```

---

## 核心服務

### 1. SentinelService (`src/services/sentinel_service.py`, 2467 行)

**10 大監控維度：**

| # | 維度 | 頻率 | 門檻 | 優先級 |
|:---|:---|:---:|:---|:---:|
| 1 | VIX Regime (Z-Score) | 每次 tick | 2.5σ / 90th 百分位 | P1 |
| 2 | Position Price Moves | 每次 tick | 跌>5% / 漲>8% | P2/P3 |
| 3 | Breaking News | 每 10 min | Keyword Score >= 0.6 | P3 |
| 4 | Macro Shifts (FRED) | 每小時 | 利率>25bps | P2 |
| 5 | Active Polling | 依設定 | — | Varies |
| 6 | Global Geopolitical | 每 30 min | Tavily 搜尋 | P2 |
| 7 | Risk Consistency | 每次 tick | 槓桿/現金一致 | P1 |
| 8 | Capital Deployment | 每次 tick | 超額現金 | P4 |
| 9 | Infrastructure Health | 每次 tick（**2026-07-12 校正**：Celery `crontab(minute="*")`＝每分鐘，非每5分鐘） | 服務可用性 | P1 |
| 10 | Allocation Drift | 每次 tick | 偏離 >5% | P3 |

**關鍵特性：**
- **VIX 動態校準**：使用 90 天滾動視窗 Z-Score，門檻基於 90th/97.5th 百分位自動調整
- **場景邏輯 (Scenario Logic)**：關稅→庫存回補、PPA→AI Energy、FSD→Physical AI 三種主題觸發
- **緊急防禦 (Emergency Protocol)**：全用戶清倉 + SQQQ 自動對沖，門檻可從 Settings 動態調整
- **通知分發**：透過 NotificationSettingsManager 查詢用戶偏好通道，零硬編碼
- **優先級標註（上表）為初步分類**：實際優先級由 SentinelAgent（LLM, fast tier）於 `_escalate()` 動態判定，上表數字僅為 LLM 呼叫失敗時的 fallback 分類
- **重複觸發防護（2026-08-02 修正）**：`portfolio-rebalance-trigger` beat 排程與 `sentinel-minutely-tick` 呼叫同一個 `process_tick()`，`*/30 8-16 Mon-Fri` 的 :00/:30 恰好命中付費 Tavily 分支（:00 另撞 FRED），每交易日約 18 次重複付費呼叫。已移除該重複排程，並在 `process_tick()` 內加上以「使用者+分鐘」為鍵的 Redis `SETNX` 鎖（TTL 120s、刻意不主動釋放、Redis 失效時 fail-open）。使用者主動觸發的再平衡改走 `force=True` 以繞過鎖。

#### 再平衡護欄（2026-08-11 修正，三個缺陷）

上述 2026-08-02 的註記提到「`_handle_rebalance_logic` 的 30 分鐘 debounce 無效」，
當時未修。2026-08-11 一併處理，三個缺陷各自都足以對實盤造成非預期下單：

1. **賣單分數是寫死的常數**：`evaluate_and_execute_trade(confidence_score=100)`，
   正規化後為 10.0，**必定**越過自動執行門檻。等於每次集中度再平衡都在無人監督下
   賣出真實部位，而其依據（權重 ≥ 25%）從未經過回測。
   現改由 `ExitCompositorService` 產生真實綜合分數（四因子：未實現損益 0.30、
   集中度 0.25、動能反轉 0.25、風險 0.20），集中度只是其中一項——**權重超標但
   論點未破的部位不再自動平倉**。詳見
   [賣出信心評分](../03_Backend_Intelligence/賣出信心評分-Exit-Confidence-Scoring.md)。
2. **cooldown 跨行程無效**：狀態存在 `self.last_fire_time`（instance dict），而
   `SentinelService` 每個 Celery task（`tasks.py`）與每次 webhook 請求都重建，
   窗口從未跨行程生效。改為 Redis `SET NX EX`，並依情境選擇方向：
   **再平衡 fail-closed**（重複賣單不可逆），**告警 fail-open**（漏掉 P0 比重複通知糟）。
3. **順序顛倒**：時間戳蓋在「空觸發檢查」**之前**，導致無事可做的 tick 也會啟動
   30 分鐘冷卻並壓掉下一次真實觸發。

共用 helper 為 `_acquire_cooldown(name, seconds, fail_open)`，`_escalate()` 亦已改用。

#### 體制事件識別與盲區自我察覺（2026-09-25 新增）
Sentinel `_check_macro_shifts()` 升級為宏觀與波動體制事件識別器（`MarketRegimeEvent`）：
- 監控體制涵蓋：`VOLATILITY_EXTREME`、`VOLATILITY_PIVOT`、`TREND_ACCELERATION`、`LIQUIDITY_SHOCK`。
- **認知盲區察覺 (Cognitive Blindspot)**：當遭遇極端環境（如 $VIX \ge 50$ 崩跌）但 `StrategyRegistry` 無可用策略合約時，自動記錄盲區警報並啟動背景演進任務進行全歷史網格探索。

#### 雙軌移動停損與階梯鎖利（2026-09-25 新增）
- **移動停損 (Trailing Stops)**：由 `enable_trailing_stops`（預設 true）與 `trailing_stop_pct`（預設 6.0%）控制。持倉突破成本價且獲利回檔超過門檻時自動鎖利出場。
- **階梯鎖利 (Ratchet Take-Profit)**：由 `enable_ratchet_take_profit` 控制，隨未實現利潤階梯性收緊停損門檻。

### 2. LeveragePolicyService 與停損反比定價風控 (`src/services/leverage_policy_service.py`)
為徹底消滅高槓桿可能面臨的黑天鵝穿倉風險，系統實裝以波動度與停損距離反比的保證金定價公式：

$$\text{Position Margin USD} = \frac{\text{Account NLV} \times \text{Max Risk Pct (預設 1\%)}}{\text{Stop Loss Distance Pct} \times \text{Leverage}}$$

- **5x 槓桿限制**：標的停損必須 $\le 3.5\%$，單檔保證金嚴格 $\le 5.0\%$ NLV。
- **2x 槓桿限制**：標的停損必須 $\le 6.0\%$，單檔保證金嚴格 $\le 10.0\%$ NLV。
- **投組名目槓桿上限**：全局槓桿嚴格限制於 $\le 1.30\text{x}$，現金保留 $\ge 20\%$。
- 詳見 [[量化策略契約與演化生命週期-Strategy-Lifecycle-Evolution]]。

### 3. RiskKeywordService (`src/services/risk_keyword_service.py`, 666 行)

**三大關鍵字發現來源：**

| 來源 | 方法 | 成本 | 頻率 |
|:---|:---|:---:|:---:|
| Reports | LLM GPT-4o-mini 批次提取 | ~$0.005/次 | 每次 refine |
| Webhook News | TF-IDF (自實作) | $0 | 每次 refine |
| Community Trends | ApeWisdom→Finnhub→pytrends fallback | $0 | 每次 refine |

**生命週期管理：**
- 自動種子 (seed defaults) → 3 來源發現 → 去重插入 → 修剪 (max 1000) → 精煉 (衰減/提升)
- 5 分鐘 TTL 快取，減少 DB 查詢

### 3. RiskManager (`src/infrastructure/risk_manager.py`, 237 行)

**動態風控門檻 (Rule #8)：**

> [!NOTE]
> **2026-07-12 校正**：門檻並非單一預設值，實際依 `risk_profile` 設定分級（Conservative/Balanced 與 Aggressive 兩組預設不同）：

| 門檻 | Conservative/Balanced 預設 | Aggressive 預設 |
|:---|:---:|:---:|
| `max_daily_trades` | 3 | 5 |
| `loss_streak_limit`（連續虧損次數） | 2 | 3 |
| `holding_days_limit`（持倉天數上限） | 14 天 | 30 天 |
| `loss_pct_threshold`（虧損百分比門檻） | 10% | 20% |

- 皆可由使用者於 Settings 個別覆寫（`ai_max_daily_trades`、`cb_loss_streak`、`cb_loss_pct`、`cb_holding_days`）。

**熔斷機制 (Circuit Breaker)：**
1. 檢查連續虧損次數 (history-based)
2. 檢查持倉深度套牢 (position-based)
3. 觸發時自動 `ai_trading_enabled = false`

> [!WARNING]
> **`ai_trading_enabled` 型別坑（2026-08-02 修正）**：`settings.value` 是 JSON 欄位，可能存成 JSON boolean（例如 Streamlit 分頁直接寫入 Python `bool`），舊版 `check_constraints()` 對讀出值直接呼叫 `.lower()`，遇到 boolean 會 `AttributeError` —— 等於**每次 `execute_order()` 都炸掉**。已改為 `str(enabled).lower()`（第 104-105 行）。此欄位仍應以字串 `"true"`/`"false"` 寫入，勿寫入 JSON boolean。

### 4. PortfolioGuard (`src/domain/portfolio_guard.py`, 51 行)

確定性規則執行：使用 Regex 掃描 Markdown 表格，將超限權重 (>20%) 替換為 `20.0%*(依風控原則限制最大權重)*`

### 5. EventImpactService 與雙軌事件量化偏置閉環 (`src/services/event_impact_service.py`, 2026-09-28 新增)

解決重大外部事件與系統後續交易決策脫節問題，嚴格分軌治理**個經 (Micro)** 與**總經 (Macro)**：

- **個經軌道 (Microeconomic Impact)**：
  - 標的特異性事件（券商降評、財報、管理層異動）以指數時間衰減：$Impact_{micro}(t) = I_0 \cdot 2^{-\Delta t / 36\text{h}}$，偏置上限 $\pm 1.5$ pt。
  - 微調買進綜合分（`ConfidenceCompositorService` 加入 `Event_Bias` 因子）。
  - 出場評估注入利空標題，杜絕快徑豁免，並設立風險評分下限 $Score_{risk} \ge 5.0 + |Impact| \times 2.0$。
  - 機會成本（`OpportunityCostService`）識別重大負面事件衝擊（$\le -1.2$），解除贏家特權放行換倉。
- **總經軌道 (Macroeconomic Impact)**：
  - 系統性宏觀衝擊（FOMC、CPI、地緣衝突）以持久半衰期（96h）追蹤總經壓力 $M(t) \in [-1.0, +1.0]$。
  - **個股 Alpha 評分完全零污染**，絕不重覆扣減個股分數。
  - 依壓力指數動態調升投資組合整體現金防禦水位（最高 $+15\%$ 現金比率）。
  - 暫態提高全市場自動交易買進執行門檻（最高 $+0.8$ pt），動盪期僅做極高確定性開倉。
- **前端可視化**：在市場情報簡報新增「即時事件量化偏置監控卡片」，提供實時衰減時數監控與手動撤銷（Dismiss）權限。

---

## 優先級系統 (Priority System)

| 等級 | 時限 | 典型場景 |
|:---|:---:|:---|
| P1 🔴 | 15 分鐘 | VIX 暴漲、市場熔斷、緊急避險 |
| P2 🟠 | 60 分鐘 | 價格急跌、重大新聞、利率異動 |
| P3 🟡 | 240 分鐘 | 個股異動、輕微新聞、再平衡需求 |
| P4 🟢 | 720 分鐘 | 排程任務、現金部署 |
| P5 🔵 | 1440 分鐘 | 日常報告、資訊更新 |

---

## 事件驅動架構

### Webhook 處理流程
1. `process_event(event)` 接收外部事件
2. 識別 source (`news`, `earnings_call`, `polygon_websocket`)
3. 執行 Supply Chain Impact 查詢 (針對財報事件)
4. 透過 `_escalate()` 昇級至 SentinelAgent

### WebSocket 即時回調
1. `on_realtime_event(event)` 接收 Polygon WebSocket 資料
2. Trade (T) 和 Aggregate (A) 兩類事件
3. 橋接至 `process_event()` 統一處理

---

## 重要資料庫表

| 表名 | 用途 | 關鍵欄位 |
|:---|:---|:---|
| `sentinel_thresholds` | 動態門檻值 | key, value, last_optimized_by, roi_hint |
| `event_logs` | 事件日誌 (JSONB) | event_type, severity, title, content, metadata |
| `risk_keywords` | 風險關鍵字 | keyword, weight, category, hit_count, last_hit_at |

---

## 相關 Agent

| Agent | 檔案 | Tier | TTL | 用途 |
|:---|:---|:---:|:---:|:---|
| SentinelAgent | `src/agents/sentinel.py` | smart | 1h | 事件優先級分類 |
| RiskAgent | `src/agents/risk.py` | fast | 4h | 評議會 VIX/資本保全分析 |

---

## 知識圖譜入口

- [🏠 全局知識圖譜 (KG)](全局知識圖譜-Knowledge-Graph)
- [📋 理解任務進度表](代碼理解進度表-Code-Understanding-Task-Board)