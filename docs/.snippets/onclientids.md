## 客戶端 ID {: #client-ids}

使用 OpenID Connect（OIDC）或 OIDC-idpcat 為 HCL Domino 和 Domino REST API 設定外部身分提供者時，必須指定客戶端 ID。預設建議使用 `Domino` 作為 Domino REST API 伺服器的客戶端 ID。不過，視貴組織的設定而定，身分提供者的管理員可能會要求使用其他值。

**Admin UI** 和 Office Forms Based Authentication（OFBA）需要各自獨立的客戶端 ID（應用程式註冊）。若要支援這些功能，請至少在身分提供者中設定下列客戶端：

- Domino REST API 伺服器使用的客戶端。您可以將此客戶端命名為 `Domino` 或任何具描述性的名稱。客戶端密碼可以透過 `idpcat.nsf` 管理。
- Domino REST API **Admin UI** 使用的客戶端。您可以將此客戶端命名為 `keepadminui` 或任何具描述性的名稱。如果希望管理員透過外部身分提供者進行驗證，請設定此客戶端。
- 用於 OFBA 往返編輯 Office 文件的客戶端。您可以將此客戶端命名為 `keepofba` 或任何具描述性的名稱。

您也應該為每個連線至 Domino REST API 的自訂應用程式分別建立客戶端。
<!--
- Use a client secret for server-side applications.
- Use PKCE for public or browser-based clients.
-->
<!--
When configuring an external IdP using OIDC or OIDC-idpcat, you need to provide a clientId. It's recommended to use `Domino`, but the admins of your IdP might have other ideas. In any case, that's the clientId for the REST server. It's _NOT_ the one for the **Admin UI** or the Office Forms Based Authentication (OFBA) for attachment editing. To be fully operational, you need to configure at least three clients on your IdP:

- `Domino` for the server (client secret might be handeled by `idpcat.nsf`).
- `keepadminui` for the Domino REST API admin client. If you also want to use your IdP for Domino REST API **Admin UI** login.
- `keepofba` for the Office document round trip experience. If you also want to use your IdP for Domino REST API OFBA round trip editing authentication.
- One each for your custom client applications (with clientSecret for servers or PKCE for clients).

!!! tip "Use the internal IdP as learning resource"

    The application configuration provided by the internal IdP makes it easy to configure and retrieve client-specific JWT that have all the required fields. Test your application with that and use the defined properties, scopes foremost, to requests the external
    IdP client configurations.
-->