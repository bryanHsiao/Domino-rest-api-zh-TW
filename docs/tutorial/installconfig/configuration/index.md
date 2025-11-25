# 安裝後

安裝後，Domino REST API 將在連接埠 8880 上運行，使用 HTTP 和用於單一伺服器使用的臨時 JWT token。這很適合試用，但尚未準備好用於生產環境。需要執行以下配置任務來完成**值得用於生產環境**的 Domino REST API 部署，並確保完整的功能和與 Domino 應用程式的安全介面。

!!! caution "重要"

    - 在部署到生產環境之前，您應該熟悉所有[配置參數](../../../references/configuration/parameters.md)和[安全性](../../../references/security/index.md)設定。
    - Domino REST API 遵循所有 Domino 存取控制機制，不允許匿名存取。有關更多資訊，請參閱[存取控制](../../../references/accesscontrol.md)。

## [檢查連線](connectivity.md)

安裝後，請確保連線正常運作。

## [安全連接埠](secureport.md)

生產環境必須在任何客戶端和 Domino REST API 伺服器之間進行加密通訊。Domino REST API 使用多個連接埠，了解如何保護它們。

## [設定功能帳戶](setupfunctionalaccount.md)

有一系列端點未與一般使用者 ID 關聯：

- 管理控制台 (Port 8889)
- 指標端點 (Port 8890)
- 健康檢查 (Port 8886)

要啟用對這些連接埠的存取，您需要功能帳戶。

## [配置 JWT](jwtconfig.md)

Domino REST API 使用 JSON Web Token (JWT) 進行授權。為了允許在不部署外部身分提供者 (IdP) 的情況下使用 Domino REST API，可以將 Domino REST API 配置為在通過 Domino 憑證驗證後提供 JWT。

JWT token 也可以在伺服器之間共享，以啟用 Domino REST API 的 SSO (單一登入)。

## [管理資料庫](admingroup.md)

作為 Domino REST API 安裝的一部分，會在 Domino 伺服器上建立資料庫。這些資料庫必須像其他生產資料庫一樣進行保護和管理。

## [讓資料庫可透過 REST API 存取](exposedb.md)

要讓資料庫在 Domino REST API 上可用，請建立一個 Domino REST API schema 並將其連結到一個公開可見的 scope。Schema 定義了哪些文件（基於其 form 項目值）、視圖、資料夾和代理可透過 HTTP 呼叫。

<!--

## [Enable a database](../../howto/database/enablingadb.md)

To make a database available on the Domino REST API, create a Domino REST API `schema` and link it to a publicly visible `scope`. The schema defines what documents, based on the value of their `form` item, views, folders, and agents are available for a call via HTTP.

## [Configure JWT](../../references/security/authentication.md)

Domino REST API uses JSON Web Token (JWT) for Authorization. To allow using Domino REST API without the deployment of an external Identity Provider (IdP), Domino REST API can be configured to provide a JWT after authentication with Domino credentials.

## [Sharing JWT between servers](../../references/security/encryption.md)

JWT token can be shared between servers, effectively enabling SSO (Single Sign On) for Domino REST API. It's LTPA for grownups.

## [Configure OAuth access for apps](../../tutorial/adminui.md)

The Admin UI allows to configure database schemas, server scopes and OAuth applications (Domino functioning as IdP).
-->

<!--# Configuration

This section describes how to configure your Domino REST API after installation
-->