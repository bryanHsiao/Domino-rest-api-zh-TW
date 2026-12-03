# OpenAPI 定義和規範

Domino REST API 由多個 OpenAPI 3.0.2 規範驅動。每個 Domino 伺服器都根據其設定顯示規範。此外,每個設定的資料庫存取(稱為 scope)都可在您的伺服器上使用。

以下定義作為參考和指南,因此您可以在未安裝 API 的情況下了解 API。

!!! info "API 定義是個別的"

    根據您的伺服器設定,並非所有端點都將處於活動狀態。自訂存取定義在此處不可見

## Basis

Domino REST API 的主要 API。它允許存取文件、視圖、資料夾和代理程式。外部應用程式只需要此規範。

[使用 ReDoc 檢視器探索 basis API](https://redocly.github.io/redoc/?url=https://opensource.hcltechsw.com/Domino-rest-api/assets/downloads/openapi.basis.json)

[開啟 `openapi.basis.json` 檔案](https://opensource.hcltechsw.com/Domino-rest-api/assets/downloads/openapi.basis.json)

## Admin

存取管理功能,允許管理:

- 使用者
- 群組
- 存取控制清單 (ACL)

[使用 ReDoc 檢視器探索 admin API](https://redocly.github.io/redoc/?url=https://opensource.hcltechsw.com/Domino-rest-api/assets/downloads/openapi.admin.json)

[開啟 `openapi.admin.json` 檔案](https://opensource.hcltechsw.com/Domino-rest-api/assets/downloads/openapi.admin.json)

## Setup

setup API 提供端點來設定對資料庫的存取。您可以指定在 REST API 中提供哪些文件、視圖、資料夾、代理程式和項目。需要對資料庫的設計者存取權限和 `LocalKeepAdmins` 成員資格。

[使用 ReDoc 檢視器探索 setup API](https://redocly.github.io/redoc/?url=https://opensource.hcltechsw.com/Domino-rest-api/assets/downloads/openapi.setup.json)

[開啟 `openapi.setup.json` 檔案](https://opensource.hcltechsw.com/Domino-rest-api/assets/downloads/openapi.setup.json)

## PIM

PIM 代表「個人資訊管理」,包括對郵件、日曆、聯絡人、待辦事項和筆記本的存取。存取基於使用者對郵件資源的所有權。

[使用 ReDoc 檢視器探索 PIM API](https://redocly.github.io/redoc/?url=https://opensource.hcltechsw.com/Domino-rest-api/assets/downloads/openapi.pim.json)

[開啟 `openapi.pim.json` 檔案](https://opensource.hcltechsw.com/Domino-rest-api/assets/downloads/openapi.pim.json)

## POI

我們為紀念一個 [Apache 專案](https://poi.apache.org/)而如此命名此 API,該專案可以存取 Microsoft Office 格式。

[使用 ReDoc 檢視器探索 POI API](https://redocly.github.io/redoc/?url=https://opensource.hcltechsw.com/Domino-rest-api/assets/downloads/openapi.poi.json)

[開啟 `openapi.poi.json` 檔案](https://opensource.hcltechsw.com/Domino-rest-api/assets/downloads/openapi.poi.json)

## WebDAV

*Web 分散式製作和版本控制*或 WebDAV API 提供端點來執行遠端 Web 內容製作操作,支援 Domino REST API 的 Office 往返體驗和虛擬試算表功能。

!!! note

    不包括 `PROPFIND`、`LOCK` 和 `UNLOCK` 方法,因為 OpenAPI 不支援這些方法。

[開啟 `openapi.webdav.json` 檔案](../assets/downloads/openapi.webdav.json)

## WOPI

*Web 應用程式開放平台介面*或 WOPI 協定提供一組端點,可在 Domino 中對文件附件進行線上協作編輯。WOPI 是一個有詳細文件的開放協定,有關更多資訊,請參閱 [WOPI 文件](https://learn.microsoft.com/en-us/microsoft-365/cloud-storage-partner-program/rest/)。

[開啟 `openapi.wopi.json` 檔案](../assets/downloads/openapi.wopi.json)

## CalDAV

!!! warning

    CalDAV Extension APIs 為實驗性功能,尚未支援在生產環境中使用。

**CalDAV Extension APIs** 允許用戶端使用 CalDAV 協定存取和管理 Domino 日曆資料,從而實現日曆的互通性。

[開啟 `openapi.caldav.json` 檔案](../assets/downloads/openapi.caldav.json)

## CardDAV

!!! warning

    CardDAV Extension APIs 為實驗性功能,尚未支援在生產環境中使用。

**CardDAV Extension APIs** 允許用戶端使用 CalDAV 協定存取和管理 Domino 日曆資料,從而實現日曆的互通性。

[開啟 `openapi.carddav.json` 檔案](../assets/downloads/openapi.carddav.json)

## DXL

!!! warning

    DXL Extension APIs 為實驗性功能,尚未支援在生產環境中使用。

**DXL Extension APIs** 透過基於 DXL 的操作,以程式設計方式存取 Domino 設計元素,從而擴充 Domino 的設計管理功能。

[開啟 `openapi.dxlext.json` 檔案](../assets/downloads/openapi.dxlext.json)

## OpenAPI 擴充 {: #openapi-extensions}

OpenAPI 規範是可擴充的,一方面您可以定義超出[預設類型](https://spec.openapis.org/oas/v3.0.3#schema-object)的新資料類型,另一方面您可以引入以 `x-` 為前綴的新方法屬性。
新增了以下資料類型:

- Names : 從/到 Domino names 項目轉換
- Authors: 從/到 Domino authors 項目轉換
- Readers: 從/到 Domino readers 項目轉換
- RichText

### 自訂屬性 {: #custom-attributes}

| 名稱 | 值 | 目的 |
| :--- | :--- | :--- |
| x-keep-version | number | 自哪個 API 版本起處於活動狀態,由 `config.json` 管理 |
| x-keep-nofly | enum (SERVER,CLIENT,EOS) | 在哪種模式 client、server、light 中此功能不可用 |
| x-preview | boolean | 端點是否僅作為預覽版可用 |
| x-keep-scope | string | ANY, $SETUP &rarr; 端點的 scope 要求 |
| x-content-disposition | string | 指定內容使用(附件 vs. 內嵌) |
