---
title: 死碼清除 (Dead Code Removal)
description: M-B1 至 M-B3 刪除沒有任何引用的模組與只剩自己測試的模組；每項刪除都要求全樹零命中，分層基準只縮小，不改變任何行為
tags: [cleanup, dead-code, layering, verification]
version: 1.0.0
created: 2026-10-19
updated: 2026-10-19
---

# 死碼清除 (Dead Code Removal)

### 版本紀錄 (Version History)

| Date | Version | 這一版換掉了哪個想法 | Author |
| :--- | :--- | :--- | :--- |
| 2026-10-19 | v1.0.0 | 初版。以前的做法是「看起來沒用就留著」；這一版改為每個模組都要全樹字串零命中才刪，三個獨立 PR（M-B1、M-B2、M-B3）執行。 | Claude Sonnet 5.5 |

---

> **English summary.** Three independent PRs removed modules with no references (M-B1 scheduler and memory-distillation services whose containers were retired 2026-08-02; M-B2 ten orphan modules plus `.streamlit/` and a stale verify script; M-B3 five modules only their own tests used). Each deletion required zero grep hits for the module name and every public symbol outside the file. No behaviour changed; the layering baseline only shrank.

## 刪了什麼、為什麼安全

| PR | 內容 | 為什麼安全 |
| :--- | :--- | :--- |
| M-B1 | `scheduler_service`、`memory_distillation_service` | 容器 08-02 已移除，Celery beat 取代；沒有任何匯入者。 |
| M-B2 | `market_data_repository`、`job_worker`、`llama_index_repository`、`ensemble_voting`、`concentration_strategy`、`cost_alert_system`、`per_user_cost_tracker`、`meta_prompt_agent`、`sensory_agent`、`domain/llm_tier`，另有 `.streamlit/`、`scripts/verify_phase_17_18.py` | 模組名與公開符號全樹零命中；Streamlit 介面早已不存在。 |
| M-B3 | `feedback_store`、`ingestion_service`、`telemetry_service`、`attribution_analyzer`、`redis_memory_repository`（連同只測它們的測試） | 除了自己的測試，沒有任何程式引用。 |

刻意保留：`gate_policy`（刻意未接線）、channels adapters（由 yaml 類別路徑載入）、skills impl、`celery_config`、`ibkr_service`、`llama_index_tools`、`deployment/postgres/init.sql`，以及任何被 `config/*.yaml` 引用的東西。M-B3 另有幾個「只剩測試引用」的模組（如 `model_scanner_service`、`multi_asset_backtest_engine`、`deterministic_council_service`）沒刪，因為它們的測試與其他模組共用檔案或與進行中的工作相關，留給後續判斷。

## 驗證指令

```bash
# 刪除前後都應為零命中（把 NAME 換成模組名與每個公開類別／函式）
git grep -n -I -w NAME -- . ':!wiki' ':!CHANGELOG.md' ':!.taskboard'
.venv/bin/python -m pytest tests/invariants tests/unit/config -q
.venv/bin/python -m tests.invariants.test_layering --update   # 只會縮小基準
scripts/ci_local.sh
```

M-B1 另把兩個模組加入 `tests/unit/core/test_memory_module_boundaries.py` 的 `DELETED_MODULES`，避免被悄悄復原。
