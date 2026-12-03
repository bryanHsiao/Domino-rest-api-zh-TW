# 為 Admin UI 登入設定外部 IdP

## 關於此任務 {: #about-this-task}

此任務將指導您設定外部 IdP,用於登入 **Admin UI**。<!--這使用 PKCE 登入流程。-->

## 用戶端 ID {: #client-ids}

在 HCL Domino 和 Domino REST API 中使用 OpenID Connect (OIDC) 或 OIDC-idpcat 設定外部身分提供者時,必須指定用戶端 ID。預設建議使用 Domino 作為 Domino REST API 伺服器的用戶端 ID。不過,視您組織的設定而定,您的身分提供者管理員可能會要求使用不同的值。

支援 **Admin UI** 需要另一個獨立的用戶端 ID。為此,您需要在外部 IdP 中設定一個獨立的用戶端。您可以自行指定用戶端 ID 的值,或者該值可能取決於您組織的 IdP 設定。

<!--8<-- "onclientids.md"-->

## 開始之前 {: #before-you-begin}

如果您要使用 Microsoft Entra ID 作為外部 IdP:

- 確保您已經在 Azure 入口網站中註冊了一個供 Domino REST API 伺服器使用的應用程式。有關更多資訊,請參閱[將 Microsoft Entra ID 設定為 IdP](../IdP/configuringAD.md)。
- 確保已將 scope `$SETUP` 新增到供 Domino REST API 伺服器使用的已註冊應用程式。

## 設定外部 IdP {: #set-up-an-external-idp}

設定您選擇的外部 IdP。有關更多資訊,請參閱[設定外部 IdP](../IdP/index.md)。

!!! warning "重要"

    設定外部 IdP 時,請確保將 `{{origin}}/admin/ui/callback` 設定為您的重新導向 URI 之一。

### 將 Microsoft Entra ID 設定為 Admin UI 登入的外部 IdP {: #setup-microsoft-entra-id-as-external-idp-for-admin-ui-login}

!!! note

    將 Microsoft Entra ID 設定為外部身分提供者 (IdP) 時,必須指定用戶端 ID。此值必須與您在 Microsoft Entra ID 中設定的用戶端應用程式的應用程式 (用戶端) ID 相符。

    此處說明的用戶端 ID 僅適用於 **Admin UI**。支援 Domino REST API 伺服器需要另一個獨立的用戶端 ID (應用程式註冊)。有關更多資訊,請參閱[將 Microsoft Entra ID 設定為 IdP](configuringAD.md)。

1. 註冊應用程式。

    1. 前往 [Azure portal](https://portal.azure.com "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../assets/images/external-link.svg){: style="height:15px;width:15px"} 並登入。

        !!! tip

            確保您位於正確的目錄中。選擇 Azure 入口網站右上角的個人資料圖示,然後選擇 **Switch directory**。請使用與您計劃註冊應用程式的目錄相同的目錄中的帳戶。

    2. 在 **Microsoft Entra ID** 中,選擇 **App registrations**,然後選擇 **New registration**。
    3. 在 **App registrations** 頁面上,輸入下表所述的應用程式註冊詳細資訊。

        |表單輸入名稱|說明|
        |:---|:---|
        |Name|輸入應用程式的描述性名稱。|
        |Supported account types|選擇誰可以登入。|
        |Redirect URI|指定驗證回應應傳送到的位置。<br/><br/>選擇 **Single-page application (SPA)** 作為平台,並使用 `{{origin}}/admin/ui/callback` 作為 Redirect URI。<br/><br/>其中:`{{origin}}` 是範本預留位置,代表託管 Domino REST API 伺服器的基本 URL。|

        ![Azure app registration](../../assets/images/entraID16.png){: style="height:70%;width:70%"}

    4. 點擊 **Register**。

    註冊後,您會看到 **Overview** 頁面。記下 **Application (client) ID** 的值。

2. 新增用戶端憑證。

    1. 在 **Manage** 下,選擇 **Certificates &amp; secrets** &rarr; **Client secrets** &rarr; **New client secret**。
    2. 為您的用戶端金鑰新增描述,並為金鑰選擇到期時間或指定自訂的有效期限。

        ![Azure app registration](../../assets/images/entraID31.png){: style="height:70%;width:70%"}

    3. 點擊 **Add**。
    4. 記錄用戶端金鑰的 **Value**。離開此頁面後,此金鑰值將不再顯示。

        ![Azure app registration](../../assets/images/entraID32.png){: style="height:70%;width:70%"}

3. 新增 Application ID URI。

    1. 在 **Manage** 下,選擇 **Expose an API**。
    2. 在頁面頂端,選擇 **Application ID URI** 旁邊的 **Add**。

        預設值為 `api://<application-client-id>`。請記下此值,在 Domino REST API 的設定中會用到。

        ![Azure app registration](../../assets/images/entraID33.png){: style="height:70%;width:70%"}

4. 設定 API 權限。

    1. 在 **Manage** 下,選擇 **API permissions**。**API permissions** 頁面開啟,其中已預先設定 `User.Read` 權限。
    2. 點擊 **Add a permission**。**Request API permissions** 窗格開啟。
    3. 選擇 **APIs my organization uses** 標籤,然後從清單中選擇您為 Domino REST API 伺服器設定的應用程式。詳細資訊請參閱[開始之前](#before-you-begin)一節。

        ![Azure app registration](../../assets/images/entraID17.png){: style="height:70%;width:70%"}

        範例圖片中選擇的是 **DRAPI-API** 應用程式,也就是[開始之前](#before-you-begin)一節所述供 Domino REST API 伺服器使用的應用程式。

    4. 在 **Select permissions** 下,選擇所需的 scope,然後點擊 **Add permissions**。確保已選擇 scope `$SETUP` 和 `$DATA`。

        ![Azure app registration](../../assets/images/entraID18.png){: style="height:70%;width:70%"}

        新增權限後,您應該會在 **API permissions** 頁面的 **Configured permissions** 下看到所選的權限。

    5. 點擊 **Grant admin consent for {your tenant}**,為應用程式設定的權限授予管理員同意。
    6. 在 **Grant admin consent confirmation** 對話框中,點擊 **Yes**。授予同意後,需要管理員同意的權限會顯示為已授予同意。

        ![Azure app registration](../../assets/images/entraID34.png){: style="height:70%;width:70%"}

5. 指派擁有者。

    1. 在 **Manage** 下,選擇 **Owners**,然後選擇 **Add owners**。**Owners** 窗格開啟。
    2. 搜尋並選擇您想要成為應用程式擁有者的使用者帳戶。

        ![Azure app registration](../../assets/images/entraID11.png){: style="height:70%;width:70%"}

    3. 點擊 **Select**,將您選擇的使用者帳戶新增為應用程式的擁有者。

6. 檢查驗證。

    1. 在 **Manage** 下,選擇 **Authentication**。
    2. 在 **Redirect URI configuration** 標籤上,確保所選和輸入的值正確。

        ![Azure app registration](../../assets/images/entraID35.png){: style="height:70%;width:70%"}

    3. 在 **Supported accounts** 標籤上,確保已選擇正確的支援帳戶類型。
    4. 在 **Settings** 標籤上,確保已選擇 **Access token**。

        ![Azure app registration](../../assets/images/entraID36.png){: style="height:70%;width:70%"}

    5. 如果您做了任何變更,請點擊 **Save**。

7. 調整應用程式清單。

    1. 在 **Manage** 下,選擇 **Manifest**。基於 Web 的清單編輯器開啟,允許您編輯清單。
    2. 將 `accessTokenAcceptedVersion` 的值從 `null` 變更為 `2`。

        === "變更前"

            ![Azure app registration](../../assets/images/configuringAD-16.png){: style="height:60%;width:60%"}

        === "變更後"

            ![Azure app registration](../../assets/images/configuringAD-17.png){: style="height:60%;width:60%"}

    3. 點擊 **Save**。

8. 檢查應用程式端點。

    選擇頂端選單中的 **Endpoints** 以開啟 **Endpoints** 頁面,其中顯示應用程式的驗證端點。記下以下端點:

    - `OpenID Connect metadata document`
    - `OAuth 2.0 authorization endpoint (v2)`
    - `OAuth 2.0 token endpoint (v2)`

## 設定 Admin UI 設定 {: #set-up-admin-ui-configuration}

要使用已設定的外部 IdP 登入 **Admin UI**,您需要在儲存於 `keepconfig.d` 的外部 IdP 設定檔中加入 `adminui` 屬性。有關 `adminui` 屬性的更多資訊,請參閱 [JWT 參數](../../references/configuration/parameters.md#jwt-parameters)。

### 設定 Admin UI 設定以使用 Microsoft Entra ID 作為外部 IdP {: #set-up-admin-ui-configuration-to-use-microsoft-entra-id-as-external-idp}

1. 開啟您在設定 Domino REST API 使用 Microsoft Entra ID 作為外部 IdP 時所用、儲存在 `keepconfig.d` 目錄中的 JSON 檔案。

2. 將以下 JSON 物件新增到 JSON 檔案中的 Microsoft Entra ID 設定。

    ```json
        "adminui": {
            "active": true,
            "client_id": "[value of Application (client) ID]",
            "application_id_uri": "[value of the Application ID URI]"
      }
    ```

    其中:

    - `client_id` 參數的值應為 Azure 入口網站中已註冊應用程式的 **Application (client) ID**。
    - `application_id_uri` 參數的值應為 Azure 入口網站中已註冊應用程式的 **Application ID URI**。它應以 `/` 結尾。

    請查看 Azure 入口網站中應用程式的 **Overview** 頁面。請參考以下範例圖片:

    ![Azure app registration](../../assets/images/entraID37.png){: style="height:70%;width:70%"}

    新增 JSON 物件後,設定應類似於以下內容:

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

### Admin UI 外部 IdP 登入 {: #admin-ui-external-idp-login}

**Admin UI** 顯示 OIDC 登入和 Domino REST API 登入,後者使用 Domino REST API IdP。要防止 **Admin UI** 顯示所有 IdP 登入,請將 `AdminUIOIDCLogin` 參數的值設定為 `false`。要停用「使用密碼登入」按鈕,請將 `AdminUIKeepLogin` 參數設定為 `false`。有關如何修改設定的更多資訊,請參閱[修改設定參數](../install/configparam.md)。

<!--
!!! note

    Admin UI 外部 IdP 登入使用帶有 PKCE 的授權碼流程。
-->

### 使用 Keycloak 作為外部 IdP 的 Admin UI 設定範例 {: #example-admin-ui-configuration-to-use-keycloak-as-external-idp}

以下是 Keycloak IdP 的範例設定:

```json
{
  "jwt": {
    "KeycloakIdP": {
      "active": true,
      "providerUrl": "https://{keycloak_host}/realms/{realm_name}",
      "adminui": {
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

您可以新增自己的 IdP 用於 Admin UI 登入。這使用 PKCE 登入流程。

## 配置

### 設定外部 IdP

在配置檔案中配置您的外部 IdP。有關更多資訊,請參閱[配置外部 IdP](../IdP/index.md)以配置您選擇的外部 IdP。

!!! note

    配置外部 IdP 時,請確保將 `{{origin}}/admin/ui/callback` 設定為您的重新導向 URI 之一。

### 設定 Admin UI 外部 IdP 登入配置

在您選擇的外部 IdP 中配置 `adminui` 屬性。有關更多資訊,請參閱 [JWT 參數](../../references/configuration/parameters.md#jwt-parameters)。

## Admin UI 外部 IdP 登入

!!! note

    Admin UI 顯示 OIDC 登入和 Domino REST API 登入,後者使用 Domino REST API IdP。要防止 Admin UI 顯示所有 IdP 登入,請將 `AdminUIOIDCLogin` 參數的值設定為 `false`。要停用使用密碼按鈕登入,請將 `AdminUIKeepLogin` 參數設定為 `false`。有關如何修改配置的更多資訊,請參閱[修改配置參數](../install/configparam.md)。

配置完成後,Admin UI 登入應如以下範例圖片所示。在範例圖片中,使用 _Keycloak_ 作為外部 IdP。

!!! note

    確保在您選擇的 IdP 中新增 `{DRAPI_HOST}/admin/ui/callback` 作為重新導向 URI。

![external IdP for Admin UI login](../../assets/images/AdminUiLoginExternalIdP.png)

點擊 **Sign in with {external_idp_name}** 開始授權碼流程。

!!! note

    Admin UI 外部 IdP 登入使用帶有 PKCE 的授權碼流程。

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
      "adminui": {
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
      "adminui": {
        "active": true,
        "client_id": "{client_id}"
      }
    }
  }
}
```
-->
