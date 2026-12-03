# 了解 HCL Domino REST API

HCL Domino REST API 是連接 Notes & Domino 與現代類 REST API 的中介軟體，主要消費和生產 JSON 資料。每個元素都有其自己的屬性（您可能會稱之為怪癖），需要考慮和決策。畢竟，設計功能就是在相互競爭的方法之間平衡權衡。

[![Understanding Domino REST API](../assets/images/UnderstandingKEEP640.png)](../assets/images/UnderstandingKEEP.png)

## Note 可以包含任何東西；API 不應該 {: #a-note-can-contain-anything-an-api-shouldnt}

Notes 資料庫中的文件 note（又稱文件）可以包含任意數量的項目。這些項目通常被稱為 _欄位_，但這個說法其實不準確。這些項目是自成一體的，描述了它們的資料類型、基數（單值或多值）和內容。與任何定義欄位的表單沒有固定的關係。

按照 _慣例_，文件包含一個名為 `Form` 的項目，指向文件「推定」可能包含的內容。**只是推定！** 文件可能不包含所引用表單中每個欄位的項目，可能包含由操作、代理或外部程式碼建立的項目，而這些項目在表單中沒有匹配的欄位，或者項目的資料類型與欄位定義不匹配。

此外，文件在其生命週期中可能會使用不同的表單查看，和/或更改其表單項目的值。

這些自由的功能不適合在 API 中公開。一個聲明「你會得到一些 JSON，但不能告訴你是什麼」的 API 用處有限。因此，如何定義要公開的資料形狀始終是需要考量的問題。最初的方法是在執行時直接使用表單設計，但發現這太受限制了。現在，_Schema 和 Scope 管理 UI_（又稱 **Admin UI**）使用表單設計作為輸入來定義接近 [JSON Schema](https://json-schema.org) 的 schema。最終的決定/限制是：

- 使用 `form` 項目的值將文件連結到 1:n 個 schema。
- 沒有 `form` 項目的文件在 API 中不可用，但可以對視圖和表單做出貢獻。
- 如果表單項目的值沒有匹配的 schema 定義，則它在 UI 中不可用。
- 任何啟用的 `form` 都有 1:n 個 schema。在 Domino REST API 中，它們被稱為 `mode` 或 `formMode`。
- 您可以使用 API 為不存在的表單建立 schema。這是有效的，因為使用的是文件表單項目的值，而不是表單本身。
- 特定使用者可以使用哪種模式由 `@Formula` 決定，該公式可以包含項目值、使用者名稱、群組和角色進行計算。這允許在 API 層面上映射權限和工作流程。
- 讀取和寫入將 note 項目值強制轉換為 schema 中定義的值。多值欄位作為陣列傳遞，而單值作為純量傳遞，無論項目內容為何。

## 安全性是聲明的，不是計算的 {: #security-is-declared-not-computed}

[Notes 的安全性](https://wissel.net/blog/2014/02/domino-development-back-to-basics-part-6-better-safe-than-sorry-security.html) 使用 ACL 條目和特殊的項目類型 `Reader`、`Name` 和 `Author` 來定義存取權限。由於這對所有應用程式都至關重要，因此 API 需要支援這一點：

- schema 的格式包含 `date-time` 或 `int64` 等值，已擴充為包括 `readers`、`names`、`authors` 和 `richtext`。這允許適當的資料映射。
- JSON 的布林資料類型映射為 0 和 1。

## 你是誰？視情況而定 {: #who-are-you-it-depends}

Domino 提供自己的身分來源，即 Domino 目錄。然而，這並不是客戶環境中使用的唯一選項。此外，應用程式需要 **代表您** 存取資料。為了適應這一點，Domino REST API 使用 [JWT](https://jwt.io) 權杖、定義的 [scope](../references/schemacomponents/scopes.md) 和符合 [OAuth 2.0](https://oauth.net/2/) 的授權服務：

- 授權是使用定義允許 scope 和使用者身分的 JWT 權杖提供的。
- 為使用者提供直接登入，可以將其停用。
- 可以設定信任第三方 JWT，因此可以使用您的企業 [IdP](https://en.wikipedia.org/wiki/Identity_provider) 簽發有效的 JWT。
- API 允許設定 OAuth 應用程式，提供 `client_id` 和 `client_secret`，讓使用者能授權應用程式在定義的 scope 範圍內存取 API。
- 管理 (8889)、指標 (8890) 和健康檢查 (8886) 端點使用儲存在 Domino REST API 設定中的 `identities : { ... }` 中的身分。預設情況下，未設定任何身分。

## 資料庫、schema 和 scope {: #databases-schemas-and-scopes}

![Databases schema and scopes](../assets/images/KeepSchemaToApp.png)

- 一個資料庫在其設計檔案資源中包含 1:n 個 schema 檔案。
- 每個 schema 包含 0:n 個表單定義。如果您只想讀取視圖/資料夾資料，則為 0。
- 每個表單定義包含 1:n 個模式。第一個模式稱為 `default`，用於文件建立。

- 當使用 [OData](https://www.odata.org) 存取時，需要一個 `odata` 模式。

- 欄位定義基於 JSON schema。
- NSF 資料庫中的每個 schema 都可以映射到目錄中的一個或多個 scope。
- scope 是用於 `?dataSource=` 的公共存取名稱。scope 名稱一旦使用就不應更改。但是，您可以隨時更改它們映射到的 schema。
- 每個 scope 一次只能映射到 **一個** schema。
- 每個 OAuth 應用程式可以儲存它想要存取的多個 scope。由管理員建立，而不是由呼叫應用程式建立。
- 在 OAuth 週期中，如果應用程式請求未定義的 scope 或未知的回調，請求將被拒絕。

## Rich Text

在 [深入細節](../references/usingdominorestapi/richtext/index.md) 之前，先回顧一下 IT 歷史。[Rich Text (RTF)](https://en.wikipedia.org/wiki/Rich_Text_Format) 由 Microsoft 於 1987 年制定。Notes/Domino 使用類似的規範。它本質上是一種容器格式，旨在支援 [純文字](https://www.youtube.com/watch?v=_mZBa3sqTrI)、格式化文字、圖片、附件、嵌入物件和佈局資訊。它是 [空白敏感的](https://twitter.com/jordwalke/status/1272431278868987904)，這是一個花哨的術語，意思是：能夠通過重複按空白鍵來「格式化」某些內容。

今天類似這些功能的容器格式有 [ECMA-376 (ISO/IEC-29500)](https://www.ecma-international.org/publications-and-standards/standards/ecma-376/) (又稱 Office Open XML)、[ISO/IEC 26300:2006](http://www.oasis-open.org/committees/download.php/19274/OpenDocument-v1.0ed2-cs1.pdf) (又稱 Open Document Format)，它們都是基於 XML 的，以及廣泛用於電子郵件的 [MIME (RFC 1341)](https://datatracker.ietf.org/doc/html/rfc1341)。主要用於文字處理器的 XML 格式不是 Web 原生的，而 MIME 沒有規定（畢竟它是 **多用途** 的）其內容部分 **並且** 也不是 Web 瀏覽器原生的。

基於源環境和目標環境的這種不匹配，設計了 Domino REST API 中 [處理 Rich Text](../references/usingdominorestapi/richtext/index.md) 的選項。

## 角色 {: #roles}

- **Domino 開發人員**：建立定義 NSF 資料庫中可存取資料的 **schema**。
- **Domino 管理員**：建立並啟用定義如何存取資料的 **scope**。還建立（可選）具有 `client_id` 和 `client_secret` 屬性的 OAuth 相容應用程式。
- **Volt MX 管理員**：設定 Volt MX 的 foundry 中介軟體，使用 foundry Domino REST API 適配器與 Domino REST API 互動。
- **應用程式開發人員**：利用 Domino REST API 端點、Volt MX 服務和前端工具（如 Volt Iris、VS Code 或任何選擇的工具和框架）開發應用程式。

在 [Domino REST API 角色](../references/usingdominorestapi/roles.md) 中閱讀更多關於它們的資訊。

<!--
## On the to-do list

- Schema doctor comparing schema to form to flag inconsistencies
- Form / document scan: check if documents contain edge cases
- More options of the JSON schema
-->
