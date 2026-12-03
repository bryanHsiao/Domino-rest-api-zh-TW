# Auth\*

## 概觀 {: #overview}

在 Domino REST API 中設定外部 IdP 的方式有很多種。詳細資訊請參閱下表,更多資訊請參閱[比較](#compare-idp-options)。

在所有選項中,JWT 權杖都會經過驗證,並根據其聲明(包括使用者身分、角色和 scope)授權存取。

|驗證選項|描述|使用時機|
|:---|:---|:---|
|[使用 idpcat 身分驗證的 OIDC](#oidc-with-idpcat-authentication)|使用 Domino 本身的 `idpcat.nsf` 來提供 IdP 金鑰的存取。需要 `clientId` 和 `clientSecret`。設定位於 IDPCAT 中。|**整個 Domino**<br/>當您的 Domino 環境已設定 IDPCAT 時使用此選項。整個 Domino 只需一份設定。|
|[OIDC](#oidc)|與 `jwt` 類似的做法,但多了一道檢查。DRAPI 會登入 IdP 以確保連到正確的 IdP,並在登入成功後擷取金鑰。登入可確保連到的是預期的 IdP。|**僅限 DRAPI** <br/>當您有 `clientId` 和 `clientSecret`,並且希望藉由登入多一層正確性保證時使用。|
|[JWT 授權](#jwt-authorization)|使用 `.well-known/openid-configuration` 取得含有 IdP 公鑰的 `jwks_uri`。這些金鑰用於驗證 JSON Web Token(JWT)。|**僅限 DRAPI** <br/> 當您可以信任 `.well-known` URL 不會遭到入侵,或您還沒有 `clientId` 和 `clientSecret` 時使用。|

## 使用 idpcat 身分驗證的 OIDC {: #oidc-with-idpcat-authentication}

!!! tip "強烈建議的選項"

    `OIDC idpcat` 支援讓您使用從 Domino 14 開始在 `idpcat.nsf`(「IdP Catalog」)中設定的提供者。要了解有關建立 `idpcat.nsf` 的更多資訊,請參閱[設定受信任的 OIDC 提供者](https://help.hcltechsw.com/domino/14.5.0/admin/secu_config_http_bearer_auth_t.html?hl=idp%2Ccatalog)

![OIDC with idpcat](../../assets/images/DRAPIAuth6.png){: style="height:70%;width:70%"}

處理流程:

- **步驟 1.** Domino Core 與外部身分提供者(IdP)發起並完成初始 OIDC 身分驗證流程。
- **步驟 2.** 交握成功後,Domino Core 從 OpenID 探索端點(https://idp/.well-known/...)擷取 IdP 設定、端點和公鑰,並將這些詳細資訊集中儲存在 Domino 的 IdP Catalog 資料庫 `idpcat.nsf` 中。
- **步驟 3.** 用戶端應用程式與外部 IdP 進行標準 OIDC 交握,以驗證最終使用者並取得已簽署的 JWT 存取權杖。
- **步驟 4.** 用戶端應用程式向 Domino REST API 發送請求,透過請求標頭提供取得的權杖。
- **步驟 5.** Domino REST API 不直接與外部 IdP 通訊,而是將權杖驗證(JWT Validation)在本機委派給 Domino Core。Domino Core 使用集中的 `idpcat.nsf` 設定和快取的公鑰,代表 Domino REST API 驗證 JWT 簽章。

### 使用 idpcat 的 OIDC 設定 {: #oidc-with-idpcat-configuration}

Domino REST API 中的設定如下:

```json
{
  "oidc-idpcat": {
    "any-name": {
      "active": true,
      "providerUrl": "https://some.keycloak.server/auth/realms/some-realm",
      "scope": "$DATA",
      "aud": "account",
      "additionalClientIds": ["keep-local"],
      "userIdentifier": "dn",
      "userIdentifierInLdapFormat": true,
      "microsoft": false,
      "allowExpired": false
    }
  }
}
```

| 項目 | 描述 |
| :--- | :--- |
| `active` | **可選** - 可用於設定為 `false` 以暫時停用某些內容而不完全刪除設定。 |
| `providerUrl` | 這是 OIDC 提供者特定的 URL。範例是 Keycloak 常見的形式,Azure 和其他提供者的形式則不同。 |
| `scope` | 期望包含在來自 OIDC 提供者的權杖中的 scope。 |
| `aud` | 期望包含在權杖中的受眾字串或字串陣列。 |
| `additionalClientIds` | **可選** - 可以是字串或字串陣列,除了在 `idpcat.nsf` 中設定的用戶端 ID 之外,將被視為有效的用戶端 ID。 |
| `userIdentifier` and `userIdentifierInLdapFormat` | **可選** |
| `microsoft` | **可選** - 可用於在內部啟用 MS-Azure 特定的解決方法 |
| `allowExpired` | **可選**- 可用於將過期的權杖視為有效。這通常應僅在開發期間使用。 |

!!! note

    - 您可以在以前使用「JWT」設定區塊的相同位置使用 `oidc-idpcat` 身分驗證,只需與核心 Domino 進行一些協調。
    - 「JWT」在 Domino 14 上的工作方式相同。如果 Domino REST API 和 Domino 具有完全不同的身分驗證提供者,則沒有衝突。
    - 如果您符合下列情況,「oidc-idpcat」就會發揮作用:

        - 希望 Domino REST API 和核心 Domino 使用相同的提供者。
        - 使用 Domino 14 或更高版本。如果您使用「jwt」或「oidc」而不設定 Domino,或者即使它們碰巧指向同一位置,也沒有害處。

### Domino 作為 OIDC 提供者 {: #domino-as-an-oidc-provider}

!!! note "此功能自 Domino REST API v1.1.4 版本起提供,僅適用於 HCL Domino v14.5 或更高版本。"

從 HCL Domino v14.5 開始,Domino HTTP 任務可以充當 OIDC 身分提供者。此功能允許管理員利用其現有的 Domino HTTP 身分驗證體驗來驗證支援 OIDC 的應用程式、伺服器和服務的最終使用者。有關更多資訊,請參閱[設定 Domino REST API 以使用 Domino 14.5 作為 OIDC 提供者](../../howto/IdP/configdomino145oidc.md)。

以下設定允許 Domino REST API 使用 Domino 作為 OIDC 提供者:

```json
{
  "oidc-idpcat": {
    "domino-oidc-idpcat": {
        "active": true,
        "providerUrl": "https://<domino oidc server>/auth/protocol/oidc",
        "scope": "$DATA",
        "aud": "some-audience"
    }
  }
}
```

| 項目 | 描述 |
| :--- | :--- |
| `active` | **可選** - 可設定為 `false` 以暫時停用此設定而不刪除設定。 |
| `providerUrl` | 包含 OIDC Domino 伺服器名稱的基本 URL。<br/><br/>例如:`https://auth.mydomains.com/auth/protocol/oidc` |
| `scope` | 期望包含在來自 OIDC 提供者的權杖中的 scope。例如 `$DATA`、`email` 等。<!--The scopes are `openid`, `email`, `profile`, `$DATA`, `Domino.user.all`. `Domino.user.all` is used for Domino HTTP.--> |
| `aud` | 期望包含在權杖中的受眾字串或字串陣列。`aud` 屬性的值可以設定為 `https://<Domino REST API DNS name>` 以符合 Domino HTTP 的期望。 |
| `additionalClientIds` | **可選** - 字串或字串陣列,指定所有有效的用戶端 ID。未列在此屬性中的用戶端 ID 一律拒絕。 |

!!! caution

    現在**只有**在使用 HCL Domino 14.5.1 或更高版本時,才能在 Domino REST API 設定中使用 `additionalClientIds` 屬性。HCL Domino 14.5 不支援此屬性。

    使用 `additionalClientIds` 時,所有應被接受為有效的用戶端 ID 都必須列在 `additionalClientIds` 陣列中。

## OIDC

OIDC (OpenID Connect) 支援讓您指向標準 OIDC 提供者,如 [Microsoft Entra ID(以前稱為 Azure Active Directory)](../../howto/IdP/configuringAD.md) 或 [Keycloak](../../howto/IdP/configuringKeycloak.md)。它類似於使用 `providerUrl` 時的[外部 JWT/OIDC 提供者設定](#external-jwtoidc-providers),但在內部更遵循 OIDC 語義 - 即,它需要用戶端 ID 和用戶端密碼。

![OIDC](../../assets/images/DRAPIAuth5.png){: style="height:70%;width:70%"}

處理流程:

- **步驟 1.** Domino REST API 與外部 IdP 執行初始 OIDC 身分驗證流程,以驗證自身並確認連線。
- **步驟 2.** 交握成功完成後,Domino REST API 從 IdP 探索端點(https://idp/.well-known/...)讀取並儲存設定和公鑰憑證。
- **步驟 3.** 用戶端應用程式與 IdP 進行自己的 OIDC 交握,以驗證最終使用者並取得已簽署的 JWT。
- **步驟 4.** 用戶端應用程式向 Domino REST API 發送請求,並在標頭中包含 JWT。Domino REST API 使用步驟 1 和 2 中建立的 IdP 金鑰驗證傳入的權杖,以授權存取。

### OIDC 設定 {: #oidc-configuration}

設定如下所示:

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

「oidc」類似於「oidc-idpcat」或「jwt」。其下的鍵名可以是任何內容,如「any-name」。這與[外部 JWT 提供者設定](#external-jwtoidc-providers)中記錄的想法相同。

| 項目 | 描述 |
| :--- | :--- |
| `active` | **可選** 可設定為 `false` 以暫時停用某些內容而不完全刪除設定。 |
| `providerURL` | 這是 OIDC 提供者特定的 URL。範例是 Keycloak 常見的形式,Azure 和其他提供者的形式則不同。 |
| `clientId` | 這是來自 OIDC 提供者的設定用戶端 ID。強烈建議使用 `Domino` 作為用戶端名稱。 |
| `clientSecret` | 這是來自 OIDC 提供者的產生用戶端密碼,通常是隨機產生的十六進位字串。 |
| `userIdentifier` and `userIdentifierInLdapFormat` | **可選** |

### `oidc` 和 `oidc-idpcat` 之間的差異 {: #differences-between-oidc-and-oidc-idpcat}

一般來說,`oidc` 和 `oidc-idpcat` 實現相同的目標,即使用完整的 OIDC 提供者。使用「oidc-idpcat」變體的優點如下:

- 如果您以前為標準 Domino 設定了 OIDC,您可以重複使用設定的部分,例如將用戶端 ID 和用戶端密碼放在單個位置。
- 由於 Domino 處理聯繫 OIDC 提供者和快取金鑰,您將受益於該共享快取以及共享診斷(例如,使用 notes.ini 選項在控制台上進行額外記錄)。

!!! note

    一般來說,當您想要或必須擁有外部身分提供者(如 Keycloak 或 Microsoft Entra ID,以前稱為 Azure Active Directory)並且這些權杖可用於 Domino REST API 呼叫時,您會使用其中任何一個(「jwt」、「oidc」、「oidc-idpcat」)。使用「jwt」-with-providerUrl 或任何一個「oidc」將讓 Domino REST API 使用標準 OIDC 端點來處理金鑰查找,避免需要將簽署者金鑰複製並貼上到 Domino REST API 設定中。

查看[設定 Domino REST API 以使用 OIDC 提供者](../../howto/IdP/configureoidc.md)。

## JWT 授權 {: #jwt-authorization}

Domino REST API 中的所有操作都使用 JWT 保護。首先,Domino 提供登入端點,讓您以 Domino 憑證(使用者名稱和 HTTP 密碼)換取用來存取 Domino REST API 的有效 JWT 權杖。

Domino 產生的 JWT:

- 使用隨機對稱金鑰,該金鑰在每次 Domino REST API 重新啟動時變更,並且僅儲存在記憶體中。
- 與一個 Domino 伺服器一起使用。
- 可以在 Domino REST API 設定中使用 `"disableDominoLogin" :true` 停用。

如果要讓 Domino 使用永久 JWT 金鑰,您可以使用公鑰/私鑰對並將其新增到 Domino REST API 設定中:

```json
{
  "JwtUsePubPrivKey": true,
  "JwtUsePemFile": true,
  "JwtIssuer": "DominoKeep",
  "JwtPrivateKeyFile": "path-to-private.key.pem",
  "JwtPublicKeyFile": "path-to-.public.key.pem",
  "JwtAlgorithm": "RSA"
}
```

!!! tip

    **Management console** UI(連接埠 8889)提供一鍵選項來產生金鑰對和設定條目,並儲存在 `keepconfig.d` 中。

    這些金鑰可以在 Domino 伺服器之間共享,例如允許重新導向到不同的郵件伺服器。

### 外部 JWT/OIDC 提供者 {: #external-jwtoidc-providers}

這是建議用於面向外部的 Domino 伺服器的設定。Domino REST API 可以接受來自多個外部提供者的 JWT 權杖。

#### 處理流程 {: #process-flow}

![OIDC](../../assets/images/DRAPIAuth4.png){: style="height:70%;width:70%"}

- **步驟 1.** Domino REST API 直接從外部 IdP 端點(https://idp/.well-known/...)讀取 OpenID Connect 探索中繼資料和 JSON Web Key Sets(JWKS),以擷取用於驗證權杖簽章的公鑰。
- **步驟 2.** 用戶端應用程式與 IdP 執行標準 OIDC 流程,以驗證使用者並取得身分/存取 JWT。
- **步驟 3.** 應用程式向 Domino REST API 發送請求,並以 JWT 作為 bearer 權杖。接著 Domino REST API 使用步驟 1 中擷取的金鑰,直接驗證權杖的簽章和聲明。

#### 設定 {: #configuration}

要啟用外部提供者,Domino REST API 需要存取提供者的公鑰,可以透過兩種方式設定。

如果您的提供者支援 [`/.well-known/openid-configuration` 端點](https://ldapwiki.com/wiki/Wiki.jsp?page=Openid-configuration "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../assets/images/external-link.svg){: style="height:13px;width:13px"},您可以在設定中提供基本 URI 或該端點的完整 URI:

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

在初始化期間,Domino REST API 將查詢此端點以取得發行者和金鑰資訊,以信任來自該服務的公鑰。

某些 IdP,例如 [Microsoft Entra ID(以前稱為 Azure Active Directory)](../../howto/IdP/configuringAD.md),不提供完整資訊,缺少演算法或準確的發行者資訊。對於它們,可以指定額外的參數 `aud`、`iss` 和 `algorithm`。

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

或者,公鑰和發行者資訊可以直接新增到設定中:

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

!!! warning

    **保持憑證安全。**

    管理員必須將金鑰檔案儲存在安全位置。最佳做法是[使用 certstore.nsf](../../howto/install/multiserver.md#shared-jwt-keys-to-login-to-drapi)。

### JWT payload {: #jwt-payload}

JWT 需要以下格式(額外條目將被忽略):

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

所有元素都需要存在。「Audience」必須設定為「Domino」,「scope」必須是資料庫別名、MAIL 和/或 $DATA 的空格分隔列表。

- MAIL 允許請求嘗試存取給定使用者的郵件檔案。存取受 Domino 的 ACL 條目限制。
- $DATA 允許請求嘗試存取為 Domino REST API 存取設定的任何資料庫。存取受 Domino 的 ACL 條目限制。使用者只能存取在 ACL 中授予他們存取權限的資料庫。
<!-- - $DECRYPT (WIP) Allow to decrypt documents secured with encryption. Without that parameter no access to an ID in the ID vault is attempted. -->
- `KeepDBAliasName` 允許請求嘗試存取在該別名名稱下設定的資料庫。存取受 Domino 的 ACL 限制。

### 專有名稱 {: #distinguished-names}

預設情況下,Domino REST API 將期望傳入權杖在權杖 payload 的 `CN` 或 `sub` 聲明中包含 Domino 格式的專有名稱,例如 `CN=John Doe/O=SomeOrg`。這可以在 Domino REST API 的 JWT 設定中設定為使用替代屬性並接受 LDAP 格式,例如 `cn=John Doe,o=SomeOrg` 名稱:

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

### 名稱解析 {: #name-resolution}

Domino REST API 探測 JWT 權杖中各種聲明的存在以確定使用者名稱。聲明按以下順序探測。在第一個可用的聲明上,探測停止。

1. keep.user.attr.dominoDn
2. CN
3. upn
4. preferred_username
5. email
6. sub

## 比較 IdP 選項 {: #compare-idp-options}

您可以參考下表比較各設定選項:

| 主題 | [內部 IdP](../../howto/IdP/configuringCertificates.md) | [外部 (JWT)](../../howto/IdP/configuringIdentityProvider.md#add-your-own-idp) | [外部 (OIDC)](../../howto/IdP/configureoidc.md) | [外部 (OIDC-idpcat)](./authentication.md#oidc-with-idpcat-authentication) |
| :--- | :--- | :--- | :--- | :--- |
| 首選 | ./. | ./. | ./. | 是 |
| 單一伺服器對稱金鑰 | 是 | ./. | ./. | ./. |
| 私鑰 | 是 | ./. | ./. | ./. |
| 公鑰 | 是 | 是 | 是 | 是 |
| 本機金鑰檔案 | 是 | 是 | ./. | ./. |
| 提供者 URL | ./. | 是 | 是 | 是 |
| 需要 `clientId` | ./. | ./. | 是 | 是 |
| 需要 `clientSecret` | ./. | ./. | 是 | ./. |
| 使用安全的 `idpcat.nsf` | ./. | ./. | ./. | 是 |
| 與核心 Domino 同步 | ./. | ./. | ./. | 是 |

--8<-- "onclientids.md"

## Domino REST API 和 OAuth {: #domino-rest-api-and-oauth}

Domino REST API 旨在使用存取權杖。此權杖可以是 OAuth 流程的結果,或僅僅是交換 Domino 憑證的結果。Domino REST API 提供執行 OAuth 流程的 IdP。

??? tip "搭配應用程式伺服器的 OAuth 流程"

    ![Flow Diagram](../../assets/images/WebAuth.png){: style="height:80%;width:80%"}

??? tip "應用程式或瀏覽器的 OAuth 流程"

    ![Flow Diagram2](../../assets/images/FlowDiagramKeep.png){: style="height:80%;width:80%"}
