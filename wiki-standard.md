# Wiki 文件規範 (Wiki Standard)

> [!NOTE]
> 本文件定義了本專案 Wiki 的書寫標準，確保知識累積的一致性與可讀性。
> This document defines the writing standards for our project Wiki, ensuring consistency and readability of knowledge accumulation.

---

## 1. 雙語原則 (Bilingual Principles)

為了維持全球化開發的便利性，所有核心技術文件必須採用 **繁體中文 (Traditional Chinese)** 與 **英文 (English)** 雙語並行。
To maintain convenience for global development, all core technical documents must use both **Traditional Chinese** and **English**.

### 標註方式 (Annotation Format)
使用 HTML 註釋或區塊區分：
Use HTML comments or blocks to distinguish:

```markdown
<!-- TW -->
## 標題
內容描述...

<!-- EN -->
## Header
Content description...
```

或簡單的段落對照：
Or simple paragraph comparison:

> **[TW]** 內容描述...
> **[EN]** Content description...

---

## 2. 結構規範 (Structural Specs)

### 目錄與命名 (Directory & Naming)
- **檔名 (Filename)**: 採用 `[中文]-[英文]` 或 `[英文]` 格式。
- **連結 (Links)**: 優先使用 Wiki 內部連結 `[[Page-Name]]`。

### 文件範本 (File Template)
每個文件應包含：
Each document should include:

1. **標題 (H1 Title)**
2. **版本紀錄 (Version History)**: 表格形式。
3. **角色導引 (Persona Guide)**: 說明誰該看這份文件。
4. **核心內容 (Core Content)**: 雙語並行。
5. **參考資源 (References)**: 程式碼連結或外部文件。

---

## 3. 範例 (Example: Home.md)

````markdown
# AI Investment Advisor Wiki 🚀

### 版本紀錄 (Version History)
| Date | Version | Description | Author |
| :--- | :--- | :--- | :--- |
| 2026-05-09 | v7.0 | Bilingual Standardization | Antigravity |

---

<!-- TW -->
歡迎來到 AI Investment Advisor 的專業知識門戶。

<!-- EN -->
Welcome to the AI Investment Advisor knowledge portal.
````

---

## 4. 提交規範 (Commit Rules)

- 任何功能變更 (Feature) 必須同步更新對應的 Wiki。
- Any feature change must update the corresponding Wiki page.
- 嚴禁出現 404 斷鏈。
- No 404 broken links allowed.
