# JSON Web Token 規範

Domino REST API 可以透過 OpenAPI 中的 `POST/auth` 端點使用使用者的 Domino 憑證發出有效的 JSON Web Token。Domino REST API 也可以處理和使用來自外部身分提供者 (IdP) 的傳入 JWT。

發出有效 JWT 時,JWT 的 payload 可能包括以下參數或聲明:

|參數/聲明|類型|描述|
|:---|:---|:---|
|iss|String|代表 *Issuer*,指 IdP 的名稱。</br></br>iss 使用 `JwtIssuer` 的值(如果存在)。如果不存在,則值為伺服器的 URL。|
|sub|String|代表 *Subject*,指完全限定的 X.500 擴充 Notes 名稱。</br></br>sub 的值包括一系列 Domino 格式的專有名稱,每個名稱都包含屬性類型和值對。屬性類型為:</br></br>- CN 為產生 JWT 的使用者的通用名稱。</br>- O 為使用者的組織名稱。</br></br>範例:`CN=My Name/O=MyOrganization`|
|iat|Integer|代表 *Issued At*,識別發出 JWT 的時間。其值為 NumericDate 值。|
|exp|Integer|代表 *Expiry Time*,識別 JWT 不得被接受處理的到期時間。到期時間必須與 `maxJwtDuration` 參數的定義值一致。其值為 NumericDate 值。|
|aud|Array|代表 *Audience*,識別 JWT 的預期接收者。其唯一值為 `Domino`(區分大小寫)。|
|CN|String|代表 *Common Name*,與 `sub` 聲明具有相同的定義和值。|
|scope|String|指使用者存取的資料庫和服務。值必須是資料庫別名、`Mail`、`$SETUP` 和/或 `$DATA` 的空格分隔列表。</br></br>有關更多資訊,請參閱[Scopes](../schemacomponents/scopes.md)|
|email|String|使用其 Domino 憑證發出 JWT 的使用者的電子郵件地址。|

處理和使用來自外部 IdP 的傳入 JWT 時,您需要透過在 `keepconfig.d` 中建立 JSON 檔案來設定 Domino REST API。JSON 檔案可能包括以下金鑰:

|金鑰|描述|
|:---|:---|
|jwt|指示設定與 JWT 相關。|
|IdP name|您為 IdP 指定的名稱。這不是固定值,但應在您的伺服器上是唯一的。|
|active|識別是否載入 JWT 設定。值為 true 或 false|
|algorithm|指示支援的演算法,目前為 `RS256`。|
|providerUrl|指向外部 IdP 的端點 URI,以從金鑰伺服器取得用於 JWT 驗證的公鑰。</br></br>Domino REST API 透過新增 `/.well-known/openid-configuration` 來擴充此 URL,並檢查包含 `jwks_uri` 金鑰的 JSON 傳回。</br></br>如果您的 IdP 不使用 `.well-known` 方法,例如 Keycloak,您需要直接指向金鑰 URL。|
|keyFile|指示相對於 `keepconfig.d` 的公鑰檔案路徑或絕對路徑。當管理員將金鑰檔案本地儲存在安全位置時使用。|
|kid|代表 *key ID*,指示使用哪個金鑰來保護 JWS。當管理員將金鑰檔案本地儲存在安全位置時使用。|
|iss|代表 *Issuer*,指向外部 IdP 的端點 URL,其中包含公鑰,以防 URL 在 IdP 設定期間變更。</br></br>如果管理員將金鑰檔案本地儲存在安全位置,它也可以指向外部 IdP 的端點 URL。|
|aud|當使用 [Microsoft Entra ID 作為 IdP](../../howto/IdP/configuringAD.md) 時,將其值設定為設定的 *Application ID URI*。|
|userIdentifier|用於設定 Domino REST API 以接受 LDAP 格式名稱。必須與 `userIdentifierinLdapFormat` 一起設定。將值設定為 `dn`。|
|userIdentifierInLdapFormat|用於設定 Domino REST API 以接受 LDAP 格式名稱。必須與 `userIdentifier` 一起設定。將值設定為 `true`。|

!!!note
    處理和使用來自外部 IdP 的傳入 JWT 時,您可以使用 2 種設定模式來設定 Domino REST API。一種設定模式使用 `providerUrl`,而另一種使用 `keyFile` 和 `kid`。要了解更多資訊,請參閱[外部 JWT/OIDC 提供者](../security/authentication.md#external-jwtoidc-providers)。

範例設定:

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

在範例設定中,**AzureAD01** 是 `IdP name`。
