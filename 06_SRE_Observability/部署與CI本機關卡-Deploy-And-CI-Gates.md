---
title: 部署與 CI 本機關卡 (Deploy & CI Gates)
description: 從本機到正式環境要過的關卡：部署前閘門、本機 CI 鏡像、PR 流程，以及已知的繞過方式與風險
tags: [deploy, ci, gate, sre, pull-request]
version: 1.0.0
created: 2026-10-17
updated: 2026-10-17
---

# 部署與 CI 本機關卡 (Deploy & CI Gates)

### 版本紀錄 (Version History)

| Date | Version | 這一版換掉了哪個想法 | Author |
| :--- | :--- | :--- | :--- |
| 2026-10-17 | v1.0 | 初版。以前「測試過就上線」，但正式容器直接掛載工作目錄，部署路徑完全不經過測試；這一版把關卡放在部署路徑上，並新增推送前的本機 CI 鏡像，避免 PR 才發現 CI 會失敗的步驟。 | Claude |

> **English summary.** Production containers bind-mount the working tree, so code goes live on restart. `scripts/predeploy_gate.sh` blocks dirty trees, non-main/non-tag HEADs, bad YAML and failing invariant/config tests; `scripts/ci_local.sh` mirrors the cheap CI gates (Alembic upgrade+check on a throwaway Postgres, Bandit, wiki links) before a push. `ALLOW_BRANCH_DEPLOY=1` is an audited override, not a normal path.

## 流程圖

```mermaid
flowchart LR
  D["開發分支 worktree"] --> T["先寫測試、再實作"]
  T --> L["scripts/ci_local.sh<br/>Alembic 升降 + check、Bandit、wiki 連結"]
  L --> P["git push（pre-push hook 約數分鐘）"]
  P --> PR["Pull Request → CI（Lab、前端、CodeQL、gitleaks）"]
  PR --> R{"審查"}
  R -->|合併 main| G["scripts/predeploy_gate.sh"]
  G -->|通過| U["docker compose up -d --no-deps --force-recreate<br/>mcp_server worker celery_beat"]
  U --> H["./start.sh health 與 /api/v1/mission/status"]
  G -.->|"ALLOW_BRANCH_DEPLOY=1（稽核）"| U
```

讀這張圖：實線是正常路徑；虛線是已知的覆寫路徑。覆寫會寫入 `backups/deploy_audit.log`，不是常態。

## 兩道關卡各自擋什麼

| 關卡 | 擋什麼 | 不擋什麼 |
| :--- | :--- | :--- |
| `predeploy_gate.sh` | 髒工作樹、HEAD 不是 `origin/main` 內容或標籤、YAML 解析失敗、alembic 多 head、`tests/unit/config`、`tests/invariants`、`tests/unit/deploy` 失敗 | 完整單元測試（約 18 分鐘，需另跑）；映像內相依版本 |
| `ci_local.sh` | Alembic `upgrade head` 後 `check` 發現 ORM 與遷移不一致、Bandit 中高風險、wiki 連結壞掉 | 單元測試、前端測試 |

## 行為與驗證指令

| 行為 | 驗證指令 |
| :--- | :--- |
| 在非 main 分支上部署會被拒絕 | `scripts/predeploy_gate.sh`（2026-10-17 在分支上實跑，回「HEAD … is not contained in origin/main」） |
| 新增資料表忘了寫 ORM 模型會讓 CI 的 `alembic check` 失敗 | `scripts/ci_local.sh`；PR #171 第一次 CI 即因此失敗，補上 `src/data/models.py` 的三個模型後通過 |
| 本機 CI 鏡像三關都過 | `scripts/ci_local.sh` → `ci_local: all gates passed` |

## 已知風險

- **正式容器掛載工作目錄**：`src`、`config`、`prompts` 是 bind mount，切換分支或合併會立即影響執行中的行程；操作前先確認 `git branch --show-current`。
- **只 recreate 不 build 時映像相依不會更新**：lockfile 的大版本升級（例如 starlette、mcp）要等映像重建才進容器，需單獨做並觀察健康檢查。
- **GitHub 分支保護尚未設定**：目前靠 CODEOWNERS 與人工審查；專案的 hermes hook 會擋直接推送 main，需走 PR。
