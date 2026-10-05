# 跨市場連鎖傳導與資產外溢分析 (Cross-Market Contagion & Inter-Asset Transmission, A7)

### 模組規格 (Module Specifications)
- **模組代號**：`A7`
- **所屬領域**：評議會智慧與跨資產宏觀傳導 (Council Swarm Intelligence & Cross-Asset Transmission)
- **核心實作**：`src/services/cross_market_contagion_service.py`
- **資料模型**：`src/api/v1/schemas/contagion_schemas.py`
- **關聯服務**：
  - [[專家反事實推理與情境壓力假設生成-Counterfactual-Reasoning|A6 專家反事實推理與情境壓力假設生成 (CounterfactualReasoningService)]]
  - [[跨專家交互辯論輪次動態終止與邊際資訊增益-Dynamic-Debate-Termination|A5 評議會辯論動態終止與邊際增益 (DynamicDebateTerminationService)]]
  - [[專家意見歧異度與群體思維盲區熵值警戒-Council-Diversity-Entropy|A4 評議會多樣性熵值與群體思維守衛 (CouncilDiversityEntropyService)]]
  - [[評議會辯論歷史向量檢索與決策歸因知識庫-Council-Debate-Memory|A3 評議會辯論記憶知識庫 (CouncilDebateMemoryService)]]
  - [[在線認知盲區偵測與自動反省校準-Cognitive-Blindspot-Detector|A2 在線認知盲區偵測 (CognitiveBlindspotService)]]
  - [[自適應評議會元學習閉環-Adaptive-Council-Meta-Learning|A1 自適應評議會元學習 (AdaptiveCouncilMetaLearningService)]]
  - [[跨資產波動率外溢預警-Cross-Asset-Volatility-Spillover|S2 跨資產波動率外溢預警 (CrossAssetVolatilitySpilloverService)]]
- **API 路由**：`src/api/v1/endpoints/council.py` (`POST /api/v1/council/contagion/assess`)
- **配置架構**：`config/settings_schema.yaml` (`council_contagion_enabled`, `council_contagion_risk_threshold`, `council_contagion_lookback_days`)

---

## 1. 核心理念與設計背景 (Design Philosophy & Motivation)

現代金融市場高度連通，個股或特定板塊的微觀基本面難以獨立於全球宏觀資產波動。當評議會（Council）專家代理人就個股形成看多或看空結論時，若忽略了債券殖利率、美元流動性、原油大宗商品與信用利差的跨市場傳導，將面臨嚴重的外溢風險盲區。例如：
- **美債殖利率跳升**：長端折現率上修，使高估值科技龍頭遭遇劇烈估值壓縮（Multiple Compression）。
- **美元指數 (DXY) 走強**：緊縮離岸流動性，引發全球套利交易（Carry Trade）平倉踩踏，衝擊跨國企業海外換匯獲利。
- **原油大宗商品暴漲**：激化通膨預期，直接擠壓非能源下游製造與民生消費品之營運利潤率。
- **信用利差與 VIX 飆升**：觸發風險平價（Risk Parity）與量化 CTA 基金無差別減倉，流動性瞬間凍結。

**A7 跨市場連鎖傳導與資產外溢分析 (Cross-Market Contagion & Inter-Asset Transmission Engine)** 在評議會裁決環節建立宏觀外溢防線：
1. **四維傳導渠道建模**：覆蓋利率（Rates）、匯率與流動性（FX/Liquidity）、大宗能源（Commodities）、信用與波動度（Credit/Volatility）。
2. **板塊自適應敏感度矩陣 (Sector Sensitivity Matrix)**：依據標的之產業特徵（科技、能源、金融、循環消費等）精確計算衝擊係數與預期價格擾動。
3. **市場體制與動態避險覆蓋 (Regime & Hedging Overlays)**：將市場分類為 `BENIGN`、`DIVERGENT`、`ACUTE_SPILLOVER`、`SYSTEMIC_CONTAGION`，並即時產出可執行的機構級對沖配置方案。

---

## 2. 架構與跨市場傳導機制 (Architecture & Transmission Mechanisms)

```mermaid
flowchart TD
    Signals["宏觀跨市場跳動輸入<br/>(US10Y, DXY, BRENT, VIX)"] --> Engine["A7 跨市場連鎖傳導引擎<br/>(CrossMarketContagionService)"]
    Target["待評估標的與板塊<br/>(Symbol, Sector)"] --> Engine

    Engine --> Matrix["板塊敏感度係數矩陣 (Sensitivities)"]
    Matrix --> C1["利率曲線渠道 (RATES_YIELD_CURVE)"]
    Matrix --> C2["外匯流動性渠道 (FX_LIQUIDITY)"]
    Matrix --> C3["大宗原物料渠道 (COMMODITIES_ENERGY)"]
    Matrix --> C4["信用與波動渠道 (CREDIT_VOLATILITY)"]

    C1 --> Aggregate["加權綜合外溢風險評分 (0.0 ~ 1.0)"]
    C2 --> Aggregate
    C3 --> Aggregate
    C4 --> Aggregate

    Aggregate --> Regime{"市場傳染體制 (Regime)"}
    Regime -- "< 0.35" --> Benign["BENIGN (傳導平穩)"]
    Regime -- "0.35 ~ 0.59" --> Divergent["DIVERGENT (區域分歧)"]
    Regime -- "0.60 ~ 0.79" --> Acute["ACUTE_SPILLOVER (顯著外溢)"]
    Regime -- ">= 0.80" --> Systemic["SYSTEMIC_CONTAGION (系統性傳染)"]

    Acute --> Hedging["合成 CIO 動態避險覆蓋方案<br/>(TLT 對沖, DXY 買權, 能源領口, 現金保護)"]
    Systemic --> Hedging
    Benign --> Card["合成 Markdown Contagion Card"]
    Divergent --> Card
    Hedging --> Card
    Card --> Deliberation["注入評議會審查紀要與終審報告"]
```

### 2.1 四大傳導渠道詳細定義 (Four Transmission Channels)

| 傳導渠道 (`channel`) | 代表性市場指標 | 經濟學與微觀傳導機制 | 受衝擊最劇板塊 |
| :--- | :--- | :--- | :--- |
| **`RATES_YIELD_CURVE`** | US 10Y Yield, 10Y-2Y Spread | 殖利率急速陡峭，DCF 股權折現率攀升；銀行淨息差 (NIM) 波動。 | 科技股 (-0.85)、半導體 (-0.80) |
| **`FX_LIQUIDITY`** | 美元指數 (DXY), USD/JPY | 美元強勢緊縮離岸流動性，引發套利交易去槓桿平倉；海外營收換匯逆風。 | 半導體 (-0.70)、科技 (-0.65) |
| **`COMMODITIES_ENERGY`** | Brent / WTI 原油, 銅金比 | 油價飆漲推升二次通膨與運輸成本，壓抑終端消費毛利；上游開採受益。 | 循環消費 (-0.70)、能源 (+0.85) |
| **`CREDIT_VOLATILITY`** | VIX 指數, HY Credit Spread | 隱含波動跳升引發 Risk Parity 減倉；高收益債利差走擴抬高邊際再融資成本。 | 金融 (-0.85)、半導體 (-0.85) |

---

## 3. 資料架構與 API 介面 (Data Schemas & API Endpoints)

### 3.1 請求與回應結構 (`src/api/v1/schemas/contagion_schemas.py`)

```python
class ContagionAssessmentRequest(BaseModel):
    symbol: str = Field(..., description="標的代碼，例如 NVDA")
    sector: Optional[str] = Field("Technology", description="產業分類")
    macro_signals: Optional[Dict[str, float]] = Field(None, description="市場宏觀跳動幅度 (%)")
    custom_shocks: Optional[Dict[str, float]] = Field(None, description="自訂情境壓力幅度")

class ContagionAssessmentResponse(BaseModel):
    symbol: str
    sector: str
    overall_contagion_risk_score: float  # [0.0, 1.0]
    contagion_regime: str                # BENIGN, DIVERGENT, ACUTE_SPILLOVER, SYSTEMIC_CONTAGION
    channel_impacts: List[AssetSpilloverImpactSchema]
    recommended_hedging_overlays: List[str]
    markdown_contagion_card: str
    is_contagion_alert: bool
    assessed_at: str
```

### 3.2 評估端點範例 (`POST /api/v1/council/contagion/assess`)

```bash
curl -X POST "http://localhost:8000/api/v1/council/contagion/assess" \
  -H "Content-Type: application/json" \
  -d '{
    "symbol": "NVDA",
    "sector": "Semiconductors",
    "macro_signals": {"US10Y": 6.5, "DXY": 2.2, "BRENT": 5.8, "VIX": 18.5}
  }'
```

**輸出範例：**
```json
{
  "symbol": "NVDA",
  "sector": "Semiconductors",
  "overall_contagion_risk_score": 0.6975,
  "contagion_regime": "ACUTE_SPILLOVER",
  "channel_impacts": [
    {
      "channel": "RATES_YIELD_CURVE",
      "source_indicator": "US10Y (+6.5%)",
      "indicator_delta_pct": 6.5,
      "sensitivity_factor": -0.8,
      "estimated_price_impact_pct": -5.2,
      "transmission_mechanism": "長端美債殖利率跳升導致股權現金流折現率上修...",
      "risk_level": "HIGH"
    }
  ],
  "recommended_hedging_overlays": [
    "長端存續期對沖：建構 TLT/IEF 長期國債保護，或買入利率上限 (Cap) 選擇權。",
    "外匯流動性對沖：布局 DXY 多頭買權價差 (Call Spread) 或建立美元/日圓雙向領口防禦。"
  ],
  "is_contagion_alert": true
}
```

---

## 4. 動態參數熱更新 (`config/settings_schema.yaml`)

| 參數鍵值 (`key`) | 型別 | 預設值 | 範圍 | 說明 |
| :--- | :---: | :---: | :---: | :--- |
| `council_contagion_enabled` | `bool` | `true` | - | 是否啟用跨市場連鎖傳導與資產外溢分析 (A7)。 |
| `council_contagion_risk_threshold` | `float` | `0.65` | `0.10 ~ 0.95` | 跨市場外溢綜合風險評分告警臨界值；超過時觸發宏觀避險通知。 |
| `council_contagion_lookback_days` | `int` | `30` | `5 ~ 180` | 計算資產動態跨市場相關性所採用之歷史交易日長度。 |

---

## 5. 測試覆蓋與品質守衛 (Verification & Quality Gate)

A7 跨市場傳導引擎納入本地端嚴格品質守衛套件：
- **單元與整合測試**：`tests/unit/services/test_cross_market_contagion_service.py` (7/7 通過，涵蓋科技/能源/金融板塊敏感度、極端衝擊預警、在線熱更新停用與 API 端點驗證)。
- **設定綱要檢驗**：`tests/unit/config/test_settings_schema.py` (31/31 通過)。
- **靜態安全掃描**：Bandit SAST 0 漏洞。
- **Wiki 鏈結完整性**：扁平化雙括號語法 0 斷鏈。
