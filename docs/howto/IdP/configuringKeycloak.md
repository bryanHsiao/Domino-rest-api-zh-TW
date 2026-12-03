# 設定 Keycloak

[Keycloak](https://www.keycloak.org/) 是由 [RedHat](https://www.redhat.com/en) 贊助的開源身分和存取管理解決方案。

Keycloak 可用於為 Domino REST API 產生 JWT 存取權杖。Keycloak 具有許多功能,例如預設設定、使用者聯合、身分代理和社交登入。這些主題不在此處涵蓋。請參閱 [Keycloak 教學](https://duckduckgo.com/?q=keycloak+tutorial&ia=web)或 [Keycloak 文件](https://www.keycloak.org/documentation)以了解更多資訊。本頁面專注於 Domino REST API 所需的設定。

--8<-- "onclientids.md"

## 關於此任務 {: #about-this-task}

本節描述關鍵概念並提供成功為 Domino REST API 設定 Keycloak 所需的步驟。

## Keycloak 概念 {: #keycloak-concepts}

僅列出與 Domino REST API 相關的概念:

![Keycloak concepts](../../assets/images/KeycloakConcepts.png){: style="height:80%;width:80%"}

- **Realm**: Keycloak 身分管理的起點,包含所有其他元素。
- **Client**: 每個存取應用程式、用戶端應用程式、單頁應用程式或伺服器應用程式都將有一個用戶端項目。用戶端項目包含應用程式 ID,如果需要,還包含應用程式金鑰。此外,它還分配了映射器和用戶端 scope。
- **Client Scopes**: Domino REST API 中的每個 scope 都將在 Keycloak 中有一個用戶端 scope,因此 Keycloak 管理員可以將它們分配給用戶端。
- **Mapper**: 設定項目,用於確定用戶端和/或用戶端 scope 中可用的資訊。每個用戶端都有一個獨立於分配的用戶端 scope 的映射器預設項目
- **Users**: 分配給使用者的標準屬性,例如使用者名稱、名字、姓氏、電子郵件、憑證以及任何自訂屬性。例如,Domino REST API 使用 `CN` 作為 Domino 樣式名稱。

## 程序 {: #procedure}

在此範例中,學習如何在 Keycloak 應用程式中建立領域、使用者、用戶端 scope、用戶端和用戶端 scope 映射器。

!!! note

    螢幕截圖是使用 Keycloak 版本 25.0 擷取的。

1. 登入 Keycloak。
2. 建立領域。

      1. 點擊左上角的 **Keycloak** 下拉選單,然後點擊 **Create Realm**。

         ![Create realm](../../assets/images/keyrealm.png)

      2. 填寫 **Realm Name**。例如 **Ameca**。

      3. 點擊 **Create**。

         ![Click Create](../../assets/images/keyrealmname.png)

3. 設定領域設定。

      1. 點擊 **Realm settings**。
      2. 填寫適用於您專案的欄位。必填欄位是帶有紅色星號(<span style="color: red;">\*</span>)的欄位。

         **Display name**: `Humanoid Robots`。

         **HTML Display Name**: `<h1> Humanoid Robots </h1>`

      3. 點擊 **Save**。

         ![Saving realm settings](../../assets/images/keyrealmgen.png)

      4. 點擊 **User Profile** 標籤。

      5. 建立屬性。

         建立屬性是可選的。這裡使用 `CN` 來儲存 Domino 樣式名稱,例如 `CN=John Doe/O=Mauraders`。

         1. 點擊 **Create Attribute**。
         2. 填寫適用於您專案的欄位。必填欄位標有紅色星號 <span style="color: red;">\*</span>。

         3. 填寫 **Attribute name**。例如 `CN`

         4. 填寫 **Display Name**。例如 `Domino common name`

         5. 將 **Required field** 切換按鈕設定為 `On` 位置。

         6. 在 **Permission** 部分下,為 **Who can view?** 選項選擇 **User** 核取方塊。

         7. 點擊 **Create**。

            ![Attribute general settings](../../assets/images/keyattr.png)

4. 新增使用者。

      1. 點擊 **Users**。

      2. 如果沒有現有使用者,點擊 **Create new user**。否則,如果有現有使用者,點擊 **Add user**。

         ![Create users screen](../../assets/images/keyusers.png)

      3. 填寫必填欄位作為儲存的最低要求。您可以在這裡看到您在 **Realm Settings** 上建立的使用者設定檔 **attribute**。例如,_Domino common name_。對於直接存取授權,您必須提供名字、姓氏和電子郵件,即使它們未標記為必填。

         填寫以下內容:

         **Username**: `harrychen`。

         **Email**: `harrychen@ameca.org`

         **First name**: `Harry`

         **Last Name**: `Chen`

         **Domino common name**: `CN=Harry Chen/O=Ameca`

      4. 點擊 **Create**。使用者已建立。

         ![Keycloak user details](../../assets/images/keyuserdetail.png)

      5. 在您的使用者詳細資訊上,例如使用者 `harrychen`,點擊 **Credential** 標籤。

         您需要設定[使用者憑證](https://www.keycloak.org/docs/latest/server_admin/#ref-user-credentials_server_administration_guide)。對於此範例,使用使用者名稱和密碼,但它可以是社交或聯合登入。查看 [Keycloak](https://www.keycloak.org/docs/latest/server_admin/#ref-user-credentials_server_administration_guide) 以了解詳細資訊。

         1. 點擊 **Set password**。

            ![User Credential](../../assets/images/keycredential.png)

         2. 使用相同的短語填寫 **Password** 和 **New password confirmation**。
         3. 將 **Display on consent screen** 切換按鈕設定為 `off` 位置。
         4. 點擊 **Save**。

            ![Setting user credentials](../../assets/images/keysavecredl.png)

5. 點擊 **Client scopes**。

      Domino 中您想要在 Keycloak 中使其可存取的每個 Domino REST API scope 都需要在 Keycloak 中有一個用戶端 scope。這包括所有命名 scope(小寫的 scope)和[特殊 scope](../../references/schemacomponents/scopes.md),例如 `$DATA` 或 `MAIL`。

      點擊 **Create client scope**。建立用戶端 scope 不會自動公開它,為此,請將其分配給一個或多個用戶端。在此範例中,建立一個名為 `demo` 的用戶端 scope。

      ![Keycloak create scope](../../assets/images/keynewscope1.png)

      1. 填寫用戶端 scope 名稱。例如,`demo`。
      2. 填寫 **Description**。例如 `demo for all demo`。
      3. 將 **Display on consent screen** 切換按鈕設定為 `On` 位置。
      4. 將 **Include in token scope** 切換按鈕設定為 `On` 位置。
      5. 點擊 **Save**。

      ![saving client scope screen](../../assets/images/keyscopename1.png)

      到目前為止的設定將識別向 Domino REST API 呈現存取權杖的使用者,但尚未提供任何存取權限。您需要指定此應用程式將被允許存取哪些 scope。您可以使用一個或多個(小寫) scope 或一些特殊 scope MAIL、$DATA 或 $DECRYPT。多個 scope 使用空格分隔。

      建立另一個特定的用戶端 scope,例如 **$DATA**。

      ![create clients scope screen](../../assets/images/keynewscope2.png)

      1. 填寫用戶端 scope 名稱。例如,`$DATA`。
      2. 填寫 **Description**。例如 `all data for database`。
      3. 將 **Display on consent screen** 切換按鈕設定為 `On` 位置。
      4. 將 **Include in token scope** 切換按鈕設定為 `On` 位置。
      5. 點擊 **Save**。

      ![saving new client scope screen](../../assets/images/keyscopename2.png)

6. 建立用戶端。

      1. 點擊 **Clients**,然後點擊 **Create client**。

         ![create client screen](../../assets/images/keycreateclient.png)

      2. 在 **General Setting** 部分,填寫以下欄位,然後點擊 **Next**。

         **Client ID**: `thespian`。

         **Name**: `thespian`。

         **Description**: `ameca's client`

         ![general settings screen](../../assets/images/keyclientid.png)

      3. 在 **Capability config** 部分,將 **Client Authentication** 切換為 `off`,然後點擊 **Next**。當它為 ON 時,OIDC 類型設定為機密存取類型。當它為 OFF 時,它設定為公共存取類型。機密用於應用程式伺服器使用 client_id 和 client_secret 存取 Domino REST API,而公共存取用於您無法擁有用戶端金鑰的情況,例如單頁應用程式或行動應用程式直接存取 API,

         ![Capability config screen](../../assets/images/keyconfig.png)

      4. 在 **Login Settings** 部分,點擊 **Save**。

         ![Login settings and save screen](../../assets/images/keyURI.png)

7. 在儲存的用戶端 ID 上,例如 **thespian**,點擊 **Clients scopes** 標籤。

   1. 點擊 **thespian-dedicated**。這是用戶端建立後的專用 scope。它用於儲存獨立於 scope 的映射器,例如使用者屬性。

      ![Add client scope screen](../../assets/images/keydedicated.png)

   2. 點擊 **Configure new mapper**,或者如果有現有映射器,點擊 **Add mappers** &rarr; **by Configuration**。您需要在專用用戶端 scope 內新增幾個映射器。

      在此範例中,您需要在 **thespian-dedicated** 用戶端 scope 內有 2 個 **Audience** 映射器和 1 個 **User Attribute**。

      ![Add a new mapper screen](../../assets/images/keynewmapper.png)

      Mapper-1 作為 **Audience** 映射器

      1. 點擊清單中的 **Audience** 映射。
      2. 填寫名稱,例如 `Domino`。
      3. 填寫 **Included Custom Audience**,例如 `Domino`。
      4. 將 **Add to access token** 切換按鈕設定為 `On` 位置。
      5. 點擊 **Save**。

         ![Mapper-1](../../assets/images/keymapper1.png)

      Mapper-2 作為 **Audience** 映射器

      1. 點擊清單中的 **Audience** 映射。
      2. 填寫名稱,例如 `dummy`。
      3. 填寫 **Included Custom Audience**,例如 `https://dummy.restapiexample.com/`。
      4. 將 **Add to access token** 切換按鈕設定為 `On` 位置。
      5. 點擊 **Save**。

         ![Mapper-2](../../assets/images/keymapper2.png)

      Mapper-3 作為 **User Attribute** 映射器

      1. 點擊清單中的 **User Attribute** 映射。
      2. 填寫:
         - 映射器名稱,例如 `DominoNameAttr`。
         - **User Attribute** 為 `CN`。
         - **Token Claim Name** 為 `CN`。
      3. 從 **Claim JSON Type** 的下拉選單中選擇 `String`。
      4. 將 **Add to access token** 切換按鈕設定為 `On` 位置。
      5. 點擊 **Save**。

         ![Mapper-3](../../assets/images/keymapper3.png)

8. 點擊 **Client details**。

      ![Client details](../../assets/images/keycdetails.png)

      1. 將所有 scope 的 **Assign Type** 設定為 **Optional**,除了您的 `email` scope。

      2. 點擊 **Add client scope**。

         ![Add client scope screen](../../assets/images/keyaddscopes.png)

      3. 勾選您想要新增到 **thespian** 用戶端 scope 的用戶端 scope 名稱,例如 `demo` 和 `$DATA`,然後點擊 **Add** 並選擇 **Default** 選項。

         ![Add client scopes to client ](../../assets/images/keycommon.png)

      4. 點擊 **Client Scope** &rarr; **Evaluate** 標籤。
      5. 填寫或選擇適用的 **Users**。
      6. 點擊 **Generated access token**。

         ![Generate access token screen](../../assets/images/keyevaluate.png)

## SPA 應用程式 {: #spa-applications}

SPA(單頁應用程式)或行動用戶端無法保留用戶端金鑰。對於這些,建議使用 Proof Key for Code Exchange (PKCE)(在 [RFC 7636](https://tools.ietf.org/html/rfc7636) 中定義)(閱讀[此介紹](https://auth0.com/docs/flows/authorization-code-flow-with-proof-key-for-code-exchange-pkce)以了解詳細資訊)。Keycloak 中唯一的區別是將 **Client Authentication** 切換為 `off`。

![Spa app screen](../../assets/images/keypkce.png)

!!! warning "重要"

    這是**安全性**,所以請了解 [Keycloak](https://www.keycloak.org/guides#getting-started/)!

## 設定 Domino REST API {: #configure-the-domino-rest-api}

如需完整的說明,請參閱[設定身分提供者](./configuringIdentityProvider.md)。簡短版本:

- 在 `keepconfig.d` 中建立 JSON 檔案以包含 Keycloak 相關資訊。
- 重新啟動 Domino REST API。

```json
{
  "jwt": {
    "Ameca": {
      "providerUrl": "https://ameca.keycloak.yours/auth/realms/Ameca"
    }
  }
}
```

其中:

| 鍵 | 說明 |
| --- | --- |
| jwt | 指示設定屬於 JWT |
| Ameca | 範例 Keycloak 領網域名稱稱。它在 JWT 鍵中必須是唯一的。用您選擇的領域替換它。 |
| providerUrl | 指向 Keycloak 的端點與公鑰。請注意,最後一段是領網域名稱稱。字串區分大小寫。 |

!!! note

    Keycloak 的 `providerUrl` 與一般 IdP 使用 `/.well-known/openid-configuration` 的做法不同,主要是因為 Keycloak 可以處理多個領域,well-known 方法無法處理。因此您需要使用 `/auth/realms/[RealmName]`

## 其他資訊 {: #additional-information}

### JWT 與 IdP 疑難排解 {: #troubleshooting-jwt-and-idp}

--8<-- "jwttroubleshoot.md"

### 在 Postman 中測試應用程式特定 scope 結果 {: #test-application-specific-scopes-result-in-postman}

要執行以下程序,您必須已設定 Postman 和 Keycloak。

1. 透過 POST 修改權杖端點,使用 `{{server}}/realms/{{realm}}/protocol/openid-connect/token`

   - server: 您的 Keycloak 伺服器
   - realm: 您的領網域名稱稱,例如 Ameca

2. 在 `Body` 中,提供來自您的 Keycloak 的 `client_id`、`client_secret`、`grant_type`、`user_name` 和 `password`。
3. 點擊 **Send**。

結果必須有一個存取權杖,必須在 [jwt](https://jwt.io/) 中測試以傳回與 Keycloak 中相同的結果。

![Postman generated access token](../../assets/images/keyacctoken.png)

**JWT**

您可以使用[官方 JWT 網站](https://jwt.io/)來解碼和檢查編碼的權杖。從 Postman 複製存取權杖並將其貼到 **Encoded** 方塊中。

解碼後,這轉換為:

HEADER: ALGORITHM & TOKEN TYPE

```json
{
  "alg": "RS256",
  "typ": "JWT",
  "kid": "dtzYxf0a22BPo_M4A72PAJS8cAHUjFDFGKVqmzpu3po"
}
```

PAYLOAD: DATA

```json
{
  "exp": 1719281929,
  "iat": 1719281629,
  "jti": "e708dfd3-8218-450b-a98e-00e23af649ff",
  "iss": "http://localhost:8080/realms/Ameca",
  "aud": ["Domino", "https://dummy.restapiexample.com/"],
  "typ": "Bearer",
  "azp": "thespian",
  "sid": "1dbc900a-c490-47ef-a242-67be3a1aa250",
  "scope": "$DATA email demo",
  "email_verified": true,
  "CN": "CN=Harry Chen/O=Ameca",
  "email": "harrychen@ameca.org"
}
```

這與 Keycloak **generated access token** 中的結果相同。

![Keycloak generated access token](../../assets/images/keyresult.png)
