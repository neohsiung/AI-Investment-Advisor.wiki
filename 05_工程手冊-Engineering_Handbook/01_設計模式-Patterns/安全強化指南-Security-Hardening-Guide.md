# 安全強化指南 (Security Hardening Guide)

> **[繁體中文 (Traditional Chinese)](#zh) | [English](#en)**

### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-04-06 | v1.0 | 初始版本：涵蓋 36 項常見安全警報的防範措施；X-API-Key 強制認證；SecretRedactor 與 bandit CI 整合。 | Antigravity |

---

<a id="zh"></a>

## 🇹🇼 安全強化指南 (v1.0)

本文件定義本系統在 v8.x/v9.0 架構下的完整安全強化策略，並提供對應每一類安全警報的防範措施與 CI 強制規則。

---

### 1. 核心安全原則 (Core Security Principles)

| 原則 | 規範 | 強制機制 |
| :--- | :--- | :--- |
| **無明文密鑰** | 所有敏感設定（API Key、Webhook Secret、SMTP Password）禁止硬編碼或出現在任何日誌、State、Git History 中 | `bandit B105/B106/B107` CI 攔截 |
| **SettingsService 唯一入口** | 所有服務組件讀取敏感資訊必須透過 `SettingsService.get(user_id, key)` | Code Review + `bandit B307` |
| **日誌強制脫敏** | 所有日誌寫入前需通過 `SecretRedactor.redact()` | `BaseAgent.__init__` 強制注入 |
| **Webhook 強制認證** | 所有外部觸發 Webhook 需驗證 `X-API-Key` header | FastAPI Dependency Injection |
| **參數化 SQL** | 禁止拼接 SQL，所有查詢使用 `$1, $2` 占位符 | Rule #10 CI `grep` AST |
| **HTTPS 強制** | 所有外部 API 呼叫必須使用 HTTPS（禁止 `verify=False`） | `bandit B501` |
| **`account_id` 隔離** | 所有跨租戶資料查詢必須帶入 `account_id` 過濾條件 | Repository 設計規範 |

---

### 2. 36 項常見安全警報對照表 (Security Alert Catalog)

#### 2.1 密鑰與憑證類 (Secrets & Credentials)

| # | 警報類型 | 危害 | 防範措施 |
| :---: | :--- | :--- | :--- |
| 1 | Hardcoded API Key in source | 密鑰洩漏至 Git | `SettingsService.get()`；`bandit B105` |
| 2 | API Key in log output | 密鑰洩漏至日誌 | `SecretRedactor.redact()` |
| 3 | API Key in environment variable (`.env` 直讀) | 容器環境洩漏 | 改用 `SettingsService`（DB 源）|
| 4 | Password in URL (connection string) | Git 歷史洩漏 | DSN 從 Secrets Manager 注入 |
| 5 | Webhook Secret 明文比對 | 攻擊者複製請求 | `hmac.compare_digest()` 等時間恆定比對 |
| 6 | JWT Secret 硬編碼 | 偽造 Token | `SettingsService` + 定期 Rotation |

#### 2.2 注入類 (Injection)

| # | 警報類型 | 危害 | 防範措施 |
| :---: | :--- | :--- | :--- |
| 7 | SQL Injection (字串拼接) | 資料庫被攻破 | Rule #10：僅允許 `$1, $2` 占位符 |
| 8 | SQL Injection (f-string 拼接) | 同上 | `bandit B608`；CI 自動攔截 |
| 9 | Command Injection (`subprocess`) | OS 命令執行 | 禁止 `shell=True`；`bandit B602` |
| 10 | SSRF (Server-Side Request Forgery) | 內網資源存取 | Allowlist URL schema 過濾 |
| 11 | Template Injection (Jinja2) | 任意程式執行 | `Environment(autoescape=True)` |
| 12 | XSS (Cross-Site Scripting) | 用戶端劫持 | FastAPI 回應強制 `Content-Type: application/json` |

#### 2.3 認證與授權類 (Auth & Authorization)

| # | 警報類型 | 危害 | 防範措施 |
| :---: | :--- | :--- | :--- |
| 13 | Missing API Key authentication | 未授權存取 | FastAPI `X-API-Key` Dependency |
| 14 | Missing `account_id` isolation | 跨租戶資料洩漏 | Repository 強制帶入 `account_id` |
| 15 | Broken Object Level Authorization | 未授權操作他人資源 | 每個端點驗證資源 `owner == request.account_id` |
| 16 | Insecure Direct Object Reference | 直接 ID 猜測 | UUID v4 取代自增 ID |
| 17 | JWT Algorithm None Attack | 偽造 Token | 強制指定 `algorithms=["RS256"]` |
| 18 | Session Fixation | 劫持使用者會話 | 登入後重新生成 Session Token |

#### 2.4 加密與傳輸類 (Crypto & Transport)

| # | 警報類型 | 危害 | 防範措施 |
| :---: | :--- | :--- | :--- |
| 19 | HTTP（非 HTTPS）呼叫外部 API | 中間人攔截 | `httpx.AsyncClient()`；禁止 `http://` |
| 20 | TLS 驗證停用 (`verify=False`) | 中間人攻擊 | `bandit B501`；PR 拒絕合入 |
| 21 | MD5 / SHA1 用於密碼或 ID | 彩虹表破解 | 強制使用 SHA256（`hashlib.sha256`）|
| 22 | AES-ECB 模式 | 模式重複暴露 | 使用 AES-GCM 或 AES-CBC+HMAC |
| 23 | 隨機數不安全 (`random.random()`) | 可預測 Token | 使用 `secrets.token_hex()` |
| 24 | 私鑰明文儲存 | 密鑰完全洩漏 | `SettingsService` + 加密 At-Rest |

#### 2.5 依賴與供應鏈類 (Dependencies & Supply Chain)

| # | 警報類型 | 危害 | 防範措施 |
| :---: | :--- | :--- | :--- |
| 25 | Known vulnerable dependency | 已知 CVE 漏洞 | `pip-audit` CI 掃描；Dependabot PR Auto-merge |
| 26 | Unpinned dependency version | 下游攻擊 | `requirements.txt` 固定版本 |
| 27 | Malicious package name (Typosquatting) | 惡意庫植入後門 | 審核 `pip install` 前確認官方名稱 |
| 28 | `eval()` / `exec()` 任意程式執行 | RCE | 禁止 `eval`；`bandit B307` |

#### 2.6 容器與基礎設施類 (Container & Infra)

| # | 警報類型 | 危害 | 防範措施 |
| :---: | :--- | :--- | :--- |
| 29 | 以 root 運行容器 | 容器逃逸風險 | Dockerfile `USER 1001` |
| 30 | 敏感 env 暴露於 `docker inspect` | 密鑰洩漏 | 改用 Kubernetes Secret + 掛載為 File |
| 31 | `COPY . .` 含 `.env` / `.git` | Git 歷史及密鑰進入映像 | `.dockerignore` 強制排除 |
| 32 | 未加密的 Persistent Volume | 靜態數據洩漏 | 使用加密 StorageClass (AES-256) |
| 33 | NodePort 80/443 直接暴露 | DDoS / 未授權存取 | Ingress + WAF 前置 |

#### 2.7 日誌與可觀測性類 (Logging & Observability)

| # | 警報類型 | 危害 | 防範措施 |
| :---: | :--- | :--- | :--- |
| 34 | 敏感資訊出現於 Trace / Span | 可觀測性平台洩漏 | `SecretRedactor` 在所有 `logger.info/debug` 前應用 |
| 35 | 完整 Stack Trace 暴露給用戶 | 洩漏內部結構 | Production 模式攔截 Exception，回傳通用錯誤碼 |
| 36 | 日誌保存週期過長（超過 90 天） | GDPR 違規、資料暴露 | OpenTelemetry 設定保留策略 ≤ 90 天 |

---

### 3. CI/CD 強制規則 (CI Enforcement)

```yaml
# .github/workflows/security.yml
security_scan:
  steps:
    - name: Bandit SAST Scan
      run: bandit -r src/ -ll -t B105,B106,B107,B307,B501,B602,B608 --exit-zero

    - name: Safe-SQL-Only Check (Rule #10)
      run: |
        ! grep -rn "f\"SELECT\|f'SELECT\|\" + \"\|' + '" src/ --include="*.py"

    - name: pip-audit (CVE Scan)
      run: pip-audit --requirement requirements.txt

    - name: Secret Leak Scan
      run: |
        ! grep -rn "api_key\s*=\s*[\"'][a-zA-Z0-9_\-]*[\"']" src/ --include="*.py"
```

---

### 4. SecretRedactor 標準實作 (Standard Implementation)

```python
# src/infrastructure/security/secret_redactor.py
import re
from typing import Any

class SecretRedactor:
    PATTERNS = [
        # API Keys (general)
        (re.compile(r'(?i)(api[_-]?key|token|secret|password)\s*[=:]\s*["\']?[\w\-\.]+["\']?'), r'\1=***REDACTED***'),
        # Bearer tokens
        (re.compile(r'Bearer\s+[\w\-\.]+'), 'Bearer ***REDACTED***'),
        # Financial API keys (Alpaca, Broker)
        (re.compile(r'[A-Z0-9]{20,}'), '***KEY***'),
    ]

    @classmethod
    def redact(cls, message: Any) -> str:
        text = str(message)
        for pattern, replacement in cls.PATTERNS:
            text = pattern.sub(replacement, text)
        return text
```

> [!CAUTION]
> `SecretRedactor` 必須在所有 `BaseAgent` 初始化時強制注入至 logging handler。禁止任何 Agent 或 Service 在脫敏前直接呼叫 `logger.info/debug`。

---

### 5. Webhook 認證標準 (Webhook Auth Standard)

```python
# FastAPI Dependency
from fastapi import Header, HTTPException
from src.infrastructure.services.settings_service import SettingsService
import hmac

async def require_api_key(
    x_api_key: str = Header(...),
    user_id: str = ...,
):
    expected_key = await SettingsService.get(user_id, "webhook_api_key")
    # ✅ 使用等時比較，防止 Timing Attack
    if not hmac.compare_digest(x_api_key, expected_key):
        raise HTTPException(status_code=401, detail="Unauthorized")
```

---

<a id="en"></a>

## 🇺🇸 Security Hardening Guide (v1.0)

### 1. Core Principles

| Principle | Rule | Enforcement |
| :--- | :--- | :--- |
| **No Plaintext Secrets** | All sensitive configs via `SettingsService.get()` | `bandit B105/B106/B107` |
| **Log Redaction** | All logs pass through `SecretRedactor.redact()` | `BaseAgent` mandatory injection |
| **Webhook Auth** | All inbound webhooks verify `X-API-Key` header | FastAPI Dependency |
| **Parameterized SQL** | No SQL string concatenation (`$1, $2` only) | Rule #10 CI grep AST |
| **account_id Isolation** | All cross-tenant queries filter by `account_id` | Repository design spec |

### 2. CI Security Gates

```bash
# Run all security checks
bandit -r src/ -ll -t B105,B106,B107,B307,B501,B602,B608
pip-audit --requirement requirements.txt
grep -rn "f\"SELECT" src/ --include="*.py" | wc -l  # must be 0
```

## 🔗 Bidirectional Links

- **API Standard**: [API端點規範](API端點規範-API-Endpoints-Standard)
- **Config Management**: [配置管理與動態演化](配置管理與動態演化-Config-and-Evolution-Spec)
- **CI Testing**: [CI 測試策略](測試策略與CI-Testing-Strategy-And-CI)
- **Tech Debt**: [技術債與待辦清單](技術債與待辦清單-Technical-Debt-And-Todos)
- **Engineering Rules**: [資料庫設計與代碼規範](資料庫設計與代碼規範-Database-Git-Standards)
