# 自主代碼合成與安全微沙盒 (Autonomous Code Synthesis & Security Sandbox)

## 1. 核心理念與邊界限定 (Core Philosophy & Bounded Domain)

在量化交易與多代理人架構中，「系統能否自主產出程式碼並演進策略」是實現真正自主投資的關鍵躍遷。然而，直接放任 LLM 在實盤運行的主程序中以裸 `exec()` 或 `eval()` 執行任意 Python 程式碼，會引發嚴重的任意程式碼執行 (ACE)、伺服器提權、資料外洩或資金爆倉災難。

本系統確立了兩大不可撼動的鐵律：
1. **純量化運算函式邊界 (Pure Functions Only)**：系統自主生成的代碼**絕不能**修改底層系統結構、資料庫綱要或下單網關，**只能生成無副作用的純量化因子函式 (Pure Quantitative Functions)**，簽章嚴格限定為：
   ```python
   def calculate_factor(df: pd.DataFrame, params: dict = None) -> pd.Series:
   ```
2. **多層縱深防禦與自測體系 (Defense-in-Depth & Autonomous TDD)**：任何生成的代碼必須同時伴生單元測試，並經歷四道防線嚴格篩檢，才具備實盤調度資格。

---

## 2. 四層式安全與驗測防線 (4-Pillar Pipeline)

```
                            [LLM Factor/Strategy Synthesizer]
                                (Smart/Advanced Tier LLM)
                                            │
                                            ▼ (產出: 代碼 + 伴生測試案例)
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│ 1. 靜態語法與 AST 安全稽核閘門 (Static AST Security & Policy Gate)                       │
│    • AST 節點白名單: 僅允許標準運算、賦值、純量/時序矩陣運算 (Module, FunctionDef, BinOp) │
│    • 嚴格禁止清單: open, exec, eval, __import__, getattr, globals, locals, os, sys, socket │
│    • 終止性與複雜度保證: 迴圈層數 <= 2, 嚴禁未設限 while 迴圈與無限遞迴               │
│    • Constraint #0 靜默失敗稽核: 靜態檢查禁止空 except 或吞噬錯誤 (No-Fail-Silent)        │
└───────────────────────────────────────────┬─────────────────────────────────────────────┘
                                            │ PASS (違規直接拒絕，不予執行)
┌───────────────────────────────────────────▼─────────────────────────────────────────────┐
│ 2. 隔離微沙盒與自主 TDD 驗測 (Ephemeral Sandbox & Autonomous TDD Verification)          │
│    • 隔離微沙盒 (Subprocess / Resource Limit): CPU <= 3s, RAM <= 128MB, 斷網 (No-Net)     │
│    • 雙生單元測試 (TDD Co-Generation): 生成程式碼同時自動產出 test_<factor>.py           │
│    • 四大極端邊界測試 (Mandatory Stress Matrix):                                          │
│      ① 零長度/空輸入 (Empty Data)           ② 全 NaN/缺失值 (All NaNs)                  │
│      ③ 極端閃崩/肥尾 (Flash Crash Outlier)  ④ 零變異度/死水盤 (Zero Variance Flatline)   │
└───────────────────────────────────────────┬─────────────────────────────────────────────┘
                                            │ PASS (若失敗則進行最多 2 次 Self-Healing 修正)
┌───────────────────────────────────────────▼─────────────────────────────────────────────┐
│ 3. 歷史經驗回測與 Alpha 篩選門檻 (Empirical Backtest & Alpha Validation Gate)            │
│    • 36 年歷史體制數據壓力回測 (FRED + Polygon 數據庫, 1990–2026)                        │
│    • StrategyValidationService 五大剛性指標檢驗:                                         │
│      ① Sharpe Ratio >= 0.8  ② Max Drawdown <= 20%  ③ Net Return > 0%                    │
│      ④ Must Beat Buy-and-Hold  ⑤ Minimum Trades >= 10                                   │
└───────────────────────────────────────────┬─────────────────────────────────────────────┘
                                            │ PASS
┌───────────────────────────────────────────▼─────────────────────────────────────────────┐
│ 4. 灰度金絲雀影子執行與操作者看板 (Provisional Canary Shadowing & Operator UI)          │
│    • 狀態機分級: DRAFT ──► VERIFIED ──► PROVISIONAL (14日影子運行) ──► ACTIVE (核發執照)   │
│    • 影子追蹤: 接入實時行情流計算信號，記錄假設損益，與真實走勢比對，不送真實券商下單       │
│    • 儀表板可視化: Dashboard 顯示生成代碼 AST 結構、測試報表、回測曲線，並配備一鍵熔斷開關│
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 3. 剛性極端數據壓力測試矩陣 (Mandatory Stress Test Matrix)

由 `MandatoryStressTestSuite` 自動注入每個候選因子代碼中執行的 5 項剛性驗測：
1. **Empty DataFrame Stress**：輸入空 DataFrame，必須安全返回空 Series，嚴禁引發 KeyError 或崩潰。
2. **All NaNs Stress**：全欄位為 NaN 的時序輸入，檢驗缺失值填補能力。
3. **Flash Crash Outlier Stress**：單根 K 線出現 $\pm 50\%$ 至 $+100\%$ 的極端熔斷跳空，確保因子輸出不產生 `inf` 或數值溢位。
4. **Zero Variance Flatline Stress**：價格連續 50 根完全不動，檢驗波動率計算中除以零 (Zero-Division) 的防護機制。
5. **Series Alignment Stress**：回傳值長度與索引必須與輸入 DataFrame 嚴格對齊。

---

## 4. 狀態機生命週期與操作者熔斷 (State Lifecycle & Kill-Switch)

| 狀態 (Status) | 說明 | 調度權限 |
|---|---|---|
| `DRAFT` | 剛經由 LLM 合成產出代碼與測試 | 無任何執行權限 |
| `VERIFIED` | 100% 通過 AST 靜態稽核與微沙盒 TDD 壓力測試 | 可進行回測評定 |
| `PROVISIONAL` | 通過 36 年歷史回測五大門檻，進入 14 日灰度影子考核 | 僅計算實時訊號記錄虛擬損益，**不下實盤單** |
| `ACTIVE` | 完成 14 日考核且維持正向 Alpha，或經操作者手動核發執照 | 註冊至 `StrategyRegistry`，具備實盤動態調度權限 |
| `REJECTED` | 回測未達標或影子期間單日虧損超過 5% 自動淘汰 | 永久封鎖 |
| `KILLED` | 操作者在 UI 按下【一鍵熔斷】緊急停用 | 立即解除所有調度關聯並凍結 |

---

## 5. API 與操作者前端介面 (REST Endpoints & Frontend UI)

### 後端端點 (`src/api/v1/endpoints/generated_code.py`)
- `GET /api/v1/generated-code`: 查詢所有自主生成之代碼合約與審計指標。
- `POST /api/v1/generated-code/synthesize`: 輸入投資假說與目標體制，啟動閉環合成、AST審計、沙盒TDD與回測。
- `POST /api/v1/generated-code/{id}/approve`: 操作者手動核發實盤執照 (狀態轉為 `ACTIVE`)。
- `POST /api/v1/generated-code/{id}/kill`: 操作者一鍵緊急熔斷 (狀態轉為 `KILLED`)。

### 前端看板 (`frontend/src/app/intelligence/generated-code/page.tsx`)
- 提供假說輸入與生成控制台。
- 顯示 AST 節點分佈、Constraint #0 合規標籤。
- 4 大壓力測試綠燈檢查清單。
- 14 日灰度影子進度條與模擬績效曲線。
- 純函式與 Pytest 程式碼檢視器，並具備顯目的【核發執照】與【一鍵熔斷】操作按鈕。

---

## 6. 背景離線自動化探索排程與資料庫持久化 (Automated Off-Market Exploration & Database Persistence)

為達成真正無人值守之自主演進，系統將因子合成與灰度管理接入 Celery Beat 背景排程器：

### 1. 定期離線探索排程 (`src/infrastructure/celery_app.py`)
- **排程鍵值**：`daily-autonomous-factor-evolution`
- **觸發頻率**：每日凌晨 01:30 EST (盤後離線安靜期)
- **執行入口**：`src.infrastructure.tasks.dispatch_autonomous_evolution` -> `run_autonomous_evolution`

### 2. 兩大核心滾動邏輯
1. **金絲雀灰度每日步進 (Shadow Day Stepping)**：
   - 遍歷用戶所有處於 `PROVISIONAL` 狀態的因子。
   - 計算當日虛擬收益率與信號強度，`shadow_days_remaining` 倒數 -1。
   - **熔斷守護**：若單日回撤超過 $-5\%$，即刻降級為 `REJECTED`；順利度過 14 天未熔斷者，晉升具備實盤動態調度資格。
2. **市場體制覆蓋度自主探索 (Regime Coverage Discovery)**：
   - 掃描四大量化核心體制：`VOLATILITY_PIVOT`、`TREND_ACCELERATION`、`RANGE_COMPRESSION`、`LIQUIDITY_SHOCK`。
   - 若偵測到任一體制缺乏 `ACTIVE` 或 `PROVISIONAL` 策略，自主擬定假說並調用 `SynthesisOrchestrator` 進行代碼合成、AST 靜態審計、微沙盒 TDD 驗測與 36 年歷史回測。

### 3. 資料庫持久化與多程序同步 (`src/repositories/generated_code_repository.py`)
- **Alembic 遷移**：`022_add_generated_code_artifacts`，建立 `generated_code_artifacts` 表及 `(user_id, status)` 複合索引。
- **持久化架構**：`CanaryShadowRunner` 內建 `GeneratedCodeRepository`，跨 API 容器、Celery Worker 與 Celery Beat 達到實時資料庫同步與狀態持久化，單元測試環境無 DB 時自動無縫回退至記憶體儲存。

### 4. 每日晨報自學成果摘要 (Self-Evolution Summary)
- 在每日晨報與 `/api/v1/dashboard/intelligence` 介面中動態揭示最新演化進展。
- 嚴格遵守格式約束：**每項標題 $\le 10$ 字，描述 $\le 30$ 字**。
- 範例項目：
  - 灰度中：`自研因子灰度中` / `liquidity_sh 36年回測達標，金絲雀跟蹤第2天。`
  - 晉升實盤：`核發實盤執照` / `VolPivot 36年回測達標，已晉升實盤動態調度合約。`
  - 緊急熔斷：`已緊急熔斷` / `liquidity_sh 依操作者指示緊急下線並撤銷授權。`

---

## 7. 實盤置信度評分層動態接入 (Live Confidence Scoring & Adaptive Ensemble Integration)

為使自主演化與微沙盒驗測之量化成果落實於實盤投資決策，系統於 `ConfidenceCompositorService`（負責驅動 `SentinelService` 閒置資金佈局）實作了自適應動態集成機制：

### 1. 核心整合架構
- **觸發與檢索**：當自研量化因子經由操作者手動核發實盤執照（`POST /api/v1/generated-code/{id}/approve`）或經 14 日金絲雀灰度無熔斷晉升為 `ACTIVE` 狀態時，系統即時納入實盤評分候選池。
- **並行聚合**：`ConfidenceCompositorService` 在 `compute_composite_decision(ticker)` 決策管線中，並行收集 4 大基礎代理人與所有 `ACTIVE` 自研因子評分。

### 2. 自適應權重動態分配公式 (Adaptive Weighting Architecture)
系統堅持 4 大基礎代理人（基本面 0.35、動能 0.25、情緒 0.20、風控 0.20）的戰略核心地位，並對自研因子實施硬性權重上限防護：
- **自研因子權重總上限**：所有 `ACTIVE` 自研因子合佔總權重上限為 **15%** ($W_{\text{synth\_total}} \le 0.15$)。
  - 當存在 $N$ 個 `ACTIVE` 因子時，各因子獲配權重：
    $$w_{\text{synth}, i} = \frac{0.15}{N}$$
  - 4 大基礎代理人權重同步按比例縮放 $(1 - W_{\text{synth\_total}}) = 0.85$：
    - Fundamental (基本面)：$0.35 \times 0.85 = 0.2975$
    - Momentum (動能)：$0.25 \times 0.85 = 0.2125$
    - Sentiment (情緒)：$0.20 \times 0.85 = 0.1700$
    - Risk (風控)：$0.20 \times 0.85 = 0.1700$
  - 系統總權重和嚴格維持 $1.0000$：
    $$\sum_{k=1}^4 w_{\text{base}, k} \cdot 0.85 + \sum_{i=1}^N w_{\text{synth}, i} = 0.85 + 0.15 = 1.0$$
- **無活化因子回退**：若當前無任何 `ACTIVE` 因子，系統平滑回退為標準 4 代理人權重 $(0.35, 0.25, 0.20, 0.20)$。

### 3. 因子計算與 Sigmoid 置信度歸一化 (Factor Execution & Sigmoid Normalization)
- **純函式動態評估**：自資料庫或快取動態載入純函式代碼，注入近 60 日行情數據執行 `calculate_factor(df, params)`。
- **Sigmoid 尺度映射**：因子的原始數值經由有界 Sigmoid 函數平滑映射為與標準代理人對齊之 $[0.0, 10.0]$ 置信度量綱：
  $$\text{Confidence} = 10.0 \times \frac{1}{1 + e^{-v}}$$
  其中 $v = \text{float}(\text{factor\_value})$。
- **可解釋性決策輸出**：決策之 `breakdown` 結構動態揭露 `Synth_{function_name}` 之評分與關鍵因子，確保每一筆部位分配皆具備清晰的透明度。

### 4. Constraint #0 靜默失敗嚴格防禦 (Fail-Silent Prevention)
- 因子純函式執行若遇任何異常（如行情缺失、數值溢出或語法邊界錯誤），嚴禁以 `except: pass` 吞沒錯誤。
- 系統強制以 $\ge \text{WARNING}$ 層級記錄日誌，並主動傳播標記 `_fallback_reason="synthesized_factor_calc_failed"`。
- 調用端得以降級剔除失效因子，確保絕不回傳偽造之置信度分數。

---

## 8. 多通道告警與生命週期即時推播 (Multi-Channel Notification Integration)

為確保自研量化因子的生命週期演化及實盤部位配置具備即時透明度，系統建立了專屬之 `FactorNotificationService`，串接多通道適配器（Telegram, Slack, Email, Web, Discord, LINE）：

### 1. 三大核心通報事件矩陣
1. **實盤執照核發 (Live License Granted)**：
   - **觸發條件**：操作者透過 REST API 手動核准（`POST /api/v1/generated-code/{id}/approve`）或於 Celery 背景排程中順利度過 14 日金絲雀灰度無熔斷晉升。
   - **通知級別**：`P1 / System`
   - **內容要素**：自研因子名稱、目標市場體制、核發途徑、Sharpe / MDD / 淨報酬實證回測指標、15% 權重分配配額說明。
2. **安全熔斷與緊急下線 (Circuit Breaker Tripped)**：
   - **觸發條件**：金絲雀灰度追蹤單日模擬虧損 $\le -5.0\%$ 自動觸發降級，或操作者調用緊急熔斷端點（`POST /api/v1/generated-code/{id}/kill`）。
   - **通知級別**：`P0 / Urgent`
   - **內容要素**：熔斷因子名稱、觸發原因、單日回撤數值、處置措施（狀態切換為 `REJECTED`/`KILLED`，即刻移出評分候選池並平滑復原基礎 4 代理人標準評分）。
3. **實盤下單決策參與 (Live Order Decision Influence)**：
   - **觸發條件**：`SentinelService` 閒置資金買入決策執行時，決策分解（breakdown）中包含 `Synth_` 前綴之自研因子評分。
   - **通知級別**：`P1 / Trading`
   - **內容要素**：下單標的與動作（如 `NVDA - BUY`）、分配金額、綜合置信度、參與自研因子名稱與置信度評分、15% 權重上限約束說明。

### 2. 渠道動態解析與多租戶隔離 (`NotificationSettingsManager`)
- 系統依據當前用戶之資料庫設定（`settings_repo`）動態解析啟用的通知渠道（`email`, `telegram`, `slack`, `web`, `discord`, `line`）。
- 若用戶未設定特定外部憑證，系統安全平滑回退至內部 `web` 事件通知，確保不因單一外部通訊軟體網路超時而阻礙主要交易與排程流程。
- 嚴格遵守 **Constraint #0**：所有通報異常以 $\ge \text{WARNING}$ 完整記錄，但絕不以未捕獲之例外中斷實盤下單或背景探索流水線。

---

## 9. 前向走查 (WFA) 與蒙地卡羅路徑擾動壓力驗證 (Walk-Forward Analysis & Monte Carlo Simulation)

為防止自主合成因子因過度參數微調造成樣本內過度擬合 (Overfitting)，並量化極端行情序列下的尾部回撤風險，系統於 `BacktestAdapter` 整合了機構級之 `WalkForwardEngine` 與 `MonteCarloSimulator`：

### 1. 前向走查效率 (Walk-Forward Analysis, WFA)
- **滾動時序切割 (Rolling Slices)**：系統將回測行情時序自動切分為 4 期滑動視窗，每期依 65% 樣本內 (In-Sample, IS) 與 35% 樣本外前向走查 (Out-of-Sample, OOS) 嚴格隔離。
- **Walk-Forward Efficiency (WFE) 評定**：
  $$WFE = \frac{\overline{\text{Return}}_{\text{OOS}}}{\overline{\text{Return}}_{\text{IS}}} \ge 0.50 \quad (50\%)$$
- **剛性篩選門檻**：
  - $WFE \ge 0.50$：確保樣本外持續具備至少 50% 樣本內 Alpha 獲利效能，杜絕假性擬合。
  - $\text{Sharpe}_{\text{OOS, avg}} \ge 0.50$：樣本外平均夏普比率具備正向超額報酬。
  - 樣本外獲利視窗比例 $\ge 75\%$。

### 2. 蒙地卡羅交易序列路徑擾動 (Monte Carlo Path Perturbation)
- **Bootstrap 隨機重抽樣**：對因子在真實回測中產生之逐筆交易收益率進行 500 次重抽樣（帶放回隨機排列）。
- **平行宇宙淨值曲線模擬**：模擬 500 條交錯排列之資產淨值曲線，評估非線性極端虧損堆疊。
- **剛性風險值門檻**：
  - **95% 分位極端最大回撤 ($MDD_{95\%} \le 25.0\%$)**：即使在 95% 最劣交易排序排列下，最大回撤亦不得超過 25.0%。
  - **獲利概率 ($P(\text{Profit}) \ge 80.0\%$)**：至少 80% 的平行宇宙路徑最終實現正報酬。

### 3. 可視化與合約指標透明度
- 回測結果字典 `backtest_metrics` 全面注入 `wfe`, `oos_sharpe`, `mc_mdd_95`, `mc_mdd_99`, `mc_profit_prob`。
- 前端看板「3. 經驗回測與 WFA 走查」卡片動態揭露走查效率與 95% 蒙地卡羅回撤數值，使操作者在手動核發實盤執照前具備完備的實證量化依據。


