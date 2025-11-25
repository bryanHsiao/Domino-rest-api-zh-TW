<!--
# Quickstart

This guide allows new users with working experience in HCL Notes and HCL Domino to quickly get started with Domino REST API. These are the steps:

- Download the installer or Container (a.k.a. Docker) image

- [Install](installconfig/index.md) and run the REST API

- Follow [the tutorials](../tutorial/index.md) to learn about [Admin UI](../tutorial/adminui.md)

- Read the introduction to the concepts, especially [schemas and scopes](../topicguides/understanding.md)

- Get to know [Postman and curl](../tutorial/postmancurl.md), two invaluable tools for REST usage

## Downloading Domino REST API

Log in to [My HCLSoftware Portal](https://my.hcltechsw.com/ "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../assets/images/external-link.svg){: style="height:15px;width:15px"} and download Domino REST API.

## Let's connect

-->
<!--
## What's New

Check [What's New](../whatsnew/index.md) to learn what's new in Domino REST API.

## The Domino REST API schema

You will find a snapshot of the Domino REST API schemas [here](../references/openapidefinitions.md). The actual schema however resides on your Domino REST API server instance as OpenAPI specification. You can read and explore it directly with your own data.
{: .alert .alert-danger}

## A few phrases you should know

- A database exposed on the API is referred to as a **scope**. The exposure happens through an entry in Domino REST API's configuration database by an administrator with `Editor` access there. The scope gets used in the URLs as `?dataSource=[scopename]`. Scopes for databases are lowercase only.
- The shape of data available is referred to as a **schema**. The schema is an json file in the design resources of the database. It gets created by a developer with `Designer` access to the NSF.
- A **Domino REST API Application** is an [OAuth](https://oauth.net/) compatible definition of a `client_id` and a `client_secret` as well as the list of permitted scopes.

- A **scope** points to a **schema** that is contained in a database. A database can have [**multiple schemas**](../assets/images/KeepSchemaToApp.png) for different use cases and a **schema** can be pointed to by **more than one scope**.

Pick the name of your **scope** wisely. It's the external name you share with others and thus hard to change without breaking external apps.
{: .alert .alert-danger}

## Let's get started

To get up and running quickly, you will need to:

- [Install](../tutorial/installconfig/index.md) Domino REST API on a Notes client or a Domino server.

- Pick a database you want to work with. You could use [demo.nsf](../references/downloads.md).

- Use the Domino REST API to create a **schema** REST access (if you dare, use Domino Designer).

  - Pick the forms and fields to expose.
  - Pick the views you want to be REST accessible.
  - Pick the agents. (Optional)

- Use the Domino REST API to create a **scope**.
- Try out the API.

You can use the built-in [Swagger API](../tutorial/swagger.md), [Postman and Curl](../tutorial/postmancurl.md), or the [Admin UI](../tutorial/adminui.md). To help you, use one of the following tutorials. We have a curl based [Domino REST API shell script](../references/downloads.md) for you to play with.

!!! tip

    Make sure to complete the [post installation steps](../tutorial/installconfig/configuration/index.md) to ensure proper operation.

### Tutorials

- Easy steps [on this site](../tutorial/index.md)

- A [tutorial for the skilled Notes developer](https://opensource.hcltechsw.com/domino-keep-tutorials/pages/todo/index)

- Similar to the previous one, but from the viewpoint of a [skilled web developer](https://opensource.hcltechsw.com/domino-keep-tutorials/pages/domino-new/index#pre-requisites)

- Explore on your own using a [Postman collection](../references/downloads.md)

![OpenAPI](../assets/images/postman.png)

The [Postman collection](../references/downloads.md) has sample interactions with the local sample `Demo.nsf`, go check it out.

### Roles

- **Domino developer** creates the **schema** that defines what data can be accessed in a nsf database.
- **Domino administrator** creates and activates the **scope** that defines how the data can be accessed. Also creates (optional) OAuth compatible applications with `client_id` and `client_secret` properties.
- **Volt MX administrator** configures Volt MX's foundry middleware to interact with Domino REST API using the foundry Domino REST API adapter
- **Application developer** develops applications leveraging Domino REST API Endpoints, Volt MX services and front-end tools like Volt MX Iris, VS Code or any tools and framework of choice

Read more about them in [Domino REST API roles](../references/usingdominorestapi/roles.md).

### Endpoints

Ensure your endpoints are [secure](../references/security/securingKEEPEndpoints.md).
Bring up a browser and verify that you can hit these endpoints:

| Endpoints | Ports | Details | Webpages |
| ---- | ---- | ---- | ----- |
| [Domino REST API Home Page](http://localhost:8880/) | 8880 | Start page | ![StartPage](../assets/images/startpage.png) |
| [Live Domino REST API](http://localhost:8880/openapi/index.html?url=/api/v1/schema/openapi.core.json) | 8880 | Interact live with the API | ![OpenAPI](../assets/images/OpenAPI.png) |
| [Admin UI](http://localhost:8880/admin/ui/) | 8880 | Login with an admin user. LocalDomainAdmin member | ![Admin Login](../assets/images/AdminLogin.png) |
| [Management API](http://localhost:8889/) | 8889 | Access to the log and runtime info | ![Server Info](../assets/images/mngmntconsole.png) |
| [Prometheus Metrics](http://localhost:8890/) | 8890 | Performance info in Prometheus format. Protected with basic authentication (metrics/metrics) | ![Performance Metris](../assets/images/PrometheusMetrics.png) |
| [Health check endpoint](http://localhost:8886/) | 8886 | Server healthcheck endpoint as used by Kubernetes or Openshift | |
| [Auth](http://localhost:8880/api/v1/auth) | 8880  | The endpoint, `[POST] http/s://${HOST}:8880/api/v1/auth`, is the default end point to exchange Domino web credentials for a JWT access token. For example, use the token in Postman request headers as a Bearer authentication header. You also can use your [own IdP](../howto/IdP/configuringIdentityProvider.md) to gain access tokens | |
 
### What's next?

Based on your interest, start by exploring the following sections of this documentation:

- Dive deeper into [installation and configuration](../tutorial/installconfig/index.md).

- Learn more about [using Domino REST API](../references/usingdominorestapi/index.md).

- Explore the internal [working of Domino REST API](../references/extensibility/howkeepworks.md) and know more about the [Barbican](../references/extensibility/barbican.md).
-->

# 快速入門

本指南旨在幫助具有 HCL Notes 和 HCL Domino 使用經驗的新使用者快速安裝、配置並開始使用 Domino REST API。按照本指南操作，您將能順利運行 Domino REST API，理解核心概念，並使用 Swagger UI、Postman 或 curl 等工具成功執行您的第一個 API 請求。

## 步驟 1：下載 Domino REST API

登入 [My HCLSoftware Portal](https://my.hcltechsw.com/) 並下載最新的 Domino REST API 安裝程式或容器 (Docker) 映像檔。更多資訊請參閱 [下載 Domino REST API](installconfig/install/downloaddrapi.md)。

## 步驟 2：安裝並運行 Domino REST API

請按照 [安裝與配置指南](https://opensource.hcltechsw.com/Domino-rest-api/tutorial/installconfig/index.html) 在 Domino 伺服器或 Notes 客戶端上安裝並啟動 REST API。

安裝完成後，請完成 [安裝後步驟](https://opensource.hcltechsw.com/Domino-rest-api/tutorial/installconfig/configuration/index.html) 以確保運作正常。

## 步驟 3：學習使用 Domino REST API 工具

- 探索 [Admin UI 教學](https://opensource.hcltechsw.com/Domino-rest-api/tutorial/adminui.html) 以了解基於 Web 的 API 管理。

- 理解核心概念，例如 [架構 (schemas) 和範圍 (scopes)](https://opensource.hcltechsw.com/Domino-rest-api/topicguides/understanding.html)。

- 熟悉 API 測試工具，如 [Postman 和 curl](https://opensource.hcltechsw.com/Domino-rest-api/tutorial/postmancurl.html)，這些是使用 REST API 的重要工具。

## 步驟 4：開始使用您的第一個資料庫

- 選擇一個要使用的資料庫。您可以使用範例 [demo.nsf](https://opensource.hcltechsw.com/Domino-rest-api/references/downloads.html)。

- 建立一個 **架構 (schema)**，定義資料結構以及您希望透過 REST 公開哪些欄位/表單。這需要由具有適當開發者權限的人員使用 Domino Designer 完成。

- 選擇您希望透過 REST 公開的視圖 (views)。

- (可選) 配置代理 (agents) 以供 REST 存取。

- 由 Domino 管理員透過 Domino REST API 管理工具建立一個 **範圍 (scope)** (這是您的資料庫/API 公開的外部別名)。

    !!! note
    
        Scope 名稱應為小寫，並且是 API URL 的一部分 (`?dataSource=[scopename]`)。

## 步驟 5：試用看看

- 使用以下一種或多種方法測試您的 API：

  - 內建的 [Swagger UI](https://opensource.hcltechsw.com/Domino-rest-api/tutorial/swagger.html)，可互動式地探索可用的端點。

  - 透過 [Postman](https://opensource.hcltechsw.com/Domino-rest-api/tutorial/postmancurl.html) 發送 API 請求。

  - 使用 [curl](https://opensource.hcltechsw.com/Domino-rest-api/tutorial/postmancurl.html) 指令或提供的 [Domino REST API shell script](https://opensource.hcltechsw.com/Domino-rest-api/references/downloads.html) 進行命令列測試。

## 附加資訊

### 理解關鍵角色

- **Domino 開發人員 (Domino Developer):** 建立 API 架構 (schemas)，定義 NSF 資料庫中可存取的資料。

- **Domino 管理員 (Domino Administrator):** 建立並啟用範圍 (scopes)，配置具有 client ID 和 secret 的 OAuth 相容應用程式。

- **Volt MX 管理員 (Volt MX Administrator):** 配置與 Volt MX Foundry 的中介軟體整合。

- **應用程式開發人員 (Application Developer):** 透過 Volt MX Iris、VS Code 或其他框架等工具，建構使用 Domino REST API 端點的應用程式。

了解更多關於 [Domino REST API 角色](https://opensource.hcltechsw.com/Domino-rest-api/references/usingdominorestapi/roles.html) 的資訊。

### 重要端點

確保您的端點是安全的。打開瀏覽器並驗證您是否可以訪問這些端點：

| 端點 | 連接埠 | 詳細資訊 |
| ---- | ---- | ---- |
| [Domino REST API 首頁](http://localhost:8880/) | 8880 | 起始頁面 |
| [Live Domino REST API](http://localhost:8880/openapi/index.html?url=/api/v1/schema/openapi.core.json) | 8880 | 與 API 進行即時互動 |
| [Admin UI](http://localhost:8880/admin/ui/) | 8880 | 使用管理員使用者登入。LocalDomainAdmin 成員 |
| [管理 API](http://localhost:8889/) | 8889 | 存取日誌和運行時資訊 |
| [Prometheus 指標](http://localhost:8890/) | 8890 | Prometheus 格式的效能資訊。受基本驗證保護 (metrics/metrics) |
| [健康檢查端點](http://localhost:8886/) | 8886 | Kubernetes 或 Openshift 使用的伺服器健康檢查端點 |
| [驗證 (Auth)](http://localhost:8880/api/v1/auth) | 8880  | 此端點 `[POST] http/s://${HOST}:8880/api/v1/auth` 是交換 Domino web 憑證以獲取 JWT 存取權杖的預設端點。例如，在 Postman 請求標頭中使用該權杖作為 Bearer 驗證標頭。您也可以使用 [您自己的 IdP](../howto/IdP/configuringIdentityProvider.md) 來獲取存取權杖 |

## 下一步？

根據您的目標，探索以下更多資源：

- 深入了解 [安裝與配置](https://opensource.hcltechsw.com/Domino-rest-api/tutorial/installconfig/index.html)

- 了解更多關於 [使用 Domino REST API](https://opensource.hcltechsw.com/Domino-rest-api/references/usingdominorestapi/index.html) 的資訊

- 探索 [內部運作原理](https://opensource.hcltechsw.com/Domino-rest-api/references/extensibility/howkeepworks.html) 以及安全層 [Barbican](https://opensource.hcltechsw.com/Domino-rest-api/references/extensibility/barbican.html)

## 加入社群並提供回饋

您的回饋非常寶貴。加入對話並透過以下方式獲得幫助：

- [HCLSoftware Digital Solutions 社群論壇](https://developer.ds.hcl-software.com/)

- [OpenNTF Discord 頻道](https://discord.com/invite/jmRHpDRnH4)

- 客戶支援資訊：[聯繫支援](https://opensource.hcltechsw.com/Domino-rest-api/references/support.html)
