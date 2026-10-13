# 跨板塊注入標的動態出清與微觀獵殺防衛 (Cross-Sector Harvest & Microstructure Anti-Hunt)

## 1. 架構概述與金融工程動機 (Overview & Rationale)

在量化多角化投資組合中，系統透過**跨板塊動能注入機制**（`SectorDriftGuardService` 與 `BatchCashDeploymentService`）挑選低相關且優質的非科技防守標的（如金融 Visa `V`、能源 ConocoPhillips `COP`、材料 Ecolab `ECL`），成功平抑科技板塊波動並引導投組集中度自癒（$\text{HHI} \le 0.18$）。

然而，伴隨資金輪動與盤中高頻微觀結構演進，系統面臨兩大關鍵挑戰：
1. **防守資本鈍化與利潤鎖定缺失 (Harvest & Recirculation Need)**：
   當跨板塊防守標的獲利豐厚（$\ge +10\%$）且投組集中度已自癒健康時，若機械式長期死抱，將導致防守標的演變為「死資金」（Dead Capital），無法將累積的超額利差及時兌現回流。為此，需要建立 **動態出清再平衡與利差回流引擎**（`CrossSectorHarvestRebalanceService`），分批收割 50% 鎖利並保留強勢 Runner，並將資金回流為可支配現金，供下一輪建倉重新注回高 Alpha 核心資產。
2. **限價吸籌盤口假單與停損獵殺 (Microstructure Spoofing & Stop-Hunt Risk)**：
   在執行主力籌碼 3-Tier 階梯限價吸籌時，盤口常出現做市商或高頻演算法的**假單撤單誘多/誘空（Quote Spoofing）**與**流動性黑洞（Phantom Liquidity）**。散戶常在看似有深度的買盤前提前掛單接飛刀，隨後做市商瞬間撤單並向下砸盤獵殺停損。為此，需要建立 **盤中微觀反欺詐嗅探器**（`MicrostructureSpoofingDetectorService`），即時計算撤單比率（CFR）與深度半衰期（DPH），自適應向下平移吸籌點位 $0.4\% \sim 0.6\%$，反向捕獲清洗後的真實低點。

---

## 2. 核心數學模型與狀態機 (Formulation & State Machines)

```mermaid
flowchart TD
    subgraph PartA["Part A: 跨板塊動態收割與利差回流 (CrossSectorHarvestRebalanceService)"]
        A1["投組 HHI 指數與科技佔比分析"] --> A2{"HHI <= 0.18 且 Tech <= 28%?"}
        A2 -->|是: 集中度健康自癒| A3{"個股未實現損益 PnL%"}
        A3 -->|PnL >= 15%| A4["RUNNER_PRESERVE<br/>(減碼 50% 鎖利, 50% 掛載 TSL 放飛)"]
        A3 -->|10% <= PnL < 15%| A5["HARVEST_ELIGIBLE<br/>(2-Tier 分批收割 50% 鎖利回流)"]
        A3 -->|PnL < 10%| A6["HOLDING_STABILIZING<br/>(維持持倉防守平抑波動)"]
        A2 -->|否: 集中度修復中| A7{"個股暴利 PnL >= 20%?"}
        A7 -->|是| A8["HARVEST_ELIGIBLE (減碼 30% 鎖利)"]
        A7 -->|否| A6
        A4 & A5 & A8 --> A9["回流現金計入 portfolio:recirculated_cash 供建倉調度"]
    end

    subgraph PartB["Part B: 微觀反欺詐獵殺嗅探 (MicrostructureSpoofingDetectorService)"]
        B1["盤口報價與微觀訂單流資料"] --> B2["計算撤單比率 CFR 與深度半衰期 DPH"]
        B2 --> B3{"4 級反欺詐體制狀態機"}
        B3 -->|CFR >= 3.0 或 DPH < 2.0s| B4["SPOOF_HUNT_DETECTED<br/>(向下平移 40 bps, 鎖定真實低點)"]
        B3 -->|2.0 <= CFR < 3.0| B5["PHANTOM_LIQUIDITY_WARNING<br/>(向下平移 20 bps 安全邊際)"]
        B3 -->|CFR < 2.0| B6["CLEAN_ORDER_FLOW<br/>(維持 0.0% 原始階梯目標)"]
        B4 & B5 --> B7["StaggeredDipBuyingService 階梯目標價等比下移<br/>(保持單調遞減: P_t3 < P_t2 < P_t1)"]
    end
```

### 2.1 Part A: 跨板塊收割 4 級狀態機與資本回流

1. **投組集中度健康狀態判斷**：
   $$\text{is\_hhi\_healthy} = (\text{HHI} \le \text{Threshold}_{\text{safe}}) \land (\text{Weight}_{\text{Tech}} \le 28.0\%)$$
   其中預設 $\text{Threshold}_{\text{safe}} = 0.18$。

2. **4 級收割狀態機 (Harvest Regimes)**：
   - **`RUNNER_PRESERVE`**：$\text{is\_hhi\_healthy} \land \text{PnL\%} \ge 15.0\%$。
     建議減碼 $50\%$ 股數，剩餘 $50\%$ 股數移交 `ExitCompositorService` 掛載動態移動停利棘輪（Ratchet），放飛長線 Alpha。
   - **`HARVEST_ELIGIBLE`**：$(\text{is\_hhi\_healthy} \land \text{PnL\%} \ge 10.0\%)$ 或 $(\neg \text{is\_hhi\_healthy} \land \text{PnL\%} \ge 20.0\%)$。
     依健康狀態減碼 $30\% \sim 50\%$，鎖定波段勝果。
   - **`HOLDING_STABILIZING`**：$\text{PnL\%} < 10.0\%$ 或投組仍在集中度修復期。
     維持底倉不減碼，持續作為抗震阻尼。
   - **`NORMAL`**：科技股或其他核心資產，由核心輪動模組管理，不在此進行收割。

3. **可回流現金計算 (Recirculated Cash)**：
   $$\text{RecirculatedUSD} = \sum_{i \in \text{Candidates}} \text{Shares}_{\text{harvest}, i} \times P_{\text{current}, i}$$
   計算成果寫入 Redis 鍵 `portfolio:recirculated_cash:{user_id}`（TTL 86400s）。

### 2.2 Part B: 微觀反欺詐嗅探與反獵殺平移

1. **盤口假單撤單比率 (Cancel-to-Fill Ratio, CFR)**：
   $$\text{CFR} = \frac{V_{\text{cancelled}}}{V_{\text{filled}}}$$
   當做市商短時間內頻繁報價並於成交前撤銷時，$\text{CFR}$ 急遽攀升（$\ge 3.0$），代表虛假深度誘導。

2. **流動性存續半衰期 (Depth Persistence Half-Life, DPH)**：
   假單盤口掛單平均存續時間極短（$\text{DPH} < 2.0\text{s}$），無法支撐實質成交。

3. **4 級嗅探體制與自適應向下平移**：
   - **`SPOOF_HUNT_DETECTED`**：$\text{CFR} \ge 3.0 \lor \text{DPH} < 2.0\text{s}$。
     向下平移幅度 $\Delta_{\text{offset}} = 0.004$（$40\text{ bps}$）。
   - **`PHANTOM_LIQUIDITY_WARNING`**：$2.0 \le \text{CFR} < 3.0$。
     向下平移幅度 $\Delta_{\text{offset}} = 0.002$（$20\text{ bps}$）。
   - **`CLEAN_ORDER_FLOW`**：$\text{CFR} < 2.0$。
     $\Delta_{\text{offset}} = 0.0$。

4. **階梯目標價單調遞減保障**：
   對於 3-Tier 階梯限價目標，等比縮減：
   $$P_{\text{tier}, i}^{\text{adjusted}} = \text{round}(P_{\text{tier}, i} \times (1.0 - \Delta_{\text{offset}}), 2)$$
   因 $P_3 < P_2 < P_1$，等比縮減嚴格保持單調遞減特性：$P_3^{\text{adj}} < P_2^{\text{adj}} < P_1^{\text{adj}} < P_{\text{current}}$。

---

## 3. 系統整合架構 (Integration Details)

### 3.1 階梯吸籌與盤中追單整合 (`StaggeredDipBuyingService`)

- **階梯限價計畫精算 (`calculate_staggered_plan_for_ticker`)**：
  在下發 3-Tier 掛單前，注入 `MicrostructureSpoofingDetectorService`。若偵測到獵殺假單，自動向下平移所有 Tier 之限價，並在 `TickerStaggeredPlan` 記錄 `spoof_regime` 與 `anti_hunt_offset_pct`。
- **14:00 盤中追單改價 (`stalk_and_reprice_pending_orders`)**：
  當多頭標的向上收斂追單折價時，同步核驗微觀欺詐風險；若盤口呈現假單撤單誘多，對新計算之追單價強制套用向下安全邊際，杜絕高位追套。

### 3.2 風控單一真理閘門 (`UnifiedRiskGatewayService`)

- 收割賣單執行 (`execute_harvest_orders`) 強制呼叫 `UnifiedRiskGatewayService.evaluate_trade_risk(action="SELL")`。
- 遵循 SELL 訂單 **Fail-Open 留痕原則**：風控通過即向券商下達市價/限價賣單；若遇極端異常則記錄審計日誌，保障資產安全。

---

## 4. 動態配置參數 (Configuration Settings)

於 `config/settings_schema.yaml` 註冊 6 項動態配置鍵：

| 配置鍵名 (`key`) | 類型 | 預設值 | 說明 |
| :--- | :---: | :---: | :--- |
| `enable_cross_sector_harvest_rebalance` | `bool` | `true` | 總開關：啟用跨板塊注入標的動態出清與再平衡利差回流 |
| `cross_sector_harvest_min_profit_pct` | `float` | `10.0` | 跨板塊收割最低未實現利潤門檻（預設 10.0%） |
| `cross_sector_harvest_safe_hhi_threshold` | `float` | `0.18` | 跨板塊收割投組健康 HHI 基準門檻（預設 0.18） |
| `enable_microstructure_spoofing_shield` | `bool` | `true` | 總開關：啟用盤中微觀獵殺與自適應反欺詐訂單簿嗅探 |
| `spoofing_cancel_to_fill_ratio_threshold` | `float` | `3.0` | 微觀假單撤單比率 (CFR) 警示門檻（預設 3.0） |
| `spoofing_anti_hunt_downward_offset_pct` | `float` | `0.004` | 反獵殺階梯限價向下平移安全邊際比例（預設 0.004 = 40 bps） |

---

## 5. 0-LLM 雙渠道指令介面 (Direct Commands)

在 `ConversationRouter` 註冊 0-LLM 系統指令，響應時間 $< 5\text{ms}$，消耗 $0\text{ Token}$：

### 5.1 `/harvest`（動態收割與利差回流儀表）
- **別名**：`/rebalance`, `/recirculate`, `收割`, `再平衡`, `利差回流`
- **輸出範例**：
  ```text
  🌾 【跨板塊注入標的動態收割與利差回流儀表】
  ━━━━━━━━━━━━━━━━━━
  • 投組 HHI 指數：0.1650 (🟢 健康低集中)
  • 可回流現金總額：$1,400.00 USD
  • 執行許可狀態：🟢 具備收割機會
  ━━━━━━━━━━━━━━━━━━
  🎯 【跨板塊自癒標的診斷清單】
  • V [Financials]：💰 分批收割 (HARVEST_ELIGIBLE)
    ├ 現價: $280.00 | 成本: $250.00 | 損益: 🟢 +12.00% (+$300.00)
    ├ 建議減碼: 5.0000 股 (回流資金: $1,400.00)
    └ 評估說明：投組 HHI 自癒完成 (0.1650) 且波段利潤達標 (+12.0%)；執行 50% 分批收割，將資金回流至高 Alpha 核心資產
  ──────────────────
  💡 再平衡閉環：收割資金自動劃撥為可支配現金，供下一批次建倉注入高 Alpha 核心股票。
  💡 快捷指令：輸入 /sector 檢視板塊分佈，輸入 /batch 檢視建倉計畫。
  ```

### 5.2 `/spoof`（微觀反欺詐訂單簿嗅探儀表）
- **別名**：`/antihunt`, `/orderbook`, `假單`, `反欺詐`, `獵殺防衛`
- **輸出範例**：
  ```text
  🛡️ 【盤中微觀獵殺與反欺詐訂單簿嗅探儀表】
  ━━━━━━━━━━━━━━━━━━
  • 標的：NVDA ➔ 🔴 獵殺假單警戒 (SPOOF_HUNT_DETECTED)
  • 微觀指標：撤單比率 (CFR) 3.5 | 深度半衰期 1.2s
  • 防獵殺平移：向下安全平移 -0.40% ($120.00 ➔ $119.52)
  • 嗅探處置說明：偵測到做市商假單撤單誘多與停損獵殺風險 (CFR: 3.5 >= 3.0, 深度半衰期: 1.2s < 2.0s)；自動將階梯目標價向下平移 0.40% 防誘單並鎖定真實清洗低點
  ──────────────────
  💡 守衛聯動：階梯限價吸籌自動下移目標價，防止散戶停損點被獵殺時過早進場接飛刀。
  💡 快捷指令：輸入 /dipbuy plan 檢視最新點位，輸入 /betadamp 檢視貝塔阻尼。
  ```

---

## 6. 品質與驗證指標 (Quality & Verification Baseline)

1. **單元測試全綠**：
   - `tests/unit/services/test_cross_sector_harvest_and_anti_hunt.py` (12/12 測試全數通過)。
2. **核心回歸測試全綠**：
   - 包含 677 項單元與整合測試，耗時 161 秒，通過率 100%。
3. **安全審計 (Bandit SAST)**：
   - 包含兩大新服務之靜態代碼掃描，0 個 High/Medium 風險。
4. **語法與作用域 (Ruff)**：
   - 0 undefined names, 0 syntax warnings。
5. **知識庫鏈結完整性 (Wiki Flat-Links)**：
   - 0 內部斷鏈，雙向同步遠端 Wiki 倉庫。
