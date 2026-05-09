# 前端主題系統 (Frontend Theme System)

> **[繁體中文 (Traditional Chinese)](#zh) | [English](#en)**

### 版本紀錄 (Version History)

| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-04-18 | v1.0 | 初版：紀錄設計系統與 `ThemeService` 整合邏輯。 | Antigravity |

---

<a id="zh"></a>

## 🇹🇼 前端主題系統概覽 (v1.0)

本文件詳解 `src/styles/` 下的設計系統與 `src/services/theme_service.py` 的動態主題切換機制。

### 1. 核心設計原則

- **變數驅動 (Variable-Driven)**: 基於 CSS Variables (`--saas-*`) 構建所有介面。
- **動態注入 (Dynamic Injection)**: `ThemeService` 根據用戶選擇或 OS 設定 (`prefers-color-scheme`) 動態產生 CSS 變數區塊。
- **高密度設計 (High Density)**: 針對專業投資分析設計，減少間距，增加資訊密度。
- **視覺一致性**: 使用 Google Fonts `Inter` (正文) 與 `Outfit` (標題)。

### 2. 檔案目錄結構

| 檔案/路徑 | 說明 |
| :--- | :--- |
| `src/styles/design_system.css` | 結構性 CSS 規範（間距、圓角、Typography、Streamlit 元件覆蓋）。 |
| `src/styles/themes/light.json` | 淺色模式顏色配置。 |
| `src/styles/themes/dark.json` | 深色模式顏色配置。 |
| `src/services/theme_service.py` | 主題加載、CSS 生成與 Plotly 模板同步服務。 |

### 3. 動態主題切換機制

`ThemeService.generate_theme_css()` 會輸出包含 Media Query 的 CSS：

```css
/* Light mode (default) */
:root {
    --saas-primary: #6C5CE7;
    /* ... other vars */
}

/* Dark mode (follows OS) */
@media (prefers-color-scheme: dark) {
    :root {
        --saas-primary: #A78BFA;
        /* ... other vars */
    }
}
```

### 4. 常用變數定義 (Common Variables)

| 變數 | 說明 |
| :--- | :--- |
| `--saas-primary` | 品牌主色 (Purple)。 |
| `--saas-bg` | 背景底色。 |
| `--saas-card-bg` | 卡片/容器背景色。 |
| `--saas-border` | 線條與邊框顏色。 |
| `--saas-text-main` | 主要文字顏色。 |
| `--saas-text-muted` | 輔助/灰度文字顏色。 |

### 5. 如何擴展主題

1. 在 `src/styles/themes/` 下新增 `{theme_name}.json`。
2. 確保色彩映射與 `light.json` 欄位一致。
3. `ThemeService` 會自動識別並加載。

---

<a id="en"></a>

## 🇺🇸 Frontend Theme System (v1.0)

Detailed explanation of the multi-tenant theme architecture and the Design System integration.

### 1. Key Features

- **Dynamic CSS Variable Injection**: Colors are loaded from JSON and injected into the DOM at runtime.
- **Auto Dark Mode Support**: Uses `prefers-color-scheme` media queries to follow OS preferences.
- **SaaS Aesthetics**: Implements glassmorphism, subtle shadows, and professional typography (`Inter` & `Outfit`).
- **Streamlit Overrides**: Comprehensive styles to make Streamlit feel like a custom-built Pro-SaaS.

### 2. Implementation Guide

To apply themes in a Streamlit page:

```python
from src.services.theme_service import ThemeService

theme_svc = ThemeService()
css, mode, details = theme_svc.generate_theme_css()
st.markdown(f"<style>{css}</style>", unsafe_allow_html=True)
```

## 🔗 相關文件 (Related Documents)

- **服務層**: [[服務層開發指南-Service-Layer-Blueprints]]
- **環境設定**: [[環境設定與本地開發-Environment-Local-Dev]]
