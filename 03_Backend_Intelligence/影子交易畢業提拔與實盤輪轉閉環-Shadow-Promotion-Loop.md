# 影子交易畢業提拔與實盤輪轉閉環 (Shadow-to-Live Automated Promotion Loop) 🔄

### 版本紀錄 (Version History)
| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-10-04 | v9.10 | **Shadow-to-Live Automated Promotion Loop (P5)**: 實裝外圍影子交易資產畢業提拔與實盤輪轉閉環服務 (`ShadowPromotionOrchestrator`)；打通 P2 影子紙上帳本 (`ShadowLedgerService`)、M3 非線性換庫機會成本門檻 (`OpportunityCostService`)、M3 Alpha 鈍化衰減服務 (`AlphaDecayService`)、E1 智能訂單路由 (`SmartOrderRoutingService`) 與 P3 雙向推播戰情中心 (`ActionableAlertHubService`)；依投組持倉容量與可用資金動態判定直接開倉 (`DIRECT_PROMOTION`) 或利差置換輪轉 (`CAPITAL_ROTATION`)；保護鎖定標的 (Pinned Immunity) 並懲罰衰減死資本；產生 E1 SOR TWAP/VWAP 拆單排程並推播雙向戰情卡 (Telegram / Slack Actionable Alert)；暴露 `/api/v1/ticker-universe/shadow/promotions` RESTful API。 | Antigravity |

---

## 1. 架構背景與設計願景 (Context & Objectives)

在傳統量化架構中，紙上模擬跟單軌道（P2 `ShadowLedgerService`）在候選標的考核合格後（`status='QUALIFIED'`），往往僅將其資料庫標記改為活躍自選股 (`status='active'`) 並發送單向通知。然而，這種「孤立提拔」在真實資產管理與對沖基金運作中存在致命缺陷：

1. **資本容量剛性約束 (Portfolio Capacity Constraints)**:
   實盤投資組合的總資產與持倉檔數有嚴格上限（如最多 8~10 檔、單檔上限 20%）。若不建立置換淘汰機制，合格標的將因滿倉無法開倉，或者直接導致過度分散與超額槓桿。
2. **死資本拖累效應 (Dead Capital Attrition)**:
   既有持倉部位可能已進入「橫盤鈍化」或跌破生命線均線（持倉天數超過 20 天且 Alpha 停滯）。若無主動汰弱換強機制，資金將被鎖定在低效部位中，錯失影子軌道中高動能新星的黃金進場窗口。
3. **微幅利差過度換手 (Friction Attrition & Fee Churn)**:
   若隨意置換，兩腿交易的摩擦成本（雙向滑價與券商手續費）將侵蝕收益。置換決策必須滿足**非線性機會成本門檻 (Hurdle Rate)**，只有當影子標的的預期淨利差顯著超越兩腿往返摩擦時，才准許放行置換。
4. **流動性感知執行斷層 (Execution Disconnect)**:
   輪轉置換若一次性以市價單對敲，極易引發市場衝擊與滑價。必須無縫產生 E1 SOR（TWAP/VWAP 流動性感知拆單）排程，並透過 P3 雙向戰情卡提供「一鍵輪轉」或「自動置換」的閉環行控。

**P5 模組 (Shadow-to-Live Automated Promotion Loop)** 徹底打通外圍影子池、非線性換庫機會成本、持倉 Alpha 衰減與智能訂單路由，構建全自主的資本再配置閉環。

```mermaid
flowchart TD
    subgraph P2 ["P2 影子驗證軌道 (Shadow Ledger)"]
        SHADOW["候選標的 7-14 天虛擬跟單考核<br/>(MTM 盯市 / 回撤 <= 5% / 主力成本未破)"]
        QUAL["考核達標<br/>status = 'QUALIFIED'"]
        SHADOW -->|考試合格| QUAL
    end

    subgraph P5 ["P5 畢業提拔與輪轉調度器 (ShadowPromotionOrchestrator)"]
        CAP{"投組容量與現金檢查<br/>Holdings < Max & Cash >= Target?"}
        QUAL --> CAP
        
        DIRECT["直接提拔開倉<br/>ACTION = DIRECT_PROMOTION"]
        CAP -->|容量充足 & 現金充沛| DIRECT
        
        ROT["評估換庫置換<br/>ACTION = CAPITAL_ROTATION"]
        CAP -->|持倉已滿或資金吃緊| ROT
        
        subgraph M3 ["M3 機會成本與 Alpha 鈍化評估"]
            SCAN["掃描現有實盤持倉 (排除 Pinned 鎖定)"]
            DECAY["AlphaDecayService<br/>計算持有天數與鈍化因子 (DecayFactor)"]
            OPP["OpportunityCostService<br/>非線性門檻 Hurdle = 2.5 * Friction + 1.0%"]
            SCAN --> DECAY --> OPP
        end
        ROT --> M3
        
        DECIDE{"利差是否跨過門檻？<br/>Net Edge >= Hurdle + MinEdge"}
        M3 --> DECIDE
        
        BLOCK["抑制換手維持現狀<br/>ACTION = BLOCKED_BY_HURDLE"]
        DECIDE -->|否: 現有持倉動能仍強| BLOCK
        
        PLAN["生成輪轉方案<br/>淘汰鈍化持倉 ⇄ 接納影子標的"]
        DECIDE -->|是: 突破門檻| PLAN
    end

    subgraph E1P3 ["E1 智能路由與 P3 雙向戰情卡"]
        SOR["E1 SOR Slicing Plans<br/>SELL 鈍化持倉 + BUY 影子標的"]
        ALERT["P3 Actionable Alert Hub<br/>Telegram / Slack 一鍵輪轉換庫按鈕"]
        DIRECT --> SOR
        PLAN --> SOR
        SOR --> ALERT
        ALERT -->|手動點擊或自動輪轉| EXEC["執行實盤置換與券商下單"]
    end
```

---

## 2. 核心數學模型與判定準則 (Mathematical Formulation)

### 2.1 雙向交易摩擦阻尼 ($F_{\text{roundtrip}}$)
置換交易包含「賣出既有部位」與「買入影子標的」兩腿，其往返交易總摩擦成本定義為：
$$F_{\text{roundtrip}} = 2 \times (\text{slippage\_pct} + \text{commission\_pct})$$
在預設基準參數下（單腿滑價 $0.10\%$、佣金 $0.05\%$）：
$$F_{\text{roundtrip}} = 2 \times (0.0010 + 0.0005) = 0.0030 \quad (0.30\%)$$

### 2.2 非線性機會成本門檻 (Non-Linear Hurdle Rate)
為避免資本在微幅利差中無謂頻繁換手，置換門檻施加非線性倍數阻尼與基本超越率：
$$\text{Hurdle} = (\text{Multiplier} \times F_{\text{roundtrip}}) + \text{HurdleRate}$$
系統預設 $\text{Multiplier} = 2.5$、$\text{HurdleRate} = 1.0\%$：
$$\text{Hurdle} = (2.5 \times 0.0030) + 0.010 = 0.0075 + 0.010 = 0.0175 \quad (1.75\%)$$

### 2.3 持倉 Alpha 鈍化衰減因子 ($\text{DecayFactor}$)
既有實盤持倉若持有時間過長且動能熄火，其有效信念分數應隨時間指數折減：
$$\text{DecayFactor} = \max\left(\text{Floor}, \exp\left(-\lambda \times (T_{\text{hold}} - T_{\text{start}})\right)\right)$$
- $T_{\text{start}} = 20$ 個交易日（寬限觀察期）。
- $\lambda = 0.035$（每 20 交易日減半）。
- $\text{Floor} = 0.40$（最低折減下限，防止暴跌至零）。
- **贏家複利豁免 (Compounding Winner Exemption)**: 價格穩居 20MA 上方且維持正超額報酬之中長期核心贏家，享有 $\text{DecayFactor} = 1.0$，堅定保護長線複利。

### 2.4 淨超額優勢判定 ($\Delta_{\text{net}}$)
影子候選標的的有效信念得分 $\text{Score}_{\text{cand}}$ 與鈍化持倉的折減信念得分 $\text{Score}_{\text{hold}} \times \text{DecayFactor}$ 之對比淨利差為：
$$\Delta_{\text{net}} = \text{Score}_{\text{cand}} - (\text{Score}_{\text{hold}} \times \text{DecayFactor}) - \text{Hurdle}$$
僅當 $\Delta_{\text{net}} \ge \text{shadow\_rotation\_min\_edge}$（預設 $1.5\%$）時，置換動作方可核准（`is_approved = True`）。

---

## 3. 動作決策狀態機 (Action Taxonomy)

| 動作類型 (`ActionType`) | 觸發條件 | 系統處置行為 |
| :--- | :--- | :--- |
| `DIRECT_PROMOTION` | 影子標的考試合格，且投組持倉數未達上限，且可用現金充沛 ($\ge \text{TargetCapital}$)。 | 無需淘汰任何持倉；直接畢業結案影子部位，晉升實盤活躍池，產生單腿 BUY SOR 拆單計劃。 |
| `CAPITAL_ROTATION` | 影子標的考試合格，但持倉已滿或資金不足；掃描持倉發現至少一檔非鎖定部位之換庫利差突破門檻 ($\Delta_{\text{net}} \ge \text{Hurdle}$)。 | 優先挑選 Alpha 鈍化持倉；產生雙腿 SELL + BUY SOR 拆單計劃；推播雙向戰情卡或依配置自動執行。 |
| `BLOCKED_BY_HURDLE` | 影子標的考試合格，但既有持倉均為強勢領導股（動能健康無鈍化），利差未能突破機會成本門檻。 | 抑制換手；維持既有持倉與影子部位，發送資訊性通知說明換手摩擦高於預期收益，防止磨損。 |
| `PENDING_QUALIFICATION`| 影子標的仍在 7~14 天觀察期內，各項指標正常推進中。 | 保持影子虛擬跟單追蹤，不發起實盤調度。 |
| `FAILED_EVICTION` | 影子標的發生致命違規（跌破主力成本防線、回撤 $> 7.5\%$、或逾期未獲利）。 | 影子部位標記淘汰 (`FAILED`)，自候選名單剔除，實盤資金全程零損失。 |

---

## 4. 系統互動與時序架構 (Sequence Diagram)

```mermaid
sequenceDiagram
    autonumber
    participant Sch as Celery Beat / API Trigger
    participant Orch as ShadowPromotionOrchestrator
    participant P2 as ShadowLedgerService
    participant M3 as OpportunityCost & AlphaDecay
    participant E1 as SmartOrderRoutingService
    participant P3 as ActionableAlertHubService
    participant User as Trader / Mobile Webhook

    Sch->>Orch: evaluate_promotions(user_id)
    Orch->>P2: list_positions(status='OPEN')
    P2-->>Orch: [Candidate Positions]
    
    loop 逐一審查影子標的
        Orch->>P2: evaluate_graduation(ticker)
        P2-->>Orch: GraduationResult (QUALIFIED)
        
        alt 投組有空位且現金充足
            Orch->>E1: generate_plan(BUY, candidate)
            E1-->>Orch: SlicingPlan (TWAP)
            Orch->>P3: dispatch_shadow_promotion_rotation_alert(DIRECT)
        else 投組額滿或現金不足
            Orch->>M3: 評估現有持倉 Alpha 鈍化與換庫機會成本
            M3-->>Orch: SwapDecision (approved=True, displaced='INTC')
            Orch->>E1: generate_plan(SELL, displaced) & generate_plan(BUY, candidate)
            E1-->>Orch: [SELL SlicingPlan, BUY SlicingPlan]
            Orch->>P3: dispatch_shadow_promotion_rotation_alert(ROTATION)
        end
    end
    
    P3-->>User: 戰情卡推播 (含 [一鍵換庫] / [暫緩] 按鈕)
    User->>P3: 點擊按鈕 (action=exec_rotation&buy=NVDA&sell=INTC)
    P3->>Orch: execute_promotion(candidate='NVDA', displaced='INTC')
    Orch->>P2: graduate_position('NVDA')
    Orch->>Orch: demote_displaced('INTC' -> candidate)
    Orch->>E1: 啟動子訂單分批撮合執行
    Orch-->>P3: 執行回報通知
    P3-->>User: 顯示已成功完成換庫置換
```

---

## 5. RESTful API 端點規範 (API Specifications)

### 5.1 查詢影子畢業提拔與輪轉方案 (`GET`)
- **路徑**: `GET /api/v1/ticker-universe/shadow/promotions`
- **權限**: 需帶有 Bearer Token 或用戶 Session
- **Query 參數**:
  - `auto_execute` (bool, default: false): 是否對符合條件且開啟自動輪轉之方案立即執行。
- **響應格式 (`200 OK`)**:
```json
{
  "status": "success",
  "data": [
    {
      "candidate_ticker": "NVDA",
      "action_type": "CAPITAL_ROTATION",
      "qualified": true,
      "candidate_metrics": {
        "evaluation_days": 10,
        "unrealized_pnl_pct": 12.5,
        "max_drawdown_pct": 2.1
      },
      "displaced_ticker": "INTC",
      "displaced_metrics": {
        "holding_days": 35,
        "has_decay": true,
        "decay_factor": 0.50,
        "unrealized_pnl_pct": -4.2
      },
      "raw_score_delta": 6.0,
      "net_opportunity_delta": 0.045,
      "hurdle": 0.0175,
      "roundtrip_friction": 0.003,
      "estimated_capital": 1500.0,
      "sor_plans": [
        {
          "symbol": "INTC",
          "action": "SELL",
          "strategy": "TWAP",
          "total_child_orders": 3,
          "estimated_amount_usd": 1500.0
        },
        {
          "symbol": "NVDA",
          "action": "BUY",
          "strategy": "TWAP",
          "total_child_orders": 3,
          "estimated_amount_usd": 1500.0
        }
      ],
      "rationale": "影子標的考核達標，且相較於現有持倉 INTC 具備顯著優勢（淨利差 +4.50% 超越機會成本門檻 1.75%）。持倉 INTC 已持有 35 天（持倉出現 Alpha 衰減鈍化，優先淘汰）。",
      "can_auto_execute": false,
      "status": "PENDING_APPROVAL"
    }
  ],
  "total_qualified": 1,
  "total_rotations": 1
}
```

### 5.2 執行指定影子標的提拔與換庫 (`POST`)
- **路徑**: `POST /api/v1/ticker-universe/shadow/promotions/execute`
- **請求格式 (`Body`)**:
```json
{
  "candidate_ticker": "NVDA",
  "displaced_ticker": "INTC",
  "auto_rebalance": true
}
```
- **響應格式 (`200 OK`)**:
```json
{
  "status": "success",
  "data": {
    "success": true,
    "action_type": "CAPITAL_ROTATION",
    "candidate_ticker": "NVDA",
    "displaced_ticker": "INTC",
    "graduated_position_id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
    "sor_execution_plans": [...],
    "alert_dispatched": true,
    "message": "Successfully promoted NVDA to live Active Universe. Rotated out INTC.",
    "timestamp": "2026-10-04T18:05:00Z"
  }
}
```

---

## 6. 設定項登錄規範 (`config/settings_schema.yaml`)

| 設定鍵值 (`Key`) | 型態 | 預設值 | 屬性 | 說明 |
| :--- | :--- | :--- | :--- | :--- |
| `shadow_auto_rotation_enabled` | bool | `false` | `danger: true` | 是否開啟無人值守自動換庫。開啟時，滿足門檻之置換將自動下單執行。 |
| `shadow_rotation_min_edge` | float | `0.015` | `min: 0.005, max: 0.10` | 影子標的換庫所需最低淨超額利差優勢（預設 1.5%）。 |
| `shadow_max_active_positions` | int | `10` | `min: 1, max: 50` | 投組實盤活躍持倉數量上限。超出上限必須觸發置換淘汰。 |

---

## 7. 驗證與回歸測試矩陣 (Testing Matrix)

本模組已全面通過四層安全守衛與單元測試矩陣檢驗：
1. **直接提拔開倉驗證 (`test_evaluate_promotions_direct_promotion_when_cash_ample`)**:
   驗證持倉未滿且現金充沛時，自動發起 `DIRECT_PROMOTION`，產生 BUY SOR 訂單且不影響任何現有持倉。
2. **鈍化持倉淘汰驗證 (`test_evaluate_promotions_capital_rotation_displaces_decaying_holding`)**:
   驗證持倉已滿時，優先偵測 `AlphaDecayAssessment.has_decay == True` 之停滯持倉，精算淨利差並產生 SELL + BUY 雙向排程。
3. **機會成本門檻阻斷驗證 (`test_evaluate_promotions_blocked_by_hurdle_when_no_weak_holding`)**:
   驗證現有持倉動能依然強勢時，微小利差被 `BLOCKED_BY_HURDLE` 攔截，落實換手抑制原則保護手續費。
4. **指定鎖定持倉豁免驗證 (`test_evaluate_promotions_skips_pinned_holdings`)**:
   驗證用戶標記 `is_pinned = True` 之長期核心持倉享有 100% 置換免疫權。
5. **雙向戰情卡與回調驗證 (`test_dispatch_shadow_promotion_rotation_alert`, `test_execute_action_exec_rotation`)**:
   驗證 Telegram / Slack 行控卡片之 Payload 結構與按鈕點擊後的後端執行閉環。
6. **API 端點回歸驗證 (`test_get_shadow_promotions_endpoint`, `test_execute_shadow_promotion_endpoint`)**:
   驗證 FastAPI 路由與 Pydantic v2 序列化規範。
