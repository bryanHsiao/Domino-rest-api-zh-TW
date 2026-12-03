# 存取控制

Domino REST API 要求各種[角色](usingdominorestapi/roles.md)具有相符的存取控制層級,如下所示:

## Domino API 管理員 {: #domino-api-administrator}

- 應該是 `LocalKeepAdmins` 群組的成員
- `LocalKeepAdmins` 預設對 `KeepConfig.nsf` 具有 `Editor` 存取權限

[Domino API 管理員](../references/usingdominorestapi/roles.md#dominodomino-rest-api-administrator)建立 **scope** 和 (OAuth) 應用程式。他們不建立 schema,這是 [Domino 開發人員](../references/usingdominorestapi/roles.md#domino-developer)的責任。他們需要對應用程式資料庫具有讀者存取權限。

## Domino 開發人員 {: #domino-developer}

[Domino 開發人員](../references/usingdominorestapi/roles.md#domino-developer)建立 **schema**。schema 位於個別資料庫中。要建立、更新或刪除 schema,他們需要對應用程式資料庫具有 `Designer` 存取權限。對 `KeepConfig.nsf` 的存取權限可以低至 `Reader`,這是預設值。

!!! note

    這些角色並非互斥。使用者可以同時擁有管理員和開發人員角色。在這種情況下,他們的存取權限會合併,取得兩個角色的全部權限。

## 應用程式存取 {: #application-access}

Domino REST API 提供自己的 IdP(身分提供者)實作,遵循 OIDC 標準。應用程式使用 `client_id` 和 `client_secret` 設定,以代表使用者請求存取。

當要使用企業 IdP 時,產生的 `AccessToken` 需要符合 [Domino REST API JWT 規範](../references/security/jwt.md)。

## 匿名存取 {: #anonymous-access}

Domino REST API **不**支援匿名存取。

## 透過 curl / Postman 存取 {: #access-via-curl-postman}

透過 `curl` 或 `Postman` 直接存取設定與 **Admin UI** 具有相同的存取要求。請求標頭需要具有帶有有效 [JWT](../references/security/jwt.md) 權杖的 `Authorization: Bearer heading`。由於直接存取不執行查找,只存取目標資料庫,因此只需要正確設定對 `KeepConfig.nsf`(管理員)和應用程式資料庫(開發人員)的存取權限。
