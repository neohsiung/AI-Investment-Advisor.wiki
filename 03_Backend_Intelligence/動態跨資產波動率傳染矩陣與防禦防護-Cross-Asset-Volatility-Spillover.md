# 動態跨資產波動率傳染矩陣與防禦防護 (Cross-Asset Volatility Spillover & Contagion Shielder, M7)

### 模組規格 (Module Specifications)
- **模組代號**：`M7`
- **所屬領域**：多資產協同與傳染性風控 (Cross-Asset Contagion & Volatility Risk Shielder)
- **核心實作**：`src/services/cross_asset_volatility_spillover_service.py`
- **關聯服務**：
  - [[盤中流動性衝擊與自適應緊急熔斷器-Intraday-Liquidity-Circuit-Breaker|P7 盤中流動性熔斷器 (IntradayLiquidityCircuitBreakerService)]]
  - [[自適應訂單執行滑價補償與成交回報反饋環-Adaptive-Execution-Slippage-Compensator|P6 自適應滑價補償器 (AdaptiveExecutionSlippageCompensator)]]
  - [[投資組合自適應智慧聚合調度-Portfolio-Adaptive-Intelligence|M1/D1 投組自適應智慧聚合 (PortfolioAdaptiveIntelligenceService)]]
  - [[動態相關性結構與自適應分群Beta風控-Dynamic-Correlation-Clustering-Beta|M3 動態相關性集群 (DynamicCorrelationClusteringService)]]
- **API 路由**：`src/api/v1/endpoints/execution.py` (`GET /api/v1/execution/circuit-breaker/spillover`)
- **配置架構**：`config/settings_schema.yaml` (`volatility_spillover_*`)

---

## 1. 核心理念與設計背景 (Design Philosophy & Motivation)

在金融市場遭遇劇烈流動性衝擊或突發黑天鵝事件時，風險的傳播鮮少侷限於單一標的。現代做市商 (HFT) 與統計套利演算法通常橫跨多個同產業龍頭或高相關股票進行一籃子造市與避險對沖。當其中一檔權重股（如半導體板塊的 NVDA 或電動車產業的 TSLA）突發斷崖式暴跌或流動性蒸發並觸發熔斷時，其對沖盤會迅速自其他同儕股票中抽取流動性，導致關聯股票的買賣點差在數秒內大幅走擴、盤口變薄。

傳統量化系統的風控盲點在於：
1. **單標的風控孤島 (Siloed Risk Controls)**：僅針對個別觸發熔斷的標的進行限制，未觸發熔斷但高度相關的同板塊成分股仍然按照原有演算法繼續大量切片下單，慘遭毒性訂單流 (Toxic Flow) 逆向選擇吞噬。
2. **缺乏全域流動性防護反饋**：宏觀熔斷或全域閃崩發生時，各子策略未能動態擴大防禦性現金水位，導致整體投組暴露於高波動傳染風險中。

**M7 動態跨資產波動率傳染矩陣與防禦防護 (Cross-Asset Volatility Spillover & Contagion Shielder)** 建立了多標的協同聯防體系：
1. **P7 熔斷監聽訂閱 (Observer Pattern)**：即時接收 P7 盤中流動性熔斷器的狀態變更通知，支援標的級熔斷與全域 (`GLOBAL`) 系統性熔斷。
2. **多維傳染強度合成 (Hybrid Spillover Intensity)**：綜合資產間歷史對數收益率相關係數與 GICS 產業板塊特徵，計算波動率溢出強度。
3. **P6 滑價補償動態回饋 (P6 Slippage Multiplier Adjustment)**：將受波及標的的滑價補償乘數依傳染強度非線性提升（最高達 $2.5\times$），使 E1 智能路由將訂單拆單拉長、步長細化，避開微觀結構毒性衝擊。
4. **M1/D1 投組自適應現金擴充 (Portfolio Defensive Cash Expansion)**：在全域性或集群傳染惡化時，動態提升投資組合防禦性現金儲備比率（最高達額外 $+15\%$）。
5. **時間指數半衰期平穩衰減 (Exponential Half-Life Recovery)**：溢出強度依據設定的時間半衰期（預設 30 分鐘）自然指數衰減，且當 P7 源頭標的解除熔斷時自動即時復原關聯受影響標的。

---

## 2. 數學模型與傳染機制 (Mathematical Formulation)

### 2.1 雙因傳染強度合成 (Composite Contagion Intensity)

設來源衝擊標的為 $i$，目標資產為 $j$。兩者之間的資產收益率相關係數為 $\rho_{ij}$，產業指示函數為 $\mathbb{I}_{\text{same\_sector}}(i, j)$（同產業為 1，否則為 0）。

傳染強度 $S_{ij}(0)$ 計算公式如下：

$$S_{ij}(0) = \alpha_{\text{corr}} \cdot |\rho_{ij}| + (1 - \alpha_{\text{corr}}) \cdot \mathbb{I}_{\text{same\_sector}}(i, j)$$

其中：
- $\alpha_{\text{corr}} \in [0, 1]$ 為相關性權重（系統預設 $0.70$，產業板塊權重為 $0.30$）。
- 當衝擊源為全域宏觀熔斷（`symbol = "GLOBAL"`）時，所有資產之傳染強度直接置為最高衝擊：
  $$S_{\text{global}, j}(0) = 1.0, \quad \forall j$$

### 2.2 衝擊門檻與受波及判定 (Spillover Threshold)

目標資產 $j$ 只有當合成傳染強度滿足防禦門檻時，才納入傳染防禦清單：

$$\text{Impacted}(j) \iff S_j(t) \ge \Theta_{\text{spillover}} \quad (\text{預設 } 0.35)$$

### 2.3 時間指數半衰期衰減 (Exponential Half-Life Decay)

在衝擊觸發時間 $t_0$ 後，經過時間差 $\Delta t = t - t_0$（分鐘），該波及之有效強度隨時間平滑指數衰減：

$$S_j(t) = S_j(0) \cdot \exp\left( - \frac{\ln(2)}{t_{1/2}} \cdot \Delta t \right)$$

其中 $t_{1/2}$ 為半衰期（預設 30.0 分鐘）。當 $\Delta t \gg t_{1/2}$ 時，傳染強度自然衰減至忽略水平；當源頭標的經由 P7 復原 (`resume`) 時，該來源的受波及映射即刻重置為 0。

### 2.4 P6 滑價補償乘數映射 (P6 Slippage Multiplier Calibration)

受波及標的 $j$ 的滑價補償乘數 $M_{\text{slip}, j}$ 隨著有效傳染強度 $S_j(t)$ 線性縮放至防禦上限：

$$M_{\text{slip}, j} = 1.0 + (M_{\text{slip, max}} - 1.0) \cdot S_j(t)$$

預設 $M_{\text{slip, max}} = 2.5$。當 $S_j(t) = 0.8$ 時，滑價補償乘數調升為 $1.0 + (2.5 - 1.0) \times 0.8 = 2.2\times$。此乘數即時注入 P6，使校準後的預期滑價 $\text{Calibrated Slippage} = \text{Base Slippage} \times M_{\text{slip}, j}$，通知 E1 採取更為保守的切片執行時序。

### 2.5 M1/D1 投組防禦現金比率擴充 (Defensive Cash Allocation)

當投資組合中存在受波及資產或全域熔斷時，M1 投組診斷引擎動態疊加額外的防禦現金比例：

$$\Delta \text{Cash}_{\text{def}} = \min\left( \text{Cash}_{\text{max}}, \; \text{Cash}_{\text{scale}} \cdot \max_{j} S_j(t) \right)$$

其中：
- $\text{Cash}_{\text{scale}} = 0.15$（即最大傳染時擴充 15% 現金水位）
- $\text{Cash}_{\text{max}} = 0.15$
- 投組建議保留現金由原評估值 $C_{\text{base}}$ 動態擴增為：
  $$C_{\text{suggested}} = \min(1.0, \; C_{\text{base}} + \Delta \text{Cash}_{\text{def}})$$

---

## 3. 架構時序與協同流程 (Architecture Sequence)

```mermaid
sequenceDiagram
    autonumber
    actor Market as 盤中市場 (Market Feed)
    participant P7 as P7 盤中熔斷器 (Intraday Circuit Breaker)
    participant M7 as M7 波動率傳染防護 (Cross-Asset Spillover)
    participant P6 as P6 自適應滑價補償 (Slippage Compensator)
    participant M1 as M1/D1 投組智慧聚合 (Portfolio Adaptive Intel)
    participant E1 as E1 智能路由 (SOR)

    Market->>P7: 注入極端點差/跳空報價 (如 NVDA 暴跌)
    P7->>P7: 判定觸發熔斷 (TRIGGERED / COOLDOWN)
    P7->>M7: 通知熔斷回調 on_circuit_breaker_triggered(status)
    M7->>M7: 查表板塊/相關性矩陣，計算受波及同儕 (AMD, TSM 等)
    M7->>P6: 注入 set_spillover_multiplier(symbol, mult=2.2x)
    M7-->>M1: 提供 get_extra_defensive_cash_pct() (+12%)

    Note over E1,P6: 交易端訂單執行協同
    E1->>P6: 查詢受波及標的預期滑價 get_calibrated_slippage(AMD)
    P6-->>E1: 返回放大後滑價 (Base * 2.2x)
    E1->>E1: 自動拉長切片排程、收緊限價單邊界防禦毒性訂單流

    Note over P7,M7: 熔斷冷卻期滿或手動解除
    P7->>P7: 狀態回歸 NORMAL / resume()
    P7->>M7: 通知解除回調 on_circuit_breaker_triggered(status)
    M7->>M7: 清除該源標的傳染映射
    M7->>P6: 重置滑價乘數 clear_spillover_multipliers()
```

---

## 4. API 端點規範 (API Specifications)

### 4.1 查詢即時跨資產傳染防禦狀態
- **端點路徑**：`GET /api/v1/execution/circuit-breaker/spillover`
- **權限需求**：標準 API 存取權限
- **響應格式**：

```json
{
  "active_source_shocks": ["NVDA"],
  "impacted_symbols_count": 2,
  "extra_defensive_cash_pct": 0.126,
  "impacted_symbols": [
    {
      "target_symbol": "AMD",
      "source_symbol": "NVDA",
      "contagion_intensity": 0.84,
      "recommended_slippage_multiplier": 2.26,
      "recommended_extra_cash_pct": 0.126,
      "elapsed_minutes": 1.5,
      "decayed_intensity": 0.811
    },
    {
      "target_symbol": "TSM",
      "source_symbol": "NVDA",
      "contagion_intensity": 0.735,
      "recommended_slippage_multiplier": 2.10,
      "recommended_extra_cash_pct": 0.110,
      "elapsed_minutes": 1.5,
      "decayed_intensity": 0.709
    }
  ]
}
```

---

## 5. 動態配置參數表 (Configuration Settings)

配置於 `config/settings_schema.yaml`，支援零重啟動態熱更新：

| 參數鍵值 | 類型 | 預設值 | 範圍 | 說明 |
| :--- | :---: | :---: | :---: | :--- |
| `volatility_spillover_enabled` | bool | `true` | - | 是否啟用跨資產波動率傳染矩陣防禦 |
| `volatility_spillover_threshold` | float | `0.35` | `[0.0, 1.0]` | 觸發溢出防禦的最小傳染強度門檻 |
| `volatility_spillover_half_life_minutes` | float | `30.0` | `[1.0, 480.0]` | 傳染強度指數衰減半衰期（分鐘） |
| `volatility_spillover_correlation_weight` | float | `0.70` | `[0.0, 1.0]` | 相關性權重比（剩餘 $1-\alpha$ 為產業同儕權重） |
| `volatility_spillover_max_slippage_mult` | float | `2.50` | `[1.0, 5.0]` | 受波及標的滑價補償乘數上限 |
| `volatility_spillover_max_defensive_cash_pct` | float | `0.15` | `[0.0, 0.5]` | 受傳染時擴充防禦現金比率上限 |

---

## 6. 測試覆蓋與品質驗證 (Test Coverage)

本服務涵蓋完整自動化單元測試，檔案路徑為 `tests/unit/services/test_cross_asset_volatility_spillover_service.py`：
1. **無衝擊常態測試 (`test_spillover_no_active_shocks`)**：驗證正常市場無熔斷狀態下，傳染防禦為空、滑價乘數保持 1.0、額外防禦現金為 0。
2. **個股衝擊傳播測試 (`test_spillover_propagation_from_single_shock`)**：驗證 NVDA 衝擊時，同產業高相關的 AMD、TSM 正確觸發溢出保護，滑價乘數顯著提升。
3. **全域熔斷測試 (`test_global_shock_propagation`)**：驗證 `GLOBAL` 衝擊時，所有候選資產均以最高傳染強度受波及，現金擴增達到上限。
4. **P7 監聽訂閱閉環測試 (`test_p7_circuit_breaker_listener_integration`)**：驗證 P7 熔斷觸發時自動通知 M7 並同步更新 P6 滑價補償器；P7 解除熔斷時自動清空受波及標的。
5. **時間半衰期指數衰減測試 (`test_exponential_time_decay`)**：驗證經過 30 分鐘半衰期後，有效傳染強度精確衰減至約 50%。
6. **M1 投組自適應智慧聚合整合測試 (`test_portfolio_adaptive_intelligence_integration`)**：驗證在 M1 診斷中，傳染強度精確疊加至建議現金儲備比例。
7. **API 端點流程測試 (`test_api_endpoint_flow`)**：驗證 FastAPI 端點在注入衝擊後正確序列化輸出 JSON 格式與各標的影響詳情。

執行品質守衛驗證：
```bash
bash scripts/pre_push_check.sh
```
嚴格確保 389+ 項測試全數通過、Bandit 靜態安全掃描零弱點、Wiki 文件超連結零斷鏈。
