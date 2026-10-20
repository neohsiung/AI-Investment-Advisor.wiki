---
title: GEX 與 Kalman 護欄不捏造資料 (Guards Never Fabricate Data)
description: 無真實選擇權鏈或價格歷史時，GEX／Kalman 護欄回「不適用」並帶 fallback_reason，不再輸出看似真實的數字，也不擋單
tags: [fail-silent, risk-gateway, gex, kalman, guards]
version: 1.0.0
created: 2026-10-19
updated: 2026-10-19
---

# GEX 與 Kalman 護欄不捏造資料 (Guards Never Fabricate Data)

### 版本紀錄 (Version History)

| Date | Version | 這一版換掉了哪個想法 | Author |
| :--- | :--- | :--- | :--- |
| 2026-10-19 | v1.0.0 | 初版。以前 GEX／Kalman 護欄在沒有真實資料時用合成輸入算出看似真實的數字；這一版改為標記 `fallback_reason`，風控閘道視為 `not_applicable`。 | Claude Sonnet 5.5 |

---

> **English summary.** The option-gamma-exposure (GEX) guard and the Kalman pairs guard used to compute
> numbers from fabricated inputs (a synthetic option chain; a pair series seeded by the per-process `hash()`)
> and report them like measurements. They now return `fallback_reason` (`no_options_chain_provider`,
> `synthetic_series`) and the risk gateway records `{"status": "not_applicable", "fallback_reason": ...}` in
> `guard_details`: no regime, no numbers, no block. `unified_risk_gateway_service.py` joins the fail-silent
> check's `DECISION_PATH_MODULES`. This is a defect fix, not a policy loosening, but it removes a guard that
> could block orders on invented numbers.

## 問題

- GEX：`src` 沒有任何 `get_options_chain` 實作，護欄永遠看不到真實選擇權鏈，卻以合成鏈算出體制與 Net GEX，且無標記。
- Kalman：合成序列用 `random.Random(hash(...))`，`PYTHONHASHSEED` 未固定，每個行程結果不同；合成 Z 分數還可能觸發熔斷。
- 兩者都違反「決策路徑不得靜默失敗」（約束 #0）。

## 現在的行為

- GEX 無鏈：`regime=UNAVAILABLE_NO_OPTIONS_CHAIN`、數值為 0、`requires_protection=False`、`fallback_reason="no_options_chain_provider"`。
- Kalman 合成序列：種子改為 `zlib.crc32`（跨行程一致），`fallback_reason="synthetic_series"`，`requires_circuit_breaker` 強制 False。
- 風控閘道：兩者在 `guard_details` 記為 `not_applicable` 並附原因，不阻擋、不當作通過。
- `enable_option_gamma_exposure_gex` schema 預設改為 false。

```mermaid
flowchart LR
  subgraph 修正前
    A1[無選擇權鏈] --> B1[合成鏈] --> C1[POSITIVE_GAMMA_STICKY 等體制與數字] --> D1[guard_details 看似真實]
    A2[無價格歷史] --> B2["hash() 種子合成序列"] --> C2[Z 分數可熔斷] --> D2[可能擋單]
  end
  subgraph 修正後
    A3[無選擇權鏈] --> E3[fallback_reason] --> F3["not_applicable，不擋"]
    A4[無價格歷史] --> E4["crc32 種子 + synthetic_series"] --> F4["not_applicable，不擋"]
  end
```

## 驗證指令

```bash
.venv/bin/python -m pytest tests/unit/services/test_l7_guard_fail_silent.py tests/bdd/test_synthetic_data_never_blocks_bdd.py tests/unit/test_fail_silent_policy.py -q
grep -n "unified_risk_gateway_service" tests/unit/test_fail_silent_policy.py
```

正式環境的實際設定值要另外查（schema 預設不等於正式狀態）：

```sql
SELECT value FROM settings WHERE key = 'enable_option_gamma_exposure_gex';
```
