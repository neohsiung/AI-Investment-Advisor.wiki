---
version: 1.0.0
created: 2026-05-04
updated: 2026-05-04
---

# 數據提供者與攝取器

> 位置: `src/data/providers/` + `src/data/ingestors/` + `src/data/ingestor.py`
> 依賴: [ORM Models](P1.1-ORM-Models) | [Repositories](P1.2-Repositories)
> 類型: 資料獲取與攝取層 (Provider Pattern + Strategy Pattern)

---

[繁體中文 (Traditional Chinese)](#zh) | [English](#en)

---

<a id="zh"></a>

## 🇹🇼 數據提供者 (Providers)

### MarketDataProvider 抽象介面

所有提供者（除 Readwise 外）繼承自 `src/data/providers/base.py` 定義的抽象類別，統一 4 個方法：

| 方法 | 簽章 | 用途 |
|:---|:---|:---|
| `fetch_current_prices` | `(tickers: List[str]) -> Dict[str, float]` | 即時/延遲股價 |
| `fetch_history` | `(ticker, period, days) -> pd.DataFrame` | 歷史 OHLCV |
| `fetch_news` | `(ticker, limit) -> List[Dict]` | 公司新聞 |
| `fetch_info` | `(ticker) -> Dict` | 基本面資訊 |

### 提供者一覽

| 提供者 | 檔案 (行數) | API Key 設定 | 特長 |
|:---|:---:|:---|:---|
| **YFinance** | yfinance_provider.py (175) | 免費免 Key | 備援方案，瀏覽器 UA 防封鎖 |
| **FMP** | fmp_provider.py (220) | `source_fmp_api_key` | + 產業表現、同業比較、關鍵指標 |
| **Finnhub** | finnhub_provider.py (149) | `source_finnhub_api_key` | + 新聞情緒分析 |
| **Alpha Vantage** | alpha_vantage_provider.py (139) | `source_alpha_vantage_api_key` | + 技術指標、新聞情緒評分 |
| **Tiingo** | tiingo_provider.py (178) | `source_tiingo_api_key` | 乾淨新聞源、調整後股價 |
| **Polygon** | polygon_provider.py (208) | `source_polygon_api_key` | v3 批量快照 + v2 逐個備援 |
| **FRED** | fred_provider.py (71) | 透過 FredService | 總經指標 (GDP/CPI/失業率) |
| **FinancialData** | financialdata_provider.py (166) | `source_financialdata_api_key` | + 內線交易、ETF 持倉 |
| **Readwise** | readwise_provider.py (79) | `source_readwise_api_key` | 用戶畫線筆記 (獨立介面) |

```mermaid
graph LR
    subgraph External["外部 API]]]"]
        AV[Alpha Vantage]
        FMP[Financial Modeling Prep]
        FH[Finnhub]
        TG[Tiingo]
        PG[Polygon.io]
        YF[YFinance]
        FRED[FRED]
        FD[FinancialData]
        RW[Readwise]
    end
    subgraph System["Provider Layer]]]"]
        BASE["MarketDataProvider<br/>ABC Interface]]"]
        YF --- BASE
        FMP --- BASE
        FH --- BASE
        TG --- BASE
        PG --- BASE
        AV --- BASE
        FRED --- BASE
        FD --- BASE
        RW[ReadwiseProvider] -.->|獨立介面<br/>no ABC| RW
    end
    subgraph Services["消費方]]]"]
        MS[MarketDataService]
        AS[Agent Services]
    end
    BASE --> MS
    RW --> AS
```

### 共通模式

- **API Key 管理**: 優先級 顯式參數 → DB Settings (`source_{name}_api_key`)
- **觀測性**: `@trace_external_call` + `setup_logger` 一致覆蓋所有提供者
- **錯誤處理**: 統一 `self.logger.error(f"...error: {e}")` 模式

---

## 🇹🇼 數據攝取器 (Ingestors)

系統有 2 套攝取器存在：

### 1. 舊版 TradeIngestor (`src/data/ingestor.py`)
- **Monolithic 風格**: 單一類別、內部私有方法 (`_ingest_simple` / `_ingest_robinhood` / `_ingest_ibkr`)
- **支援 Brokers**: Simple CSV / Robinhood / IBKR
- **方法**: `ingest_csv(file_path, broker, user_id)`, `ingest_manual_trade(...)`
- **輸出**: 寫入 `transactions` 表，DEPOSIT/WITHDRAW 同步寫入 `cash_flows`

### 2. 策略模式 Ingestors (`src/data/ingestors/`)

| 檔案 | 角色 | 行數 |
|:---|:---|:---:|
| `base.py` | ABC 介面 `BaseIngestor.ingest(df, user_id)` | 13 |
| `factory.py` | `IngestorFactory.get_ingestor(broker, db_path)` | 17 |
| `strategies.py` | 4 種策略實作 | 243 |

**策略清單**:

| 策略 | 支援 Broker | 主要處理邏輯 |
|:---|:---|:---|
| SimpleIngestor | 通用 CSV | `cost`→`price` 別名，JSON raw_data 儲存 |
| RobinhoodIngestor | Robinhood | `symbol`/`ticker` 兼容，`side`→action 映射 |
| IBKRIngestor | Interactive Brokers | `type` 區分 Trade/Dividend，負數量=SELL |
| EtoroIngestor | eToro | `Asset`/`Type` 欄位映射，price=amount/qty 推算 |

> [!IMPORTANT]
> `src/data/ingestor.py` (舊版 monolithic) 與 `src/data/ingestors/` (策略模式) 邏輯重複。建議確認後者是否已完全取代前者。

---

## 🇹🇼 數據流

```mermaid
sequenceDiagram
    participant External as 外部資料源 (API/CSV)
    participant Provider as Provider (9個)
    participant Ingestor as Ingestor (5種策略)
    participant DB as PostgreSQL / SQLite
    participant Service as 服務層/Agent

    rect rgb(200, 230, 255)
        Note over External,Service: 即時資料流
        External->>Provider: REST API call
        Provider->>Provider: 解析/轉換
        Provider->>Service: Dict/DataFrame
        Service->>DB: Repository 寫入
    end

    rect rgb(255, 230, 200)
        Note over External,Service: 歷史資料攝取流
        External->>Ingestor: CSV 檔案
        Ingestor->>Ingestor: 欄位正規化
        Ingestor->>DB: INSERT transactions
        DB->>Service: Repository 讀取
    end
```

---

## 🇹🇼 待釐清事項

1. **ReadwiseProvider** 未繼承 `MarketDataProvider` — 故意還是遺留？
2. **舊版 vs 策略 Ingestors** — `TradeIngestor` 是否已棄用？
3. **EtoroIngestor 引用問題**: `factory.py` 匯入 `EtoroIngestor` 但 strategies.py 的 import 列表頂部並未包含
4. **提供者優先級矩陣**: 多提供者共存時，誰決定調用順序？
5. **Polygon 多重備援**: v3→v2→prev_close 三層備援可能掩蓋訂閱問題

---

<a id="en"></a>

## 🇺🇸 Data Providers

### MarketDataProvider ABC

All providers (except Readwise) extend `MarketDataProvider` from `src/data/providers/base.py`:

| Method | Signature | Purpose |
|:---|:---|:---|
| `fetch_current_prices` | `(tickers: List[str]) -> Dict[str, float]` | Real-time/delayed prices |
| `fetch_history` | `(ticker, period, days) -> pd.DataFrame` | Historical OHLCV |
| `fetch_news` | `(ticker, limit) -> List[Dict]` | Company news |
| `fetch_info` | `(ticker) -> Dict` | Fundamental info |

### Provider Summary

| Provider | File (lines) | API Key Setting | Specialty |
|:---|:---:|:---|:---|
| **YFinance** | yfinance_provider.py (175) | Free/No key | Backup, browser UA anti-block |
| **FMP** | fmp_provider.py (220) | `source_fmp_api_key` | + Sector perf, peers, key metrics |
| **Finnhub** | finnhub_provider.py (149) | `source_finnhub_api_key` | + News sentiment analysis |
| **Alpha Vantage** | alpha_vantage_provider.py (139) | `source_alpha_vantage_api_key` | + Technical indicators, sentiment |
| **Tiingo** | tiingo_provider.py (178) | `source_tiingo_api_key` | Clean news, adjusted prices |
| **Polygon** | polygon_provider.py (208) | `source_polygon_api_key` | v3 bulk + v2 fallback |
| **FRED** | fred_provider.py (71) | Via FredService | Macro data (GDP/CPI/unemployment) |
| **FinancialData** | financialdata_provider.py (166) | `source_financialdata_api_key` | + Insider trading, ETF holdings |
| **Readwise** | readwise_provider.py (79) | `source_readwise_api_key` | User highlights (standalone) |

### Common Patterns

- **API Key**: Explicit arg > DB settings (`source_{name}_api_key`)
- **Observability**: `@trace_external_call` + `setup_logger` on all providers
- **Error Handling**: Uniform `self.logger.error(f"...error: {e}")` pattern

## 🇺🇸 Ingestors

Two coexisting ingestor systems:

### 1. Legacy TradeIngestor (`src/data/ingestor.py`)
- Monolithic class with private methods (`_ingest_simple`, `_ingest_robinhood`, `_ingest_ibkr`)
- Methods: `ingest_csv()`, `ingest_manual_trade()`
- Outputs to `transactions` table + `cash_flows` sync

### 2. Strategy Pattern Ingestors (`src/data/ingestors/`)

| File | Role | Lines |
|:---|:---|:---:|
| `base.py` | ABC `BaseIngestor.ingest(df, user_id)` | 13 |
| `factory.py` | `IngestorFactory.get_ingestor(broker, db_path)` | 17 |
| `strategies.py` | 4 strategy implementations | 243 |

**Strategies**: SimpleIngestor (generic CSV), RobinhoodIngestor, IBKRIngestor (Trade/Dividend support, negative qty=SELL), EtoroIngestor (price=amount/qty)

> [!IMPORTANT]
> The legacy `src/data/ingestor.py` and `src/data/ingestors/` (strategy pattern) have duplicated broker logic. Confirm whether the former is deprecated.

## 🇺🇸 Data Flow

```mermaid
sequenceDiagram
    participant External as External Source (API/CSV)
    participant Provider as Provider (9)
    participant Ingestor as Ingestor (5 strategies)
    participant DB as PostgreSQL / SQLite
    participant Service as Service/Agent Layer

    rect rgb(200, 230, 255)
        Note over External,Service: Real-time Flow
        External->>Provider: REST API call
        Provider->>Provider: Parse/Transform
        Provider->>Service: Dict/DataFrame
        Service->>DB: Repository write
    end

    rect rgb(255, 230, 200)
        Note over External,Service: Historical Ingest Flow
        External->>Ingestor: CSV File
        Ingestor->>Ingestor: Column Normalization
        Ingestor->>DB: INSERT transactions
        DB->>Service: Repository read
    end
```

## 🇺🇸 Unresolved Questions

1. **ReadwiseProvider** doesn't extend `MarketDataProvider` — intentional or incomplete refactor?
2. **Legacy vs Strategy Ingestors** — is `TradeIngestor` deprecated?
3. **EtoroIngestor import**: `factory.py` imports it from strategies.py but top-level import there doesn't include it
4. **Provider Priority**: Who decides the call order when multiple providers exist?
5. **Polygon multi-fallback**: v3→v2→prev_close may mask subscription issues

---

> 最後更新: 2026-05-04 | 狀態: ✅ 完成掃描