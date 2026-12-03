---
hide:
  - toc
---

# 教學課程

這些教學課程旨在讓 Domino REST API 管理員以及 Notes 和 Web 開發人員熟悉 Domino REST API 的功能和用法。

## [快速入門](quickstart.md) {: #quickstart}

適用於具有 HCL Notes 和 HCL Domino 工作經驗、想要快速安裝、設定並開始使用 Domino REST API 的使用者。

## [安裝與設定](installconfig/index.md) {: #installation-and-configuration}

概述安裝 Domino REST API 的步驟,以及安裝後完成生產就緒部署所需的設定工作,確保您的 Domino 應用程式具備完整功能和安全的介面。

## [功能逐步引導](walkthrough/index.md) {: #capability-walkthrough}

逐步引導您使用和設定 Domino REST API,運用命令列、Postman、Domino REST API **Admin UI** 和程式碼範例。

## [使用 Admin UI](adminui.md) {: #using-admin-ui}

提供使用 **Admin UI** 設定和管理 Domino 資料庫的簡單逐步說明。引導您準備資料庫存取、登入、建立 schema 和 scope、設定表單、視圖和代理程式,最後從 **Admin UI** 登出。

## [使用 Postman 和 curl](postmancurl.md) {: #using-postman-and-curl}

引導您搭配 Postman 和 curl 使用 Domino REST API。

## [使用 Swagger UI](swagger.md) {: #using-swagger-ui}

引導您使用 Swagger UI 視覺化 Domino REST API 端點並與之互動。

## [OData 教學](odata/index.md) {: #odata-tutorial}

示範如何使用 Domino REST API 將資料從 Notes 資料庫匯出到 [OData](https://www.odata.org)。

## [擴充性教學](extensibility/index.md) {: #extensibility-tutorial}

引導您建立一個自訂 URL 端點,用於處理一般請求的批准和拒絕。

!!! note

    您需要熟悉 Java 和 Domino 才能進行本教學。

## 更多教學課程 {: #more-tutorials}

其他教學課程可在 [HCL Domino REST API Tutorials 頁面](https://opensource.hcltechsw.com/domino-keep-tutorials/index.html)取得。如需更多資訊,請參閱以下教學課程說明:

- [Domino ToDo Database 教學](https://opensource.hcltechsw.com/domino-keep-tutorials/pages/todo/index)

    適用於 Notes 和 Domino 開發人員。本教學將引導您完成:

    - 使用 XPages ToDo 應用程式。
    - 透過 Domino REST API Postman API 查看 ACL。
    - 為經過驗證的 Domino REST API 存取進行設定。
    - 使用 OData 在 Microsoft Excel 中存取資料 [^1]。所有步驟都透過 Domino REST API **Admin UI** 完成。

[^1]: Microsoft 和 Microsoft Excel 是 Microsoft Corporation 在美國和/或其他國家/地區的註冊商標或商標。

- [New Domino Database 教學](https://opensource.hcltechsw.com/domino-keep-tutorials/pages/domino-new/index)

    適用於剛接觸 Domino 的 Web 開發人員。本教學將引導您完成:

    - 建立新的 Domino 資料庫。
    - 為客戶和聯絡人新增表單。
    - 新增視圖。
    - 為經過驗證的 REST API 存取設定資料庫。
    - 更新資料庫的存取權限。某些步驟透過 Domino REST API **Admin UI** 完成,某些步驟透過 Postman 完成。

<!--
# 教學課程


這些教學課程旨在讓 Domino REST API 管理員以及 Notes 或 Web 開發人員熟悉 Domino REST API。

!!! note "重要"

    在開始教學課程之前,請確保 Domino REST API 已安裝並正在運行。如需更多資訊,請參閱[安裝和配置](../tutorial/installconfig/index.md)。

在本教學課程中,我們將使用資料庫 `Demo.nsf`。您可以從[可下載資源](../references/downloads.md)下載它。

## 下一步

本教學課程包含多個部分。您將了解如何將資料庫新增到 Domino REST API 配置中,以便 Domino REST API 可以存取其內容。您還將執行基本操作,例如查看資料庫清單、檢查視圖和表單、建立文件、刪除文件等。這些操作都可以使用 Admin UI 或 Postman/curl 執行。

!!! tip "忙碌專業人士的快速入門"

    如果您有 HCL Notes 和 HCL Domino 的工作經驗,並希望快速開始使用 Domino REST API,您可以直接前往[快速入門](../tutorial/quickstart.md)。

## 更多教學課程

其他教學課程可在[此處](https://opensource.hcltechsw.com/domino-keep-tutorials/)取得。如需更多資訊,請參閱以下說明: <!--and also [can be found here](https://opensource.hcltechsw.com/domino-keep-tutorials/):-->

<!--For new features, please see the [Office Round Trip Experience with Domino Documents](../tutorial/roundtrip.md)

### Notes 和 Domino 開發人員

請遵循適用於 Notes 和 Domino 開發人員的 [Domino ToDo Database](https://opensource.hcltechsw.com/domino-keep-tutorials/pages/todo/index) 教學課程。它將引導您完成:

- 使用 XPages ToDo 應用程式。
- 透過 Domino REST API Postman API 查看 ACL。
- 為經過驗證的 Domino REST API 存取進行配置。
- 使用 OData 在 Microsoft Excel 中存取資料 [^1]。所有步驟都透過 Domino REST API 管理 GUI 完成。

[^1]: Microsoft 和 Microsoft Excel 是 Microsoft Corporation 在美國和/或其他國家/地區的註冊商標或商標。

### Web 開發人員

如果您是 Domino 新手,請參閱適用於 Web 開發人員的 [New Domino Database](https://opensource.hcltechsw.com/domino-keep-tutorials/pages/domino-new/index) 教學課程。它將引導您完成:

- 建立新的 Domino 資料庫。
- 為客戶和聯絡人新增表單。
- 新增視圖。
- 為經過驗證的 REST API 存取配置資料庫。
- 更新資料庫的存取權限。某些步驟透過 Domino REST API 管理 GUI 完成,某些步驟透過 Postman 完成。

### OData

[教學課程](../tutorial/odata/index.md)示範如何使用 Domino REST API 將資料從 Notes 資料庫匯出到 [OData](https://www.odata.org)。

-->