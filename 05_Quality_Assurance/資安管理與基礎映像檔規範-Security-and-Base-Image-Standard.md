# 資安管理與基礎映像檔規範 (Security and Base Image Standard)

## 版本紀錄 (Iteration Record)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-04-06 | v2.0 | **全面安全強化 (36 alerts)**：CodeQL 36 項警報完整修復；`SecretRedactor` 集中化；SSE stream 洩漏關閉；`X-API-Key` 標準化；`verify_streaming.py` allowlist 驗證；`google_auth_oauthlib` lazy-load；依賴版本升級 (litellm 1.83.3, httpx 0.28.1, pillow CVE-2026-25990)。 | Antigravity |
| 2026-03-22 | v1.2 | 實作集中化脫敏工具 (`src/utils/security.py`)。 | Antigravity |
| 2026-03-08 | v1.1 | SHA256 雜湊規範與全域秘密遮蔽機制 (BaseAgent Redaction)。 | Antigravity |
| 2026-02-17 | v1.0 | 初始規範建立，Rule #11 標準。 | Antigravity |

---

## 概述

本文件定義 AI Investment Advisor 平台的容器映像檔建置規範、依賴項資安審計流程，以及 v2.0 新增的**全系統安全強化標準**。依據 **Rule #11 (Managed-Security-Base)**，所有生產環境基礎設施必須遵循「最小化、硬化與可追蹤」原則。

---

## 1. 基礎映像檔規範

### 1.1 基礎映像檔選擇

強制使用官方維護的 **Slim** 或 **Hardened** 變體：

- **標準映像檔**: `python:3.11-slim-bookworm` (Debian 12 為基礎)。
- **Python 版本**: **僅支援 Python 3.11** (v9.0 移除 3.10 CI matrix)。
- **禁用**: 嚴禁使用 `latest` 標籤或未認證的第三方映像檔。

### 1.2 映像檔建置原則

- **非 Root 執行**: 映像檔內部必須建立 `appuser` (UID/GID 10001)，嚴禁使用 root 執行。
- **`.dockerignore` 強制**: 排除測試程式、日誌、敏感憑證、`wiki/`、`node_modules/`。
- **快取優化**: 優先複製 `requirements.txt` 利用 Docker 層級快取。

---

## 2. 依賴項管理 (Dependency Management)

### 2.1 版本鎖定

| 套件 | 鎖定版本 | 原因 |
| :--- | :--- | :--- |
| `litellm` | `==1.83.3` | 需要 `httpx==0.28.1` 與 `python-dotenv==1.0.1` |
| `httpx` | `==0.28.1` | litellm 強依賴，不可低版本 |
| `python-dotenv` | `==1.0.1` | litellm 1.83.3 依賴衝突解除 |
| `streamlit` | `>=1.42` | 解除 `pillow<12` 限制 (CVE-2026-25990) |
| `pillow` | `>=12.0` | CVE-2026-25990 修復 |

### 2.2 資安審計流程

```mermaid
graph TD
    A["代碼提交 Code Commit]]]]"] --> B{"資安掃描 Scan}}}}"}
    B -->|Bandit| C["SAST 靜態檢查\n(B608 SQL Injection)]]]]"]
    B -->|pip-audit| D["OSV 資料庫對比\n(CVE 比對)]]]]"]
    B -->|CodeQL| E["36 項警報追蹤\n(taint analysis)]]]]"]
    C --> F{"通過審核?}}}}"}
    D --> F
    E --> F
    F -->|Yes| G["映像檔建置 Image Build]]]]"]
    F -->|No| H["修補漏洞 Fix/Patch\n→ 48h SLA]]]]"]
    H --> A
```

### 2.3 已清除依賴項（v9.0）

以下 P0 無使用紀錄的遺留套件已清除：

> 10 個 legacy packages 已從 `requirements.txt` 移除，包含 `futu-api`、`dspy`（已整合至 litellm）等。詳見 commit `4da37bc`。

---

## 3. CodeQL 安全警報解決方案 (36 Alerts — v2.0)

> [!IMPORTANT]
> 以下為本月修復的關鍵安全類型，每類均有對應實作規範。

### 3.1 SSE Stream 洩漏 (CodeQL #56)

**問題**: `/stream` endpoint 在異常時回傳完整 `traceback`，洩漏內部實作細節。

**修復規範**:
```python
# ✅ 正確：捕捉所有 exception，僅回傳 error code
async def stream_endpoint():
    try:
        async for chunk in generate_stream():
            yield chunk
    except Exception as e:
        logger.error(f"Stream error: {type(e).__name__}")
        yield "data: {\"error\": \"internal_error\"}\n\n"  # 不洩漏 message

# ❌ 錯誤：直接再拋出或回傳 str(e)
```

### 3.2 Allowlist 驗證 (CodeQL #59)

**問題**: `verify_streaming.py` 先前未驗證輸入是否在允許清單內。

**修復規範**:
```python
ALLOWED_STREAM_TYPES = {"market_data", "alerts", "reports"}

def verify_streaming(stream_type: str) -> bool:
    if stream_type not in ALLOWED_STREAM_TYPES:  # ✅ allowlist 驗證
        raise ValueError(f"Invalid stream_type: {stream_type}")
    return True
```

### 3.3 Webhook 身份驗證 (CodeQL #57/#58)

**問題**: Sentinel taint paths 未正確清理輸入。

**修復規範**:
- 所有 Webhook 必須使用 `X-API-Key` header 進行身份驗證（取代 Bearer Token）。
- `WebhookService` 透過 `SettingsRepository` 讀取 `webhook_api_key` 並 SHA256 比對。
- 嚴禁任何 Webhook handler 在未驗證前執行業務邏輯。

### 3.4 SQL Injection 防護 (Bandit B608)

**修復規範**: 所有 SQL 必須使用靜態字面量 + 參數化查詢：
```python
# ✅ 正確
query = "SELECT * FROM transactions WHERE user_id = :user_id"
result = session.execute(text(query), {"user_id": user_id})

# ❌ 錯誤
query = f"SELECT * FROM transactions WHERE user_id = '{user_id}'"
```

---

## 4. 秘密遮蔽與日誌安全 (Secret Redaction — v1.2+)

### 4.1 集中化脫敏工具

**唯一入口**: `src/utils/security.py` 中的 `redact_secrets()` 函數。使用場景：
- 任何可能包含 API Key、Bearer Token、Ticker ID 的日誌輸出。
- `BaseAgent._redact_secrets()` 於狀態持久化前調用。
- `SentinelService` 日誌輸出前自動脫敏。

```python
from src.utils.security import redact_secrets

# ✅ 正確用法
logger.info(redact_secrets(f"Processing request for user: {context}"))

# ❌ 錯誤：直接記錄含敏感資訊的 context
logger.info(f"Processing: {context}")
```

### 4.2 日誌安全規範

| 禁止記錄 | 允許記錄 |
| :--- | :--- |
| API Key / Bearer Token 的任何部分 | 請求大小 (bytes) |
| Webhook Secret | 操作類型 (enum) |
| 完整 Ticker → User 映射 | 處理成功/失敗狀態 |
| SQL 查詢中的參數值 | 查詢執行時間 (ms) |

### 4.3 Google Auth 安全修復

**問題**: `google_auth.py` 頂層 `import google_auth_oauthlib` 導致 MCP 測試 collection 失敗（`ModuleNotFoundError`）。

**解決方案**: Lazy-load pattern：
```python
def _get_flow(self):
    from google_auth_oauthlib.flow import Flow  # ✅ 懶載入，避免頂層 import
    return Flow.from_client_config(...)
```

---

## 5. 密碼學規範 (Cryptographic Standards)

- **雜湊算法**: 嚴禁 `MD5` / `SHA1`，強制使用 `SHA256` 或更高版本。
- **Webhook 簽名**: `WebhookService` 使用 `SHA256` 驗證 `X-Signature` header。
- **隨機數**: 使用 `secrets` 模組生成安全 token，嚴禁使用 `random`。

---

## 6. CI/CD 安全整合

```yaml
# .github/workflows/ — 安全掃描強制步驟
- name: Security Scan
  run: |
    pip install bandit pip-audit
    bandit -r src/ -ll          # B608 SQL Injection
    pip-audit --requirement requirements.txt

- name: CodeQL Analysis
  uses: github/codeql-action/analyze@v3
  with:
    languages: python,javascript
```

---

## 7. 定期維護流程

1. **每月審查**: 每月第一週進行依賴項版本掃描與更新評估。
2. **緊急補丁**: 高風險 CVE 公布後，**48 小時內**完成映像檔重建與部署。
3. **基礎升級**: 每半年進行 Python 大版本或基礎 OS 升級評估。
4. **CodeQL 巡查**: 每次 PR merge 前確認 Security 頁面 0 active alerts。

---

## Overview (English)

This document defines container image build specifications and the **v2.0 Security Hardening Standard** for the AI Investment Advisor platform.

### Key v2.0 Changes
- **36 CodeQL/Dependabot alerts resolved** (SSE stream leakage, input allowlist, sentinel taint paths, SQL injection).
- **Centralized `SecretRedactor`** (`src/utils/security.py`) — single source of truth for log sanitization.
- **`X-API-Key` standardized** as webhook authentication header.
- **Lazy-load `google_auth_oauthlib`** to prevent MCP collection failures.
- **Dependency upgrades**: litellm 1.83.3, httpx 0.28.1, python-dotenv 1.0.1, pillow ≥ 12.

### Design Principles
- **Least Privilege**: Containers only possess permissions necessary for their tasks.
- **Immutable Infrastructure**: Manual package installation in running containers is strictly prohibited.
- **Async-Safe Security**: All security middleware is `async`-compatible.

## 🔗 Bidirectional Links
- **Architecture**: [System Landscape](系統全景圖-System-Landscape)
- **Database Standards**: [Database & Git Standards](資料庫設計與代碼規範-Database-Git-Standards)
- **Dependency Management**: [dependency-management skill](../03_開發者指南-Developer_Guide/環境設定與本地開發-Environment-Local-Dev)
- **CI Test**: [測試與外部服務整合](../03_開發者指南-Developer_Guide/測試與外部服務整合-Testing-External-Services)
