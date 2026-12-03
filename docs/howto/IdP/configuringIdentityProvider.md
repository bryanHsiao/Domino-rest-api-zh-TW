# 設定身分提供者

在其預設設定中,Domino REST API 使用自身作為其身分提供者 (IdP),因此它同時是用戶端和 IdP。
這允許您開箱即用地開始評估和測試。要啟用此功能,您需要在 Domino 中設定 HTTP 密碼,這對於內部使用已經足夠好了。

但是,對於實際部署,您可能想要設定自己的 IdP 和驗證流程。唯一的 IdP 要求是使用支援的演算法進行簽署以及具有預期格式的權杖。

--8<-- "onclientids.md"

## 關於此任務 {: #about-this-task}

提供的資訊將指導您設定自己的 IdP 和驗證流程以用於實際部署。

## 身分提供者 {: #identity-providers}

Domino REST API 支援可以產生 JWT 存取權杖的身分提供者。一些範例包括:

- Microsoft Active Directory
- Redhat [Keycloak](https://keycloak.org/)

- Tivoli Federate Identity Manager
- Okta
- Auth0

- [自行建立](../../references/security/customIdp.md)

<!-- prettier-ignore -->
!!! tip

    查看 [Keycloak](configuringKeycloak.md) 範例設定。

## JWT 編碼範例 {: #example-for-encode-jwt}

您可以使用[官方 JWT 網站](https://jwt.io/)來解碼和檢查編碼的權杖。

![JWT Encode & Decode](../../assets/images/JWTEncode&Decode.png)

```bash
eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJUaGUgRGVtbyBXaXp6YXJkIiwic3ViIjoiQ049RG9jdG9yIE5vdGVzL0
89UHJvamVjdEtlZXAiLCJzY29wZXMiOiJNQUlMICREQVRBIiwiaWF0IjoxNjE4NTA2MzM5LCJleHAiOjE2MTg1MDk5MzksI
mF1ZCI6IkRvbWlubyJ9.HJC2MTu8OPT8KnsZnLWqIIc3CoPaEmzQwnygEaRjapk
```

解碼後,這轉換為:

HEADER: ALGORITHM & TOKEN TYPE

```json
{
  "typ": "JWT",
  "alg": "HS256"
}
```

PAYLOAD: DATA

```json
{
  "iss": "The Demo Wizzard",
  "sub": "CN=Doctor Notes/O=ProjectKeep",
  "scope": "MAIL $DATA",
  "iat": 1618506339,
  "exp": 1618509939,
  "aud": "Domino"
}
```

其中:

- `iss` 代表 _Issuer_,指提供聲明的 IdP 名稱。
- `sub` 代表 _Subject_,指完全限定的 X500 擴充 Notes 名稱,以 `CN=` 開頭。
- `scope` 指使用者存取的資料庫和服務。有關更多資訊,請參閱[Scope](../../references/schemacomponents/scopes.md)。

- `iat` 代表 _Issued at_,指建立的紀元時間。
- `exp` 代表 _Expiry_,指到期的紀元時間。它必須符合 `maxJwtDuration` 分鐘數。
- `aud` 代表 _Audience_,**必須**具有 `Domino` 的值(區分大小寫)。

VERIFY SIGNATURE

```json
HMACSHA256(
  base64UrlEncode(header) + "." +
  base64UrlEncode(payload),

your-256-bit-secret

) secret base64 encoded
```

## 新增您自己的 IdP {: #add-your-own-idp}

要新增 IdP:

1. 在 `keepconfig.d` 目錄中建立 JSON 檔案。
2. 允許從您的 IdP 存取公鑰。

JSON 檔案如下所示:

```json
{
  "disableJwtExpiryCheck": false,
  "jwt": {
    "my-idp": {
      "active": true,
      "algorithm": "RS256",
      "keyFile": "10-jwt.pubkey"
    }
  }
}
```

其中:

- `disableJwtExpiryCheck`: 預設值為 `false`。設定為 `true` 時會停用 JWT 到期的強制執行。**不要**在生產系統上將值設定為 `true`。
- `jwt`: 與 JWT 授權相關的項目。
- `my-idp`: 您為 IdP 指定的名稱。它可以是 `Rumpelstielzchen`,但需要在您的伺服器上是唯一的。
- `active`: `true` 或 `false`。設定為 `false` 時 IdP 為停用狀態。
- `algorithm`: 支援 `RS256`。
- `keyFile`: 公鑰檔案(PEM 格式)的路徑,相對於 `keepconfig.d` 或絕對路徑。

Domino REST API 支援多個 IdP,透過範例中的名稱 `my-idp` 來區分。您設定的身分提供者越多,存取檢查需要的時間就越長,因為 Domino REST API 會檢查每個提供者的金鑰,直到找到匹配項。

## 直接從 IdP 取得公鑰 {: #obtaining-the-public-key-directly-from-the-idp}

為了簡化設定並簡化金鑰輪換,可以直接從金鑰伺服器取得用於 JWT 驗證的公鑰。您有責任僅使用受信任的連線。

```json
{
  "disableJwtExpiryCheck": false,
  "jwt": {
    "somother": {
      "active": true,
      "providerUrl": "https://someidp.your.domain"
    }
  }
```

Domino REST API 會將此 URL 擴充為 `https://someidp.your.domain/.well-known/openid-configuration` 並檢查傳回的 JSON 是否包含 `jwks_uri` 鍵。當您的 IdP 不使用 `.well-known` 方法時,例如 [Keycloak](./configuringKeycloak.md),您需要直接指向金鑰 URL。

!!! note

    Keycloak 的 `providerUrl` 與一般 IdP 使用 `/.well-known/openid-configuration` 的做法不同,主要是因為 Keycloak 可以處理多個領域,而 well-known 方法不能。因此您需要使用 `/auth/realms/[RealmName]`。
