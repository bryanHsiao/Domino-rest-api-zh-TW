# 設定 Domino REST API 以使用 OIDC 提供者

## 關於此任務 {: #about-this-task}

此程序將指導您如何設定 Domino REST API 以使用 **OpenID Connect (OIDC)** 提供者進行驗證。

--8<-- "onclientids.md"

## 程序 {: #procedure}

1. 使用文字編輯器建立 JSON 檔案。
2. 將 JSON 物件複製到 JSON 檔案中。

    ```json
    {
      "oidc": {
        "any-name": {
          "active": true,
          "providerUrl": "https://some.keycloak.server/auth/realms/some-realm",
          "clientId": "some-clientid",
          "clientSecret": "some-clientsecret",
          "userIdentifier": "dn",
          "userIdentifierInLdapFormat": true
        }
      }
    }
    ```

3. 將 `providerUrl`、`clientId` 和 `clientSecret` 參數的值設定為來自您的身分提供者(例如 Keycloak)的值。

    ```json
    {
      "oidc": {
        "any-name": {
          "active": true,
          "providerUrl": "https://some.keycloak.server/auth/realms/some-realm",
          "clientId": "a3fe24-88dd-a003d3",
          "clientSecret": "16072d-cf96-1ea8d9",
          "userIdentifier": "dn",
          "userIdentifierInLdapFormat": true
        }
      }
    }
    ```

4. 將 JSON 檔案儲存在 `keepconfig.d` 目錄中。

    !!! tip

        使用能夠顯示其用途的檔案名稱作為 JSON 檔案。要了解更多關於如何處理 `keepconfig.d` 中的 JSON 檔案,請參閱[設定管理和覆蓋層次結構](../../references/configuration/understandingconfig.md)。

5. 在所有伺服器上重新啟動 Domino REST API。

## 重複上述步驟 {: #rinse-and-repeat}

- [為 Office Round Trip Experience 設定外部 IdP](roundtripidp.md)
- [為 Admin UI 登入設定外部 IdP](adminuiidp.md)
