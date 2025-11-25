# 為 Admin UI IdP 設定外部 IdP

--8<-- "onclientids.md"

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
