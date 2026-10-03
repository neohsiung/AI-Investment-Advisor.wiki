# 執行層智能訂單路由與流動性感知分批執行 (Smart Order Routing & TWAP/VWAP Slicing)

> **版本支援**：v9.1+  
> **核心模組**：`SmartOrderRoutingService` (`src/services/smart_order_routing_service.py`)  
> **關聯配置**：`sor_enabled`, `sor_adv_max_pct`, `sor_max_slippage_bps`, `sor_default_execution_window_minutes`, `sor_twap_jitter_pct`

---

## 1. 架構背景與執行摩擦痛點 (Context & Problem Statement)

在量化投組管理體系中，即使中後台演算法 (M1~M6) 精確計算出最優調倉權重與超額 Alpha，若在底層執行層直接下達一次性市價單或大額單筆委託，將遭遇致命的**實盤交易摩擦 (Implementation Shortfall)**：
1. **流動性衝擊與市場衝擊成本 (Market Impact)**：
   - 針對中小型市值或成交量較小的成長標的，單筆大額下單會瞬間吃穿訂單簿深度，導致成交價遠偏離抵達價格 (Arrival Price)。
2. **高頻做市商 (HFT) 反向掠奪與搶先交易**：
   - 固定週期、無微擾的心跳式拆單或裸露市價單極易被演算法做市商辨識，進而推高買入成本或壓低賣出價格。
3. **無防護的滑價累積侵蝕 Alpha**：
   - 當市場發生日內微結構閃崩或流動性瞬間蒸發時，若缺乏實時滑價熔斷保護，單次失控的調倉可能抹煞數個月累積的 Alpha。

---

## 2. 核心架構與演算法設計 (Mathematical Formulation & Architecture)

```mermaid
flowchart TD
    A["調倉委託訊號 (Symbol, Action, Qty, Arrival Price)"] --> B["20日日均成交量審核 (ADV20 Constraint)"]
    
    B -->|委託量 <= 1.5% ADV| C["全額核准 approved_qty = Q"]
    B -->|委託量 > 1.5% ADV| D["截斷執行 approved_qty = 1.5% ADV\n超額部分進入 Rollover Queue"]
    
    C & D --> E{"智能訂單路由決策 (SOR)"}
    
    E -->|小額 (< $500 或 < 0.05% ADV)| F["DIRECT_LIMIT 直連最佳限價/市價"]
    E -->|一般大中型部位| G["自適應 TWAP 拆單\n(隨機間隔 & 數量抖動 ±15%)"]
    E -->|日內流動性節奏| H["VWAP 日內 U-Curve 加權分批"]
    
    G & H --> I["生成子訂單排程佇列 (Child Orders Schedule)"]
    I --> J["逐筆成交回報監控 (Fill Monitoring)"]
    
    J --> K{"實時滑價檢驗 (Slippage bps)"}
    K -->|Slippage <= 35 bps| L["更新累計 VWAP 均價與執行效率\n推進下一筆子訂單"]
    K -->|Slippage > 35 bps| M["🚨 觸發 Circuit Breaker 熔斷\n立即撤銷剩餘子單並告警"]
```

### A. 20 日日均成交量約束 (ADV20 Liquidity Gate)

系統嚴格防範調倉規模超越市場吸納能力：
$$\text{Max Executable Shares} = \text{ADV}_{20} \times \rho_{\max} \quad (\rho_{\max} = 1.5\%)$$
$$\text{Approved Quantity } Q_{\text{approved}} = \min(Q_{\text{requested}}, \text{Max Executable Shares})$$
$$\text{Rollover Queue Quantity } Q_{\text{rollover}} = \max(0, Q_{\text{requested}} - Q_{\text{approved}})$$
- 超額股數自動沉澱至待執行隊列，避免單一交易日對單一資產產生超過 $1.5\%$ 的成交量衝擊。

### B. 自適應 TWAP 拆單與防 HFT 隨機抖動 (Randomized Jitter)

針對選定 TWAP 路由之訂單，在設定的時間窗口 $T$（預設 30 分鐘）內均勻分散，並施加雙重隨機微擾：
1. **時間間隔微擾 (Time Jitter)**：
   $$\Delta t_k = \Delta t_{\text{base}} \times (1 + \delta_{t, k}), \quad \delta_{t, k} \sim \mathcal{U}(-\text{jitter}, +\text{jitter})$$
2. **子單規模微擾 (Quantity Jitter)**：
   $$q_k = \frac{Q_{\text{approved}}}{N} \times (1 + \delta_{q, k}), \quad \delta_{q, k} \sim \mathcal{U}(-\text{jitter}, +\text{jitter})$$
   $$\sum_{k=1}^N q_k = Q_{\text{approved}} \quad (\text{最後一筆子單精確補足小數誤差})$$

### C. VWAP 日內 U-Curve 典型流動性加權

若指定或選用 VWAP 模式，子單規模依照美股/台股典型的雙峰 U-shape 成交量分佈加權：
$$w_k = 1.0 + 1.5 \times \left(\frac{k - (N-1)/2}{(N-1)/2}\right)^2, \quad \hat{w}_k = \frac{w_k}{\sum_{i=1}^N w_i}$$
$$q_k = Q_{\text{approved}} \times \hat{w}_k$$
開盤與收盤前流動性最高時段分配更多份額，午盤清淡時段減小下單規模。

### D. 實時滑價監控與異常熔斷機制 (Circuit Breaker)

對於每一筆子單的成交回報，實時計算相對於抵達價格之滑價（基點 bps）：
$$\text{Slippage (bps)} = \begin{cases} \frac{P_{\text{fill}} - P_{\text{arrival}}}{P_{\text{arrival}}} \times 10,000 & (\text{BUY}) \\ \frac{P_{\text{arrival}} - P_{\text{fill}}}{P_{\text{arrival}}} \times 10,000 & (\text{SELL}) \end{cases}$$

- **熔斷條件**：若任一子單的 $\text{Slippage} > \text{max\_slippage\_bps}$（預設 35 bps）：
  1. 立即標記計畫為 `CIRCUIT_BREAKER_TRIGGERED`；
  2. 立即撤銷剩餘所有尚未送出的子訂單（狀態變更為 `CANCELLED`）；
  3. 產出告警日誌與原因記錄，防範閃崩與深度枯竭。

---

## 3. 系統配置參數註冊表

所有核心參數均登錄於 `config/settings_schema.yaml`，支援動態熱調整：

| 配置鍵名 | 類型 | 預設值 | 允許範圍 | 業務意涵與設計目的 |
| :--- | :---: | :---: | :---: | :--- |
| `sor_enabled` | bool | `true` | - | 是否啟用執行層智能訂單路由與分批拆單 |
| `sor_adv_max_pct` | float | `0.015` | `0.001 ~ 0.050` | 單日最大執行量佔 20 日日均成交量之比例上限 (1.5%) |
| `sor_max_slippage_bps` | float | `35.0` | `5.0 ~ 150.0` | 觸發執行層即時熔斷保護之最大單筆滑價容忍度 (35 bps) |
| `sor_default_execution_window_minutes` | int | `30` | `5 ~ 240` | TWAP / VWAP 演算法拆單之預設時間跨度窗口（分鐘） |
| `sor_twap_jitter_pct` | float | `0.15` | `0.0 ~ 0.40` | TWAP 子單間隔與股數隨機微擾比例 (15%)，防止 HFT 模式識別 |

---

## 4. 驗證與測試覆蓋

專屬測試套件 `tests/unit/services/test_smart_order_routing.py` 提供 10/10 100% 通過之嚴格驗證：
- `test_adv_constraint_and_rollover_clamping`: 驗證超額訂單準確截斷並存入 rollover queue。
- `test_order_within_adv_fully_approved`: 驗證常態訂單全額核准。
- `test_small_order_direct_limit_routing`: 驗證小額委託直連最佳限價路由。
- `test_adaptive_twap_slicing_and_exact_sum`: 驗證 TWAP 時間單調遞增與股數總和精確守恆。
- `test_vwap_u_curve_weighting`: 驗證 VWAP 兩端權重嚴格大於中段之 U-Curve 分佈。
- `test_fill_recording_and_slippage_metrics`: 驗證累計 VWAP 均價、滑價基點與執行效率計算。
- `test_circuit_breaker_on_excessive_buy_slippage`: 驗證買單滑價超標時熔斷並撤銷後續子單。
- `test_sell_order_slippage_and_breaker`: 驗證賣單滑價超標時熔斷。
- `test_settings_repo_custom_overrides`: 驗證使用者自定義參數覆寫。
- `test_empty_or_zero_quantity_edge_cases`: 驗證邊界異常處理。
