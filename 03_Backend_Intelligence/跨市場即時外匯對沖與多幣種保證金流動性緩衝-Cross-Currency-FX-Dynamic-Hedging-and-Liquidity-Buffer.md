# 跨市場即時外匯對沖與多幣種保證金流動性緩衝 (Cross-Currency FX Dynamic Hedging & Liquidity Buffer)

## 1. 概述與問題背景 (Context & Problem Statement)
在跨市場美股量化投資中，非美元區投資人（如結算本幣為 TWD、EUR、JPY、GBP、AUD、CAD、SGD 等）面臨兩大外匯風控與流動性痛點：
1. **外匯逆風吞噬超額 Alpha (Currency Drag)**：美股名義上累積顯著上漲，但若美元兌本幣走入中長期空頭破位，換算本幣後之淨值將遭受嚴重侵蝕。
2. **多幣種券商保證金流動性赤字與強制換匯懲罰 (FX Margin Liquidity Risk)**：在 Interactive Brokers 等多幣種綜合帳戶中，若跨幣種買入過量資產，一旦美元大幅波動觸發保證金警示，券商將徵收高額融資利息（7%~11%）或以懲罰性點差強制換匯。

Phase 65 實裝了 **`CrossCurrencyFXHedgingService`**，以 **0-LLM 數理引擎** 實現三段式外匯體制動態追蹤、99% 10日 FX VaR 保證金緩衝精算、中央風控閘門第 12 防線整合，以及 0-Latency 秒級直通指令 `/fx` 與 `/fx hedge`。

---

## 2. 核心架構與數理模型 (Architecture & Mathematical Formulations)

### 2.1 匯率標準化與多幣種先驗矩陣 (Benchmark Priors)
系統支援跨市場主流非美結算貨幣，統一換算為：
$$\text{Rate}_{\text{base}} = \frac{\text{Base Currency Units}}{1 \text{ USD}}$$

為杜絕外部網路延遲與 API 額度耗盡問題，系統具備 0-Latency 先驗牌價矩陣（Benchmark Priors），離線測試與實盤瞬斷時可 0ms 無縫降級：
* **TWD**：32.20 (SMA20: 32.10, SMA50: 31.80, 年化波動率 5.2%)
* **EUR**：0.925 (1.08 EUR/USD, SMA20: 0.921, SMA50: 0.916, 年化波動率 6.5%)
* **JPY**：152.00 (SMA20: 150.50, SMA50: 147.50, 年化波動率 9.5%)
* **GBP**：0.770 (1.30 GBP/USD, SMA20: 0.765, SMA50: 0.758, 年化波動率 7.2%)
* **AUD / CAD / SGD / HKD / CNY**：均具備對應先驗均線與日均波動率基準。

### 2.2 三段式外匯體制判定 (Three-State FX Regime)
以現價 $P$、20日均線 $SMA_{20}$、50日均線 $SMA_{50}$ 及偏離度 $\Delta = \frac{P - SMA_{50}}{SMA_{50}}$ 劃分三種體制：

```mermaid
stateDiagram-v2
    [*] --> PARTIAL_HEDGE_BUFFER: 系統初始化 / 震盪區間
    PARTIAL_HEDGE_BUFFER --> UNHEDGED_FAVORABLE: P > SMA50 且 SMA20 > SMA50 且 Δ > +1.5%
    PARTIAL_HEDGE_BUFFER --> ACTIVE_HEDGING_DEFICIT: Δ < -1.5% (跌破 MA50)
    UNHEDGED_FAVORABLE --> PARTIAL_HEDGE_BUFFER: Δ 收斂至 ±1.5% 死區
    ACTIVE_HEDGING_DEFICIT --> PARTIAL_HEDGE_BUFFER: 站回 MA50 - 1.5% 以上
```

1. **`UNHEDGED_FAVORABLE` (美元強勢多頭通道)**：
   * **條件**：$P > SMA_{50}$ 且 $SMA_{20} \ge SMA_{50}$ 且 $\Delta > +1.5\%$。
   * **策略**：建議避險比例 $0\%$，維持 100% 美元多頭曝險，享受美股獲利與美元升值雙重紅利。
2. **`PARTIAL_HEDGE_BUFFER` (區間震盪死區緩衝帶)**：
   * **條件**：$|\Delta| \le 1.5\%$ 或均線糾結。
   * **策略**：建議保留 $25\% \sim 50\%$（基準 35%）彈性防守緩衝，緊盯 MA50 支撐，不進行微調以杜絕換匯手續費與摩擦。
3. **`ACTIVE_HEDGING_DEFICIT` (美元空頭破位避險)**：
   * **條件**：$\Delta < -1.5\%$（實體跌破 50日均線超過 1.5%）。
   * **策略**：建議提高避險比例至 $75\% \sim 100\%$，自動產生兩大操作路徑：
     * **利潤結匯 (Profit Repatriation)**：將未實現美股利潤之 50% 結匯回本幣帳戶鎖定收益。
     * **反向代理對沖 (Inverse Proxy)**：配置等值外匯遠期或做多非美貨幣期貨/ETF，沖銷美元貶值匯損。

### 2.3 99% 10日 FX VaR 與保證金流動性緩衝精算
基於巴塞爾資本協定與多幣種券商清算週期（10 個交易日）：
$$\sigma_{\text{daily}} = \frac{\text{AnnualizedVol}}{\sqrt{252}}$$
$$\text{FX VaR}_{99\%, 10d, \text{USD}} = 2.33 \times \sigma_{\text{daily}} \times \sqrt{10} \times \text{TotalEquity}_{\text{USD}}$$
$$\text{FX VaR}_{99\%, 10d, \text{Base}} = \text{FX VaR}_{99\%, 10d, \text{USD}} \times \text{Rate}$$

**應提最低流動性緩衝 (Required Buffer)**：
* 基礎下限：$\text{MinBuffer}_{\text{Base}} = \text{TotalEquity}_{\text{Base}} \times \text{BufferRatio}$（預設 $8\%$）。
* 動態體制修正：
  * 在 `ACTIVE_HEDGING_DEFICIT` 下：$\text{RequiredBuffer} = \max(\text{MinBuffer}_{\text{Base}}, \text{FX VaR}_{99\%} \times 1.25)$。
  * 在 `PARTIAL_HEDGE_BUFFER` 下：$\text{RequiredBuffer} = \max(\text{MinBuffer}_{\text{Base}}, \text{FX VaR}_{99\%} \times 1.0)$。
  * 在 `UNHEDGED_FAVORABLE` 下：$\text{RequiredBuffer} = \text{MinBuffer}_{\text{Base}}$。
* **流動性餘裕 (Headroom)**：
  $$\text{Headroom}_{\text{Base}} = \text{AvailableCash}_{\text{Base}} - \text{RequiredBuffer}_{\text{Base}}$$
  * $\text{Headroom} \ge 0$：🟢 `SUFFICIENT`
  * $\text{AvailableCash} \ge \text{RequiredBuffer} \times 0.70$：🟡 `WARNING`
  * $\text{AvailableCash} < \text{RequiredBuffer} \times 0.70$：🔴 `DEFICIT`

---

## 3. 中央風控閘門第 12 防線 (Unified Risk Gateway Integration)
`CrossCurrencyFXHedgingService.evaluate_order_fx_liquidity` 正式納入 `UnifiedRiskGatewayService` 事前風控管線：
* **Fail-Open on SELL 契約**：所有賣單（SELL, EXIT, TRIM）無條件放行，因平倉可增加流動性資金，有助修復緩衝。
* **Fail-Closed on BUY 契約**：買單（BUY, ADD, ACCUMULATE）需計算訂單金額折算本幣後之衝擊：
  $$\text{ProjectedHeadroom} = \text{Headroom} - (\text{OrderAmount}_{\text{USD}} \times \text{Rate})$$
  若預計扣款後現金小於 0 或缺口大於應提緩衝之 25%，風控閘門立即拒絕買單（`RiskSeverity.BLOCKED`，阻斷代碼 `FXLiquidityBufferDeficit`），防範券商強制換匯罰息。

---

## 4. 0-LLM 指令直通 (Conversation Commands)

使用者可於 Telegram 或 Web 終端直接輸入指令，不消耗任何 LLM Token，0.01 秒即時回傳：

### 4.1 `/fx [base_currency]` — 外匯體制與流動性儀表
```text
💱 【跨市場即時外匯對沖與多幣種保證金流動性儀表 (Phase 65)】
━━━━━━━━━━━━━━━━━━
• 結算基準貨幣：TWD | 匯率牌價：1 USD = 32.2000 TWD
• 外匯體制判定：🟡 區間震盪緩衝 (PARTIAL_HEDGE_BUFFER)
• 建議避險比例：35% (未避險曝險：$10,400.00 USD)
• 體制分析依據：美元兌 TWD 位於震盪緩衝帶 (偏離 MA50 +1.26%)，建議維持基礎保證金緩衝與 35% 彈性防護。
━━━━━━━━━━━━━━━━━━
【投組跨市場外匯曝險與 VaR 精算】
• 總淨值 (NAV)：$20,000.00 USD (約 644,000 TWD)
• 美元持倉曝險率：80.0%
• 99% 10日 FX VaR：$482.71 USD (15,543 TWD)
━━━━━━━━━━━━━━━━━━
【多幣種保證金流動性緩衝檢驗】
• 緩衝健康狀態：🟢 充足 (SUFFICIENT)
• 應提保證金緩衝：51,520 TWD
• 可用本幣現金緩衝：128,800 TWD
• 安全餘裕 (Headroom)：+77,280 TWD
━━━━━━━━━━━━━━━━━━
【執行建議與防護方針】
• 🛡️ 緩衝監控：維持目前 $4,000.00 USD (128,800 TWD) 流動性儲備，若美元破位再依序啟動階梯避險。
```

### 4.2 `/fx hedge [base_currency]` — 動態避險與利潤結匯執行方案
```text
🛡️ 【外匯動態避險與利潤結匯執行方案 (Phase 65)】
━━━━━━━━━━━━━━━━━━
• 基準貨幣：TWD | 當前牌價：32.2000
• 外匯體制：ACTIVE_HEDGING_DEFICIT
• 當前總美元持倉：$16,000.00 USD
• 建議對沖避險額度：$12,000.00 USD (約 386,400 TWD)
━━━━━━━━━━━━━━━━━━
【具體操作路徑】
1. 利潤結匯 (Profit Repatriation)：建議自美股帳戶結匯約 $6,000.00 USD 回 TWD 鎖定獲利。
2. 反向代理避險 (Inverse Proxy)：對於長線核心部位，可配置等值 $6,000.00 USD 之外匯遠期或非美貨幣期貨以沖銷美元貶值風險。
```

---

## 5. 配置清單 (Configuration Registry)

| 設定鍵 (Key) | 型別 | 預設值 | 說明 |
| :--- | :--- | :--- | :--- |
| `enable_fx_dynamic_hedging` | `bool` | `true` | 是否啟用跨市場即時外匯對沖與多幣種保證金流動性緩衝 |
| `portfolio_base_currency` | `str` | `"TWD"` | 投組結算基準貨幣 (支援 TWD, EUR, JPY, GBP, AUD, CAD, SGD, HKD 等) |
| `fx_liquidity_buffer_ratio` | `float` | `0.08` | 最低無負擔現金緩衝佔總淨值比例 (預設 8%) |
| `fx_hedging_vol_lookback_days`| `int` | `60` | 外匯歷史波動率與 99% VaR 交易日回測天數 |
