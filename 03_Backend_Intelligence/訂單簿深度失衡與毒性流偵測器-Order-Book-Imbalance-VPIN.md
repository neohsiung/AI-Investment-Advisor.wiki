# 訂單簿深度失衡與毒性流偵測器 (Order Book Imbalance & VPIN Toxicity Detector, E3)

### 模組規格 (Module Specifications)
- **模組代號**：`E3`
- **所屬領域**：微觀結構前瞻風控與訂單流毒性防禦 (Microstructure Toxicity Defense & Informed Trading Prediction)
- **核心實作**：`src/services/order_book_toxicity_detector_service.py`
- **關聯服務**：
  - [[執行層智能訂單路由與流動性感知分批執行-Smart-Order-Routing|E1 智能訂單路由 (SmartOrderRoutingService)]]
  - [[自適應訂單執行滑價補償與成交回報反饋環-Adaptive-Execution-Slippage-Compensator|P6 自適應滑價補償器 (AdaptiveExecutionSlippageCompensator)]]
  - [[盤中流動性衝擊與自適應緊急熔斷器-Intraday-Liquidity-Circuit-Breaker|P7 盤中流動性熔斷器 (IntradayLiquidityCircuitBreakerService)]]
  - [[即時訂單執行監控與成交回報反饋-Order-Execution-Feedback|E2 訂單執行反饋 (OrderExecutionFeedbackService)]]
- **API 路由**：`src/api/v1/endpoints/execution.py` (`/api/v1/execution/orderbook/*`)
- **配置架構**：`config/settings_schema.yaml` (`vpin_*`, `obi_*`, `toxicity_*`)

---

## 1. 核心理念與設計背景 (Design Philosophy & Motivation)

在量化演算法交易中，實施缺口 (Implementation Shortfall) 與滑價損失的主要根源之一來自**逆向選擇 (Adverse Selection)**。當市場存在掌握私有資訊的「知情交易者 (Informed Traders)」或高頻掠奪性演算法時，做市商會迅速撤走保護性掛單，導致盤口深度在數百毫秒內極度單邊傾斜。此時若傳統排程演算法（如 TWAP/VWAP）仍盲目送出市價或積極限價子單，將直接被知情交易者的毒性訂單流吞噬吃穿。

傳統風控體系存在時間差盲區：
1. **P7 盤中點差熔斷**：屬於「事中防禦」，通常在做市商已全面撤單、點差已擴張 3~5 倍後才觸發，此時第一批子單往往已蒙受巨大滑價。
2. **P6 滑價補償器**：屬於「事後反饋」，依賴歷史成交回報之 EWMA 偏離調整未來的拆單乘數。

**E3 訂單簿深度失衡與毒性流偵測器 (Order Book Imbalance & VPIN Toxicity Detector)** 為此提供**「前瞻性 (Forward-Looking)」微觀預警**：
1. **盤口掛單佇列失衡 (Order Book Imbalance, OBI)**：以微秒級速度追蹤最佳買賣報價掛單量之非對稱偏斜，即時捕捉流動性撤單跡象。
2. **成交量同步毒性機率 (Volume-Synchronized Probability of Toxicity, VPIN)**：突破傳統「日曆時間」限制，以固定成交量的「交易量時鐘 (Volume Clock)」累積計算知情交易者在總訂單流中的佔比。
3. **前瞻微觀防禦閉環**：
   - 偵測到中度毒性 (`ELEVATED_TOXICITY`) 時，主動拉長 E1 SOR 切片時間窗 1.5 倍並提升 P6 滑價補償保護乘數。
   - 偵測到重度毒性 (`CRITICAL_TOXICITY`) 時，於點差尚未失控擴大前提前 3~5 秒對主動進場訂單實施前置阻斷 (`TOXICITY_HALTED`)，杜絕被套利者獵殺。

---

## 2. 數學模型與演算法原理 (Mathematical Formulation)

### 2.1 訂單簿深度失衡度 (Order Book Imbalance, OBI)

根據 Cartea & Jaimungal (2014) 及 Cont et al. (2014)，最佳買賣價位之掛單深度失衡度定義如下：

$$OBI = \frac{V_{\text{bid}} - V_{\text{ask}}}{V_{\text{bid}} + V_{\text{ask}}} \in [-1.0, \; +1.0]$$

其中：
- $V_{\text{bid}}$：最佳買價掛單總量 (Best Bid Depth)。
- $V_{\text{ask}}$：最佳賣價掛單總量 (Best Ask Depth)。
- 當 $OBI > +0.60$：買方排隊深度大幅厚於賣方，短線向上推升；但若我方擬執行賣單，可能面臨承接力虛胖撤單風險。
- 當 $OBI < -0.60$：賣方排隊深度壓倒性沉重，若我方擬執行市價買單，將面臨強烈逆向選擇衝擊。

### 2.2 成交量同步毒性機率 (VPIN, Easley et al., 2012)

根據 Easley, Lopez de Prado, O'Hara (2012)《The Volume Clock: Insights into the High Frequency Predictability of Flash Crashes》：

#### 步驟 1：交易量時鐘切分 (Volume Bucketing)
不以固定秒數劃分時間，而以固定成交股數容量 $V_{\text{bucket}}$（系統預設 1,000 股）為單位切分連續成交流。每當累計成交量達到 $V_{\text{bucket}}$，該桶即封口並開啟下一桶。

#### 步驟 2：逐筆方向分類 (Tick Rule Classification)
若交易所未明確標註主動買賣方向，採用 Tick Rule 判定方向：
$$\text{Direction}_t = \begin{cases} \text{BUY}, & \text{若 } P_t > P_{t-1} \\ \text{SELL}, & \text{若 } P_t < P_{t-1} \\ \text{Direction}_{t-1}, & \text{若 } P_t = P_{t-1} \end{cases}$$

#### 步驟 3：滑動視窗毒性比率計算
在最近 $N$ 個已完成交易量桶（預設 $N=20$）中，計算買賣方成交量失衡之累積絕對值：

$$VPIN = \frac{\sum_{\tau=1}^N |V_\tau^B - V_\tau^S|}{N \times V_{\text{bucket}}} \in [0.0, \; 1.0]$$

其中：
- $V_\tau^B$：第 $\tau$ 桶內買方主動成交量。
- $V_\tau^S$：第 $\tau$ 桶內賣方主動成交量。
- 當買賣完全對稱時，$|V_\tau^B - V_\tau^S| \approx 0 \implies VPIN \to 0$。
- 當存在知情交易者極端單邊掃盤時，$|V_\tau^B - V_\tau^S| \to V_{\text{bucket}} \implies VPIN \to 1.0$。

### 2.3 毒性狀態等級與前瞻防禦判定

| 毒性等級 | 判定條件 | 建議行動 (`recommended_action`) | E1 / P6 防禦閉環措施 |
| :--- | :--- | :---: | :--- |
| **`NORMAL`** | $VPIN < 0.50$ 且 $\|OBI\| < 0.60$ | `PROCEED` | 正常執行 TWAP/VWAP 拆單排程，滑價加成 0.0。 |
| **`ELEVATED_TOXICITY`** | $0.50 \le VPIN < 0.75$ 或 $\|OBI\| \ge 0.60$ 或 逆向方向偏斜 | `THROTTLE_SLICES` | E1 執行時間窗自動拉長 1.5 倍以緩解衝擊；P6 滑價補償乘數動態疊加 $+0.3\sim +1.0\times$。 |
| **`CRITICAL_TOXICITY`** | $VPIN \ge 0.75$ 或 ($VPIN \ge 0.50$ 且逆向偏斜) | `HALT_AGGRESSIVE_FLOW` | E1 SOR 拆單排程事前阻斷標記 `TOXICITY_HALTED`，拒絕市價吃單；P6 疊加滿額 $+1.0\times$ 補償保護。 |

---

## 3. 架構時序與協同流程 (Architecture Sequence)

```mermaid
sequenceDiagram
    autonumber
    actor Tape as 市場即時行情 (Tape & OrderBook)
    participant E3 as E3 毒性流偵測器 (ToxicityDetector)
    participant P6 as P6 自適應滑價補償 (SlippageCompensator)
    participant E1 as E1 智能訂單路由 (SOR)
    actor Trader as 交易操作者 (Trader / Algo)

    Tape->>E3: 注入盤口深度 record_quote(Bid/Ask Size)
    Tape->>E3: 注入逐筆成交 record_trade(Price, Volume)
    E3->>E3: 推進 VPIN 交易量時鐘，計算滾動 VPIN 與 OBI

    alt 偵測到中度毒性 (ELEVATED_TOXICITY)
        E3->>P6: 自動疊加滑價保護 boost set_spillover_multiplier(mult=1.5x)
    else 偵測到重度毒性 (CRITICAL_TOXICITY)
        E3->>P6: 疊加滿額防護 boost (mult=2.0x)
    end

    Trader->>E1: 請求生成拆單計劃 generate_plan(symbol, qty)
    E1->>E3: 查詢微觀毒性狀態 evaluate_toxicity(symbol, action)
    alt 處於 CRITICAL_TOXICITY
        E3-->>E1: 回傳 HALT_AGGRESSIVE_FLOW (VPIN >= 0.75)
        E1-->>Trader: 阻斷開倉，狀態標記 TOXICITY_HALTED (0 子單)
    else 處於 ELEVATED_TOXICITY
        E3-->>E1: 回傳 THROTTLE_SLICES (VPIN >= 0.50)
        E1->>E1: 自適應拉長時間窗 1.5x、細化切片步長
        E1-->>Trader: 輸出保護性拆單排程
    else 處於 NORMAL
        E1-->>Trader: 正常輸出 TWAP/VWAP 拆單排程
    end
```

---

## 4. API 端點規範 (API Specifications)

### 4.1 查詢標的即時訂單流毒性與失衡評估
- **端點路徑**：`GET /api/v1/execution/orderbook/toxicity`
- **查詢參數**：
  - `symbol` (str, 必填)：標的代碼（如 `NVDA`）
  - `action` (str, 可選)：擬執行方向（`BUY` 或 `SELL`），用於評估定向逆向選擇風險
- **響應格式**：

```json
{
  "symbol": "NVDA",
  "vpin": 0.7825,
  "order_book_imbalance": -0.6842,
  "toxicity_level": "CRITICAL_TOXICITY",
  "is_toxic": true,
  "recommended_action": "HALT_AGGRESSIVE_FLOW",
  "recommended_slippage_boost": 1.0,
  "details": {
    "vpin_value": 0.7825,
    "obi_value": -0.6842,
    "completed_buckets_count": 20,
    "is_adverse_skew": true,
    "top_spread_bps": 4.15,
    "bid_size": 300.0,
    "ask_size": 1600.0
  },
  "timestamp": "2026-10-04T13:50:00Z"
}
```

### 4.2 錄入盤口深度快照
- **端點路徑**：`POST /api/v1/execution/orderbook/quote`
- **請求格式**：
```json
{
  "symbol": "NVDA",
  "bid_price": 120.50,
  "ask_price": 120.55,
  "bid_size": 1500.0,
  "ask_size": 1200.0
}
```

### 4.3 錄入逐筆成交 Tick
- **端點路徑**：`POST /api/v1/execution/orderbook/trade`
- **請求格式**：
```json
{
  "symbol": "NVDA",
  "price": 120.52,
  "volume": 200.0,
  "direction": "BUY"
}
```

---

## 5. 動態配置參數表 (Configuration Settings)

配置於 `config/settings_schema.yaml`，支援零重啟動態熱更新：

| 參數鍵值 | 類型 | 預設值 | 範圍 | 說明 |
| :--- | :---: | :---: | :---: | :--- |
| `toxicity_detector_enabled` | bool | `true` | - | 是否啟用訂單簿深度失衡與 VPIN 毒性偵測器 |
| `vpin_bucket_size` | float | `1000.0` | `[100.0, 50000.0]` | VPIN 交易量時鐘單桶容量（股） |
| `vpin_window_buckets` | int | `20` | `[5, 100]` | VPIN 滾動評估視窗桶數 |
| `vpin_elevated_threshold` | float | `0.50` | `[0.20, 0.80]` | VPIN 中度毒性預警門檻 |
| `vpin_critical_threshold` | float | `0.75` | `[0.50, 0.95]` | VPIN 重度毒性閃崩防禦門檻 |
| `obi_extreme_threshold` | float | `0.60` | `[0.20, 0.95]` | 訂單簿深度失衡極端偏斜門檻 |
| `toxicity_slippage_boost_max` | float | `1.00` | `[0.10, 3.00]` | 毒性訂單流額外滑價倍數加成上限 |

---

## 6. 測試覆蓋與品質驗證 (Test Coverage)

本服務具備完整單元測試，檔案路徑為 `tests/unit/services/test_order_book_toxicity_detector_service.py`：
1. **盤口掛單失衡公式測試 (`test_order_book_imbalance_calculation`)**：驗證平衡盤口 ($OBI=0$)、強買盤 ($OBI=0.8$)、強賣盤 ($OBI=-0.8$) 及零深度邊界防護。
2. **VPIN 交易量時鐘測試 (`test_vpin_calculation_balanced_vs_toxic`)**：驗證均勻對稱成交流 ($VPIN \approx 0$) vs. 純單邊知情賣單流 ($VPIN=1.0$)。
3. **毒性評級狀態機測試 (`test_toxicity_level_evaluation`)**：驗證 NORMAL、ELEVATED_TOXICITY 與 CRITICAL_TOXICITY 判定精確性。
4. **P6 滑價補償器閉環測試 (`test_closed_loop_slippage_compensator_integration`)**：驗證高毒性自動調升 P6 滑價補償保護乘數。
5. **E1 SOR 拆單協同測試 (`test_closed_loop_sor_integration`)**：驗證常態下正常拆單、中度毒性拉長時窗、重度毒性立即前置阻斷標記 `TOXICITY_HALTED`。
6. **API 端點函數整合測試 (`test_api_endpoints_flow`)**：驗證 Quote 錄入、Trade 錄入與即時查詢端點輸出正確。

執行品質守衛驗證：
```bash
bash scripts/pre_push_check.sh
```
確保全項回歸測試通過、Bandit 靜態安全掃描零弱點、Wiki 文件超連結零斷鏈。
