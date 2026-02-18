# 數據攝取架構 (Data Ingestion Architecture)

### 版本紀錄 (Version History)
| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-02-18 | v1.0 | Initial Release: Documented `IngestorFactory` and `Strategy` patterns for broker-specific parsing. | Neo |

---

<a id="zh"></a>

## 🇹🇼 數據攝取架構 (Overview)

本專案採用 **策略模式 (Strategy Pattern)** 來處理來自不同券商 (Robinhood, IBKR, eToro) 的原始交易數據。攝取層的核心目標是將非結構化的 CSV 或 API 反應轉化為系統統一的 `Transaction` 實體。

### 1. 核心組件 (Core Components)

#### 1.1 攝取器工廠 (IngestorFactory)
位於 `src/data/ingestors/factory.py`。
- **職責**: 根據傳入的券商名稱，動態建立對應的實作類別。
- **支援類型**: `simple`, `robinhood`, `ibkr`, `etoro`。

#### 1.2 策略實作 (Ingestion Strategies)
位於 `src/data/ingestors/strategies.py`。
- **RobinhoodIngestor**: 處理特定欄位映射 (e.g., `Instrument` -> `Ticker`)。
- **IBKRIngestor**: 處理複雜的基於活動 (Activity-based) 的對帳。
- **SimpleIngestor**: 提供標準化模板的快速匯入。

### 2. 資料流與原子性 (Data Flow & Atomicity)
所有攝取操作遵循 **原子提交原則 (Atomic Commit)**：
1. **Validation**: 檢查資料完整性。
2. **Transformation**: 將原始欄位映射為 `domain.Transaction`。
3. **Atomic Batch**: 使用 `TransactionRepository` 在單一事務中寫入資料庫，任一錯誤即觸發 Rollback。

---

<a id="en"></a>

## 🇺🇸 Data Ingestion Architecture

### 1. Strategy Pattern
We utilize the **Strategy Pattern** to handle diverse data formats from various brokers.
- **Factory**: `IngestorFactory` simplifies the creation of specialized parsers.
- **Strategies**: Specific logic for Robinhood, IBKR, and eToro is encapsulated in `strategies.py`.

### 2. Component Logic
- **Robinhood**: Map instrument strings to tickers.
- **IBKR**: Complex settlement and activity reconciliation.
- **Simple**: Standardized template for generic CSV imports.

### 3. Atomicity
Ingestion is performed in atomic batches. If any single record fails validation or insertion, the entire batch is rolled back to maintain database integrity.

## 🔗 Bidirectional Links
- **Data Models**: [Data & Domain Models](資料與領域模型-Data-Domain-Models)
- **Repository**: [Service Layer Blueprints](服務層開發指南-Service-Layer-Blueprints)
