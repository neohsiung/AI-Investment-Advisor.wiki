# 標的池動能剪枝與換血機制 (Adaptive Universe Momentum Pruning & Garbage Collection)

## 📌 概述 (Overview)

為了捍衛系統扣除各項成本後超越大盤 SPY 10% 的財務目標，標的池（Universe）必須維持高度敏捷與動能精銳。若僅有機制吸納新標的，而缺乏將停滯衰竭之死資本剔除淘汰的代謝管道，將導致：
1. **候選池容量塞滿**：30 檔候選額度被橫盤或表現平庸之標的佔用，新晉高動能標的無法被探索吸收。
2. **影子帳本無效觀察**：在紙上模擬帳本中長期未展現超額收益之標的持續佔據運算資源。
3. **板塊過度擁擠**：單一產業板塊（例如熱門科技股）過度集中，失去多產業跨週期平衡。

**標的池動能剪枝與換血機制 (`UniverseLifecycleService`)** 建立三大自適應垃圾回收（Garbage Collection）防線：
- **候選股動能衰竭剪枝 (`prune_stagnant_candidates`)**：標的在候選池停留超過 14 天且 14 日相對於 SPY 的累積報酬率落後超過 -2.5% 時，自動修剪至歷史冷儲存庫（`status='removed'`）。
- **影子部位過期清理 (`prune_stale_shadow_positions`)**：在影子觀測池停留超過 14 天且紙上報酬未達標或虧損之標的，自動清理歸檔。
- **單一板塊候選額度控管 (`enforce_sector_contender_quotas`)**：同一產業板塊在活躍候選池中最多容納 3 檔龍頭，超出配額者按評分淘汰末位標的，防止板塊過度擁擠。

---

## 🏗️ 剪枝與換血工作流 (Pruning Workflow)

```mermaid
flowchart TD
    CAND["現存標的池 (Candidates & Shadow)"] --> CHECK1{"駐留天數 >= 14 天？"}
    CHECK1 -->|否| KEEP["保留繼續觀察 (Tenure < 14d)"]
    CHECK1 -->|是| PINNED{"是否為置頂標的 (is_pinned)？"}
    
    PINNED -->|是| EXEMPT["置頂豁免 (Exempt from Pruning)"]
    PINNED -->|否| EVAL["動能與超額收益檢驗"]
    
    EVAL --> D1{"候選股相對 SPY 報酬率<br/>RS_14d < -2.5%？"}
    EVAL --> D2{"影子持倉 14d 報酬<br/>MTM <= 0.0%？"}
    EVAL --> D3{"單一產業候選檔數<br/>Sector Contenders > 3？"}
    
    D1 -->|是| PRUNE_CAND["🔻 候選股動能淘汰<br/>status='removed', reasoning='stagnant_alpha_pruned'"]
    D2 -->|是| PRUNE_SHAD["🔻 影子持倉過期淘汰<br/>status='removed', reasoning='shadow_expired_pruned'"]
    D3 -->|是| PRUNE_SECT["🔻 板塊配額超額淘汰<br/>淘汰評分最低之超額標的"]
    
    PRUNE_CAND & PRUNE_SHAD & PRUNE_SECT --> VACANCY["釋出儲備額度，引進新晉高 Alpha 潛力標的"]
    VACANCY --> NOTIFY["推播戰報與 0-LLM /universe 指令鏡像"]
```

---

## ⚙️ 核心配置參數 (`config/settings_schema.yaml`)

| 設定鍵 | 型別 | 預設值 | 說明 |
| :--- | :--- | :--- | :--- |
| `enable_universe_momentum_pruning` | `bool` | `true` | 外圍標的池動能剪枝與換血總開關 |
| `universe_candidate_max_stagnation_days` | `int` | `14` | 候選標的動能停滯容忍上限天數 (預設 14 天) |
| `universe_candidate_relative_strength_cutoff` | `float` | `-0.025` | 候選標的相對於 SPY 14 日報酬率差值淘汰門檻 (-2.5%) |
| `universe_max_contenders_per_sector` | `int` | `3` | 活躍候選池中同一板塊允許容納之最多候選檔數 (預設 3 檔) |

---

## 📱 0-LLM 快捷指令與互動 (Interactive Commands)

用戶可於 Telegram 或 Web 介面輸入以下指令，零 LLM 消耗快速查詢與操作：

- `/universe`：即時檢視實盤活躍池（Active Tickers）、儲備候選池（Top Candidates）、影子觀測池（Shadow Tickers）、歷史淘汰池以及板塊 HHI 集中度。
- `/universe prune`（或別名 `/universe gc`, `/universe clean`）：手動一鍵觸發全套動能剪枝與板塊額度清理，即刻釋出儲備配額並回報淘汰清單。
- `/universe scan`：啟動全量背景生命週期演化掃描。
