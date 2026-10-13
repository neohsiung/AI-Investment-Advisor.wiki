# 開盤建倉前動態利差競標與自適應摩擦抵消 (Alpha Spread Bidding & Friction Offset Engine)

## 1. 架構概述與金融工程動機 (Overview & Rationale)

在量化投資組合實盤運作中，當科技板塊過度集中（科技股佔淨值比重 $> 30\%$ 或板塊 $\text{HHI} > 0.25$）時，系統會啟動「跨板塊動能注入機制」，將儲備庫中之優質非科技龍頭（如金融 Visa `V`、能源 ConocoPhillips `COP`、材料 Ecolab `ECL`）納入開盤分批建倉名單。

然而，美股 09:30 EST 開盤時段常伴隨盤口買賣價差（Bid-Ask Spread）擴大、微觀訂單流知情交易者毒性（VPIN）上升與潛在衝擊滑點。若機械式固定分配基準 35% 資金，將面臨兩大非對稱風險：
1. **高摩擦侵蝕超額 (High Friction Drag)**：若候選標的盤口點差過寬或毒性聚集，固定配額買入將使實際交易摩擦吞噬掉預期超額收益（Alpha）。
2. **優質流動性窗口錯失 (Liquidity Opportunity Cost)**：若候選標的流動性充裕、買賣價差僅 1~2 bps 且淨確信利差高達 30+ bps，維持 35% 配額將延緩組合降低 HHI 集中度的速度。

為此，Phase 57 引入**開盤建倉前動態利差競標與自適應摩擦抵消引擎 (`AlphaSpreadBiddingService`)**。在開盤前即時度量各標的之預期毛超額（Expected Gross Alpha）與交易摩擦（Total Friction），依據「淨確信利差（Net Alpha Spread）」動態自適應調節跨板塊分配配額（20% ~ 45%），並自動等比縮放批次其餘科技股，捍衛年化 +10% 淨 Alpha 財務目標。

---

## 2. 核心數學模型 (Mathematical Formulation)

```mermaid
flowchart TD
    A["09:20-09:35 EST 候選標的"] --> B["1. 物理摩擦精算 (Total Friction bps)"]
    A --> C["2. 預期毛超額精算 (Expected Gross Alpha bps)"]
    B -->|Half-Spread + Toxicity| D["3. 淨確信利差度量 (Net Alpha Spread)"]
    C -->|Multi-Factor + 12 bps 溢價| D
    D --> E{"4. 5 級自適應競標階梯"}
    E -->|Net >= 22.5 bps| F["AGGRESSIVE_EXPAND (45% 配額)"]
    E -->|Net >= 15.0 bps| G["EXPAND (40% 配額)"]
    E -->|5.0 <= Net < 15.0 bps| H["NEUTRAL_PROCEED (35% 基準)"]
    E -->|0.0 <= Net < 5.0 bps| I["DEFENSIVE_CONTRACT (25% 配額)"]
    E -->|Net < 0.0 bps| J["FRICTION_BLOCKED (20% 保底)"]
    F & G & H & I & J --> K["5. 批次預算守恆縮放 (科技股 1 - Quota)"]
```

### 2.1 物理交易摩擦精算 (Estimated Total Friction)

單一標的之總體預估摩擦 $F_i$（單位：基點 bps）由兩大微觀結構維度加總構成：

$$\text{Total Friction}_i = \text{Half-Spread}_i + \text{Toxicity Friction}_i$$

1. **買賣價差半幅 (Half-Spread bps)**：
   $$\text{Half-Spread}_i = \frac{\text{Ask}_i - \text{Bid}_i}{2 \cdot \text{Mid}_i} \times 10{,}000$$
   若缺失即時盤口 Bid-Ask，則優先採用 `spread_pct / 2`，若仍缺失則依美股權值龍頭基準安全回退至 $3.5\text{ bps}$。

2. **訂單流毒性與實現滑點補償 (Toxicity & Slippage bps)**：
   結合 `AdaptiveExecutionSlippageCompensator` 與 `VPINToxicityGuardService`：
   $$\text{Toxicity Friction}_i = (M_{\text{slip}, i} - 1.0) \times 8.0 + \min(15.0, \text{Adverse}_i \times 3.0) + \max(0.0, (\text{VPIN}_i - 0.20) \times 50.0)$$

### 2.2 標的預期毛超額精算 (Expected Gross Alpha)

標的預期毛超額 $\alpha_{\text{gross}, i}$（單位：bps）結合量化綜合多因子確信評分與跨板塊多角化溢價：

$$\alpha_{\text{gross}, i} = 15.0 + (\text{Confidence}_i - 5.0) \times 5.0 + \text{Premium}_{\text{diversification}}$$

- **信心評分映射**：基準 $5.0$ 分映射為 $15.0\text{ bps}$，每提升 $1.0$ 分增加 $+5.0\text{ bps}$ 預期超額。
- **跨板塊多角化溢價 ($\text{Premium}_{\text{diversification}}$)**：非科技跨板塊自癒注入標的（`is_cross_sector_injected=True`）因能直接降低整體投組 HHI 集中度與非系統性風險，享有固定 $+12.0\text{ bps}$ 溢價加成（可透過動態設定調整）。

### 2.3 淨確信利差與 5 級自適應競標階梯

淨確信利差定義為預期毛超額扣除物理交易摩擦：

$$\text{Net Alpha Spread}_i = \alpha_{\text{gross}, i} - \text{Total Friction}_i$$

系統依據基準門檻 $\text{Hurdle} = 15.0\text{ bps}$（0.15%）進行 5 級階梯動態定價：

| 淨利差條件 ($\text{Net Spread}$) | 競標決策狀態 | 跨板塊注入配額 ($Q_{\text{adj}}$) | 科技股縮放係數 ($1 - Q_{\text{adj}}$) | 金融決策意圖 |
| :--- | :--- | :---: | :---: | :--- |
| $\ge 1.5 \times \text{Hurdle}$ ($\ge 22.5\text{ bps}$) | `AGGRESSIVE_EXPAND` | **45.0%** | **55.0%** | 利差極佳且流動性優質，激進上浮配額以最大化分散 HHI |
| $\ge 1.0 \times \text{Hurdle}$ ($\ge 15.0\text{ bps}$) | `EXPAND` | **40.0%** | **60.0%** | 淨利差充裕覆蓋門檻，適度上浮配額加速建倉 |
| $5.0 \le \text{Net} < 15.0\text{ bps}$ | `NEUTRAL_PROCEED` | **35.0%** | **65.0%** | 淨利差中性，維持標準 35% 自癒配額 |
| $0.0 \le \text{Net} < 5.0\text{ bps}$ | `DEFENSIVE_CONTRACT` | **25.0%** | **75.0%** | 淨利差微弱，防守性縮減配額以減少摩擦消耗 |
| $< 0.0\text{ bps}$ | `FRICTION_BLOCKED` | **20.0%** | **80.0%** | 摩擦成本超過毛 Alpha，降至保底配額避免盲目侵蝕 |

---

## 3. 系統整合架構 (System Integration)

### 3.1 批次建倉預算守恆律 (Conservation Law)

在 `BatchCashDeploymentService.get_deployment_plan` 中：
1. 當觸發跨板塊注入且選定 Contender（如 `V`）時，調用 `AlphaSpreadBiddingService.evaluate_bidding_for_batch`。
2. 根據評估成果將 `quota_pct` 設為 `cross_sector_adjusted_quota_pct`（20% ~ 45%）。
3. 批次其餘科技股金額均勻乘以 $\text{Scale Factor} = 1.0 - \text{quota\_pct}$。
4. **資金守恆保證**：全批次總下單金額嚴格守恆，絕不穿透 $20\%$ 剛性防守現金儲備與 $\$10.00\text{ USD}$ 券商物理下單門檻。

### 3.2 0-LLM 快速指令直通 (`/spread`)

在 `ConversationRouter` 註冊系統指令白名單，支援 0-Token 開銷快速即時查詢：
- **指令別名**：`/spread`, `/bidding`, `/friction`, `利差`, `摩擦`。
- **輸出標準**：遵循 Telegram HTML 與 Email `nl2br` 雙渠道排版標準。

---

## 4. 動態設定參數表 (Settings Schema)

| 配置鍵名 | 類型 | 預設值 | 範圍 | 說明 |
| :--- | :---: | :---: | :---: | :--- |
| `enable_alpha_spread_bidding` | bool | `true` | - | 啟用開盤建倉前動態利差競標與自適應摩擦抵消 |
| `alpha_bidding_hurdle_bps` | float | `15.0` | 0.0 ~ 100.0 | 動態利差競標基準淨超額門檻 (bps) |
| `cross_sector_max_bidding_quota_pct` | float | `0.45` | 0.20 ~ 0.60 | 跨板塊利差競標最大上浮配額比例 (45%) |
| `cross_sector_min_bidding_quota_pct` | float | `0.20` | 0.05 ~ 0.35 | 跨板塊利差競標保底防守配額比例 (20%) |
| `alpha_bidding_diversification_premium_bps` | float | `12.0` | 0.0 ~ 50.0 | 跨板塊多角化降低 HHI 超額溢價加成 (12 bps) |

---

## 5. 驗證與測試 (Verification & Testing)

- **單元測試套件**：`tests/unit/services/test_alpha_spread_bidding_service.py` (15/15 測試全綠)
  - 物理摩擦精算（Bid-Ask 半價差、點差百分比、缺失回退、滑點補償器與 VPIN 懲罰）。
  - 毛 Alpha 精算與跨板塊 $+12\text{ bps}$ 多角化溢價。
  - 5 級競標階梯狀態機決策精準度。
  - Dataclass 雙向序列化與反序列化 (`to_dict` / `from_dict`)。
  - `BatchCashDeploymentService` 注入連動與配額縮放。
  - `ConversationRouter` 0-LLM `/spread` 指令直通。
- **靜態安全分析**：Bandit SAST 0 漏洞、Ruff 語法檢查 100% 通過。
