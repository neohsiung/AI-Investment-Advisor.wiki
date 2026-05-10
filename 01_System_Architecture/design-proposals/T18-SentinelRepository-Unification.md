# T18 — SentinelRepository 統一方案

> **設計方案** | 2026-05-10 | Slot 2 (Design)

## 現狀調查

經代碼探勘後發現，**SentinelRepository 已統一**。檔案 `src/repositories/sentinel_repository.py` 已包含：

| 組件 | 類型 | 說明 |
|------|------|------|
| `ISentinelRepository` | ABC 介面 | 定義 6 個抽象方法 |
| `AlchemySentinelRepository` | 實作類別 | 繼承 `BaseRepository` + `ISentinelRepository` |
| `SentinelRepository` | 別名 | 第 198 行: `SentinelRepository = AlchemySentinelRepository` |

**消費者分析：**
- `sentinel_service.py` → 直接 import `AlchemySentinelRepository`
- `experience_replay_service.py` → import `ISentinelRepository` + `AlchemySentinelRepository`
- 無人 import 舊路徑 `src.data.repositories.alchemy_sentinel_repository`（該檔案已不存在）

## 結論

**此任務已實質完成** — 不存在兩個 Repository 混用的問題。統一工作已透過以下方式達成：

1. 將實作集中在單一檔案 `src/repositories/sentinel_repository.py`
2. 提供介面 `ISentinelRepository` 供抽象依賴注入
3. 提供別名 `SentinelRepository` 供向後相容

## 建議的微調

| 項目 | 優先級 | 說明 |
|------|--------|------|
| 更新看板 | **立即** | T18 可標記為 ✅ 完成 |
| 檢查 `__init__.py` export | 低 | 確認 `src/repositories/__init__.py` 有 export `SentinelRepository` |
| 統一 import 名稱 | 低 | 建議所有消費者改為 `from src.repositories.sentinel_repository import SentinelRepository` 而非直接 import `AlchemySentinelRepository`（可選） |

## 風險評估

- **無風險**: 現狀已正確統一，無需修改代碼
- **低**: 若未來要嚴格遵守依賴反轉原則，可將消費者中的 `AlchemySentinelRepository` 替換為 `SentinelRepository` 別名或介面注入，但非必要