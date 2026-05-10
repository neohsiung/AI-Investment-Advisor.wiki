
# PAD 待釐清事項 — 任務看板

> **來源**: PAD 21任務報告中 20 條待釐清事項  
> **建立日期**: 2026-05-09 13:40  
> **排程**: 每日 10:00-22:00，每 3 小時（每日 4 slots）  
> **狀態圖例**: 🔴 待辦 🟡 進行中 ✅ 完成 ❌ 取消/保留

---

## P1: 資料層 (Data Layer)

### T1 — ReadwiseProvider 介面統一
| 欄位 | 內容 |
|------|------|
| 🔍 問題 | ReadwiseProvider 未繼承 `MarketDataProvider`，是故意設計還是遺留未重構？ |
| 📋 任務 | 調研兩者的實際用法、繼承關係與調用方式，決定是否/如何重構為統一介面 |
| ⚠️ 風險 | 無統一介面，後續新增 Provider 可能持續偏離規範 |
| 📂 涉及檔案 | `src/data/providers/readwise_provider.py`, `src/data/providers/market_data_provider.py` |
| 📊 狀態 | 🔴 待辦 |
| ⏱ 預估 | ~30min（調研型） |

### T2 — TradeIngestor 棄用風險評估
| 欄位 | 內容 |
|------|------|
| 🔍 問題 | 舊版 `TradeIngestor` (`ingestor.py`) 是否已被策略模式完全取代？ |
| 📋 任務 | 檢查 `ingestor.py` 是否仍被引用，確認可安全刪除或標記 @deprecated |
| ⚠️ 風險 | 誤刪 runtime 引用導致 ImportError |
| 📂 涉及檔案 | `src/data/ingestor.py`, `src/data/ingestors/` |
| 📊 狀態 | 🔴 待辦 |
| ⏱ 預估 | ~30min（調研型） |

### T3 — EtoroIngestor 引用修復
| 欄位 | 內容 |
|------|------|
| 🔍 問題 | `factory.py` 匯入 `EtoroIngestor` 但 `strategies.py` 頂層 import 未包含，不符 Design Pattern |
| 📋 任務 | 確認引用鏈，修正 `strategies.py` 的 import |
| ⚠️ 風險 | 低，僅 missing import |
| 📂 涉及檔案 | `src/data/providers/factory.py`, `src/data/ingestors/strategies.py` |
| 📊 狀態 | 🔴 待辦 |
| ⏱ 預估 | ~15min（Bug 修復） |

### T4 — 提供者優先級矩陣釐清
| 欄位 | 內容 |
|------|------|
| 🔍 問題 | 多提供者共存時誰決定調用順序？（用戶: 「優先級矩陣是什麼意思？」） |
| 📋 任務 | 調研現有 Data Provider 的優先級/備援邏輯，撰寫文件解釋目前架構 |
| 📂 涉及檔案 | `src/data/providers/factory.py`, `src/data/providers/polygon/*` |
| 📊 狀態 | 🔴 待辦 |
| ⏱ 預估 | ~30min（調研型） |

### T5 — Polygon 備援監控 + Threshold
| 欄位 | 內容 |
|------|------|
| 🔍 問題 | v3→v2→prev_close 三層備援可能掩蓋底層訂閱故障 |
| 📋 任務 | (1) 新增備援次數 threshold 監控 (2) 超標時觸發警告 (3) 記錄備援日誌 |
| ⚠️ 風險 | 無監控時 API 故障無法被及早發現 |
| 📂 涉及檔案 | `src/data/providers/polygon/*` |
| 📊 狀態 | 🔴 待辦 |
| ⏱ 預估 | ~45min（開發型） |

---

## P2: Agent 層 (Agent Layer)

### T6 — AlphaEngineer Mock 整合
| 欄位 | 內容 |
|------|------|
| 🔍 問題 | `system_engineer_agent.py` 的 `CodeGenerator`/`BacktestRunner` 為 `random.uniform` stub |
| 📋 任務 | 評估替換為真實實作或保留 stub 但增加 logging + 標記 TODO |
| 📂 涉及檔案 | `src/agents/system_engineer_agent.py` |
| 📊 狀態 | 🔴 待辦 |
| ⏱ 預估 | ~30min（調研型） |

### T7 — Dual Engineer 重構規劃
| 欄位 | 內容 |
|------|------|
| 🔍 問題 | `engineer.py`（提示優化）vs `system_engineer_agent.py`（alpha 發現）職責重疊 |
| 📋 任務 | 規劃重構計劃：合併 / 職責切分 / 介面統一 |
| 📂 涉及檔案 | `src/agents/engineer.py`, `src/agents/system_engineer_agent.py` |
| 📊 狀態 | ✅ 完成 |
| 📝 方案 | 提取 PromptOptimizerAgent，標記 AlphaDiscovery 為 deprecated。方案見 wiki design-proposals/T7-* |
| ⏱ 預估 | ~45min（設計型） |

### T8 — CouncilService vs SwarmOrchestrator 整併
| 欄位 | 內容 |
|------|------|
| 🔍 問題 | 兩者都負責多 Agent 協調，功能高度重疊 |
| 📋 任務 | 分析差異，提出最佳整併方案（含 migration plan） |
| 📂 涉及檔案 | `src/agents/council_service.py`, `src/agents/swarm/swarm_orchestrator.py` |
| 📊 狀態 | ✅ 完成 |
| 📝 方案 | 保持分離 + 統一介面 IAgentOrchestrator，CouncilService 專注高階決策辯論，SwarmOrchestrator 專注通用 3-Tier 調度。方案見 design-proposals/T8-* |
| ⏱ 預估 | ~60min（設計型） |

### T9 — CIO ticker_data 釐清
| 欄位 | 內容 |
|------|------|
| 🔍 問題 | `council_transcript` vs `ticker_data` 兩種輸入格式用途不明 |
| 📋 任務 | 調研 `ticker_data` 的來源、用途、儲存位置，產出說明文件 |
| 📂 涉及檔案 | `src/agents/cio.py` |
| 📊 狀態 | 🔴 待辦 |
| ⏱ 預估 | ~30min（調研型） |

### T10 — portfolio_guard.enforce_position_limits 分析
| 欄位 | 內容 |
|------|------|
| 🔍 問題 | 該方法是否已實現？用途是什麼？ |
| 📋 任務 | 調研實作狀態 + 調用鏈，提供分析報告 |
| 📂 涉及檔案 | `src/domain/portfolio_guard.py` |
| 📊 狀態 | 🔴 待辦 |
| ⏱ 預估 | ~30min（調研型） |

### T11 — _redact_secrets Dead Code 清理
| 欄位 | 內容 |
|------|------|
| 🔍 問題 | `engineer.py` 第 65 行 `return redacted` 不可達 |
| 📋 任務 | 移除 dead code 或重構為可達邏輯 |
| ⚠️ 風險 | 低，安全清理 |
| 📂 涉及檔案 | `src/agents/engineer.py` |
| 📊 狀態 | 🔴 待辦 |
| ⏱ 預估 | ~15min（Bug 修復） |

---

## P3.1: 交易服務 (Trading Services)

### T12 — IBKRService 骨架保留
| 狀態 | ❌ 取消 — 用戶決議不加入，維持現狀 |
|------|------|

### T13 — EtoroService.execute_order user_id 硬編碼修正
| 欄位 | 內容 |
|------|------|
| 🔍 問題 | `user_id = "default_user"` 硬編碼，多用戶場景下交易歸屬錯誤 |
| 📋 任務 | 改為從 context/session 獲取真實 `user_id` |
| ⚠️ 風險 | 中 — 多租戶環境下交易記錄錯誤 |
| 📂 涉及檔案 | `src/services/etoro_service.py` |
| 📊 狀態 | ✅ 完成 |
| ⏱ 預估 | ~20min（Bug 修復） |

### T14 — EtoroService._sync_cash_balance sync/async 不一致
| 欄位 | 內容 |
|------|------|
| 🔍 問題 | 第 939 行使用 sync `self.get_account()` 而非 `await` |
| 📋 任務 | 修正為 `await self.get_account()` |
| ⚠️ 風險 | 中 — 可能造成協程阻塞或資料不一致 |
| 📂 涉及檔案 | `src/services/etoro_service.py` |
| 📊 狀態 | 🔴 待辦 |
| ⏱ 預估 | ~15min（Bug 修復） |

### T15 — AutomatedTradingService._get_current_price 退回計劃
| 欄位 | 內容 |
|------|------|
| 🔍 問題 | 無 `get_quote` 時退回 `quantity=1.0` |
| 📋 任務 | 調研更好的退回策略（歷史價格快取 / 上次交易價 / 估算模型）並提供方案 |
| 📂 涉及檔案 | `src/services/automated_trading_service.py` |
| 📊 狀態 | 🔴 待辦 |
| ⏱ 預估 | ~30min（設計型） |

---

## P3.2: 哨兵與風控 (Sentinel + Risk)

### T16 — SentinelService sleep(delay) 去抖機制
| 欄位 | 內容 |
|------|------|
| 🔍 問題 | `sleep(delay)` 阻塞 `process_tick` 協程，重複觸發浪費算力 |
| 📋 任務 | 實作去抖/限流機制（debounce/throttle），確保不阻塞主流程 |
| 📂 涉及檔案 | `src/services/sentinel_service.py` |
| 📊 狀態 | 🔴 待辦 |
| ⏱ 預估 | ~45min（開發型） |

### T17 — Emergency Protocol 設定預設值
| 欄位 | 內容 |
|------|------|
| 🔍 問題 | Settings 表默認空字串 → `float()` 拋 ValueError |
| 📋 任務 | 確認 Settings 應有的預設值，補上合理預設 |
| 📂 涉及檔案 | `src/services/sentinel_service.py`, DB migrations |
| 📊 狀態 | 🔴 待辦 |
| ⏱ 預估 | ~15min（Bug 修復） |

### T18 — SentinelRepository vs AlchemySentinelRepository 統一
| 欄位 | 內容 |
|------|------|
| 🔍 問題 | 兩種 Repository 混用，職責不明 |
| 📋 任務 | 提出統一方案（擇一或抽象化 Repository 介面） |
| 📂 涉及檔案 | `src/repositories/sentinel_repository.py`, `src/data/repositories/alchemy_sentinel_repository.py` |
| 📊 狀態 | ✅ 完成 |
| 📝 結論 | 已統一 — 單一檔案含 ISentinelRepository 介面 + AlchemySentinelRepository + 別名。無需額外修改。方案見 design-proposals/T18-* |
| ⏱ 預估 | ~30min（設計型） |

### T19 — RiskKeywordService TF-IDF 建議
| 欄位 | 內容 |
|------|------|
| 🔍 問題 | 自實作 TF-IDF，無 sklearn、無 N-gram 支援 |
| 📋 任務 | 分析現有實作 vs sklearn 方案，給出改進建議 |
| 📂 涉及檔案 | `src/services/risk_keyword_service.py` |
| 📊 狀態 | 🔴 待辦 |
| ⏱ 預估 | ~30min（調研型） |

### T20 — PortfolioGuard regex 強化
| 欄位 | 內容 |
|------|------|
| 🔍 問題 | 僅處理 `| Ticker |` 開頭表格列，非常脆弱 |
| 📋 任務 | 強化 regex 或改用 AST/parser 方案 |
| 📂 涉及檔案 | `src/domain/portfolio_guard.py` |
| 📊 狀態 | 🔴 待辦 |
| ⏱ 預估 | ~30min（開發型） |

---

## 排程計畫

| Slot | 時間 | 任務類型 | 優先級原則 |
|------|------|---------|-----------|
| 1 | 10:00-13:00 | 開發/Bug 修復 (高專注) | Bug 優先：T13 → T14 → T3 |
| 2 | 13:00-16:00 | 設計/規劃 (中專注) | 設計優先：T8 → T7 → T16/T17 |
| 3 | 16:00-19:00 | 調研/分析 (輕量) | 調研優先：T1 → T9 → T10 |
| 4 | 19:00-22:00 | 開發/收尾 (低強度) | 開發收尾：T5 → T11 → T15 |

**預計工期**: 19 個有效任務 ÷ 4 slots/日 ≈ 5 天  
**優先通道**: Bug 修復（T13, T14, T3）→ 設計整併（T8, T7）→ 調研分析 → 開發強化

---

*最後更新: 2026-05-10 13:40 (Slot 2 — Design: T7, T8, T18 ✅)*
