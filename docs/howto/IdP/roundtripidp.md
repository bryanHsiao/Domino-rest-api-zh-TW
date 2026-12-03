# 為 Office Round Trip Experience 設定外部 IdP

## 關於此任務 {: #about-this-task}

本任務說明如何設定外部身分提供者(IdP),用於登入 Office Round Trip Experience。

## 用戶端 ID {: #cliend-ids}

透過 OpenID Connect(OIDC)或 OIDC-idpcat 為 HCL Domino 與 Domino REST API 設定外部身分提供者時,您必須指定用戶端 ID。預設建議使用 Domino 作為 Domino REST API 伺服器的用戶端 ID。不過,視您組織的設定而定,您的身分提供者管理員可能會要求使用不同的值。

要支援 Office Forms Based Authentication,需要另一個用戶端 ID。為此,您需要在外部 IdP 中設定另一個用戶端。用戶端 ID 的值可以由您指定,也可能取決於您組織的 IdP 設定。

<!--8<-- "onclientids.md"-->

## 開始之前 {: #before-you-begin}

如果您打算使用 Microsoft Entra ID 作為外部身分提供者(IdP),請確保您已在 Azure 入口網站中註冊供 Domino REST API 伺服器使用的應用程式。相關說明請參閱[將 Microsoft Entra ID 設定為 IdP](../IdP/configuringAD.md)。

## 設定外部 IdP {: #set-up-an-external-idp}

設定您選擇的外部 IdP。有關更多資訊,請參閱[設定外部 IdP](../IdP/index.md)。

!!! warning "重要"

    設定外部 IdP 時,請確保將 `{{origin}}/api/webdav-v1/login/callback` 設定為您的重新導向 URI 之一。

### 將 Microsoft Entra ID 設定為 Office Forms Based Authentication 的外部 IdP {: #setup-microsoft-entra-id-as-external-idp-for-office-forms-based-authentication}

!!! note

    將 Microsoft Entra ID 設定為外部身分提供者(IdP)時,您必須指定用戶端 ID。此值必須與您在 Microsoft Entra ID 中設定的用戶端應用程式的應用程式(用戶端)ID 相符。

    此處所述的用戶端 ID 僅適用於 Office Forms Based Authentication。要支援 Domino REST API 伺服器,需要另一個用戶端 ID(應用程式註冊)。有關更多資訊,請參閱[將 Microsoft Entra ID 設定為 IdP](configuringAD.md)。

1. 註冊應用程式。

    1. 前往 [Azure 入口網站](https://portal.azure.com "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../assets/images/external-link.svg){: style="height:15px;width:15px"} 並登入。

        !!! tip

            請確認您位於正確的目錄。選擇 Azure 入口網站右上角的個人資料圖示,然後選擇 **Switch directory**。請使用與您打算註冊應用程式位於同一目錄中的帳戶。

    2. 在 **Microsoft Entra ID** 中,選擇 **App registrations**,然後選擇 **New registration**。
    3. 在 **App registrations** 頁面上,輸入下表所述的應用程式註冊詳細資訊。

        |表單輸入名稱|說明|
        |:---|:---|
        |Name|輸入應用程式的描述性名稱。|
        |Supported account types|選擇誰可以登入。|
        |Redirect URI|指定驗證回應要傳送到哪裡。<br/><br/>選擇 **Single-page application (SPA)** 作為平台,並使用 `{{origin}}/api/webdav-v1/login/callback` 作為 Redirect URI。<br/><br/>其中:`{{origin}}` 是範本預留位置,代表 Domino REST API 伺服器所在的基礎 URL。|

        ![Azure app registration](../../assets/images/entraID21.png){: style="height:70%;width:70%"}

    4. 點擊 **Register**。

    註冊完成後,您會看到 **Overview** 頁面。記下 **Application (client) ID** 的值。

2. 新增用戶端憑證。

    1. 在 **Manage** 下,選擇 **Certificates &amp; secrets** &rarr; **Client secrets** &rarr; **New client secret**。
    2. 為您的用戶端金鑰新增描述,並選擇金鑰的到期時間或指定自訂的有效期限。

        ![Azure app registration](../../assets/images/entraID22.png){: style="height:70%;width:70%"}

    3. 點擊 **Add**。
    4. 記下用戶端金鑰的 **Value**。離開此頁面後,此金鑰值將不再顯示。

        ![Azure app registration](../../assets/images/entraID23.png){: style="height:70%;width:70%"}

3. 新增 Application ID URI。

    1. 在 **Manage** 下,選擇 **Expose an API**。
    2. 在頁面頂端,選擇 **Application ID URI** 旁邊的 **Add**。

        預設值為 `api://<application-client-id>`。請記下此值,在 Domino REST API 的設定中會用到。

        ![Azure app registration](../../assets/images/entraID24.png){: style="height:70%;width:70%"}

    3. 點擊 **Save**。

4. 設定 API 權限。

    1. 在 **Manage** 下,選擇 **API permissions**。**API permissions** 頁面開啟,其中已設定 `User.Read` 權限。
    2. 點擊 **Add a permission**。**Request API permissions** 窗格開啟。
    3. 選擇 **APIs my organization uses** 分頁,然後從清單中選擇您為 Domino REST API 伺服器設定的應用程式。詳細資訊請參閱[開始之前](#before-you-begin)一節。

        ![Azure app registration](../../assets/images/entraID25.png){: style="height:70%;width:70%"}

        範例圖片中選擇的是 **DRAPI-API** 應用程式,也就是[開始之前](#before-you-begin)一節所述供 Domino REST API 伺服器使用的應用程式。

    4. 在 **Select permissions** 下,選擇所需的 scope,然後點擊 **Add permissions**。

        ![Azure app registration](../../assets/images/entraID26.png){: style="height:70%;width:70%"}

        新增權限後,您應該會在 **API permissions** 頁面的 **Configured permissions** 下看到所選權限。

    5. 點擊 **Grant admin consent for {your tenant}**,為應用程式所設定的權限授予管理員同意。
    6. 在 **Grant admin consent confirmation** 對話方塊中,點擊 **Yes**。授予同意後,需要管理員同意的權限會顯示為已授予同意。

        ![Azure app registration](../../assets/images/entraID27.png){: style="height:70%;width:70%"}

5. 指派擁有者。

    1. 在 **Manage** 下,選擇 **Owners**,然後選擇 **Add owners**。**Owners** 窗格開啟。
    2. 搜尋並選擇您想要成為應用程式擁有者的使用者帳戶。

        ![Azure app registration](../../assets/images/entraID11.png){: style="height:70%;width:70%"}

    3. 點擊 **Select**,將您選擇的使用者帳戶新增為應用程式的擁有者。

6. 檢查驗證。

    1. 在 **Manage** 下,選擇 **Authentication**。
    2. 在 **Redirect URI configuration** 分頁上,確認所選與輸入的值正確無誤。

        ![Azure app registration](../../assets/images/entraID28.png){: style="height:70%;width:70%"}

    3. 在 **Supported accounts** 分頁上,確認已選擇正確的支援帳戶類型。
    4. 在 **Settings** 分頁上,確認已選擇 **Access token**。

        ![Azure app registration](../../assets/images/entraID29.png){: style="height:70%;width:70%"}

    5. 如果您做了任何變更,請點擊 **Save**。

7. 調整應用程式清單。

    1. 在 **Manage** 下,選擇 **Manifest**。基於 Web 的清單編輯器隨即開啟,讓您編輯清單。
    2. 將 `accessTokenAcceptedVersion` 的值從 `null` 變更為 `2`。

        === "變更前"

            ![Azure app registration](../../assets/images/configuringAD-16.png){: style="height:70%;width:70%"}

        === "變更後"

            ![Azure app registration](../../assets/images/configuringAD-17.png){: style="height:70%;width:70%"}

    3. 點擊 **Save**。

8. 檢查應用程式端點。

    1. 在 **Manage** 下,選擇 **Overview**。
    2. 選擇頂端選單中的 **Endpoints** 以開啟 **Endpoints** 頁面,其中會顯示應用程式的驗證端點。記下以下端點:

        - `OpenID Connect metadata document`
        - `OAuth 2.0 authorization endpoint (v2)`
        - `OAuth 2.0 token endpoint (v2)`

## 在 Domino REST API 中設定 OFBA 設定 {: #set-up-ofba-configuration-in-domino-rest-api}

要使用已設定的外部 IdP 進行 Office Round Trip Experience 登入,您需要在儲存於 `keepconfig.d` 的外部 IdP 設定檔中加入 `ofba` 屬性。有關 `ofba` 屬性的更多資訊,請參閱 [JWT 參數](../../references/configuration/parameters.md#jwt-parameters)。

### 設定 OFBA 設定以使用 Microsoft Entra ID 作為外部 IdP {: #set-up-ofba-configuration-to-use-microsoft-entra-id-as-external-idp}

1. 開啟您在設定 Domino REST API 使用 Microsoft Entra ID 作為外部 IdP 時所用、儲存在 `keepconfig.d` 目錄中的 JSON 檔案。

2. 將以下 JSON 物件新增到 JSON 檔案中的 Microsoft Entra ID 設定。

    ```json
        "ofba": {
            "active": true,
            "client_id": "[value of Application (client) ID]",
            "application_id_uri": "[value of the Application ID URI]"
      }
    ```

    其中:

    - `client_id` 參數的值應為 Azure 入口網站中已註冊應用程式的 **Application (client) ID**。
    - `application_id_uri` 參數的值應為 Azure 入口網站中已註冊應用程式的 **Application ID URI**,且應以 `/` 結尾。

    請查看 Azure 入口網站中應用程式的 **Overview** 頁面。請參考以下範例圖片:

    ![Azure app registration](../../assets/images/entraID30.png){: style="height:70%;width:70%"}

    新增 JSON 物件後,設定應類似以下內容:

      ```json
      {
            "jwt": {
                  "AzureIdP": {
                        "active": true,
                        "providerUrl": "[value of the OpenID Connect metadata document endpoint of the app used by the Domino REST API server]",
                        "aud": "[value of the Application (client) ID of the app used by the Domino REST API server]",
                        "iss": "[issuer value]",
                        "algorithm": "RS256",
                        "adminui": {
                              "active": true,
                              "client_id": "[value of Application (client) ID]",
                              "application_id_uri": "[value of the Application ID URI]"
                        }
                  }
            }
      }
      ```

    有關 `providerUrl`、`aud` 和 `iss` 鍵的定義與值的更多資訊,請參閱 [Domino REST API 中的設定](../IdP/configuringAD.md#configuration-in-domino-rest-api),了解 Microsoft Entra ID 設定的詳細資訊。

3. 儲存變更並重新啟動 Domino REST API。

## 其他資訊 {: #additional-information}

### OFBA 登入 {: #ofba-log-in}

設定完成後,OFBA 的登入 UI 應如以下範例圖片所示。在範例圖片中,使用 _Keycloak_ 作為外部 IdP。

![OFBA external IdP login UI](../../assets/images/OfbaExternalIdp.png){: style="height:70%;width:70%"}

點擊 **Sign in with {external_idp_name}** 開始授權碼流程。

<!--
!!! note

    Office Round Trip Experience 外部 IdP 登入使用帶有 PKCE 的授權碼流程。
-->

### 使用 Keycloak 作為外部 IdP 的 OFBA 設定範例 {: #example-ofba-configuration-to-use-keycloak-as-external-idp}

以下是 Keycloak IdP 的範例設定:

```json
{
  "jwt": {
    "KeycloakIdP": {
      "active": true,
      "providerUrl": "https://{keycloak_host}/realms/{realm_name}",
      "ofba": {
        "active": true,
        "client_id": "{client_id}"
      }
    }
  }
}
```

### JWT 與 IdP 疑難排解 {: #troubleshooting-jwt-and-idp}

--8<-- "jwttroubleshoot.md"

<!--
## 關於此任務

除了預設的 Domino REST API 登入頁面外,您還可以使用配置的外部 IdP 進行 Office Round Trip Experience 登入。

## 配置

### 設定外部 IdP

在配置檔案中配置您的外部 IdP。有關更多資訊,請參閱[配置外部 IdP](../IdP/index.md)以配置您選擇的外部 IdP。

!!! note

    配置外部 IdP 時,請確保將 `{{origin}}/api/webdav-v1/login/callback` 設定為您的重新導向 URI 之一。

### 設定 OFBA 配置

在您選擇的外部 IdP 中配置 `ofba` 屬性。有關更多資訊,請參閱 [JWT 參數](../../references/configuration/parameters.md#jwt-parameters)。

## OFBA 登入

配置完成後,OFBA 的登入 UI 應如以下範例圖片所示。在範例圖片中,使用 _Keycloak_ 作為外部 IdP。

![OFBA external IdP login UI](../../assets/images/OfbaExternalIdp.png)

點擊 **Sign in with {external_idp_name}** 開始授權碼流程。

!!! note

    Office Round Trip Experience 外部 IdP 登入使用帶有 PKCE 的授權碼流程。

## 範例

### Azure

以下是 Azure IdP 的範例配置:

```json
{
  "jwt": {
    "AzureIdP": {
      "active": true,
      "providerUrl": "https://login.microsoftonline.com/{tenant_id}/v2.0/.well-known/openid-configuration",
      "aud": "{client_id}",
      "iss": "https://login.microsoftonline.com/{tenant_id}/v2.0",
      "algorithm": "RS256",
      "ofba": {
        "active": true,
        "client_id": "{client_id}",
        "application_id_uri": "api://dominorest/"
      }
    }
  }
}
```

### Keycloak

以下是 Keycloak IdP 的範例配置:

```json
{
  "jwt": {
    "KeycloakIdP": {
      "active": true,
      "providerUrl": "https://{keycloak_host}/realms/{realm_name}",
      "ofba": {
        "active": true,
        "client_id": "{client_id}"
      }
    }
  }
}
```
-->
