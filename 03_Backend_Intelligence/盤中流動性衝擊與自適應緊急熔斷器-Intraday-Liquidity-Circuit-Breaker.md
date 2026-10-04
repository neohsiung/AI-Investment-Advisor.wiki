# 盤中流動性衝擊與自適應緊急熔斷器 (Intraday Liquidity Circuit Breaker, P7)

### 模組規格 (Module Specifications)
- **模組代號**：`P7`
- **所屬領域**：微觀結構風控防禦 (Microstructure Liquidity Risk Defense)
- **核心實作**：`src/services/intraday_liquidity_circuit_breaker_service.py`
- **關聯服務**：
  - [[執行層智能訂單路由與流動性感知分批執行-Smart-Order-Routing|E1 智能訂單路由 (SmartOrderRoutingService)]]
  - [[即時訂單執行監控與成交回報反饋-Order-Execution-Feedback|E2 訂單執行反饋 (OrderExecutionFeedbackService)]]
  - [[自適應訂單執行滑價補償與成交回報反饋環-Adaptive-Execution-Slippage-Compensator|P6 自適應滑價補償器 (AdaptiveExecutionSlippageCompensator)]]
  - [[即時戰情中心與互動推播-Actionable-Alert-Hub|P3 行動推播戰情中心 (ActionableAlertHubService)]]
- **API 路由**：`src/api/v1/endpoints/execution.py` (`/api/v1/execution/circuit-breaker/*`)
- **配置架構**：`config/settings_schema.yaml` (`circuit_breaker_*`)

---

## 1. 核心理念與設計背景 (Design Philosophy & Motivation)

在現代金融市場中，高頻做市商 (HFT) 的做市策略通常具備動態撤單特徵。當遭遇宏觀地緣黑天鵝、盤中重大財報失誤、或大額毒性訂單流 (Toxic Flow) 衝擊時，市場深度 (Order Book Depth) 會在數百毫秒內迅速蒸發，導致買賣點差 (Bid-Ask Spread) 出現非線性擴張暴增（如 5x~10x 擴大）。

傳統交易系統多半僅依賴事後的日級止損或單筆靜態滑價上限，在面臨日內閃崩 (Flash Crash) 或流動性瞬間枯竭時，容易導致演算法訂單（如 TWAP/VWAP 切片）以毀滅性的逆向選擇價格被市價吃穿，造成不可逆的實施缺口損失。

**P7 盤中流動性衝擊與自適應緊急熔斷器 (Intraday Liquidity Circuit Breaker)** 為此提供高頻、微秒級 (<1μs 內存查表) 的動態熔斷防禦網：
1. **多維微觀衝擊偵測**：即時識別點差暴增 (`SPREAD_EXPANSION`)、瞬時價格跳空閃崩 (`PRICE_GAP_SHOCK`)、波動率突增暴衝 (`VOLATILITY_SURGE`) 與手動緊急熔斷 (`MANUAL`)。
2. **多層級防禦阻斷**：支援標的級 (Symbol-Level) 與全域級 (GLOBAL) 雙層阻斷。
3. **E1 SOR 拆單剛性阻斷**：在智能訂單路由切片排程生成前攔截已熔斷標的，拒絕開倉並標記 `CIRCUIT_BREAKER_HALTED`。
4. **P3 行動卡片閉環行控**：觸發時即時派發雙向互動按鈕卡片至 Telegram 與 Slack，支援一鍵手動復原 (`Resume`)、延長冷卻 (`Extend`) 與一鍵轉入緊急防守現金 (`Emergency Cash`)。

---

## 2. 數學模型與判定條件 (Mathematical Formulation)

### 2.1 買賣點差與擴張倍數 (Spread Expansion)
即時報價的點差基點 (bps) 與擴張倍數計算如下：

$$\text{Mid Price} = \frac{P_{\text{ask}} + P_{\text{bid}}}{2}$$

$$S_{\text{bps}} = \left( \frac{P_{\text{ask}} - P_{\text{bid}}}{\text{Mid Price}} \right) \times 10,000$$

$$R_{\text{spread}} = \frac{S_{\text{bps}}}{\max(1.0, S_{\text{baseline}})}$$

**熔斷條件 1 (`SPREAD_EXPANSION`)**：
當點差擴張倍數超過設定閾值且絕對點差超過保護門檻時觸發：
$$R_{\text{spread}} \ge \Theta_{\text{mult}} \quad (\text{預設 } 3.0\times) \quad \text{且} \quad S_{\text{bps}} \ge \Theta_{\text{abs}} \quad (\text{預設 } 50.0 \text{ bps})$$

### 2.2 瞬時價格跳空與閃崩 (Price Gap Shock)
相對於參考基準價格（如前一日收盤價或定價基準 $P_{\text{ref}}$）：

$$\Delta P_{\text{gap}} = \left( \frac{|P_{\text{last}} - P_{\text{ref}}|}{P_{\text{ref}}} \right) \times 100\%$$

**熔斷條件 2 (`PRICE_GAP_SHOCK`)**：
$$\Delta P_{\text{gap}} \ge \Theta_{\text{gap}} \quad (\text{預設 } 3.5\%)$$

### 2.3 盤中波動率劇增 (Volatility Surge)
當最新日內實時年化波動率 $\sigma_{\text{intraday}}$ 相對於歷史基線 $\sigma_{\text{baseline}}$ 之偏離超過標準差倍數：

$$Z_{\sigma} = \frac{\sigma_{\text{intraday}} - \sigma_{\text{baseline}}}{0.33 \times \sigma_{\text{baseline}}}$$

**熔斷條件 3 (`VOLATILITY_SURGE`)**：
$$Z_{\sigma} \ge \Theta_{\text{vol}} \quad (\text{預設 } 3.0\sigma)$$

### 2.4 狀態機轉換 (Finite State Machine)
- `NORMAL`：各項微觀指標正常，允許下單交易。
- `WARNING`：點差或跳空達到熔斷門檻之 60%，記錄日誌並通知監控但不停牌。
- `TRIGGERED`：指標突破熔斷條件，立即鎖定標的進入停牌狀態，暫停 E1 SOR 拆單，設定冷卻到期時間 $T_{\text{cooldown}} = T_{\text{now}} + \Delta t$（預設 15 分鐘），並非同步派發 P3 互動警報。
- `COOLDOWN`：冷卻觀察期間；時間屆滿自動平穩回歸 `NORMAL`，亦可由操作者手動提前復原或延長。

---

## 3. 架構時序與協同流程 (Architecture Sequence)

```mermaid
sequenceDiagram
    autonumber
    actor Market as 盤中行情數據 (Market Feed)
    participant P7 as P7 熔斷服務 (CircuitBreaker)
    participant E1 as E1 智能路由 (SOR)
    participant P3 as P3 行動中心 (ActionableHub)
    actor Trader as 交易操作員 (Operator)

    Market->>P7: 注入最新報價 evaluate_quote(Quote)
    alt 指標正常
        P7-->>P7: 保持狀態 NORMAL
    else 點差 >= 3.0x 或 價格跳空 >= 3.5%
        P7->>P7: 狀態轉換為 TRIGGERED / COOLDOWN (15m)
        P7-->>P3: 非同步派發 dispatch_liquidity_circuit_breaker_alert()
        P3-->>Trader: 推送 Telegram/Slack 戰情卡 [🟢 解除 / 🛡️ 防守 / ⏸️ 延長]
    end

    Trader->>E1: 請求調倉下單 generate_plan(symbol, qty)
    E1->>P7: 檢查 is_halted(symbol)
    alt 處於熔斷狀態
        P7-->>E1: 返回 is_halted = True
        E1-->>Trader: 拒絕下單，狀態標記 CIRCUIT_BREAKER_HALTED (0 子單)
    else 處於正常狀態
        P7-->>E1: 返回 is_halted = False
        E1->>E1: 正常生成 TWAP/VWAP 拆單排程
    end

    Trader->>P3: 點擊 [🟢 一鍵解除熔斷]
    P3->>P7: 調用 resume(symbol)
    P7-->>P7: 狀態重設回 NORMAL
```

---

## 4. 系統動態配置參數 (Dynamic Configuration Schema)

於 `config/settings_schema.yaml` 中註冊之動態參數如下：

| 參數鍵值 (Setting Key) | 類型 | 預設值 | 允許範圍 | 說明 |
| :--- | :--- | :--- | :--- | :--- |
| `circuit_breaker_enabled` | `bool` | `true` | `true/false` | 是否啟用盤中流動性熔斷器總開關 |
| `circuit_breaker_spread_multiplier_threshold` | `float` | `3.0` | `1.5 ~ 10.0` | 點差相對於基底之擴張倍數門檻 |
| `circuit_breaker_spread_absolute_bps_threshold` | `float` | `50.0` | `10.0 ~ 200.0` | 點差絕對基點保護門檻 (bps) |
| `circuit_breaker_price_gap_pct` | `float` | `3.5` | `1.0 ~ 10.0` | 瞬時價格跳空/閃崩百分比門檻 (%) |
| `circuit_breaker_vol_spike_sigma` | `float` | `3.0` | `1.5 ~ 5.0` | 盤中實時波動率異常標準差倍數 ($\sigma$) |
| `circuit_breaker_cooldown_minutes` | `int` | `15` | `1 ~ 120` | 觸發熔斷後之預設冷卻觀察期（分鐘） |

---

## 5. RESTful API 端點規範 (API Specifications)

掛載於 `/api/v1/execution` 下：

### 5.1 查詢全域熔斷狀態
- **端點**：`GET /api/v1/execution/circuit-breaker/status`
- **回應**：
```json
{
  "status": "success",
  "total": 5,
  "circuit_breakers": {
    "GLOBAL": {
      "symbol": "GLOBAL",
      "state": "NORMAL",
      "trigger_type": null,
      "reason": null,
      "spread_bps": 0.0,
      "spread_multiplier": 1.0,
      "price_shock_pct": 0.0,
      "vol_sigma": 0.0,
      "triggered_at": null,
      "cooldown_until": null,
      "actions_taken": []
    },
    "TSLA": {
      "symbol": "TSLA",
      "state": "TRIGGERED",
      "trigger_type": "SPREAD_EXPANSION",
      "reason": "Bid-Ask spread exploded to 65.0 bps (4.20x baseline)",
      "spread_bps": 65.0,
      "spread_multiplier": 4.2,
      "price_shock_pct": 1.2,
      "vol_sigma": 1.8,
      "triggered_at": "2026-10-04T14:30:00Z",
      "cooldown_until": "2026-10-04T14:45:00Z",
      "actions_taken": ["HALTED_EXECUTION_QUEUE"]
    }
  }
}
```

### 5.2 查詢單一標的熔斷狀態
- **端點**：`GET /api/v1/execution/circuit-breaker/status/{symbol}`

### 5.3 提交報價與即時評估
- **端點**：`POST /api/v1/execution/circuit-breaker/assess`
- **請求**：
```json
{
  "symbol": "NVDA",
  "bid_price": 120.50,
  "ask_price": 122.00,
  "last_price": 121.00,
  "intraday_volatility": 0.45
}
```

### 5.4 手動緊急觸發熔斷
- **端點**：`POST /api/v1/execution/circuit-breaker/trigger`
- **請求**：
```json
{
  "symbol": "GLOBAL",
  "reason": "Geopolitical macro flash headline",
  "cooldown_minutes": 30
}
```

### 5.5 手動解除熔斷
- **端點**：`POST /api/v1/execution/circuit-breaker/resume`
- **請求**：
```json
{
  "symbol": "GLOBAL"
}
```

---

## 6. 品質守衛與測試驗證 (Quality Gates & Verification)

本模組已全面通過專案四大品質守衛與回歸驗證：
1. **單元測試**：`tests/unit/services/test_intraday_liquidity_circuit_breaker_service.py` 涵蓋 15 項全流程測試（報價評估、點差/跳空/波動暴增偵測、警告狀態、手動觸發與復原、全域阻斷、冷卻到期平穩回歸、E1 拆單攔截整合、P3 行動卡片回調整合、FastAPI 端點完整流程）。
2. **SAST 安全稽核**：納入 `scripts/pre_push_check.sh` 之 Bandit 靜態安全掃描，達到 0 警告、0 弱點。
3. **微秒級延遲保證**：`is_halted()` 判定純記憶體字典查表，延遲小於 1 微秒，不對訂單撮合引入任何 I/O 延遲負擔。
