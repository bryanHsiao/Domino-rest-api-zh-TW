# Domino REST API 介紹

## Domino REST API 能為您做什麼？ {: #what-can-the-domino-rest-api-do-for-you}

HCL Domino REST API 提供了一個安全的 REST API，可用於存取 HCL Domino 伺服器和資料庫。

Domino REST API 執行在 Windows/Linux/Mac 上的 Domino 和/或您的 Notes 用戶端上。擁有 Notes 和 Domino 使用經驗的人可以[快速上手](../tutorial/quickstart.md) Domino REST API。

Domino REST API 基於行業標準，允許從其他平台存取 Notes 和 Domino，遵循標準 API，具有可擴充性，並使用 Notes 和 Domino 的安全模型。Domino REST API 還將權力交還給開發人員，讓他們可以使用自己喜歡的程式語言進行開發。

*您可以點擊圖片中的主題以了解更多資訊。*

<object type="image/svg+xml" data="../assets/images/svg/keepblockdiagram.svg" width="100%">
打開 <a href="../assets/images/svg/keepblockdiagram.svg">概覽</a>
</object>

Domino REST API 旨在重建 Domino 作為世界級、現代化、符合標準、雲原生和企業級協作平台的地位。它為 Notes 和 Domino 添加了現代的 [REST API](https://www.redhat.com/en/topics/api/what-is-a-rest-api)，讓您可以使用自己選擇的工具獲得現代化的程式設計體驗。

傳統的 Domino 應用程式是面向文件的，通常基於批准模型：文件在業務生命週期中流轉，並在每個階段進行批准。Domino 開發人員為每個批准狀態開發單獨的使用者介面，供執行該狀態操作的人員使用。

<!-- prettier-ignore -->
!!! tip "哪裡有 **真正的** API 文件？"

    Domino REST API 使用基於 [OpenAPI](https://www.openapis.org) 的 API 規範。啟動 Domino REST API 並打開其 URL（取決於您的 Domino 伺服器 URL）後，即可查看其文件。這樣，您可以確保始終查看執行在您伺服器上的、最新且準確的規範。

Domino REST API 將存取控制從程式碼中移出，轉入設定中。但這意味著控制權保留在需要支援資料的人手中，而不是使用資料的人手中。Domino REST API 根據文件資料的內容和查看者，授予細粒度的存取權限（如讀取或寫入）。這種方法確保正確的人員可以對文件及其資料執行正確的操作。最重要的是，這意味著對資料品質的控制權保留在需要支援資料的人手中，而不是提供和使用資料的人手中。

![Barbican1](../assets/images/BarbicanInActionPart1.png)

例如，在員工提交費用報告的情況下，批准者和員工只能編輯與其角色相對應的欄位。批准者可能只能批准和添加備註，而員工可能只能提供主題、描述和成本。

這種透過設定管理的細粒度存取控制是 Domino REST API 獨一無二的地方。

此外，在 Domino REST API 中構建了現代 REST API，旨在將 Notes 和 Domino 帶入當前市場。Domino REST API 為 Domino 添加了 OpenAPI 指定的 REST API，並允許後者透過 HTTP、HTTPS 或 HTTP/2 與任何伺服器或用戶端通訊。使用 Domino REST API，任何使用 HTTPS 通訊的應用程式都可以存取 Domino 資料庫中的資料，從而將這些資料的可用性擴充到 Notes 用戶端之外。

![Basic KEEP Diagram](../assets/images/svg/Basic_KEEP_Diagram.svg)

例如，以前只能在 Notes 用戶端中查看的 Domino 資料庫資料，現在可以使用 Domino REST API 在行動應用程式上查看。請參閱 [使用案例](usecases.md) 以取得更多範例。

Domino REST API 安全且符合標準，使其成為您的 Notes 和 Domino 生態系統的正確選擇。

<!-- prettier-ignore -->
!!! info

    就像鞏固城堡的主堡（keep）一樣，Project Domino REST API 增強了 Notes 和 Domino 提供的現有功能。

<!-- prettier-ignore -->
Domino REST API 可以執行在您的開發者桌面上，您可以從您的 Notes 用戶端評估它。Domino REST API 可作為 Notes 和 Domino 12.0.2 及更高版本的附加元件，在 Windows（用戶端和伺服器）、Linux（伺服器）、Docker（伺服器）和 macOS（用戶端）上使用。

Domino REST API 既服務於 Domino 郵件，也服務於 Domino 應用程式，無論它們的工作方式有何不同。雖然 Domino 郵件允許使用者和郵件檔案之間的一對一映射（只有偶爾的例外），但 Domino 應用程式允許多個使用者存取同一個應用程式。Domino REST API 超越了這種差異，同時服務於 Domino 郵件和 Domino 應用程式。

![MailVsApplication](../assets/images/svg/MailVsApps.svg)

## Domino REST API 支援哪些應用程式？ {: #what-applications-does-domino-rest-api-support}

Domino REST API 旨在與以下應用程式配合使用：

- 直接存取 Domino 伺服器的桌面應用程式，可以用任何語言編寫，例如 Java、C#、Rust、[Electron](https://www.electronjs.org/)、[Jupyter](https://jupyter.org/)、[Python](https://www.python.org/)

- 託管在 Domino REST API 或其他地方的基於瀏覽器的應用程式，使用 HTML 和 JavaScript 編寫，例如 [ReactJS](https://reactjs.org/)、[VueJS](https://vuejs.org/)、[Svelte](https://svelte.dev/)、[Angular](https://angular.io/)、[VanillaJS](http://vanilla-js.com/)

- 基於應用程式伺服器的應用程式，例如 [NodeJS](https://nodejs.org/en/)、[HCL DX](https://www.hcltechsw.com/dx)、[Spring](https://spring.io/projects/spring-framework)、[SpringBoot](https://spring.io/projects/spring-boot)、[Vaadin](https://vaadin.com)、[Vert.x](https://vertx.io)、[Quarkus](https://quarkus.io)、[PHP](https://www.php.net/)、[WordPress](https://wordpress.com/)

- 命令列介面 (CLI)，包括但不限於 [curl](../references/usertools.md)

- [OData](https://www.odata.org) 感知應用程式，例如 SAP、Salesforce、Microsoft Excel、[Tableau](https://help.tableau.com/current/pro/desktop/en-us/examples_odata.htm)

- 低程式碼環境，如 [HCL Volt MX](https://www.hcltechsw.com/volt-mx)、[NodeRED](https://nodered.org/)

### Domino REST API 是安全的 {: #domino-rest-api-is-secure}

Domino REST API 預設是安全的，因為它繼承了 Notes 和 Domino 的所有 [安全功能](../references/security/index.md)。所有對資料庫的存取都使用 [JSON Web Token (JWT)](https://jwt.io/) 和 [Scopes](../references/security/authentication.md) 進行驗證。身分識別可以使用 Domino 憑證和/或您的企業 IdP（身分提供者），如 Keycloak 或 Active Directory。可以存取的資料庫或表單和視圖都明確列出。安全性擴充到由 [Barbican](../references/extensibility/barbican.md) 控制的欄位級讀/寫控制。

### 現代 Java API (Java 8++) {: #modern-java-api-java-8}

Project Domino REST API 使用重新設計的名為 Domino JNX (Domino Java Next) 的 Java API，該 API 遵循行業標準和最佳實踐。

### 基於 OpenAPI 3.0 的公共 API {: #public-api-based-on-openapi-30}

遵循 [API 優先](https://swagger.io/resources/articles/adopting-an-api-first-approach/) 的設計，並提供完整的互動式文件。公共 API 遵循 OpenAPI 3.0 設定的標準。您在伺服器上的 Swagger/Redoc 中看到的 OpenAPI 規範被 Domino REST API 動態用於驗證請求，因此您知道它們是最新的。

### 可擴充架構 {: #extensible-architecture}

Domino REST API 具有可擴充的架構，允許它從一個 Domino 伺服器提供多個 API 版本。目前支援 admin、core、CI/CD 和 PIM API，但 Domino REST API 可以擴充以添加更多 API。

### 用於 Schema、Scope 和 App 管理的 Web GUI {: #web-gui-for-schema-scope-and-app-management}

Domino REST API 提供了一個 [Web UI](../references/usingwebui/index.md)，方便管理 schema、scope 和應用程式。

### 設計、管理和資料 {: #design-admin-and-data}

除了應用程式設計和管理功能外，Domino REST API 還支援對文件進行 CRUD 操作、檢索集合（視圖和資料夾）、執行查詢，以及提交存取控制、設計和程式碼元素，同時維護和擴充 Domino 的安全模型。
