---
title: 交易服務 (Trading Services)
description: 交易執行服務 — eToro、IBKR、Broker 工廠、自動化交易
tags: [pad, trading, service-layer, broker, etoro, ibkr]
version: 1.0.0
created: 2026-05-04
updated: 2026-05-04
---

> 本文件由 Hermes Agent 於 cronjob P3.1 自動產出，掃描 `src/services/` 與 `src/domain/` 交易相關程式碼。

---

# 交易服務 (Trading Services)

本模組負責所有交易執行相關功能，包含券商抽象層、具體券商實作、自動化交易決策引擎。

This module handles all trade execution functionality, including broker abstraction layer, specific broker implementations, and the automated trading decision engine.

---

## 1. 領域模型 (Domain Models)

```mermaid
classDiagram
    class BrokerType {
        <<enumeration>>
        ETORO
        IBKR
        US_GENERIC
        MOCK
    }
    class OrderAction {
        <<enumeration>>
        BUY
        SELL
        HOLD
    }
    class OrderType {
        <<enumeration>>
        MARKET
        LIMIT
    }
    class OrderSizingMode {
        <<enumeration>>
        AMOUNT
        SHARES
    }
    class Order {
        +str symbol
        +OrderAction action
        +float quantity
        +float amount_usd
        +OrderSizingMode sizing_mode
        +OrderType order_type
        +int leverage
        +str position_id
        +str reason
    }
    class Position {
        +str symbol
        +float quantity
        +float open_price
        +float current_price
        +float market_value
        +float unrealized_pnl
        +float leverage
        +str position_id
        +datetime open_date
    }
    class Account {
        +BrokerType broker_type
        +str account_id
        +float total_equity
        +float available_cash
        +str currency
        +float maintenance_margin
    }
    class IBroker {
        <<interface>>
        +get_name()
        +get_account()
        +get_positions()
        +get_history()
        +execute_order()
        +sync_history()
        +get_pending_orders()
    }
    IBroker <|.. EtoroService
    IBroker <|.. IBKRService
    EtoroService --> Order
    EtoroService --> Position
    EtoroService --> Account
    Order --> OrderAction
    Order --> OrderType
    Order --> OrderSizingMode
    Account --> BrokerType
```

### 1.1 `src/domain/trading.py` (60 行)
- **`Order`**: 訂單資料類別，支援 `amount_usd`（BUY 用 USD 金額）和 `sizing_mode`（AMOUNT/SHARES）
- **`Position`**: 持倉資料類別，含槓桿、未實現損益、position_id
- **`Account`**: 帳戶摘要，含總權益、可用現金、保證金

### 1.2 `src/domain/broker.py` (46 行)
- **`IBroker`**: 抽象介面 (Adapter Pattern)，定義 7 個抽象方法
- 所有券商必須實作此介面以確保一致性

---

## 2. 架構總覽

```mermaid
graph TD
    subgraph "API Layer"
        D[Dashboard Router]
    end
    subgraph "Agent Layer"
        C[CouncilService]
    end
    subgraph "Trading Services"
        ATS[AutomatedTradingService]
        BF[BrokerFactory]
        ET[eToroService]
        IB[IBKR Service]
    end
    subgraph "Domain"
        DO[Domain Models<br/>Order/Position/Account]
        IBR[IBroker Interface]
    end
    subgraph "Data Layer"
        TR[TransactionRepository]
        SR[SettingsRepository]
    end
    subgraph "Infrastructure"
        RM[RiskManager]
        NS[NotificationService]
    end

    C -->|decision_text| ATS
    D -->|API calls| ATS
    ATS -->|get_broker| BF
    BF -->|creates| ET
    BF -->|creates| IB
    ET -.->|implements| IBR
    IB -.->|implements| IBR
    IBR --> DO
    ET --> TR
    ET --> RM
    ATS --> NS
    BF --> SR
```

---

## 3. 核心服務

### 3.1 AutomatedTradingService (`src/services/automated_trading_service.py`, 443 行)

自動化交易執行的核心引擎，負責：
- **信心分數三階段決策**:
  - `score < min_threshold` (default 3): 靜默跳過
  - `score >= auto_threshold` (default 9): 自動執行
  - `min ≤ score < auto`: 請求用戶核准 (5 分鐘逾時)
- **權重式部位計算** (v7.0): 透過 `delta_weight × portfolio_value` 計算部位
- **BUY 部位規模守衛**: 可用現金上限、單一部位比例上限 (default 10%)
- **SELL 持倉守衛**: 不超過實際持倉量
- **過量現金再投資**: 偵測現金比例過高後自動降低執行閾值
- **Council 決策處理**: `process_council_decision()` 使用 `extract_actions` skill 解析決策文字

### 3.2 EtoroService (`src/services/etoro_service.py`, 1,168 行)

eToro 券商完整實作，透過 eToro Public API v1 或 Local Bridge 通訊：
- **憑證管理**: 優先級 Arg → DB Settings (加密儲存) → 環境變數
- **帳戶查詢**: `get_account()` 從 clientPortfolio 計算 NLV (淨值) = Cash + Market Value
- **持倉查詢**: `get_positions()` 支援 AggregatedMirror/clientPortfolio 兩種回應格式
- **ID 解析系統**: 儀器 ID ↔ Symbol 雙向映射，含 JSON 檔案緩存 (`data/etoro_id_cache.json`)
- **訂單執行**: `execute_order()` 包含預飛檢查 → 風險檢查 → 解析 ID → 下單 → 通知
- **歷史同步**: `sync_history()` 使用簽章去重 (`trade_date_action_quantity_price`)，支援 initial_sync
- **現金同步**: `_sync_cash_balance()` 自動調整本地現金餘額，含安全上限 ($5,000)
- **Position Lots**: `_sync_position_lots()` FIFO 全量重播
- **當前價格**: `_fetch_current_prices()` 使用 yfinance 異步回補

### 3.3 BrokerFactory (`src/services/broker_factory.py`, 90 行)

靜態工廠模式，根據使用者設定建立 broker 實例：
- 支援的 broker type: `etoro`, `ibkr`
- 預設讀取使用者的 `preferred_broker` 設定
- 快取實例避免重複初始化 (per user per type)
- `get_enabled_brokers()` 檢查 `enable_etoro` / `enable_ibkr` 設定

### 3.4 IBKRService (`src/services/ibkr_service.py`, ~88 行)

> [!WARNING]
> **Skeleton Implementation** — 當前僅為骨架，所有方法回傳 mock 值。
> 未來需整合 `ib_insync` 函式庫進行真實 API 呼叫。

---

## 4. 資料流

### 自動交易流程

```mermaid
sequenceDiagram
    participant C as CouncilService
    participant ATS as AutomatedTradingService
    participant BF as BrokerFactory
    participant ET as EtoroService
    participant RM as RiskManager
    participant NS as NotificationService

    C->>ATS: process_council_decision(decision_text)
    ATS->>ATS: extract_actions skill → parse trades
    loop for each trade
        ATS->>ATS: evaluate_and_execute_trade()
        ATS->>BF: get_broker(user_id)
        BF->>ET: return EtoroService instance
        ATS->>ET: get_account() → NLV, Cash
        ATS->>ATS: Position Sizing Guard
        alt score >= threshold
            ATS->>ET: execute_order(order)
            ET->>RM: check_constraints()
            ET->>ET: resolve_instrument_id(ticker)
            ET->>ET: POST /trading/execution/market-open-orders
            ET->>ATS: result
            ATS->>NS: notify_all(trade_executed)
        else score in [min, threshold)
            ATS->>ATS: request_approval()
            ATS->>NS: notify_all(approval_needed)
            Note over ATS,NS: Wait 5 min for user response
        end
    end
```

---

## 5. 相關文件
- [服務層開發指南](../服務層開發指南-Service-Layer-Blueprints)
- [Agent 骨架 (BaseAgent + Factory)](../Agent骨架-Agent-Skeleton)
- [決策層智能體](../決策層智能體-Decision-Agents)
- [碎股交易與再平衡](../碎股交易與再平衡-Fractional-Trading-Rebalance)
- [Repository 層指南](../Repository層指南-Repository-Layer-Guide)

## ❓ 待釐清事項
1. **IBKRService** 僅為骨架 — 是否已排入開發 RoadMap？
2. **EtoroService.execute_order** 中 `user_id` 被硬編碼為 `"default_user"` — 應改為由參數傳入
3. **AutomatedTradingService._get_current_price** — 當 broker 無 get_quote 時回傳 None，權重計算退回到 quantity=1.0
4. **EtoroService._sync_cash_balance** 使用 `self.get_account()` (sync) 而非 `await self.get_account()` (async) — 第 939 行可能為潛在 bug