# 在線認知盲區偵測與自動反省校準 (Cognitive Blindspot Detector & Self-Reflection Alignment) 🧐 🆕

### 規格宣告與版本對齊 (Specification Metadata)
- **模組代號**: A2 Engine
- **版本**: v9.9
- **首度實裝日期**: 2026-10-04
- **負責核心**: `src/services/cognitive_blindspot_service.py`
- **對應資料模型**: `src/data/models.py` (`AgentCognitiveBlindspot`)
- **資料庫遷移**: `alembic/versions/023_add_agent_cognitive_blindspots.py`
- **REST API 端點**: `/api/v1/council/blindspots`

---

## 1. 業務背景與問題意識 (Context & Problem Statement)

在多 Agent 評議會架構（Multi-Agent Council）中，各專家 Agent（如 Technical, Fundamental, Sentiment, Valuation, Risk）依據專業維度給予投資建議。然而，即使具備 A1 元學習的動態體制權重，在特定市場情境下個別專家仍可能出現系統性的「認知失調」或「認知偏誤」：
1. **趨勢過度自信 (Trend Overconfidence)**: 技術面專家在強烈多頭慣性下，對轉折訊號視而不見，連續追高導致顯著負 Alpha。
2. **下行否認 (Downtrend Denial)**: 基本面或成長型專家在熊市或劇烈回撤體制中，拒絕防禦減倉，堅持接飛刀買入。
3. **錨定偏誤 (Anchoring Bias)**: 估值專家過度執著於過去的歷史本益比或貼現模型目標價，忽視資金成本（WACC）與宏觀轉向。
4. **虛警妄想 (False Alarm Paranoia)**: 風控專家在常態波動中持續發布防禦賣出信號，導致評議會錯失市場主升段（高未實現機會成本）。
5. **體制錯配 (Regime Mismatch)**: 策略未適應當前市場隱馬爾可夫體制，造成連敗。

若不對連續失誤進行及時的認知自我反省與硬性約束，專家 Agent 的偏見將持續干擾評議會決策品質。

---

## 2. 核心架構與在線反省閉環 (Architecture & Online Feedback Loop)

```mermaid
flowchart TD
    subgraph DecisionMemory ["💾 歷史決策結算記憶 (P1 Memory)"]
        DO["decision_outcomes (Agent 決策、訊號、實現報酬、超額 Alpha)"]
    end

    subgraph BlindspotDetector ["🧐 A2 認知盲區偵測器 (Cognitive Blindspot Service)"]
        SCAN["掃描近 200 筆已結算決策 (Scan Outcomes)"]
        STREAK{"連續失誤次數 >= 2 ? (Streak Detection)"}
        CLASSIFY["偏誤模式分類 (Bias Pattern Classification)"]
        GUIDE["生成結構化反省約束引導 (Corrective Guidance Prompt)"]
        PERSIST[("寫入 agent_cognitive_blindspots (Active=True)")]
        SCAN --> STREAK
        STREAK -- 是 --> CLASSIFY --> GUIDE --> PERSIST
        STREAK -- 否 --> PASS["維持專家正常先驗"]
    end

    subgraph CouncilExecution ["⚖️ 評議會執行期注入 (Council LLM Runtime)"]
        AGENT_CALL["專家 Agent 呼叫 (_call_agent_llm)"]
        PROMPT_INJECT["注入反省硬約束 (Self-Reflection Constraint)"]
        CIO_SUMMARY["注入全體專家盲區總覽至 CIO (CIO Cross-Examination)"]
        CONSENSUS["CIO 客觀降權與終審裁決 (Consensus Decision)"]
        
        PERSIST --> PROMPT_INJECT --> AGENT_CALL
        PERSIST --> CIO_SUMMARY --> CONSENSUS
    end

    DO --> SCAN
```

---

## 3. 偏誤模式分類與反省引導矩陣 (Bias Patterns & Corrective Guidance)

| 偏誤模式 (`BiasPattern`) | 觸發特徵條件 | 嚴重度評級 (`Severity`) | 結構化反省引導方針 (`Corrective Guidance`) |
| :--- | :--- | :--- | :--- |
| **TREND_OVERCONFIDENCE** | 技術專家、連續多頭訊號且 Alpha < 0 | HIGH / CRITICAL | 1. 嚴禁假定動能延續；<br>2. 強制檢驗成交量背離與長週期均線下破；<br>3. 信心評級主動下調一級。 |
| **DOWNTREND_DENIAL** | 熊市體制 (BEAR)、發出 BUY 訊號且虧損 | CRITICAL | 1. 強制優先考慮資本保全而非抄底；<br>2. 假定低點未至直至反轉確認；<br>3. 任何買入必須提供硬性止損條件。 |
| **ANCHORING_BIAS** | 估值專家、連續決策失效 | MEDIUM / HIGH | 1. 重新審視資本成本 (WACC) 與終端成長假設；<br>2. 承認價值陷阱可能性；<br>3. 尋找近端催化劑。 |
| **FALSE_ALARM_PARANOIA** | 風控專家、連續放空/防禦導致錯失大漲 | MEDIUM | 1. 嚴格區分常態波動與系統性危機；<br>2. 無 EVT 黑天鵝告警前不得要求全面現金防禦；<br>3. 改以機率性風控表述。 |
| **REGIME_MISMATCH** | 其他專家在特定體制下勝率顯著低落 | MEDIUM | 1. 檢驗當前市場體制；<br>2. 調整基礎先驗並參考其他專家視角。 |

---

## 4. 評議會雙向剛性注入機制 (Council Dual Injection Mechanism)

1. **專家自我約束注入 (`Agent LLM System Prompt`)**:
   當 `_call_agent_llm` 執行特定專家（如 Technical）時，`CognitiveBlindspotService.get_agent_guidance("Technical")` 查詢資料庫。若存在作用中的盲區，將反省規則直接注入到 System Prompt：
   ```text
   ## Self-Reflection Constraint (Cognitive Blindspot Alignment):
   ⚠️ COGNITIVE BLINDSPOT ALERT: [Technical] has failed 2 consecutive decisions (avg alpha loss: -4.50%) under BULL_HIGH_VOL.
   1. CRITICAL: You are exhibiting TREND OVERCONFIDENCE. Stop assuming momentum persistence.
   2. You MUST verify volume exhaustion, divergence indicators, and multi-timeframe moving average breakdowns before confirming any BUY.
   3. Lower your default conviction rating by at least 1 notch (e.g., STRONG_BUY -> SPECULATIVE_BUY).
   ```

2. **CIO 交叉審查注入 (`CIO Final Consensus Context`)**:
   在最後 CIO 綜合辯論逐字稿時，`CognitiveBlindspotService.get_cio_blindspot_summary()` 會彙整當前參與辯論專家的盲區清單並注入給 CIO：
   ```text
   ## Cognitive Blindspot Warnings for Debate Participants:
   - Technical (TREND_OVERCONFIDENCE, Severity: HIGH): 2 consecutive misjudgments under BULL_HIGH_VOL (avg alpha loss: -4.5%). CIO Directive: Cross-examine this expert's assumptions and discount high-conviction claims.
   ```

---

## 5. 資料庫模型與 Alembic 遷移 (Database Schema)

資料庫遷移腳本：`alembic/versions/023_add_agent_cognitive_blindspots.py`

```sql
CREATE TABLE IF NOT EXISTS agent_cognitive_blindspots (
    id VARCHAR(64) PRIMARY KEY,
    user_id VARCHAR(64) NOT NULL,
    agent_name VARCHAR(64) NOT NULL,
    bias_pattern VARCHAR(50) NOT NULL,
    regime VARCHAR(50) NOT NULL,
    consecutive_failures INTEGER NOT NULL DEFAULT 2,
    avg_alpha_loss NUMERIC(10, 4) DEFAULT 0.0,
    severity VARCHAR(20) NOT NULL DEFAULT 'MEDIUM',
    corrective_guidance TEXT NOT NULL,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    detected_at TIMESTAMPTZ DEFAULT NOW(),
    resolved_at TIMESTAMPTZ
);

CREATE INDEX IF NOT EXISTS ix_agent_blindspots_user_agent_active 
    ON agent_cognitive_blindspots (user_id, agent_name, is_active);
```

---

## 6. REST API 規格 (API Endpoints)

| 方法 | 端點路徑 | 說明 | 回應格式 |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/council/blindspots` | 查詢使用者當前所有作用中的認知盲區清單 | `BlindspotListResponse` |
| `POST` | `/api/v1/council/blindspots/scan?regime={regime}` | 觸發在線全量決策歷史掃描與盲區辨識 | `BlindspotScanResponse` |
| `POST` | `/api/v1/council/blindspots/{blindspot_id}/resolve` | 手動或自動解除指定的認知盲區約束 | `BlindspotResolveResponse` |

---

## 7. 驗證與測試覆蓋 (Verification & Testing)

本模組已全面整合至預檢守衛與自動化測試套件：
- **單元測試**: `tests/unit/services/test_cognitive_blindspot_service.py` (5 項測試全數通過)
  - 模式分類驗證 (`test_classify_bias_pattern`)
  - 反省引導文本生成驗證 (`test_generate_corrective_guidance`)
  - 歷史模擬掃描與連續失誤判定 (`test_scan_and_detect_blindspots_with_mock_history`)
  - CIO 總覽摘要注入驗證 (`test_get_cio_blindspot_summary`)
  - RESTful API 端點連通性驗證 (`test_blindspots_api_endpoints`)
- **預檢守衛 (Pre-Push Gate)**: 納入 `scripts/pre_push_check.sh`，通過 343 項全核心回歸測試。
