---
title: LLM 模型分層最佳化規劃 (LLM Tier Optimization Plan)
description: 評估與規劃多模型分層策略，涵蓋 NVIDIA NIM 免費資源、本機 Ollama 與 OpenRouter 階層配置。
tags: [llm, tiers, routing, nim, ollama, cost-optimization]
---

# LLM 模型分層最佳化規劃 (LLM Tier Optimization Plan)

> **導航跳轉 (Navigation)**: [Wiki 首頁 (Home)](../Home.md) | [產品需求規格總綱](../00_Product_Strategy/產品需求規格總綱-PRD-Master-System-Specs.md) | [LLM成本追蹤與模型分層](./LLM成本追蹤與模型分層-LLM-Cost-Tracking.md)

### 版本紀錄 (Version History)
| 日期 (Date) | 版本 (Version) | 變更說明 (Description) | 作者 (Author) |
| :--- | :--- | :--- | :--- |
| 2026-09-20 | v1.1.0 | 整併至 Wiki 後端智能層目錄，對齊 config/llm_tiers.yaml 與單一受眾標準 | Antigravity |
| 2026-06-14 | v1.0.0 | 初版模型階層審計報告 | AI Team |

---

### 角色導引 (Persona Guide)
- **目標受眾 (Target Audience)**: 🛠️ **後端 AI 工程師 (AI Backend Engineer)**
- **閱讀時間 (Reading Time)**: 約 3~4 分鐘 (Approx. 3-4 mins)
- **文件目的 (Purpose)**: 說明各階層（nano/fast/smart/advanced）之認知定位、模型選型、延遲目標與成本最佳化原則。

---

## 🇹🇼 繁體中文 (Traditional Chinese)

### 1. 認知分層架構 (Cognitive Tier Architecture)

| 階層 (Tier) | 認知層次 (Cognitive Level) | 典型應用場景 (Use Cases) | 目標延遲 (Target Latency) |
| :--- | :--- | :--- | :--- |
| **nano** | System 0 反射層 | 意圖分類、簡單路由、格式化校準 | $< 500\text{ ms}$ |
| **fast** | System 1 快思層 | 摘要生成、特徵提取、情緒分析 | $< 2\text{ s}$ |
| **smart** | System 2 慢想層 | 深度財務推理、多步決策、反思校正 | $< 5\text{ s}$ |
| **advanced** | System 2+ 深思層 | CIO 策略辯論、宏觀經濟推演 | $< 10\text{ s}$ |

### 2. 供應商配置與降級策略

核心原則：**免費算力優先，付費 API 保險**。

1. **Nano Tier**：
   - Primary: `mistralai/mistral-small-4-119b-2603` (NVIDIA NIM 免費)
   - Fallback 1: `gemma3:4b` (本地 Ollama 免費)
   - Fallback 2: `qwen2.5:7b` (本地 Ollama 免費)
2. **Fast Tier**：
   - Primary: `deepseek-ai/deepseek-v4-flash` (NVIDIA NIM 免費)
   - Fallback 1: `google/gemma-4-31b-it` (NVIDIA NIM 免費)
   - Fallback 2: `deepseek/deepseek-v4-flash` (OpenRouter 付費保險)
3. **Smart Tier**：
   - Primary: `deepseek-ai/deepseek-v4-pro` (NVIDIA NIM 免費)
   - Fallback 1: `qwen/qwen3-coder-480b-a35b-instruct` (NVIDIA NIM 免費)
   - Fallback 2: `qwen/qwen3.6-plus` (OpenRouter 付費保險)

---

## 🇬🇧 English

### 1. Tier Allocation Principles
We prioritize high-capacity free cloud tiers (NVIDIA NIM) and local private runtimes (Ollama), reserving paid commercial routes exclusively for fallback insurance.

---

### 參考資源 (References)
- **相關需求文檔 (Related Documents)**:
  - [Wiki 首頁 (Home)](../Home.md)
  - [產品需求規格總綱 (Master PRD)](../00_Product_Strategy/產品需求規格總綱-PRD-Master-System-Specs.md)
  - [LLM成本追蹤與模型分層](./LLM成本追蹤與模型分層-LLM-Cost-Tracking.md)
  - [條件裁決引擎產品規格](../00_Product_Strategy/條件裁決引擎產品規格-PRD-Reflex-Arbiter.md)
- **模型配置檔 (Config References)**:
  - 階層宣告: [config/llm_tiers.yaml](../../config/llm_tiers.yaml)
  - 模型目錄: [config/llm_providers.yaml](../../config/llm_providers.yaml)
