---
title: 外部服務配額守衛 (External Quota & Rate Governor)
description: 外部相依服務 (Polygon, FRED, Tavily, eToro, LiteLLM) 60% 容量利用率剛性防護與 40% 安全彈性空間治理
tags: [governance, quota, rate-limit, sre, resiliency, polygon, fred, tavily, etoro, litellm]
version: 1.0.0
created: 2026-09-25
updated: 2026-09-25
---

| 日期 (Date) | 版本 (Version) | 變更說明 (Description) | 作者 (Author) |
| :--- | :--- | :--- | :--- |
| 2026-09-25 | v1.0.0 | 建立中央配額與速率守衛，落實 60% 利用率上限、防抖平滑排隊與單元測試隔離。 / Established central quota and rate governor enforcing <= 60% capacity utilization, debounce smoothing queue, and test hermeticity. | Antigravity |

---

# 🛡️ 外部服務配額守衛 (External Quota Governor)

> **硬性約束 (Hard Invariant)**：所有外部相依工具之使用率必須嚴格維持在 **60% 以下**，保留至少 **40% 的安全彈性緩衝**，以因應暴增突波、緊急避險停損與手動使用者操作。
> **Hard Invariant**: Usage of all external dependencies must strictly remain **under 60% of official capacity**, preserving at least **40% headroom** for traffic bursts, emergency liquidation, and manual user operations.

---

## 1. 為什麼需要配額守衛 (Why This Exists)

在多 Agent 與非同步排程系統中，外部 API 呼叫面臨三大致命威脅：
1. **API 超限封鎖 (Rate Limit Exceeded / 429)**：例如免費層 Polygon (5 req/min) 或 Tavily 被高頻循環打滿，造成全站行情或新聞中斷。
2. **緊急操作無配額**：當黑天鵝發生需執行緊急平倉對沖時，若背景攝取或巡檢把配額消耗殆盡，交易指令會被阻斷。
3. **無防抖導致密集併發**：短時間內重複並行發送相同請求，引發遠端反爬蟲機制或暫時性封鎖。

---

## 2. 外部服務配額規則矩陣 (`QuotaRule`)

程式碼位置：`src/infrastructure/governance/quota_governor.py`

| 服務名稱 (`provider`) | 官方名義上限 (`limit_count`) | 滑動窗口 (`window_seconds`) | 最大利用率 (`utilization_cap`) | 60% 限制水位 (`max_allowed_count`) | 最小間隔防抖 (`min_interval_seconds`) | 保留彈性空間 (`headroom_pct`) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Polygon** | 5 次 | 60 秒 (1 分鐘) | **60%** | **最多 3 次 / 分** | 15.0 秒 | $\ge 40.0\%$ |
| **FRED** | 120 次 | 60 秒 (1 分鐘) | **60%** | **最多 72 次 / 分** | 0.5 秒 | $\ge 40.0\%$ |
| **Tavily** | 33 次 | 86,400 秒 (1 天) | **60%** | **最多 20 次 / 天** | 2.0 秒 | $\ge 40.0\%$ |
| **eToro** | 10 次 | 1 秒 | **60%** | **最多 6 次 / 秒** | 170 毫秒 | $\ge 40.0\%$ |
| **LiteLLM** | 60 RPM | 60 秒 (1 分鐘) | **60%** | **最多 36 次 / 分** | 0.2 秒 | $\ge 40.0\%$ |

---

## 3. 核心設計與運作模式 (`ExternalQuotaGovernor`)

### 3.1 單例模式與滑動窗口
- 全域單例：透過 `ExternalQuotaGovernor.get_instance()` 存取。
- 雙重檢查：
  1. **間隔檢查 (Debounce)**：若距離上次呼叫未滿 `min_interval_seconds`，立即拒絕或排隊。
  2. **容量檢查 (Capacity Cap)**：清理過期滑動窗口後，若當前次數已達 `max_allowed_count`，立即拒絕或排隊。

### 3.2 兩種使用介面
1. **立即檢查 (Non-blocking)**：
   ```python
   governor = ExternalQuotaGovernor.get_instance()
   if not governor.can_acquire("polygon"):
       logger.warning("Polygon 60% cap reached; deferring to secondary provider.")
       return {}
   governor.record_usage("polygon")
   ```
2. **非同步平滑等待 (Async Smoothing Queue)**：
   ```python
   ok = await governor.acquire("etoro", wait=True, max_wait_seconds=5.0)
   if not ok:
       raise RateLimitExceeded("Unable to acquire quota within 5 seconds")
   ```

### 3.3 即時遙測與觀測指標 (`get_status`)
每個 provider 均可透過 `governor.get_status(provider)` 取得實時統計：
```json
{
  "provider": "polygon",
  "managed": true,
  "window_seconds": 60.0,
  "official_limit": 5,
  "effective_cap_60pct": 3,
  "current_window_usage": 1,
  "official_utilization": 0.2,
  "capped_utilization": 0.333,
  "headroom_pct": 80.0,
  "can_acquire_now": true
}
```

---

## 4. 單元測試隔離規範 (Hermetic Testing)

### 4.1 問題與根因 (The Leaky Singleton Problem)
由於 `ExternalQuotaGovernor` 為進程內單例，若測試 A 呼叫了真實 Provider 記錄了請求時間戳（如 Polygon 的 15 秒間隔防抖），同進程內緊接著執行的測試 B 會立即判定配額不足或處於防抖冷卻中，導致請求被攔截且 `requests.get` 未被調用。

### 4.2 解決方案：全域測試隔離 Fixture
在 `tests/conftest.py` 中宣告 `autouse=True` fixture：
```python
@pytest.fixture(autouse=True)
def isolate_quota_governor():
    """Keep external quota governor state hermetic across unit tests."""
    from src.infrastructure.governance.quota_governor import ExternalQuotaGovernor
    ExternalQuotaGovernor.get_instance().reset()
    yield
    ExternalQuotaGovernor.get_instance().reset()
```
- 每個測試執行前與執行後自動清空時間戳歷史與防抖游標。
- 單獨測試模組（如 `test_polygon_provider.py`、`test_fred_service.py`）亦內建區域重置 fixture，提供多層防護。

---

## 5. 相關文件 (Related Docs)

- [[交易服務-Trading-Services|交易服務 (Trading Services)]]
- [[哨兵與風控服務-Sentinel-Risk-Services|哨兵與風控服務 (Sentinel & Risk Services)]]
- [[量化策略契約與演化生命週期-Strategy-Lifecycle-Evolution|量化策略契約與演化生命週期]]
- [[冷備份與可觀測性-Cold-Backup-Observability|冷備份與可觀測性]]
