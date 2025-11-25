# 為 Office Round Trip Experience 設定外部 IdP

--8<-- "onclientids.md"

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
