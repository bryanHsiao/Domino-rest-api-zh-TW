# 配置 JWT

Domino REST API 中的所有操作都使用 JSON Web Token (JWT) 進行保護。Domino REST API 提供了一個內建端點，用於將您的 Domino 憑證交換為有效的 JWT。

Domino 產生的 JWT：

- 使用隨機對稱金鑰，該金鑰在每次 Domino REST API 重新啟動時都會更改，並且僅儲存在記憶體中。
- 適用於單個 Domino 伺服器。
- 可以在 Domino REST API 配置中使用 `"disableDominoLogin" :true` 停用。

Domino REST API 也可以接受來自多個外部提供者的 JWT token。

## 關於此任務

此任務引導您配置 Domino REST API 以：

- 在使用 Domino 憑證驗證後使用永久 JWT

    或

- 接受並使用來自多個外部提供者的 JWT token

## 程序

### 使用永久 JWT 金鑰

此程序使您能夠使用公開/私有金鑰對，並將其新增到 Domino REST API 配置中以使用永久 JWT 金鑰。

1. 登入 **Management console**。
2. 在 **Management console** 上，在 **Certificate Name** 欄位中輸入您想要稱呼 IdP 憑證的名稱。不應有空格或特殊字元。

    範例：MultiDomain

3. 選擇 **Algorithm**，**RSA** 或 **Elliptic Curve**，然後點擊 **Create IdP Certificate**。

    Domino REST API 會產生一個 IdP 憑證、一個公開/私有金鑰對，以及 `keepconfig.d` 目錄中的一個配置檔案。使用提供的範例名稱，將產生以下檔案：

    - MultiDomain.cert.pem
    - MultiDomain.json
    - MultiDomain.private.key.pem
    - MultiDomain.public.key.pem

4. 重新啟動 Domino REST API。

### 使用來自外部提供者的 JWT token

!!! note

    強烈建議對面向外部的 Domino 伺服器使用此配置。

要使用來自外部提供者的 JWT token，Domino REST API 需要存取提供者的公開金鑰。這可以透過兩種方式完成：

- 一種方式是在配置中提供 [`/.well-known/openid-configuration` 端點](https://ldapwiki.com/wiki/Wiki.jsp?page=Openid-configuration){: target="_blank"} 的基本 URI 或完整 URI，如果您的外部提供者支援 [`/.well-known/openid-configuration` 端點](https://ldapwiki.com/wiki/Wiki.jsp?page=Openid-configuration){: target="_blank"}。

    1. 使用文字編輯器建立一個 JSON 檔案。
    2. 將 JSON 物件複製到 JSON 檔案中，並使用正確的值更新它，以提供端點的基本 URI 或完整 URI。

        ```json
        {
        "jwt": {
            "some-name": {
            "active": true,
            "providerUrl": "https://auth.example.com/auth/realms/master"
            }
          }
        }
        ```

    3. 將 JSON 檔案儲存在 `keepconfig.d` 目錄中。
    4. 重新啟動 Domino REST API。

    在初始化期間，Domino REST API 將查詢此端點以獲取發行者和金鑰資訊，以信任來自該服務的公開金鑰。

    某些 IdP，例如 [Microsoft Entra ID（前身為 Azure Active Directory）](../../../howto/IdP/configuringAD.md)，不提供完整資訊，缺少演算法或準確的發行者資訊。對於它們，可以指定額外的參數 `aud`、`iss` 和 `algoritm`，如下所示：

    ```json
    {
    "jwt": {
        "AzureAD01": {
        "active": true,
        "providerUrl": "https://login.microsoftonline.com/[your-tennantid-here]/v2.0/.well-known/openid-configuration",
        "aud": "api://dominorest",
        "iss": "https://sts.windows.net/[your-tennantid-here]/",
        "algorithm": "RS256"
        }
      }
    }
    ```

- 另一種方式是直接將公開金鑰和發行者資訊新增到配置中。

    1. 使用文字編輯器建立一個 JSON 檔案。
    2. 將 JSON 物件複製到 JSON 檔案中，並使用正確的值更新公開金鑰和發行者資訊。

        ```json
        {
        "jwt": {
            "some-name": {
            "active": true,
            "algorithm": "RS256",
            "iss": "https://auth.example.com/auth/realms/master",
            "kid": "id-matching-expected-key",
            "keyFile": "path-to-jwt.pubkey"
            }
          }
        }
        ```

    3. 將 JSON 檔案儲存在 `keepconfig.d` 目錄中。
    4. 重新啟動 Domino REST API。

!!! tip

    管理員有責任將金鑰檔案儲存在安全位置。

## 額外資訊

### 在伺服器之間共享 JWT

如果您使用了[永久 JWT 金鑰](#use-a-permanent-jwt-key)，您可以將 4 個產生的檔案複製到其他 Domino 伺服器的 `keepconfig.d` 目錄中，以在多個 Domino 伺服器上設定 Domino REST API 使用相同的 JWT 金鑰，並實現單一登入和解密功能。

### 相關資訊

- 要了解有關 *JWT payload*、*distinguished names* 和 *name resolution* 的更多資訊，請參閱 [Auth*](../../../references/security/authentication.md)。
- 要了解有關 Domino REST API 中需要加密金鑰的區域以及如何產生這些金鑰的更多資訊，請參閱[加密金鑰](../../../references/security/encryption.md)。

## 下一步

前往[管理資料庫](admingroup.md)。
<!--
### JWT Payload

The JWT requires the following format. Additional entries get ignored.

```json
{
  "iss": "Issuer Name",
  "sub": "CN=Common Name/O=Org",
  "scopes": "MAIL $DATA",
  "iat": 1618506339,
  "exp": 1618509939,
  "aud": "Domino"
}
```

All elements need to be present. *Audience* must be set to “Domino” and “scope” must be a space-separated list of database aliases, `MAIL`, and/or `$DATA`.

- `MAIL` allows a request to attempt to access the mail file of a given user. Access is limited by Domino’s ACL entries.
- `$DATA` allows a request to attempt to access any database configured for Domino REST API access. Access is limited by Domino’s ACL entries. Users can only access databases that grant them access in the ACL.
- [KeepDBAliasName] allows a request to attempt to access a database configured under that alias name. Access is limited by Domino’s ACL.

### Distinguished Names

By default, Domino REST API will expect that incoming tokens contain a Domino-format distinguished name, for example `CN=John Doe/O=SomeOrg`, in either the `CN` or `sub` claims of the token payload. This can be configured in Domino REST API's JWT configuration to use an alternative property and to accept LDAP-format, for example `cn=John Doe,o=SomeOrg` names:

```json
{
  "jwt": {
    "some-name": {
      "active": true,
      "providerUrl": "https://auth.example.com/auth/realms/master",
      "userIdentifier": "dn",
      "userIdentifierInLdapFormat": true
    }
  }
}
```

### Name resolution

The Domino REST API probes for the existence of various claims in the JWT token to determine the username. The claims are probed in the following sequence. On the first available claim, the probing stops.

1. keep.user.attr.dominoDn
2. CN
3. upn
4. preferred_username
5. email
6. sub

### References

To learn more, see [JWT Authorization](../../../references/security/authentication.md#jwt-authorization) and [Encryption Keys](../../../references/security/encryption.md).
-->