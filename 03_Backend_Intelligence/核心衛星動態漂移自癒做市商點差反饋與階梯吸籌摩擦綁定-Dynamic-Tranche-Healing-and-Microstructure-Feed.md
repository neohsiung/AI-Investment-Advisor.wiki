# 核心/衛星動態漂移自癒、做市商點差反饋與階梯吸籌摩擦綁定 (Dynamic Tranche Rebalancing & Microstructure Friction Feed)

## 📌 概述與問題背景 (Overview & Problem Statement)

在 Phase 63 建立「遲滯回差帶過濾」與「70/30 核心/衛星倉位分級」基礎後，系統成功遏阻了臨界點頻繁翻轉磨損（Flip-Flop Churning）。然而，在真實動態市場環境中，靜態配置暴露出三大結構性限制：

1. **資產動態漂移引發結構失衡 (Organic Tranche Drift)**：
   - 標的價格隨市場自然波動：若標的大漲（如 NVDA 突破新高），70% 核心底倉市值佔比將自然膨脹至 80%~85%，導致未實現利潤過度集中，且 30% 衛星池失去彈性調整額度；反之，若標的遭遇大幅回撤，核心部位縮水至 60% 以下，複利底倉護城河失守。
   - 若無「容差帶自癒機制」，系統要麼對微小漂移過度反應造成頻繁摩擦換手，要麼在極端漂移時缺乏自適應再平衡。
2. **靜態點差估算無法因應微觀盤口突波 (Static Spread vs. Live Order Book)**：
   - 靜態查表（Static Lookup）假設 SPY 點差為固定 0.01%、NVDA 為 0.02%。但遇到流動性真空、盤中數據公布或開盤盤口拉大時，實時點差可能急劇擴大 5~10 倍。使用靜態查表將低估真實摩擦，導致在點差極度不利時盲目執行；反之，在盤中高流動性時又可能高估摩擦而錯失換手良機。
3. **階梯吸籌與衛星部位缺乏防護約制 (Dip Buying & Tranche Cannibalization)**：
   - 「主力支撐階梯限價吸籌（Staggered Dip Buying）」在標的回檔時分批佈局限價單。若無嚴格的倉位隔離約制，階梯吸籌可能無限制消耗資金，甚至侵蝕 70% 核心長線底倉，使總部位失去防禦縱深。

為此，Phase 64 全面實裝**核心/衛星動態漂移自癒**、**實時微觀盤口點差反饋**與**階梯限價吸籌衛星預算剛性綁定**，達成 0-LLM 數理引擎的閉環自律。

---

## 📐 核心數理機制 (Core Mathematical Formulations)

### 1. 動態漂移與 $\pm 5\%$ 柔性容差自癒帶 (Dynamic Tranche Drift & Tolerance Band)

系統追蹤單一標的之核心持股比例 $R_{\text{core}}$，並與基準目標 $R_{\text{core}}^* = 70\%$ 進行偏差監控：

$$R_{\text{core}} = \frac{S_{\text{core}}}{S_{\text{total}}}, \quad \Delta_{\text{drift}} = R_{\text{core}} - R_{\text{core}}^*$$

定義 $\tau = \pm 5\%$ 的柔性容差帶（Tolerance Band），即有效平衡區間為 $[65\%, 75\%]$：

$$\text{DriftState} = \begin{cases}
\text{BALANCED} & \text{if } 65\% \le R_{\text{core}} \le 75\% \\
\text{CORE\_EXPANDED} & \text{if } R_{\text{core}} > 75\% \\
\text{CORE\_DEFICIT} & \text{if } R_{\text{core}} < 65\%
\end{cases}$$

- **狀態自癒決策邏輯 (Self-Healing Actions)**：
  - **`BALANCED`**：維持現狀（`HOLD`），調倉股數 $S_{\text{rebal}} = 0$。徹底杜絕 $65\% \sim 75\%$ 區間內的無效換手摩擦損耗。
  - **`CORE_EXPANDED`**：核心持倉過度膨脹，建議執行 `TRIM_CORE_TO_SATELLITE`：
    $$S_{\text{rebal}} = S_{\text{core}} - (R_{\text{core}}^* \times S_{\text{total}})$$
    將膨脹的利潤溢出轉移至衛星戰術池，使核心持倉精確回歸 70%。
  - **`CORE_DEFICIT`**：核心底倉佔比不足，建議執行 `TOP_UP_CORE_FROM_SATELLITE`：
    $$S_{\text{rebal}} = (R_{\text{core}}^* \times S_{\text{total}}) - S_{\text{core}}$$
    從衛星池提撥股數歸入核心長線底倉，鞏固長線複利根基。

- **經濟可行性驗證 (Economic Viability Gate)**：
  自癒調倉必須同時滿足最低調倉金額門檻（預設 $USD_{\text{rebal}} \ge \$10.0$），避免極微量碎股調倉引發的零碎開銷。

```
        65% (Lower Bound)        70% (Target)        75% (Upper Bound)
─────────|────────────────────────────●────────────────────|─────────> Core Ratio
  CORE_DEFICIT               BALANCED ZONE               CORE_EXPANDED
(TOP_UP_CORE)            (Zero Friction / HOLD)         (TRIM_TO_SATELLITE)
```

---

### 2. 實時做市商盤口點差反饋注入 (Live Order Book Spread Injection)

做市商摩擦感知模型升級為雙軌輸入架構：

$$\text{Spread} = \begin{cases}
\text{Spread}_{\text{live}} & \text{if Live Feed Available and Valid} \quad (\text{標註: LIVE\_ORDERBOOK}) \\
\text{Spread}_{\text{static\_map}} & \text{if Live Feed Missing / Offline} \quad (\text{標註: STATIC\_LOOKUP})
\end{cases}$$

雙向往返換手摩擦精算公式：

$$\text{Friction}_{\text{roundtrip}} = 2 \times \left(\frac{\text{Spread}}{2} + \text{Slippage}\right) + \text{Fee}$$

- 支援外部實時 Level 1 / Level 2 盤口注入（`live_spread_pct`）。
- 若盤口劇烈拉大（如開盤或財報波動期間），`FrictionAwareTrancheSizingService` 能即時捕捉擴大的磨損成本，動態提高調倉門檻，自動阻止被做市商獵殺。
- 數據中斷時具備 0-Latency 無縫降級至靜態保守對照表之能力。

---

### 3. 階梯限價吸籌與衛星倉位精準綁定 (Staggered Dip Buying & Satellite Binding)

為保護 70% 核心長線部位，所有階梯限價吸籌計畫（`TickerStaggeredPlan`）強制綁定衛星屬性：

1. **屬性剛性標註**：
   - 階梯吸籌計畫明確註記 `tranche_type="SATELLITE"`。
2. **衛星預算上限約束與等比縮放 (Proportional Budget Capping)**：
   - 計算當前標的衛星可用預算上限：
     $$\text{Budget}_{\text{cap}} = \text{PortfolioNLV} \times \text{Weight}_{\text{target}} \times 30\%$$
   - 當各階限價掛單總金額 $\sum_{i=1}^n \text{Amount}_i > \text{Budget}_{\text{cap}}$ 時，系統自動觸發等比截斷：
     $$\kappa = \frac{\text{Budget}_{\text{cap}}}{\sum_{i=1}^n \text{Amount}_i}, \quad \text{Amount}_i' = \text{Amount}_i \times \kappa$$
   - 計畫標記 `is_tranche_capped=True`，確保掛單總量絕對不侵蝕 70% 核心底倉。

---

### 4. 風控閘門 Fail-Open 守則與遲滯回差緩衝區豁免

為維護系統最核心的交易安全哲學：
1. **Fail-Closed on BUY, Fail-Open on SELL**：
   - `UnifiedRiskGatewayService` 嚴格遵守「賣出/避險永不被困」原則。施密特遲滯回差帶與做市商摩擦門檻僅對買入單實施事前硬性阻斷；對於所有賣單（SELL/EXIT），風控閘門維持 100% Fail-Open 放行，並完整記錄遙測監控。
2. **遲滯回差帶死區例外豁免 (Deadband Exemptions)**：
   - `TrendHysteresisLockoutService` 之施密特遲滯帶（HOLD_BUFFER）僅針對未有明確催化劑之常規動量追價訊號進行濾波。
   - 現金再投資（`batch_cash_deployment`）、逢低吸籌（`staggered_dip_buying`）、投組集中度分散再平衡（`rebalance_diversification`）與人工審批流程（`require_approval`）全數豁免於死區攔截，確保系統流動性調度順暢。

---

## 🛠️ 0-LLM 指令直通 (CLI & Conversational Commands)

無需耗費 LLM Token，透過數理路由直接查詢與試算：

### 1. `/tranche [ticker]` — 倉位分級與漂移狀態儀表
```bash
/tranche AAPL
```
**回傳範例：**
```
📊 【核心/衛星倉位分級與漂移自癒儀表 (Phase 64)】
--------------------------------------------------
標的代碼: AAPL | 現價: $230.00
總持股數: 100.0000 股 ($23,000.00)
- 🔒 核心底倉: 70.0000 股 (70.0% / 門檻 [65%, 75%])
- 🚀 衛星波段: 30.0000 股 (30.0%)

⚖️ 漂移監控狀態: 🟢 BALANCED (平衡正常)
- 當前核心佔比: 70.0% (漂移偏差: +0.0%)
- 自癒建議: HOLD (無需調倉，杜絕摩擦損耗)
- 盤口點差來源: LIVE_ORDERBOOK (即時盤口: 0.0120%)
- 往返摩擦估算: 0.2120%
```

### 2. `/tranche heal [ticker]` — 動態漂移自癒試算與執行
```bash
/tranche heal NVDA
```
**回傳範例：**
```
🩺 【核心/衛星動態漂移自癒試算 (Phase 64A)】
--------------------------------------------------
標的代碼: NVDA | 試算模式: PROPOSED (Dry Run)
現前狀態: 🟡 CORE_EXPANDED (核心擴張漂移)
- 漂移前佔比: 82.0% (超出容差上限 75.0%)
- 建議動作: TRIM_CORE_TO_SATELLITE
- 建議轉移: 12.0000 股 (約 $1,620.00 USD)
- 預估摩擦成本: $3.43 USD
- 經濟可行性: ✅ 可行 (金額 >= $10)

調倉後預期分佈:
- 核心底倉: 70.0000 股 (70.0%)
- 衛星波段: 30.0000 股 (30.0%)
💡 說明: 核心持倉佔比膨脹，建議將 12.0000 股利潤溢出轉移至衛星戰術池，使核心回歸 70%。
```

---

## ⚙️ 系統設定參數清單 (Configuration Schema)

所有參數皆已註冊於 `config/settings_schema.yaml`：

| 參數鍵名 | 類型 | 預設值 | 說明 |
| :--- | :---: | :---: | :--- |
| `enable_tranche_auto_healing` | `bool` | `true` | 是否啟用核心/衛星倉位動態漂移自癒與容差帶監控 |
| `tranche_drift_tolerance_pct` | `float` | `0.05` | 核心部位漂移容差帶百分比（預設 $\pm 5\%$，即 $65\% \sim 75\%$） |
| `enable_live_spread_feed` | `bool` | `true` | 是否優先採用外部實時訂單簿盤口點差反饋 |
| `staggered_dip_enforce_satellite_tranche` | `bool` | `true` | 是否對階梯限價吸籌嚴格實施衛星部位預算約制與等比截斷 |

---

## 🧪 驗證與測試覆蓋 (Testing & Quality Assurance)

- `tests/unit/services/test_friction_aware_tranche_sizing_service.py`：
  - 核心/衛星 70/30 比例分割與緊急停損豁免驗證。
  - 容差帶內 BALANCED 判定（0 動作、0 摩擦）。
  - 核心擴張（CORE_EXPANDED）溢出轉移與核心赤字（CORE_DEFICIT）提撥自癒。
  - 實時盤口點差（LIVE_ORDERBOOK）注入與離線降級（STATIC_LOOKUP）。
  - 漂移自癒試算與文字卡片報告格式化。
- `tests/unit/services/test_staggered_dip_buying_service.py`：
  - 標註 `tranche_type="SATELLITE"`。
  - 衛星預算上限檢驗與超額等比縮放截斷（`is_tranche_capped`）。
- `tests/unit/core/test_conversation_router_p64.py`：
  - `/tranche [ticker]` 與 `/tranche heal [ticker]` 0-LLM 數理路由即時響應。
- `tests/unit/services/test_unified_risk_gateway_and_universe_telemetry.py`：
  - 風控閘門 Fail-Open on SELL 契約驗證。
- `tests/unit/services/test_automated_trading_service.py`：
  - 33 項交易、再平衡、現金部署與人工審批回歸全數通過。
- `scripts/pre_push_check.sh`：
  - 本地 748 項核心回歸測試 100% 綠燈、Bandit 0 安全漏洞、Wiki 0 斷鏈。
