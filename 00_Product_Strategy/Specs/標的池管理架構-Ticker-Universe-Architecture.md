# 標的池管理架構 — Ticker Universe Architecture

> **版本**: v2.0
> **日期**: 2026-09-21
> **範疇**: User-specific 標的池生命週期管理、品質把關閘門 (QualityGateService)、宏觀體制演化 (UniverseLifecycleService)、信心指數驅動配置、再平衡買賣協調
> **專章指南**: 詳見 [[標的池品質把關與生命週期-Ticker-Universe-Lifecycle]]

---

## 1. Problem Statement

### 1.1 現狀問題

| 問題 | 描述 | 影響 |
|------|------|------|
| **無持久化標的池** | 買入標的每次從 Tavily 動態發現 | 每次發現不一致，無法累積分析 |
| **賣買矛盾** | 賣出與買入是兩條獨立路徑 | 可能賣出後又買回同一標的 |
| **等額分配** | 新資金等額分配給所有候選標的 | 無法因應信心差異做加減碼 |
| **無目標配置模型** | 只有 25% 單一權重上限 | 無法對應真實投資策略 |
| **無剔除機制** | 標的從未從候選池移除 | 基本面惡化仍可能被建議買入 |

### 1.2 設計目標

1. **Persistent Pool**：User-specific 的持久化標的池，Agent 持續研究累積
2. **Confidence-Driven**：資金配置由信心指數與預期報酬驅動，非等額分配
3. **Conflict-Free**：賣出與買入原子化執行，同一標的不會同時買賣
4. **Lifecycle Management**：標的有完整的 added → reviewed → removed 生命週期
5. **Multi-Agent Collaboration**：各 Agent 依職責貢獻信心分數

---

## 2. 資料表設計 (Data Model)

### 2.1 標的池核心表

```sql
-- ═══════════════════════════════════════════════════════════════
-- Table: ticker_universe
-- 功能：User 專屬的持久化標的池（持倉 + 可投資標的 + 觀察中）
-- ═══════════════════════════════════════════════════════════════
CREATE TABLE ticker_universe (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    ticker          VARCHAR(10) NOT NULL,
    company_name    TEXT,
    sector          VARCHAR(50),
    industry        VARCHAR(50),
    status          VARCHAR(20) DEFAULT 'active',
        -- 'active'   = 可投資標的（含持倉中與待買入）
        -- 'watch'    = 觀察中，信心指數不足
        -- 'removed'  = 已剔除（基本面惡化/破產/策略變更）
    added_at        TIMESTAMPTZ DEFAULT NOW(),
    removed_at      TIMESTAMPTZ,
    removal_reason  TEXT,
        -- '長期無展望' | '財報造假' | '破產重整' | '策略變更' | '流動性不足'
    last_reviewed_at TIMESTAMPTZ,
    UNIQUE(user_id, ticker)
);

-- 索引：活躍標的快速查詢
CREATE INDEX idx_ticker_universe_active
    ON ticker_universe(user_id, status)
    WHERE status = 'active';
```

### 2.2 研究報告表

```sql
-- ═══════════════════════════════════════════════════════════════
-- Table: ticker_research
-- 功能：各 Agent 產出的研究報告（定期檢視 + 主動發現 + 風險預警）
-- ═══════════════════════════════════════════════════════════════
CREATE TABLE ticker_research (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id           UUID NOT NULL,
    ticker            VARCHAR(10) NOT NULL,
    agent_name        VARCHAR(50) NOT NULL,
        -- 'FundamentalAgent' | 'MomentumAgent' | 'SentinelAgent' |
        -- 'CAIAgent' | 'MacroAgent' | 'Council'
    research_type     VARCHAR(30) NOT NULL,
        -- 'periodic_review' | 'new_discovery' | 'risk_alert' |
        -- 'earnings_analysis' | 'technical_analysis'
    confidence_score  NUMERIC(5,4),      -- 0.0000 - 1.0000
    target_weight     NUMERIC(5,4),      -- Agent 建議配置比例
    expected_return   NUMERIC(8,6),      -- 預期年化報酬率
    risk_score        NUMERIC(5,4),      -- 風險指標 (0-1)
    thesis            TEXT,               -- 投資論述
    risks             TEXT[],             -- 風險因素陣列
    data_sources      JSONB,              -- 分析使用的數據源
    raw_analysis      JSONB,              -- Agent 的完整分析 JSON
    created_at        TIMESTAMPTZ DEFAULT NOW()
);

-- 索引：最新報告查詢
CREATE INDEX idx_ticker_research_latest
    ON ticker_research(user_id, ticker, created_at DESC);
```

### 2.3 目標配置表

```sql
-- ═══════════════════════════════════════════════════════════════
-- Table: target_allocations
-- 功能：信心指數 + 均值-方差優化後的目標配置
-- ═══════════════════════════════════════════════════════════════
CREATE TABLE target_allocations (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id             UUID NOT NULL,
    ticker              VARCHAR(10) NOT NULL,
    target_weight       NUMERIC(5,4),       -- 0.0000 - 1.0000
    confidence_score    NUMERIC(5,4),       -- 0.0000 - 1.0000
    expected_return     NUMERIC(8,6),       -- 預期年化報酬率
    risk_adjusted_return NUMERIC(8,6),      -- Sharpe Ratio 或同級指標
    min_weight          NUMERIC(5,4),       -- 最低權重限制
    max_weight          NUMERIC(5,4),       -- 最高權重限制（預設 0.25）
    last_optimized_at   TIMESTAMPTZ,
    UNIQUE(user_id, ticker)
);
```

### 2.4 操作日誌表

```sql
-- ═══════════════════════════════════════════════════════════════
-- Table: ticker_universe_logs
-- 功能：標的池所有操作的可稽核日誌
-- ═══════════════════════════════════════════════════════════════
CREATE TABLE ticker_universe_logs (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id     UUID NOT NULL,
    ticker      VARCHAR(10),
    action      VARCHAR(20) NOT NULL,
        -- 'added' | 'removed' | 'reviewed' | 'upgraded' |
        -- 'downgraded' | 'confidence_updated'
    agent_name  VARCHAR(50),
    reasoning   TEXT,
    old_status  VARCHAR(20),
    new_status  VARCHAR(20),
    created_at  TIMESTAMPTZ DEFAULT NOW()
);

-- 索引：用戶操作歷史
CREATE INDEX idx_ticker_logs_user
    ON ticker_universe_logs(user_id, created_at DESC);
```

---

## 3. 資料流圖與 Agent 職責

### 3.1 標的池雙層品質防線與生命週期 (v2.0)

為落實嚴格品質控制，標的池設有兩道閘門：
1. **【閘門 1】標的準入防線 (Admission Gate - `QualityGateService`)**：
   - 硬性門檻：現價 $\ge \$5.00$（排除仙股）、市值 $\ge \$2.0\text{B}$、20 日均成交金額 $\ge \$5.0\text{M}$。
   - 綜合品質分：$\text{Overall Score} = 0.45 S_{\text{Fund}} + 0.35 S_{\text{Tech}} + 0.20 S_{\text{Liq}} \ge 6.5$。
   - 宏觀體制（VIX $\ge 25$ 或殖利率倒掛）動態調升入選門檻（$+0.5$ 分）。
2. **【閘門 2】在池品質複檢與淘汰 (Retention/Eviction Gate - `UniverseLifecycleService`)**：
   - 週期性複檢，若分數劣質化 $< 4.0$ 分或破壞硬門檻，自動予以剔除 (`status = 'removed'`)。

```mermaid
flowchart TD
    A["候選來源<br/>S&P ETF / 全市場龍頭 / 手動]]"] --> B{"【閘門 1】品質把關<br/>QualityGateService}}"}
    B -- "未達標" --> C["🚫 阻絕入池]]"]
    B -- "通過" --> D[("標的池 ticker_universe<br/>status='active'")]
    D --> E{"【閘門 2】在池品質複檢<br/>review_and_evict}}"}
    E -- "分數惡化 < 4.0" --> F["🗑️ 自動剔除<br/>status='removed']]"]
    E -- "品質健全" --> G["保留活躍標的]]"]
    G --> H["深入研究與權重配置]]"]
```

### 3.2 Agent 職責劃分

| Agent | 頻率 | 職責 | 產出欄位 |
|-------|------|------|----------|
| **FundamentalAgent** | 每週 | 財報分析、產業展望、競爭優勢評分 | `confidence_score`, `expected_return`, `thesis`, `risks` |
| **MomentumAgent** | 每日 | 技術指標（RSI, MACD, MA）、動能趨勢 | `confidence_score` 調整, `risk_score` |
| **SentinelAgent** | 即時 | 風險監控、黑天鵝預警、新聞情感 | `risk_alert`, 降級/移除建議 |
| **CAIAgent** | 每日 | 市場情緒、新聞分析、事件驅動評分 | `confidence_score` 調整 |
| **Council (評議會)** | 每次再平衡 | 匯總所有 Agent 意見，生成共識分數 | `target_weight`, `final_confidence` |
| **CIOAgent** | 每月 | 宏觀配置、產業輪動策略 | 調整 sector 權重上下限 |
| **KeywordRefine** | 每週一 | 專業領域風險關鍵字研究 | 更新 `risk_keywords` 表 |

### 3.3 信心指數聚合流程

```
各 Agent 獨立產出信心分數
        │
        ▼
┌─────────────────────┐
│  加權平均聚合        │
│  C_final = Σ(w_i × c_i) │
│  w_i: Agent 歷史準確率  │
│  c_i: Agent 信心分數    │
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│  均值-方差優化        │
│  max: Σ(w_i × μ_i)  │
│  s.t. Σw_i = 1      │
│       w_i ≤ 0.25    │
│       sector ≤ 0.4  │
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│  target_allocations │
│  (逆向盈餘加權)      │
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│  再平衡執行          │
│  計算 diff = target  │
│       - current      │
│  先賣後買            │
└─────────────────────┘
```

---

## 4. 信心指數計算公式

### 4.1 Agent 信心分數

```
C_agent(ticker) = α × C_fundamental + β × C_momentum + γ × C_market + δ × C_risk

where:
  C_fundamental = PE比率評估 + 營收成長趨勢 + 毛利率 + ROE
  C_momentum    = RSI(14)歸一化 + MACD交叉信號 + 成交量趨勢
  C_market      = 產業相對強度 + 市場情緒指標
  C_risk        = 1 - (Z-Score歸一化 + 波動率歸一化) / 2

weights (base):
  α = 0.40 (Fundamental 權重最高)
  β = 0.25 (Momentum 次之)
  γ = 0.20 (Market Context)
  δ = 0.15 (Risk Adjustment)
```

### 4.2 最終信心聚合

```python
def aggregate_confidence(research_records: list[dict]) -> float:
    """
    加權聚合各 Agent 的信心分數。
    權重 = Agent 歷史預測準確率（自動更新）。
    """
    agents = {r['agent_name']: r for r in research_records}
    weights = get_agent_historical_accuracy(user_id)  # 從 DB 讀取
    
    total_weight = sum(weights.values())
    if total_weight == 0:
        return 0.5  # default
    
    confidence = sum(
        agents[name]['confidence_score'] * weights[name]
        for name in agents
        if weights.get(name, 0) > 0
    ) / total_weight
    
    return max(0.0, min(1.0, confidence))
```

### 4.3 均值-方差優化配置

```python
def optimize_weights(universe: list[dict], total_cash: float) -> dict[str, float]:
    """
    最大化 Σ(w_i × c_i × μ_i)
    限制條件:
      - Σw_i = 1.0
      - 0.05 ≤ w_i ≤ 0.25 (active 標的)
      - sector_concentration ≤ 0.40
      - cash ≥ 0.05
    """
    target_weights = {}
    scores = {t['ticker']: t['confidence'] for t in universe}
    expected_returns = {t['ticker']: t['expected_return'] for t in universe}
    
    # 逆向盈餘加權: 分配與信心分數成正比
    # w_i = (c_i × μ_i) / Σ(c_j × μ_j)
    numerator = {}
    total_numerator = 0
    for ticker in scores:
        score = scores[ticker]
        er = expected_returns.get(ticker, 0.02)
        num = score * (1 + er)
        numerator[ticker] = num
        total_numerator += num
    
    for ticker in numerator:
        raw = numerator[ticker] / total_numerator
        # 裁剪到 [min_weight, max_weight]
        target_weights[ticker] = max(0.05, min(0.25, raw))
    
    # 重新歸一化
    total = sum(target_weights.values())
    if total > 0:
        for t in target_weights:
            target_weights[t] /= total
    
    return target_weights
```

---

## 5. 標的剔除引擎

### 5.1 四層級決策

```
Level 1 — 財務危機預測 (Quantitative)
  ├─ Altman Z-Score < 1.81  → 破產風險高 → 建議移除
  └─ Ohlson O-Score > 0.5   → 破產機率 > 50%

Level 2 — 長期衰退判定 (Trend)
  ├─ 連續4季營收衰退 (YoY < -10%)
  ├─ 連續4季 EPS 衰退 (YoY < -20%)
  └─ 股價 < 200日MA 且 < 50日MA (死亡交叉持續 > 30天)

Level 3 — Agent 路演 (LLM Analysis)
  └─ Council Agent 評議會共識: "長期無展望"

Level 4 — 最終確認
  └─ 僅在至少兩個層級觸發時執行移除
```

### 5.2 排除邏輯

```python
async def evaluate_removal(ticker: str, user_id: str) -> RemovalDecision:
    """
    四層級評估是否應將標的從 ticker_universe 移除。
    至少兩層觸發才執行。
    """
    triggers = 0
    reasons = []
    
    # Level 1: 財務危機預測
    z_score = await calculate_altman_z(ticker)
    o_score = await calculate_ohlson_o(ticker)
    if z_score and z_score < 1.81:
        triggers += 1
        reasons.append(f"Altman Z-Score={z_score:.2f} (< 1.81)")
    if o_score and o_score > 0.5:
        triggers += 1
        reasons.append(f"Ohlson O-Score={o_score:.2f} (> 0.5)")
    
    # Level 2: 長期衰退
    decline = await check_long_term_decline(ticker)
    if decline:
        triggers += 1
        reasons.append(f"長期衰退: {decline}")
    
    # Level 3: LLM 分析
    llm_verdict = await council_analyze_ticker(ticker)
    if llm_verdict.get('suggest_removal', False):
        triggers += 1
        reasons.append(f"LLM 共識: {llm_verdict.get('reasoning', '')}")
    
    return RemovalDecision(
        should_remove=triggers >= 2,
        trigger_count=triggers,
        reasons=reasons,
        verdict="長期無展望" if triggers >= 2 else "保留觀察"
    )
```

### 5.3 兩階段金字塔標的初篩器 (Two-Stage Pyramid Screener)

#### 架構背景與設計理念
傳統標的池管理面臨兩難：
1. **候選池過小**：若僅鎖定 30~40 檔傳統大型權值股，容易陷入「市場風格轉換時無強勢標的符合買入條件」的窘境。
2. **計算成本爆炸**：若直接將 160+ 檔標的送交 LLM 多 Agent 評議會或深度財報剖析，Token 消耗與推理時間將呈指數級擴張。

**兩階段金字塔架構 (Two-Stage Pyramid Solution)**：
```mermaid
flowchart TD
    Pool["擴展候選池 (160+ 檔核心美股龍頭與成長標的)]"] --> Stage1["Stage 1: 0 成本 Python 純量化過濾器 (PyramidScreenerService)]"]
    Stage1 -->|"排除仙股、低量、破位<br>動態量化評分 QuantScore"| Elite["Top 12 菁英候選名單]"]
    Elite --> Stage2["Stage 2: 深度品質把關 (QualityGateService)]"]
    Stage2 -->|"財務比率、流動性硬指標、基本面"| Pass["通過審查標的]"]
    Pass -->|"自動或手動納入"| Active["活躍標的池 (TickerUniverse)]"]
```

#### 第一階段量化篩選指標 (Stage 1 Quant Formula)
- **硬性門檻**：
  - 價格門檻：$\text{Price} \ge \$5.00$（阻絕仙股）
  - 流動性門檻：日均成交金額 $\ge \$10\text{M}$
  - 趨勢保護：股價不低於 200 日均線的 75%（$\text{Price} \ge 0.75 \times \text{SMA}_{200}$，避免空頭自由落體）
  - 超買超賣過濾：$25 \le \text{RSI}_{14} \le 85$
- **量化動量評分 (Quant Score, 0-10 分)**：
  - 趨勢多頭排列權重 (30%)：$\text{Price} \ge \text{SMA}_{50} \ge \text{SMA}_{200}$
  - RSI 甜點區間權重 (25%)：$45 \le \text{RSI} \le 65$
  - 20 日相對動量權重 (25%)：$+2\% \sim +15\%$ 溫和強勢
  - 流動性溢價 (20%)：日均成交額 $> \$50\text{M}$

---

## 6. 再平衡整合 (Rebalance Integration)

### 6.1 新再平衡流程

```
[Rebalance Trigger]
        │
        ▼
┌─────────────────────────┐
│ 1. 讀取 target_allocations │
│    信心指數優化後的目標配置 │
└─────────┬───────────────┘
          │
          ▼
┌─────────────────────────┐
│ 2. 計算 diff 矩陣         │
│    for each ticker:      │
│    diff = target_weight  │
│         - current_weight │
└─────────┬───────────────┘
          │
          ▼
┌─────────────────────────┐
│ 3. 生成訂單列表 (原子化)   │
│    diff > +0.01 → BUY    │
│    diff < -0.01 → SELL   │
└─────────┬───────────────┘
          │
          ▼
┌─────────────────────────┐
│ 4. 排序: 先賣後買         │
│    SELL orders first     │
│    釋放資金 + 安全檢查    │
└─────────┬───────────────┘
          │
          ▼
┌─────────────────────────┐
│ 5. 執行前衝突檢查          │
│    同一標的不會同時買賣    │
│    剛移除的標的不買入      │
└─────────┬───────────────┘
          │
          ▼
┌─────────────────────────┐
│ 6. 執行訂單               │
│    Redis lock 防止併發    │
└─────────────────────────┘
```

### 6.2 關鍵程式碼

```python
async def atomic_rebalance(user_id: str, triggers: list):
    """原子化執行再平衡：計算淨變化，避免買賣矛盾"""
    
    # 1. 讀取目標配置
    targets = await target_allocations_repo.get_all(user_id)
    
    # 2. 讀取目前持倉
    current = await portfolio_service.get_weighted_holdings(user_id)
    
    # 3. 計算 diff 並生成訂單
    orders = []
    for ticker, target in targets.items():
        current_w = current.get(ticker, 0.0)
        target_w = target['target_weight']
        diff = target_w - current_w
        
        if abs(diff) < 0.01:  # 1% 以下忽略
            continue
        
        orders.append(OrderRequest(
            ticker=ticker,
            action="BUY" if diff > 0 else "SELL",
            target_weight_pct=target_w,
            current_weight_pct=current_w,
            confidence=target['confidence_score'],
        ))
    
    # 4. 先賣後買排序
    orders.sort(key=lambda o: (0 if o.action == "SELL" else 1, -abs(o.target_weight_pct - o.current_weight_pct)))
    
    # 5. 衝突檢查（sell 過的 ticker 不再 buy）
    sold_tickers = {o.ticker for o in orders if o.action == "SELL"}
    for o in orders:
        if o.action == "BUY" and o.ticker in sold_tickers:
            logger.warning(f"跳過 {o.ticker}: 同一輪已賣出，不再買入")
            continue
        await trade_execution_service.execute(o)
```

---

## 7. API 設計

### 7.1 REST Endpoints

```
GET    /api/v1/ticker-universe          → 查詢標的池（可過濾 status）
POST   /api/v1/ticker-universe          → 加入新標的
PATCH  /api/v1/ticker-universe/:ticker  → 更新標的狀態
DELETE /api/v1/ticker-universe/:ticker  → 軟刪除（設為 removed）

GET    /api/v1/ticker-research/:ticker  → 查詢指定標的研究報告
POST   /api/v1/ticker-research          → Agent 寫入研究報告

GET    /api/v1/target-allocations       → 查詢當前目標配置
POST   /api/v1/target-allocations/optimize → 觸發信心優化

GET    /api/v1/ticker-universe/removal-candidates → 查詢待剔除候選
```

### 7.2 MCP Tool Registration

```python
@tool("ticker_universe_add")
async def add_to_universe(ticker: str, company: str = "", sector: str = ""):
    """將新標的加入標的池"""

@tool("ticker_universe_search")
async def search_universe(query: str, status: str = "active"):
    """搜尋標的池中的標的"""

@tool("ticker_research_submit")
async def submit_research(ticker: str, agent_name: str, confidence: float, thesis: str):
    """Agent 提交研究報告"""

@tool("ticker_removal_evaluate")
async def evaluate_removal(ticker: str):
    """評估是否應將標的從池中移除"""
```

---

## 8. 實作計劃

### Phase 1: 資料庫與 API (P1 — 今天)

| 項目 | 預估 | 相依 |
|------|------|------|
| Migration SQL (4 張表) | 30 min | — |
| Repository Layer (CRUD) | 45 min | Migration |
| Service Layer | 30 min | Repository |
| REST API (FastAPI) | 45 min | Service |
| 持倉數據遷移腳本 | 20 min | API |
| **Total** | **~3h** | |

### Phase 2: Agent 自動化 (P2 — 明天)

| 項目 | 預估 | 相依 |
|------|------|------|
| FundamentalAgent 每週研究 job | 60 min | Phase 1 |
| Agent 主動發現機制 (Tavily + LLM) | 45 min | Phase 1 |
| Confidence 聚合邏輯 | 30 min | Phase 2 |
| User Model 集成 | 20 min | Phase 2 |
| **Total** | **~3h** | |

### Phase 3: 再平衡整合 (P3 — 本週)

| 項目 | 預估 | 相依 |
|------|------|------|
| `optimize_allocation()` 演算法 | 45 min | Phase 2 |
| `atomic_rebalance()` 重構 | 30 min | Phase 3a |
| 衝突檢查與排除 | 20 min | Phase 3b |
| 剔除引擎 (4-tier) | 45 min | Phase 2 |
| **Total** | **~3h** | |

### Phase 4: Frontend (P4)

| 項目 | 預估 | 相依 |
|------|------|------|
| 標的池管理 UI | 2h | Phase 1-3 |
| 目標配置視覺化 | 1h | Phase 3 |
| E2E 測試 | 1h | All |

---

## 9. 信心指數參考文獻

| 模型 | 用途 | 適用場景 |
|------|------|----------|
| **Markowitz Mean-Variance** | 目標權重優化 | 持倉比例計算 |
| **Kelly Criterion** | 最優下注比例 | 單筆投入決策 |
| **Black-Litterman** | 市場均衡 + 主觀觀點 | CIO Agent 宏觀調整 |
| **Kalman Filter** | 動態權重更新 | 每日信心微調 |
| **Altman Z-Score** | 破產預測 | Level 1 剔除 |
| **Ohlson O-Score** | 破產機率 | Level 1 剔除 |
| **Beneish M-Score** | 財報操縱偵測 | Level 1 輔助 |
| **Piotroski F-Score** | 基本面強度 | 信心加分項目 |

---

## 10. 相關連結

- [再平衡設計](碎股交易與再平衡-Fractional-Trading-Rebalance)
- [數據領域模型](資料與領域模型-Data-Domain-Models)
- [哨兵與評議會架構](哨兵與評議會架構-Sentinel-Council-Architecture)
- [智能體調度規範](智能體調度與通訊規範-Agentic-Orchestration-Specs)