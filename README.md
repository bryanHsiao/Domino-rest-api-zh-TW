# HCL Domino REST API 文件：繁體中文社群翻譯

📖 **線上閱讀：<https://bryanhsiao.github.io/Domino-rest-api-zh-TW/>**

> ⚠️ **這是非官方的社群翻譯。** 我們盡力翻譯並持續跟上英文原文，但內容仍可能落後或有翻譯錯誤，一切以 [英文官方文件](https://opensource.hcltechsw.com/Domino-rest-api/) 為準。
>
> *This is an unofficial, community-maintained Traditional Chinese (zh-TW) translation of the [HCL Domino REST API documentation](https://github.com/HCL-TECH-SOFTWARE/Domino-rest-api). It aims to keep up with the English original, which remains authoritative.*

## 這是什麼

[HCL Domino REST API](https://opensource.hcltechsw.com/Domino-rest-api/)（DRAPI）官方文件的繁體中文翻譯，方便台灣的 Domino 開發者與管理者查閱。

- **原文 repo**：[HCL-TECH-SOFTWARE/Domino-rest-api](https://github.com/HCL-TECH-SOFTWARE/Domino-rest-api)
- **翻譯方式**：直接以原文 repo 為基礎，把 `docs/` 下的 Markdown 翻成中文。git 歷史跟原文相連，原文更新時用 `git merge` 同步，有衝突的地方就是需要重新翻譯的段落
- **翻譯進度**：見下方「同步狀態」

## 同步狀態

| 項目 | 狀態 |
|---|---|
| 翻譯基準 | 原文 PR #239（2025-11，DRAPI v1.1.6） |
| 原文最新 | v1.1.8 |
| 同步作業 | 已同步到 v1.1.8（2026-12-03），所有頁面皆已翻成中文；用詞統一與舊譯修潤持續進行中 |

## 不翻譯的內容

為了跟產品實際畫面和 API 對得上，以下保留英文：

- 程式碼、API 路徑、JSON key、設定值
- Admin UI 的按鈕與選單名稱（第一次出現時括號補中文）
- 產品與功能專有名詞，例如 Domino REST API、KeepConfig、scope、schema

## 回報問題

- **翻譯錯誤或語意不清**：請到本 repo 的 [Issues](https://github.com/bryanHsiao/Domino-rest-api-zh-TW/issues) 回報
- **英文原文本身的錯誤**：請回報到 [原文 repo](https://github.com/HCL-TECH-SOFTWARE/Domino-rest-api/issues)，不要回報到這裡

## 本機預覽

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install mkdocs-material mkdocs-awesome-pages-plugin mkdocs-git-revision-date-localized-plugin mike mkdocs-markdownextradata-plugin mkdocs-git-authors-plugin mkdocs-section-index
mkdocs serve
```

開啟 <http://127.0.0.1:8000>。

## 授權

- 原文 Copyright © HCL America, Inc.，依 [Apache License 2.0](LICENSE) 授權，原文的 [NOTICE](NOTICE) 一併保留
- 本 repo 修改了 `docs/` 下幾乎所有的 Markdown 檔案（翻譯為繁體中文），以及網站設定（`mkdocs.yml`、`theme_overrides/`、`.github/workflows/`）以標示非官方翻譯
- 翻譯內容同樣依 Apache License 2.0 授權
- HCL、Domino 等名稱與標誌為其所有者的商標，本 repo 使用它們僅為指稱原產品，不代表任何授權或背書
