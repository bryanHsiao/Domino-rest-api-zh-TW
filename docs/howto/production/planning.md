# 規劃您的應用程式

Domino REST API 允許靈活地使用 Domino 作為 NoSQL 資料存儲。這種靈活性要求您根據 Domino REST API 的特性進行周密規劃並考慮幾個問題。

## 關於此任務

本程序將引導您透過考慮以下關鍵標準來規劃您的應用程式:

- 應用程式類型
- 身份驗證
- 存取管理

## 程序

1. 確定您要建立的應用程式類型。

    - 如果您的應用程式是行動應用程式、桌面應用程式(包括 Microsoft Excel[^1])或使用 cURL 的命令列,則需要直接存取伺服器。

        [^1]: Microsoft 和 Microsoft Excel 是 Microsoft Corporation 在美國和/或其他國家的註冊商標或商標。

        ![本地應用程式](../../assets/images/access/LocalApp.png)

    - 如果您的應用程式是使用 ReactJS 或 Angular 等框架建立的 Web 應用程式,您可以將靜態檔案託管在 `keepweb.d` 目錄或您選擇的 Domino 伺服器上。

        ![Domino REST API 屬性](../../assets/images/access/WebApp-local.png)

        ![Domino REST API 屬性](../../assets/images/access/WebApp-nginx.png)

    - 如果您正在使用 NodeJS、Ruby、Spring Boot、PHP、Rust 或 Go 等技術建立基於伺服器的應用程式,它可以充當 Domino REST API 與另一個應用程式之間的中介。請注意,這種類型的應用程式不支援開放存取,需要額外的憑證。

        ![應用程式伺服器](../../assets/images/access/AppServer-App.png)

2. 確定您要為應用程式實作的身份驗證方法。

    - 您可以使用 Domino REST API,它提供一個端點,允許您將 Domino 使用者名稱和密碼交換為 JWT 存取權杖。

    - 對於更強大和靈活的身份驗證方法,您可以使用外部身份提供者 (IdP),它會在 OAuth 流程的結果中產生 JWT 存取權杖。請參考以下圖表以更好地理解 OAuth 流程。

        ![Domino REST API 屬性](../../assets/images/OAuthDance.png)

3. 透過 Domino REST API 配置微調您的存取權限。Domino REST API 允許您:

    - 執行 DQL 查詢。可以使用 `@Formula` 進一步微調存取權限。
    - 發布程式碼片段(JS 或 Groovy)以供執行。
    - 如果使用者擁有合適的金鑰,則解密加密項目。
    - 指定要在 API 上公開的視圖。
    - 指定要在 API 上公開的代理程式。

    - 指定要在 API 上公開的表單。在這裡,[Barbican 的功能](../../references/extensibility/barbican.md)用於根據文件資料和當前使用者調整欄位存取,允許基於 API 的資料完整性。

    ![Domino REST API 屬性](../../assets/images/access/KEEPproperties.png)

<!--
# Planning your application

Domino REST API allows a very flexible approach to utilize Domino as your NoSQL data store. This flexibility requires that you plan well and consider a number of questions, based on Domino REST API's properties.

## Application type

Determine what type of application you want to build.

If the planned application is mobile, desktop (including Excel), or just uses a command line with curl, it would use direct access.

![Local applications](../../assets/images/access/LocalApp.png)

If the planned application is a web application, build using ReactJS, Angular, etc, you can host the static application files in `keepweb.d` directory or your Domino server of choice.

![Domino REST API Properties](../assets/images/access/WebApp-local.png)

![Domino REST API Properties](../assets/images/access/WebApp-nginx.png)

Finally, if the planned application is application-server-based, like NodeJS, Ruby, SpringBoot, PHP RUST or Go, it can sit between Domino REST API and the application. This type of application doesn't support open access and requires additional credentials.

![Application server](../assets/images/access/AppServer-App.png)

## Authentication

Domino REST API provides an endpoint to exchange a Domino user name and password for a JWT Access Token. This is a great way to get started.

For more robust and flexible authentication, the use of an external identity provider (IdP) that generates the JWT access token as result of an OAuth flow is recommended.

![Domino REST API Properties](../assets/images/OAuthDance.png)

## Detailed access management

The Domino REST API configuration allows you to fine tune access permissions. Domino REST API allows you to:

- Execute DQL queries. Further access can be fine tuned using an `@Formula`.
- Post code snippets (JS or Groovy) for execution.
- Decrypt encrypted items, if the user has a suitable key.
- Specify which views to expose on the API.
- Specify which agents to expose on the API.

- Specify which forms to expose on the API. Here, [the Barbican's capabilities](../references/extensibility/barbican.md) is used to tailor field access based on document data and current user, allowing for API-based data integrity.

![Domino REST API Properties](../assets/images/access/KEEPproperties.png)
-->
