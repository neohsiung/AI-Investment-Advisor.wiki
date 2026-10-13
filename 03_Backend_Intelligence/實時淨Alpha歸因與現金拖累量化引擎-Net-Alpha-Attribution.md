# 實時淨 Alpha 歸因與現金拖累量化引擎 (Net Alpha & Cash Drag Attribution Engine)

## 1. 核心定位與設計理念

本系統的核心財務目標為：**扣除 AI 模型調用費用與 SaaS 訂閱成本後，年化報酬率實質打贏大盤標普 500 (SPY) +10%**。

在實盤運作中，投資者最常面臨兩大核心困惑：
1. **「扣除模型與營運成本後，我們真正跑贏大盤多少？」**（淨 Alpha 財務閉環）。
2. **「目前帳戶持有高比例現金，究竟是合規的風險防守，還是喪失了潛在的機會成本？」**（現金拖累 vs 防守價值）。

`NetAlphaAttributionService` 建立了高精度的數理計算模型，盤中與收盤後動態追蹤淨 Alpha、營運成本折損率，並量化現金機會成本（Cash Drag）與下行保護價值（Downside Saved）。

---

## 2. 數理模型與歸因公式

```mermaid
flowchart TD
    PORT["投組總權益 E_t 與 本金 E_0"] --> RET["投組累積報酬率 R_port"]
    MKT["MarketDataService (SPY 行情)"] --> SPY_RET["大盤基準報酬率 R_SPY"]
    RET & SPY_RET --> GROSS["毛超額報酬 Gross Alpha = R_port - R_SPY"]
    
    TOKEN["TokenLoggerService (LLM 花費)"] --> COSTS["營運與 AI 調用成本總計"]
    SUB["SaaS / 訂閱月費預設攤提"] --> COSTS
    COSTS --> DRAG["成本折損比率 Cost Drag = Costs / E_0"]
    
    GROSS & DRAG --> NET_ALPHA["實時淨 Alpha = Gross Alpha - Cost Drag"]
    NET_ALPHA --> TARGET_EVAL["年化超額目標檢驗 Target +10% Gap"]
    
    CASH["可用現金 C_t"] --> CASH_ANALYSIS["現金拖累 vs 防守價值精算"]
    CASH_ANALYSIS --> DRAG_CALC["Cash Drag (機會成本) = C_idle * (R_contenders - R_f)"]
    CASH_ANALYSIS --> PUT_CALC["Cash Put Value (防守價值) = C_t * |R_SPY| (當 SPY < 0)"]
    DRAG_CALC & PUT_CALC --> RATING["五級現金健康度評級"]
```

### A. 實時淨 Alpha (Net Alpha)
$$\text{Gross Alpha} = R_{\text{portfolio}} - R_{\text{SPY}}$$
$$\text{Cost Drag} = \frac{\text{LLM Costs} + \text{SaaS Costs}}{E_0}$$
$$\text{Net Alpha} = \text{Gross Alpha} - \text{Cost Drag}$$
$$\text{Annualized Net Alpha} = \text{Net Alpha} \times \left( \frac{365}{\text{Lookback Days}} \right)$$
$$\text{Target Gap} = \text{Annualized Net Alpha} - 10.0\%$$

### B. 現金機會成本 (Cash Drag)
若帳戶持有超過 20% 剛性防守儲備的閒置資金 $C_{\text{idle}}$，其未投入候選池強勢龍頭標的所產生的機會成本折損為：
$$\text{Cash Drag (USD)} = C_{\text{idle}} \times \max\left(0, R_{\text{contenders}} - R_f\right)$$
其中 $R_{\text{contenders}}$ 為候選池 Contenders 標的同期平均報酬率，$R_f$ 為美國 3 個月國庫券無風險利率。

### C. 現金下行防守保護價值 (Cash Put Value)
當市場回檔下跌時（$R_{\text{SPY}} < 0$），持有現金成功規避了市場貝塔下殺：
$$\text{Downside Saved (USD)} = C_t \times |R_{\text{SPY}}|$$

---

## 3. 現金健康度五級動態評級

| 評級代碼 | 觸發條件 | 意涵與後續行動 |
| :--- | :--- | :--- |
| `HEALTHY_DEPLOYED` | 現金比率 $\le 25\%$ | 現金維持於健康防守底線，資本運用效率極佳。 |
| `OPTIMAL_DEFENSE` | 大盤回檔且 $\text{Downside Saved} \ge \text{Cash Drag}$ | 市場下殺避險中，防守價值顯著高於機會成本。 |
| `BALANCED_DEPLOYING` | 盤中活躍階梯限價掛單待命中 | 資金正透過主力支撐階梯限價單被動折價吸籌中。 |
| `EXCESS_DRAG_WARNING` | 現金 $> 40\%$ 且候選股強勢上漲 | 存在嚴重機會成本拖累，建議下發 `/dipbuy run` 加速建倉。 |

---

## 4. 0-LLM 秒級指令介面

系統註冊 0-LLM 指令 `/alpha`（別名 `/netalpha`, `/cashdrag`, `/歸因`, `/淨額`, `/成本歸因`）：
* `/alpha`：預設檢視 30 天期淨 Alpha 與現金拖累戰報。
* `/alpha 7`：檢視近 7 天短線歸因。
* `/alpha ytd`：檢視今年以來 (YTD) 累計超額與財務目標差距。

---

## 5. 相關文檔與相依
* [[主力支撐階梯限價吸籌引擎-Staggered-Limit-Buying]]
* [[標的池動能剪枝與換血機制-Universe-Momentum-Pruning]]
* [[統一中央風控閘門與自適應熔斷架構-Unified-Risk-Gateway]]
* [[推理成本收益門檻閘門-Inference-Hurdle-Gate]]
