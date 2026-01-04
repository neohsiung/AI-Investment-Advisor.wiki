# 快速啟動與操作指南 (Quickstart & User Guide)

> **[繁體中文 (Traditional Chinese)](#zh) | [English](#en)**

<a id="zh"></a>

## 🇹🇼 快速啟動與操作指南

本文件旨在引導您從安裝、啟動到日常操作 AI 投資顧問系統，發揮系統的最大價值。

### 1. 部署方案選擇 (Deployment Options)

| 特性 | 本地輕量版 (Local Docker) | 雲端企業版 (GCP Cloud Run) |
| :--- | :--- | :--- |
| **適用場景** | 個人使用、開發測試、離線分析 | 團隊協作、24/7 自動排程 |
| **資料庫** | SQLite (`.db` 檔案) | Cloud SQL (PostgreSQL) |
| **成本** | **$0** | 低 (依用量計費) |
| **啟動難度** | 極低 (./start.sh) | 中 (需設定 GCP) |

### 2. 本地快速啟動 (Local Quickstart)

#### 🔄 數據攝取流程 (Data Ingestion Workflow)
> [!NOTE]
> 流程圖展示了系統如何處理來自不同券商的交易數據。
> This diagram shows how the system processes trade data from different brokers.

```mermaid
graph TD
    A["CSV 檔案 (IBKR/Robinhood)<br/>CSV Files"] --> B{"攝取工廠<br/>Ingestor Factory"}
    B --> C["策略解析<br/>Strategy Parsing"]
    C --> D["去重與校驗<br/>Deduplication & Validation"]
    D --> E[("資料庫<br/>Database")]
```

<details>
<summary><b>🛠️ 點擊查看詳細啟動步驟 (Click for Detailed Steps)</b></summary>

#### 前置需求
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [Git](https://git-scm.com/)

#### 啟動指令
```bash
# 1. 下載專案
git clone https://github.com/neohsiung/AI-Investment-Advisor.git
cd AI-Investment-Advisor

# 2. 設定環境變數
cp .env.example .env  # 請在 .env 填入 API Keys

# 3. 一鍵啟動
./start.sh
```
啟動後請訪問：`http://localhost:8501`

</details>

### 3. 日常操作指南 (Operation Guide)

### 1. 數據管理實務 (Data Management Best Practices)

> [!IMPORTANT]
> 準確的數據輸入是資產分析與收益率 (ROI) 計算的基礎。

#### 1.1 資金與槓桿管理 (Cash & Margin)
- **入金/出金 (Deposit/Withdraw)**:
    - 預設代號：`USD` 或 `CASH`。
    - 動作：`DEPOSIT` (入金) / `WITHDRAW` (出金)。
    - 邏輯：這將影響「投入資本」基數，確保 ROI 計算不因本金增減而失真。
- **槓桿交易 (Margin Trading)**:
    - 系統自動計算槓桿水位。您只需輸入 `BUY` 交易即可。
    - **邏輯**: 若購買總額 > 現金餘額，現金將呈現負值 (融資金額)，系統自動更新 **Leverage Ratio**。
    - **風險指標**: <1.0 安全, >1.5 警告, >2.0 危險。

#### 1.2 股息處理 (Dividend Handling)
- **現金股息 (Cash Dividend)**: 動作設為 `DIVIDEND`，數量為總金額，單價為 `1`。這會增加現金餘額。
- **股票股息 (Stock Dividend)**: 動作設為 `BUY`，數量為獲配股數，單價為 `0`。這會更新持倉量並稀釋平均成本。

---

#### 顧問聊天室 (Advisor Chat)
- 直接輸入如「AAPL 技術面如何？」或「市場現在安全嗎？」。
- 系統會自動調用 **Momentum (動能)**、**Fundamental (基本面)** 或 **Macro (總經)** 專家進行分析。

### 4. 自動化排程 (Cron Setup)

### 2. 環境部署與自動化 (Deployment & Automation)

#### 2.1 本地 Docker 快速啟動
若要在本地隱私環境運行，請執行：
```bash
git clone https://github.com/neohsiung/AI-Investment-Advisor.git
cp .env.example .env # 填入您的 API Keys
./start.sh
```
訪問 `http://localhost:8501` 即可進入儀表板。

#### 2.2 自動化排程 (Cron Setup)
建議在美股收盤後執行自動化掃描：
- **每日掃描 (`run_daily_check.sh`)**: 檢測動能異常。
- **每週報告 (`run_weekly_report.sh`)**: 生成完整 CIO 分析與 Email 報告。

**Crontab 範例**:
```cron
30 06 * * 1-5 /path/to/project/scripts/run_daily_check.sh
00 10 * * 6 /path/to/project/scripts/run_weekly_report.sh
```

---

### 3. 常見問題與疑難排解 (Troubleshooting & FAQ)

#### 3.1 外部服務問題
| 服務 (Service) | 常見問題 (Issue) | 解決方案 (Solution) |
| :--- | :--- | :--- |
| **網路搜尋** | DuckDuckGo 超時或封鎖。 | 在 `.env` 設定 `TAVILY_API_KEY` 使用專業 API。 |
| **市場數據** | yfinance 數據解析失效。 | 填入 `POLYGON_API_KEY` 或 `FMP_API_KEY` 改用官方數據源。 |
| **DSPy 框架** | 更新頻繁導致介面不相符。 | 檢查 `requirements.txt` 版本或查看系統日誌。 |

#### 3.2 功能與邏輯
- **Q: 為什麼損益顯示為 0？**
    - A: 必須有 `BUY` 交易才能建立成本基礎。若僅匯入賣出或股息，系統無法回溯成本。
- **Q: 備註 (Note) 欄位會被儲存嗎？**
    - A: 匯入範本中的 `note` 欄位僅供人類閱讀，系統會自動忽略，不存入資料庫以求簡潔。

---

<a id="en"></a>

## 🇺🇸 Quickstart & User Guide

### 1. Data Management
- **Cash**: Log `DEPOSIT`/`WITHDRAW` for accurate ROI.
- **Margin**: Simply `BUY`; negative cash balance represents your margin loan.
- **Dividends**: `DIVIDEND` for cash, or `BUY` at `$0` for stock splits.

### 2. Deployment
- **Local**: Use `./start.sh` with Docker.
- **Automation**: Setup `crontab` for daily/weekly AI analysis.

### 3. Troubleshooting
- **Search Failures**: Switch to **Tavily API** for stability.
- **Data Inconsistencies**: Use **Polygon.io** instead of the yfinance scraper.
- **Zero P&L**: Ensure you have recorded the initial `BUY` transaction.

## 🔗 See Also
- [雲端部署 (GCP Cloud Run)](雲端部署-Deployment-GCP-CloudRun)
- [命令行手冊 (CLI Reference)](命令行手冊-CLI-Reference)
