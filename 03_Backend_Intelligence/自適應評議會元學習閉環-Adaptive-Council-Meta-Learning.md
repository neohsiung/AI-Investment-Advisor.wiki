# 自適應評議會元學習閉環 (Adaptive Council Meta-Learning Loop - A1)

> **版本狀態**: v9.8 Production Ready  
> **模組路徑**: `src/services/adaptive_council_meta_learning_service.py`, `src/services/council_service.py`  
> **端點路由**: `/api/v1/council/meta-learning/*`  
> **前置整合**: D1 投組五維健康雷達、O1 貝氏 HMM 動態體制、O2 EVT 極值理論尾部黑天鵝預警

---

## 1. 架構概述與設計動機

在傳統的多 Agent 投資評議會架構中，專家角色（宏觀、動量、基本面、估值、風控等）常使用固定不變的權重進行決策與綜合裁決。然而，金融市場具有高度非平穩性（Non-stationarity）與體制突變性（Regime Shifts）：
1. **體制錯配**: 在低波牛市（BULL_LOW_VOL）中過度依賴防禦性風控可能導致嚴重踏空；而在黑天鵝暴跌（CRITICAL_BLACK_SWAN）中過度信任動量策略則會造成致命回撤。
2. **缺乏事後反饋閉環**: Agent 過往的預測勝率若無法在線反饋至未來決策權重，系統便無法隨市場演化自我進化。

**自適應評議會元學習閉環 (A1 Engine)** 將 D1 五維健康總分、O1 貝氏 HMM 隱馬爾可夫體制與 O2 EVT 極值黑天鵝預警剛性注入評議會作為**前置先驗 (`prior_context`)**，並追蹤各專家在歷史結算事件中的 Alpha 貢獻與滾動勝率，動態校準其投票影響力 (`meta_weights`)。在黑天鵝警戒觸發時，賦予 Risk Agent 一票否決權 (`veto_power`)。

```mermaid
sequenceDiagram
    autonumber
    participant D1 as D1/O1/O2 (Health & EVT)
    participant A1 as A1 Meta-Learning Service
    participant DB as Decision Outcomes DB
    participant CS as Council Service
    participant Agents as Council Debate Agents
    participant CIO as CIO Consensus

    D1->>A1: 即時體制 (O1) + EVT尾部告警 (O2) + 健康總分 (D1)
    DB->>A1: 歷史結算決策 (realized_return, alpha)
    Note over A1: 1. Laplace 平滑計算滾動勝率<br/>2. 貝氏元權重校準<br/>3. 黑天鵝否決權判定
    A1->>CS: 注入 AdaptiveCouncilContext
    CS->>Agents: 廣播先驗指引 (Regime, EVT, Meta-Weights)
    Agents->>CIO: 各專家立論與加權決策依據
    Note over CIO: 依動態元權重與體制規則達成最終共識
    CIO-->>CS: 產出裁決與防禦配置
```

---

## 2. 核心數學原理與演算法

### 2.1 拉普拉斯平滑滾動勝率 (Laplace Smoothed Win Rate)

為避免冷啟動或小樣本期間少數幾次預測造成權重極端偏誤，A1 採用拉普拉斯平滑（Laplace / Lidstone Smoothing）估計各專家的滾動勝率 $\hat{w}_i$：

$$
\hat{w}_i = \frac{Hits_i + 1}{N_i + 2}
$$

- 當 $N_i = 0$ 時，$\hat{w}_i = 0.50$（回歸中性無偏先驗）。
- 隨著結算樣本數 $N_i$ 增加，$\hat{w}_i$ 平滑收斂至經驗真實命中率。
- 命中判定標準：
  - 多頭訊號 (BUY/BULLISH): $\alpha_i > 0$ 或實際超額報酬 $> 1\%$
  - 空頭/防禦訊號 (SELL/BEARISH/DEFENSIVE): $\alpha_i < 0$ 或下行風險迴避成功

### 2.2 體制條件下的貝氏元權重校準 (Bayesian Meta-Weights Calibration)

系統首先根據 O1 貝氏 HMM 即時體制選取基礎先驗權重矩陣 $Prior_i(\text{regime})$：

| 專家角色 | BULL_LOW_VOL | SIDEWAYS / NEUTRAL | BEAR_HIGH_VOL | CRITICAL_BLACK_SWAN |
| :--- | :---: | :---: | :---: | :---: |
| **Technical** | 28% | 15% | 10% | 7% |
| **Sentiment** | 20% | 10% | 8% | 5% |
| **Fundamental** | 20% | 25% | 20% | 15% |
| **Valuation** | 12% | 25% | 22% | 18% |
| **Risk** | 20% | 25% | 40% | **55% (Veto)** |

結合歷史表現進行貝氏後驗微調：

$$
Score_i = Prior_i(\text{regime}) \times \left(1 + 0.6 \times (\hat{w}_i - 0.5)\right) \times \exp(\bar{\alpha}_i)
$$

$$
W_i = \frac{Score_i}{\sum_{k} Score_k}
$$

- 若專家勝率 $> 50\%$ 且貢獻正 Alpha，其權重獲動態放大；反之則被抑制。
- 權重總和嚴格歸一化保持 $\sum_i W_i = 1.0$。

### 2.3 EVT 黑天鵝極值尾部一票否決權 (Black Swan Veto Authority)

當 O2 極值理論黑天鵝警報為 `WARNING` 或 `CRITICAL`（例如 99.9% 閉式解損失超過閾值或肥尾倍數 $> 1.3\times$）時：
1. 立即切換為 `CRITICAL_BLACK_SWAN` 體制。
2. **Risk Agent 權重強制釘錨在 $\ge 50\%$**。
3. 評議會激活一票否決權機制 (`veto_power_active = True`)，任何在黑天鵝期間未經風控認可的激進做多提案均被自動阻斷。

---

## 3. 系統整合點

### 3.1 評議會管線注入 (`CouncilService`)
在標準議程 (`_run_standard_session`) 與辯論邏輯 (`_run_debate_logic`) 中：
- `debate_context` 注入 `adaptive_prior_context` 與 `regime`。
- `final_context` (CIO) 注入 `adaptive_prior_context` 與 `meta_weights`。
- 會議結果包含結構化 `adaptive_context` 供前端戰情室與可解釋性面板渲染。

### 3.2 系統設定登錄 (`config/settings_schema.yaml`)
- `adaptive_council_meta_learning_enabled`: 自適應評議會元學習閉環總開關（預設 `true`）。
- `meta_learning_smoothing_kappa`: 專家勝率平滑因子（預設 `10.0`）。
- `meta_learning_black_swan_risk_veto`: 黑天鵝 Risk Agent 一票否決權開關（預設 `true`）。

---

## 4. API 規格與端點

| 方法 | 路徑 | 描述 |
| :--- | :--- | :--- |
| `GET` | `/api/v1/council/meta-learning/status` | 取得當前 HMM 體制、EVT 尾部指標、專家動態權重與注入文字 |
| `GET` | `/api/v1/council/meta-learning/attributions` | 取得各專家歷史決策次數、命中次數、滾動勝率與 Alpha 貢獻 |
| `POST` | `/api/v1/council/meta-learning/calibrate` | 觸發在線動態權重校準並回傳最新自適應上下文 |

---

## 5. 驗證與測試覆蓋

- **單元測試**: `tests/unit/services/test_adaptive_council_meta_learning.py` (7 項專用測試)
  - 基礎先驗矩陣歸一化驗證
  - 空歷史拉普拉斯平滑基準驗證
  - 歷史決策結算與 Alpha 權重激勵驗證
  - 黑天鵝 Risk 一票否決權（權重 $\ge 50\%$）驗證
  - 結構化 Context 與 Prompt 生成驗證
  - FastAPI 3 大端點整合測試
- **整合迴歸測試**: `tests/unit/services/test_council_service.py` (9 項測試全數通過)
- **守衛檢驗**: 通過 `./scripts/pre_push_check.sh` 4 關檢驗 (338 項測試) 與前端 `vitest` (35 項測試)。
