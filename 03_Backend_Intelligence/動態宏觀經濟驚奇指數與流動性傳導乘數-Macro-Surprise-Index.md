# 動態宏觀經濟驚奇指數與流動性傳導乘數 (Macro Surprise Index & Liquidity Beta Dampener, M8)

### 模組規格 (Module Specifications)
- **模組代號**：`M8`
- **所屬領域**：自適應風控與宏觀流動性傳導 (Adaptive Risk & Macro Liquidity Transmission)
- **核心實作**：`src/services/macro_surprise_service.py`
- **資料模型**：`src/api/v1/schemas/macro_surprise_schemas.py`
- **關聯服務**：
  - [[統一投組自適應智慧聚合服務-Portfolio-Adaptive-Intelligence|D1 統一投組自適應智慧聚合 (PortfolioAdaptiveIntelligenceService)]]
  - [[動態相關性分群與總體Beta穿透-Dynamic-Correlation-Clustering-Beta|M2 動態相關性分群與總體 Beta 穿透 (TickerUniverseService)]]
  - [[動態跨資產波動率傳染矩陣與防禦防護-Cross-Asset-Volatility-Spillover|M7 跨資產波動率傳染防護 (CrossAssetVolatilitySpilloverService)]]
  - [[貝葉斯隱馬爾可夫體制轉移與在線現在預測-Bayesian-HMM-Regime|O1 貝氏 HMM 動態體制轉移 (BayesianRegimeHMMService)]]
  - [[快速啟動與操作指南-Quickstart-User-Guide|FRED 聯邦儲備經濟數據服務 (FredService)]]
- **API 路由**：`src/api/v1/endpoints/adaptive_intelligence.py` (`POST /api/v1/adaptive-intelligence/macro/surprise`)
- **配置架構**：`config/settings_schema.yaml` (`macro_surprise_enabled`, `macro_surprise_shock_threshold`, `macro_surprise_min_beta_multiplier`, `macro_surprise_max_cash_adjustment`)

---

## 1. 核心理念與設計背景 (Design Philosophy & Motivation)

在現代量化投資體系中，多數風險模型（如 Barra 或傳統風險平價）僅依賴**歷史價格與波動率統計**。然而，金融市場的劇烈波動往往源自於**總體宏觀經濟數據相對於市場預期的非對稱落差 (Macroeconomic Surprises)**：
1. **強勢升息/通膨衝擊 (Hawkish Tightening Shock)**：當 CPI、非農就業 (NFP) 數據遠超市場共識時，市場立即預期央行將維持高利率或加速縮表，無風險利率與折現率飆升，引發高估值成長股與高 Beta 標的劇烈估值壓縮 (Multiple Compression)。
2. **衰退/停滯性萎縮衝擊 (Recessionary Contraction Shock)**：當 GDP 意外滑落、殖利率曲線劇烈倒掛 (10Y2Y Spread Inversion) 或就業斷崖式降溫時，企業獲利預期下修引發基本面踩踏。

**M8 動態宏觀經濟驚奇指數與流動性傳導乘數 (Macro Surprise Index & Liquidity Beta Dampener)** 建立了在線宏觀數據衝擊即時響應引擎：
- **標準化經濟驚奇分數 (Z-Score)**：即時對照 FRED 發布值與基準預期差，消除不同宏觀量綱差異。
- **綜合宏觀驚奇指數 (MSI)**：以加權模型合成跨通膨、利率、就業、成長與殖利率利差的單一連續指數 $MSI \in [-3.5, +3.5]$。
- **四級宏觀衝擊狀態機**：劃分 NORMAL、MODERATE_SURPRISE、HAWKISH_TIGHTENING_SHOCK 與 RECESSIONARY_SHOCK 四大狀態。
- **流動性 Beta 阻尼乘數 ($M_{\beta}$)**：即時下調投組容許之目標市場 Beta（從 1.0x 阻尼壓縮至最低 0.40x~0.50x）。
- **閉環防禦現金擴增**：與 D1 投組自適應智慧中樞直接閉環，在極端宏觀衝擊期間自動拉升 $+10\% \sim +15\%$ 防禦性現金儲備。

---

## 2. 數學模型與演算法原理 (Mathematical Formulation)

### 2.1 標準化指標驚奇分數 (Standardized Indicator Surprise)

對於第 $k$ 項宏觀經濟指標，令其最新發布值為 $A_k$、市場共識預期為 $E_k$，滾動標準差為 $\sigma_k$。定義標準化驚奇差 $z_k$：

$$z_k = \frac{A_k - E_k}{\sigma_k}$$

| 指標代碼 | 指標名稱 | 預設權重 $w_k$ | 典型標準差 $\sigma_k$ | 衝擊傳導方向 |
| :--- | :--- | :---: | :---: | :--- |
| `CPI` | 消費者物價指數 (YoY) | 0.30 | 0.35% | 正向超預期 $\to$ 鷹派緊縮衝擊 ($+z$) |
| `FEDFUNDS` | 聯邦基金有效利率 | 0.25 | 0.50% | 正向超預期 $\to$ 流動性收縮衝擊 ($+z$) |
| `NFP` | 非農就業新增人數 (千人) | 0.20 | 45.0k | 顯著過熱 $\to$ 薪資通膨螺旋 ($+z$)；驟降 $\to$ 衰退 |
| `GDP` | 實質 GDP 年化季增率 | 0.15 | 0.80% | 驟降負值 $\to$ 衰退衝擊 ($-z$) |
| `10Y2Y_Spread` | 10年與2年期美債殖利率利差 | 0.10 | 0.30% | 嚴重負值 (倒掛) $\to$ 經濟萎縮預警 (反向傳導) |

### 2.2 綜合宏觀驚奇指數 (Composite Macro Surprise Index, MSI)

合成跨維度綜合宏觀驚奇指數 $MSI$：

$$MSI = \frac{\sum_{k} w_k \cdot z_k^{\text{effective}}}{\sum_{k} w_k}, \quad MSI \in [-3.5, +3.5]$$

其中針對反向指標（如殖利率利差倒掛），$z_k^{\text{effective}} = -z_k$。

### 2.3 四級衝擊狀態機 (Macro Shock State Machine)

設衝擊門檻為 $\theta_{\text{shock}} = 1.50$，溫和警戒門檻為 $\theta_{\text{mod}} = 0.75$：

```mermaid
stateDiagram-v2
    [*] --> CheckMSI
    CheckMSI --> NORMAL: |MSI| < 0.75
    CheckMSI --> MODERATE_SURPRISE: 0.75 <= |MSI| < 1.50
    CheckMSI --> HAWKISH_TIGHTENING_SHOCK: MSI >= 1.50
    CheckMSI --> RECESSIONARY_SHOCK: MSI <= -1.50

    NORMAL: M_beta = 1.0x, Extra Cash = 0%
    MODERATE_SURPRISE: M_beta = 0.80x~0.90x, Extra Cash = +3%~+6%
    HAWKISH_TIGHTENING_SHOCK: M_beta = 0.50x~0.70x, Extra Cash = +10%~+15%
    RECESSIONARY_SHOCK: M_beta = 0.40x~0.65x, Extra Cash = +12%~+15%
```

| 狀態等級 (`regime_shock_level`) | 判定條件 | 流動性 Beta 乘數 $M_{\beta}$ | 防禦現金擴增 $\Delta \text{Cash}$ | 系統風控策略 |
| :--- | :--- | :---: | :---: | :--- |
| **`NORMAL`** | $|MSI| < 0.75$ | $1.00\times$ | $0.0\%$ | 數據處於預期區間內，維持標準投組配置。 |
| **`MODERATE_SURPRISE`** | $0.75 \le |MSI| < 1.50$ | $0.80\times \sim 0.90\times$ | $+3.0\% \sim +6.0\%$ | 溫和偏離預期，預防性微幅阻尼高 Beta 部位。 |
| **`HAWKISH_TIGHTENING_SHOCK`** | $MSI \ge 1.50$ | $0.50\times \sim 0.70\times$ | $+10.0\% \sim +15.0\%$ | 通膨與利率重度超預期，剛性削峰高 Beta 科技資產。 |
| **`RECESSIONARY_SHOCK`** | $MSI \le -1.50$ | $0.40\times \sim 0.65\times$ | $+12.0\% \sim +15.0\%$ | 成長失速與利差倒掛，大幅轉入防守現金避險。 |

### 2.4 Beta 阻尼調降與投組聯動 (Beta Dampening Closed-Loop)

當 M8 阻尼器啟動時，投組目標 Beta 調節為：

$$\text{TargetBeta}_{\text{adjusted}} = \max\Big(0.20, \; \min\big(1.80, \; \text{TargetBeta}_{\text{base}} \times M_{\beta}\big)\Big)$$

同時向 D1 投組自適應智慧中樞注入 $\Delta \text{Cash}$：

$$\text{SuggestedCash}_{\text{final}} = \min(0.90, \; \text{BaseCash} + \text{ExtraSpilloverCash} + \Delta \text{Cash}_{\text{macro}})$$

---

## 3. 架構整合與交互數據流 (Architectural Integration Flow)

```mermaid
sequenceDiagram
    autonumber
    participant FRED as FRED API / FredService
    participant M8 as MacroSurpriseService
    participant D1 as PortfolioAdaptiveIntelligenceService (D1)
    participant M2 as TickerUniverseService (M2)
    participant E1 as SmartOrderRoutingService (E1)

    FRED->>M8: 獲取最新 CPI, FedFunds, NFP, GDP, 10Y2Y 利差
    M8->>M8: 計算各指標 Z-score 與綜合 MSI 指數 (+2.10)
    Note over M8: 判定為 HAWKISH_TIGHTENING_SHOCK<br/>(Beta Multiplier = 0.60x, Extra Cash = +12%)
    D1->>M8: 查詢宏觀驚奇評估與現金擴增比例
    M8-->>D1: 回傳 extra_macro_cash = +0.12 (12%)
    D1->>D1: 投組目標現金比例拉升至 32% (Base 20% + Macro 12%)
    M2->>M8: 查詢流動性 Beta 阻尼乘數
    M2->>M2: 將目標 Beta 從 1.10 壓縮至 0.66 (1.10 * 0.60x)
    D1->>E1: 產生防禦性再平衡與減倉拆單排程
```

---

## 4. API 規格與請求範例 (RESTful API Specification)

### 4.1 端點資訊
- **URL**：`POST /api/v1/adaptive-intelligence/macro/surprise`
- **權限**：需通過認證使用者（自動解析租戶或 owner_id）

### 4.2 請求酬載範例 (Request Payload)
支援可選自訂指標覆寫，便於壓測或情境模擬：
```json
{
  "custom_indicators": {
    "CPI": {
      "actual": 4.1,
      "expected": 3.0,
      "std": 0.35
    },
    "FEDFUNDS": {
      "actual": 5.6,
      "expected": 4.5,
      "std": 0.50
    }
  }
}
```

### 4.3 回應範例 (Response Payload)
```json
{
  "macro_surprise_index": 2.14,
  "regime_shock_level": "HAWKISH_TIGHTENING_SHOCK",
  "liquidity_beta_multiplier": 0.625,
  "recommended_cash_adjustment_pct": 0.118,
  "is_dampener_active": true,
  "indicators": {
    "CPI": {
      "indicator": "CPI",
      "actual_value": 4.1,
      "expected_value": 3.0,
      "raw_surprise": 1.1,
      "rolling_std": 0.35,
      "standardized_surprise": 3.1429,
      "weight": 0.3,
      "impact_direction": "HAWKISH"
    },
    "FEDFUNDS": {
      "indicator": "FEDFUNDS",
      "actual_value": 5.6,
      "expected_value": 4.5,
      "raw_surprise": 1.1,
      "rolling_std": 0.5,
      "standardized_surprise": 2.2,
      "weight": 0.25,
      "impact_direction": "HAWKISH"
    }
  },
  "rationale": "Severe Hawkish Tightening Shock detected (MSI=2.14 >= 1.50). Aggressive inflation/rates surprise forces liquidity beta reduction (0.62x) and defensive cash expansion (+11.8%).",
  "evaluated_at": "2026-10-05T13:00:00Z"
}
```

---

## 5. 動態配置參數表 (Configuration Settings)

配置於 `config/settings_schema.yaml`，支援在線熱更新：

| 參數鍵值 | 類型 | 預設值 | 範圍 | 說明 |
| :--- | :---: | :---: | :---: | :--- |
| `macro_surprise_enabled` | bool | `true` | - | 是否啟用動態宏觀驚奇指數與流動性傳導乘數 |
| `macro_surprise_shock_threshold` | float | `1.50` | `[0.50, 3.00]` | 宏觀驚奇衝擊觸發門檻（Z-score 絕對值） |
| `macro_surprise_min_beta_multiplier` | float | `0.50` | `[0.20, 0.90]` | 流動性 Beta 阻尼最小乘數下限 |
| `macro_surprise_max_cash_adjustment` | float | `0.15` | `[0.02, 0.30]` | 宏觀驚奇最大防禦現金擴增比例（預設 0.15 即 +15%） |

---

## 6. 測試覆蓋與品質驗證 (Test Coverage)

測試套件位於 `tests/unit/services/test_macro_surprise_service.py`，涵蓋 7 項核心場景：
1. **常態宏觀環境測試 (`test_normal_macro_environment`)**：當數據符合預期時，MSI 接近 0，Beta 乘數維持 1.0x，現金零額外擴增。
2. **鷹派緊縮衝擊測試 (`test_hawkish_tightening_shock`)**：高通膨與升息預期觸發 `HAWKISH_TIGHTENING_SHOCK`，Beta 乘數壓縮至 0.50x~0.75x，現金擴增 $\ge 10\%$。
3. **衰退萎縮衝擊測試 (`test_recessionary_contraction_shock`)**：GDP 驟降、利差倒掛與就業轉冷觸發 `RECESSIONARY_SHOCK`，Beta 阻尼乘數壓縮至 0.40x~0.65x，現金擴增 $\ge 12\%$。
4. **溫和宏觀偏離測試 (`test_moderate_macro_surprise`)**：輕微偏離預期時觸發 `MODERATE_SURPRISE` 與平滑阻尼。
5. **配置開關停用測試 (`test_disabled_macro_surprise`)**：當 `macro_surprise_enabled=False` 時維持中性預設。
6. **D1 統一調度器閉環整合測試 (`test_d1_central_orchestrator_integration`)**：驗證 D1 診斷流程自動獲取宏觀現金擴增比率。
7. **RESTful API 整合測試 (`test_api_macro_surprise_endpoint`)**：驗證 FastAPI 端點輸出之結構正確性。

執行完整品質守衛確認：
```bash
bash scripts/pre_push_check.sh
```
確保全項回歸測試通過、Bandit 靜態安全掃描零弱點、Wiki 文件超連結零斷鏈。
