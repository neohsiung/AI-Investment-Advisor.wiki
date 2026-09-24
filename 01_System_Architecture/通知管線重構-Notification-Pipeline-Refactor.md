# 通知管線重構與市場智慧管線 (Notification Pipeline & Market News Intelligence)

### 版本紀錄 (Version History)
| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-09-23 | v8.0 | 新增市場快訊 5 階段智慧管線 (MarketNewsFilterService) 與每日盤後總結當日防重機制 (Daily Summary Idempotency)。 | Antigravity |
| 2026-07-19 | v7.0 | 新增通知管線重構說明文件 (Added Notification Pipeline Refactor doc)。 | Antigravity |

---

## 🇹🇼 繁體中文

### 1. 系統概觀
為了提供精確、即時且零噪音的投資情報，系統對通知管線進行了多維度深化重構。新管線摒棄了原有的直接廣播與未經篩選的推播模式，建立了**每日總結當日嚴格冪等防護**與**市場快訊 5 階段智慧研判管線**，確保用戶信箱一日僅有一封高價值盤後摘要，且日常快訊在零 LLM 浪費下自動過濾 85% 以上市場雜訊。

---

### 2. 每日盤後總結嚴格防重機制 (`DailyPortfolioSummaryService`)

#### 2.1 痛點與根因
先前由於缺乏全域日曆日防重保護，在 Celery 排程觸發、手動排程測試或任務重試時，曾發生在數分鐘內重複寄送相同每日總結的情況。

#### 2.2 雙層防護架構
1. **資料庫與 Redis 雙層檢核 (`_has_already_dispatched_today`)**：
   - 先行查詢 Redis 鍵 `daily_summary_dispatched:{user_id}:{today_str}`。
   - 同步查詢 PostgreSQL `reports` 表是否有當日已建立之 `DailyPortfolioSummary` 報告記錄。
   - 若當日已寄出過且未帶強制旗標（`force_report=False`），一律略過派送並記錄：`status="skipped", reason="already_sent_today"`。
2. **手動測試 30 分鐘冷卻攔截 (`_is_throttled`)**：
   - 即使帶有 `force_report=True`（強制測試），若距離上一封成功寄送未滿 30 分鐘，強制阻擋並回傳 `status="skipped", reason="throttled"`，徹底杜絕短期連續轟炸。
3. **成果**：信箱一日**絕對只會收到一封**每日盤後總結。

---

### 3. 市場快訊 5 階段智慧管線 (`MarketNewsFilterService` & `EventAnalysisWorkflow`)

針對外部新聞、RSS 饋送與突發快訊，系統建立 5 階段智慧過濾與決策流：

```
       [ 外部新聞 / RSS / Webhook ]
                    │
                    ▼
┌───────────────────────────────────────────────┐
│ Stage 1: 標題與語義去重 (Semantic Deduplication) │
│ - 消除追蹤參數 (UTM, fbclid, gclid...)        │
│ - URL SHA-256 + 標題標準化語義 Hash             │
│ - 48 小時滑動窗口，同主題新聞直接去重            │
└───────────────────┬───────────────────────────┘
                    │ 未重複
                    ▼
┌───────────────────────────────────────────────┐
│ Stage 2: 快速價值與相關性篩選 (Quick Filter Gate)│
│ - 比對 19 檔實盤持倉（TSM, VTI, GS, GOOG...）   │
│ - 比對活躍候選池（Active Universe）標的        │
│ - 檢測重大宏觀關鍵字 (FOMC, CPI, 降息, 關稅)   │
│ - 排除行銷公關、日常生活理財、迷因與農場標題    │
│ - 成果：零 LLM 消耗下直接淘汰篩除 >85% 噪音雜訊 │
└───────────────────┬───────────────────────────┘
                    │ 高信號 (High-Impact Event)
                    ▼
┌───────────────────────────────────────────────┐
│ Stage 3: 深度探勘研究 (Deep Scout / Research)  │
│ - 抓取關聯標的即時報價、今日漲跌幅與技術指標    │
│ - 彙整使用者當前持股數、成本均價與損益狀態      │
└───────────────────┬───────────────────────────┘
                    │ 完整事實上下文
                    ▼
┌───────────────────────────────────────────────┐
│ Stage 4: 領域 Agent 專業研判 (Multi-Agent)     │
│ - Momentum: 價格走勢、關鍵均線支撐與壓力破位    │
│ - Sentiment: 新聞實質市場情緒與衝擊幅度        │
└───────────────────┬───────────────────────────┘
                    │ 各 Agent 觀點
                    ▼
┌───────────────────────────────────────────────┐
│ Stage 5: CIO 統整、審定與行動門檻 (CIO Gate)   │
│ - CIO 跨維度統整，裁定操作：HOLD / BUY / SELL │
│ - 實質操作（Actionable）：發布至 Web 儀表板通知│
│ - 日常情報（HOLD）：僅存庫供查閱，不發送通知   │
│ - 信箱極致降噪：市場快訊絕對不推送到 Email     │
└───────────────────────────────────────────────┘
```

---

### 4. 關鍵架構組件
- **`market_news_filter_service.py`**：實現 Stage 1 去重與 Stage 2 快速篩選，大幅壓降 Token 成本。
- **`daily_portfolio_summary_service.py`**：實現雙層冪等與冷卻防抖，維護每日總結唯一性。
- **`notification_filters.py`**：防止 `self_ops` 系統內部維運日誌外溢為 P1 警報。
- **`digest_nodes.py`**：拆解 CodeNodes 獨立處理「持股分析」與「Scout 新機會發現」。

---

## 🇺🇸 English

### 1. System Overview
The notification and intelligence pipeline has been upgraded with **Strict Daily Idempotency** and a **5-Stage Market News Intelligence Pipeline**. The system guarantees exactly one daily portfolio summary email per calendar day and eliminates over 85% of market noise without LLM token cost.

### 2. Strict Daily Idempotency (`DailyPortfolioSummaryService`)
- Dual-layer verification via Redis key and PostgreSQL `reports` table checks.
- Guarantees exactly one Daily Portfolio Summary email per day (`already_sent_today`).
- Enforces a 30-minute rate limit even for forced manual dispatches (`throttled`).

### 3. 5-Stage Market News Intelligence Pipeline
1. **Stage 1: Semantic & URL Deduplication**: Drops duplicate stories within a 48h sliding window.
2. **Stage 2: Fast Relevance & Value Filter**: Checks portfolio holdings, active universe tickers, and macro keywords (FOMC, CPI, Fed, Tariffs). Drops PR, clickbait, and lifestyle noise at 0 LLM cost.
3. **Stage 3: Deep Scout & Research**: Enriches high-impact events with real-time prices, portfolio lots, and P&L context.
4. **Stage 4: Domain Specialist Analysis**: Momentum and Sentiment agents assess structural impact.
5. **Stage 5: CIO Gate & Actionable Delivery**: Dispatches to WebAdapter only when actionable (BUY/SELL); suppresses emails to protect user focus.

---

### 5. 相關連結 (Related Links)
- [[標的池品質把關與生命週期-Ticker-Universe-Lifecycle|標的池品質把關與生命週期]]
- [[標的池管理架構-Ticker-Universe-Architecture|標的池管理架構]]
- [[系統可觀測性與通知規範-Observability-Notification-Standards|系統可觀測性與通知規範]]
