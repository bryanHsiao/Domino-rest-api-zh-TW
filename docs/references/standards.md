# 標準和詞彙表

提供 Domino REST API 的標準和常用術語參考。

## 標準 {: #standards}

盡可能實施開放標準,因為它們經過更徹底的審查,擁有更廣泛的支援,並促進更容易的互動。

<!--We love open standards, there are [so many to pick from](https://xkcd.com/927/).
When possible, we implement those since they are better scrutinized, have wider support, and make interaction easier.

In alphabetical order:-->

- [ECMA-404](https://www.json.org/json-en.html): JSON 資料交換標準(因為 XML 已經過時,而二進位格式...)

- [ISO 10646 / RFC 2277](https://tools.ietf.org/html/rfc2277): Unicode UTF-8,支援所有語言

- [ISO/IEC 20802-1:2016](https://www.iso.org/standard/69208.html): 開放資料協定 (OData) v4.0 — 第 1 部分:核心

- [ISO/IEC 20802-2:2016](https://www.iso.org/standard/69209.html): 開放資料協定 (OData) v4.0 — 第 2 部分:OData JSON

- [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601): 日期和時間資訊,時區感知

- [JSON Schema](https://datatracker.ietf.org/doc/draft-handrews-json-schema/): 即將推出的 JSON 結構規範標準

- [OpenAPI](http://spec.openapis.org/oas/v3.0.3): 由 [Linux 基金會](https://www.linuxfoundation.org/)提供的 REST API 標準

- [RFC 3886](https://tools.ietf.org/html/rfc3986): URI 通用語法

- [RFC 5246](https://tools.ietf.org/html/rfc5246): TLS 1.2(即將支援 [RFC8446](https://tools.ietf.org/html/rfc8446))

- [RFC 6797](https://tools.ietf.org/html/rfc6797): HTTP 嚴格傳輸安全

- [RFC 6838](https://tools.ietf.org/html/rfc6838): 媒體類型定義,例如標頭接受 applications/json

- [RFC 7230](https://tools.ietf.org/html/rfc7230): HTTP/1.1

- [RFC 7231](https://httpwg.org/specs/rfc7231.html): HTTP 狀態碼

- [RFC 7235](https://httpwg.org/specs/rfc7235.html): HTTP/1.1 身分驗證

- [RFC 7517](https://tools.ietf.org/html/rfc7517): JSON Web Key (JWK)

- [RFC 7519](https://tools.ietf.org/html/rfc7519): JSON Web Token (JWT)。除了登入和 OData 之外,所有端點都使用 JWT(OData 需要基本驗證,Excel 無法處理 JWT)

- [RFC 7540](https://tools.ietf.org/html/rfc7540): HTTP/2

- [RFC 7807](https://tools.ietf.org/html/rfc7807): HTTP API 的問題詳細資訊

- [RFC 8681](https://jmap.io/spec/rfc8621/): 郵件和其他的 JSON 實作

## 詞彙表 {: #glossary}

Domino REST API 的常用術語。

### JKS

Java KeyStore (JKS) 是 Java 專用的儲存庫,用於存放 TLS/SSL 驗證與安全通訊所使用的私鑰、公鑰憑證和受信任憑證。

### JWT

JSON Web Token (JWT) 是一種簽署過的權杖,用於驗證使用者,並在系統之間安全地傳遞身分和授權聲明。

### NSF

Notes 檔案系統

### PEM

Base64 ASCII 編碼安全憑證,用於 SSL 加密。包括授權和公鑰、私鑰和根金鑰。

### PIM

個人資訊管理,例如郵件日曆、聯絡人、筆記本/日誌、任務/待辦事項

### PKS

用於 SSL 加密的安全憑證。

### keepconfig.d

您可以修改 Domino REST API 某些設定的目錄。位於所有平台的 Domino 資料目錄中。例如,在 Linux 中,它位於 **`/local/notesdata/keepconfig.d`**。在 Windows 中,它位於 **`C:\Domino\Data\keepconfig.d`**。

### domino-keep.log

儲存日誌的預設檔案。它儲存在 `Notes/Domino` 資料目錄的 `IBM_TECHNICAL_SUPPORT` 子目錄中。有關更多資訊,請參閱[日誌記錄](../howto/production/logging.md)。