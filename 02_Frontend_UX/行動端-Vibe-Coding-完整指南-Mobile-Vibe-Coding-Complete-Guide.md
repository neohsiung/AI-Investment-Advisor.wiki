# 行動端 Vibe Coding 完整指南 (Mobile Vibe Coding — Complete Guide)

> **[繁體中文 (Traditional Chinese)](#zh) | [English](#en)**

### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-04-06 | v2.0 | **P2 重整合併**：將「行動端架構」與「行動端使用指南」合併為完整指南。 | Antigravity |
| 2026-02-20 | v1.0 | Initial Creation: Hub-and-Spoke architecture and state-machine logic | Antigravity |

---

<a id="zh"></a>

## 🇹🇼 系統架構 (Hub-and-Spoke Architecture)

系統採用 **GitHub 雲端 (Hub)** 與 **本地 IDE 環境 (Spoke)** 之間的橋接模式，讓你在任何地方透過手機操控本地 Agent。

```mermaid
graph TD
    subgraph "GitHub (Cloud Hub)"
        Issue["Issue #3: Mobile Session Hub]]]]"]
    end

    subgraph "Local Environment (Spoke)"
        Bridge["scripts/github_bridge.py]]]]"] <-->|Polls/Posts| Issue
        Agent["Antigravity Agent]]]]"] <-->|Signal Files| Bridge
        IDE["IDE Codebase]]]]"] <--> Agent
    end
```

---

## ⚙️ 運作原理 (Operational Principles)

### 1. 輪詢機制 (Polling)

`github_bridge.py` 每 10 秒透過 GitHub REST API（`gh api`）輪詢 Hub Issue 的新留言，避開複雜的 Webhook/ngrok 設定。

### 2. 嚴格身分驗證 (Identity Verification)

橋接器會嚴格驗證每個留言的 `login` 欄位，**僅處理來自已驗證擁有者帳號（如 `neohsiung`）的留言**。

### 3. 狀態機核准迴圈 (State Machine)

| 狀態 | 觸發條件 | 動作 |
| :--- | :--- | :--- |
| **IDLE** | 偵測到 `/task <cmd>` | 擷取任務 → `AWAITING_PLAN` |
| **AWAITING_PLAN** | 本地 Agent 生成計畫 | 計畫貼至 GitHub → `AWAITING_APPROVAL` |
| **AWAITING_APPROVAL** | 偵測到 `Approve` | 狀態 → `EXECUTING` |
| **EXECUTING** | 任務完成訊號 | 貼上結果/Walkthrough → `IDLE` |

---

## 🛠️ 快速啟動 (Quickstart)

```bash
# 1. 確保本地機器已登入 GitHub CLI
gh auth status

# 2. 啟動監聽器
python3 scripts/github_bridge.py

# 3. 在手機 GitHub App 開啟 Hub Issue
# https://github.com/neohsiung/AI-Investment-Advisor/issues/3
```

---

## 💬 指令手冊 (Command Reference)

在 Issue 留言中輸入以下指令：

### 任務下達 `/task`

```
/task [你的指令內容]
```

**範例**：
```
/task 幫我重構 src/agents/factory.py 並增加單元測試
/task 檢查 src/services/ 中的資安漏洞
```

**效果**：觸發本地 Agent 開始分析任務並生成實作計畫。

### 審核流程 (Approval)

Agent 回傳計畫後，回覆以下關鍵字：

| 關鍵字 | 意義 |
| :--- | :--- |
| `Approve` | 授權 Agent 開始修改本地代碼 |
| `Disapprove` | 取消任務，Agent 返回 IDLE 狀態 |

---

## 📋 最佳實踐 (Best Practices)

- **具體化指令**：提供檔案路徑或明確功能描述
- **審閱計畫**：在手機上仔細閱讀 Agent 回傳的 `Proposed Plan`
- **身分限制**：僅有你的帳號（`neohsiung`）的指令會被處理

---

## 🔒 安全設計 (Security Design)

| 機制 | 說明 |
| :--- | :--- |
| **本地憑證** | 系統使用本地 `gh` token，憑證絕不離開你的機器 |
| **顯式閘控** | 所有代碼變更需 `Approve` 回覆才執行，無法繞過 |
| **Git 隔離** | `github_bridge.py` 已加入 `.gitignore`，保持核心代碼純淨 |
| **身分驗證** | 嚴格比對 `login` 欄位，僅處理授權帳號留言 |

---

<a id="en"></a>

## 🇺🇸 Mobile Vibe Coding Guide (Hub-and-Spoke)

### Architecture

The system bridges **GitHub Cloud (Hub)** with the **Local IDE (Spoke)** via a polling bridge script that runs locally every 10 seconds.

### Commands

| Command | Effect |
|:---|:---|
| `/task [instruction]` | Triggers local Agent to generate an implementation plan |
| `Approve` | Authorizes Agent to execute changes locally |
| `Disapprove` | Cancels the task; returns to IDLE |

### Security Notes

- Local `gh` token — credentials never leave your machine
- Explicit `Approve` gating — no destructive change without consent
- Strict `login` identity verification on every comment

## 🔗 Bidirectional Links

- **Agent Workflow**: `/vibe-mobile` workflow in `.agent/workflows/vibe-mobile.md`
- **System Architecture**: [系統全景圖](系統全景圖-System-Landscape)
- **Security**: [安全強化指南](安全強化指南-Security-Hardening-Guide)
