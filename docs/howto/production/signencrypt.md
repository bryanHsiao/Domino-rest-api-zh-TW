# 設定 Domino REST API 的加密、解密和簽署

!!! note

    此功能僅從 Domino REST API v1.1.0 版本開始提供。

Domino REST API 可以使用儲存在您的 Notes ID 檔案中的金鑰來加密或解密文件欄位並簽署文件,使用本主題中描述的設定。

## 關於此任務 {: #about-this-task}

本程序將引導您對 Domino ID 保管庫設定、IdP 目錄、Domino 伺服器設定、OIDC 提供者設定和 Domino REST API 設定進行變更,以使 Domino REST API 能夠加密或解密文件欄位並簽署文件。

## 開始之前 {: #before-you-begin}

- 您擁有 Domino 14 或更高版本。
- ID 儲存在 ID Vault 中。
- Domino 已設定 OIDC 提供者。

## 程序 {: #procedure}
  
!!! note

    這些步驟要求您為 Domino REST API 定義 OIDC 提供者。在這種情況下,您將使用 Keycloak 安裝作為範例。如果您尚未設定 Keycloak,請在繼續之前參閱[設定 Keycloak](../IdP/configuringKeycloak.md)。

### 1. 設定 Keycloak {: #1-configure-keycloak}

您需要在 Keycloak 安裝中進行一些修改,以允許存取 ID Vault 中的 ID。

1. 在 Keycloak 中,選擇您在 Keycloak 設定過程中建立的領域,然後前往 **Client Scopes**。
2. 建立一個用戶端 scope。

    1. 點擊 **Create client scope**。
    2. 將 **Name** 設定為 *Domino.user.all*。
    3. 將 **Include in token scope** 切換開關切換到開啟位置。
    4. 點擊 **Save**。

3. 建立另一個用戶端 scope。

    1. 返回 **Client Scopes** 並點擊 **Create client scope**。
    2. 將 **Name** 設定為 *Domino.vault.{DominoOrg}-O={VaultName}*。

        其中:
        - *DominoOrg* 是您保管庫成員所屬的組織。
        - *VaultName* 是包含這些成員 ID 的 ID 保管庫的名稱。

    3. 將 **Include in token scope** 切換開關切換到開啟位置。
    4. 點擊 **Save**。

4. 新增對應器。

    1. 儲存後,您將看到 **Mappers** 標籤。點擊它。
    2. 點擊 **Add Mapper**,然後點擊 **Configure a new mapper**。
    3. 在 **Configure a new mapper** 對話框中,選擇 **Audience**。
    4. 將 **Name** 設定為 *VaultAud*。
    5. 將 **Included Custom Audience** 設定為 *{DominoOrg}-O={VaultName}*。
    6. 將 **Add to ID token** 切換開關切換到開啟位置。
    7. 點擊 **Save**。

5. 將 scope 新增到用戶端。

    1. 在左側導航器中點擊 **Clients**。
    2. 選擇您在 Keycloak 設定過程中建立的用戶端。
    3. 點擊 **Client Scopes** 標籤。
    4. 點擊 **Add client scope**。
    5. 選擇您剛建立的 2 個 scope。
    6. 點擊 **Add**,然後選擇 **Default**。

6. 記下所需資訊。

    - 取得用戶端名稱。

        1. 在左側導航器中點擊 **Clients**。
        2. 找到您先前建立的用戶端的名稱。

    - 取得用戶端金鑰。

        1. 點擊 **Clients**,然後選擇您的用戶端。
        2. 點擊 **Credentials** 標籤。
        3. 在 **Client Secret** 欄位中,點擊 **Copy to clipboard** 圖示將用戶端金鑰複製到剪貼簿。

    - 取得基礎 URL。

        1. 前往 **Realm settings**。
        2. 在 **General** 標籤底部,點擊 `OpenID Endpoint Configuration` 連結。將顯示 JSON。
        3. 找到鍵 `"issuer"`,其值就是基礎 URL 的值。

### 2. 更新 `notes.ini` {: #2-update-notesini}

- 將 `$$TEST_JWTIDVAULT=1` 新增到 Domino Administrator 用戶端的 `notes.ini` 並重新啟動 Domino Administrator。這對於公開某些功能是必要的。

### 3. 設定 Domino {: #3-configure-domino}

1. 前往 **People / Policies / Settings** 並編輯保管庫的 **Security Settings** 文件。
  
    1. 將 `Allow Notes-based programs to use the Notes ID Vault` 設定為 `Yes`。
    2. 將 `Bearer token (JWT)` 設定為 `Yes`
    3. 儲存並關閉。

2. 前往 **Configuration / Web / Internet sites** 並編輯此主機的網站文件。
  
    !!! note

        您必須為此特定主機名稱建立網際網路網站文件,而不是使用 `DEFAULT_SITE` 設定。
  
    1. 前往 `Security` 標籤並將 `Bearer token (JWT)` 設定為 `Yes`。
    2. 儲存並關閉。

3. 開啟 IdP Catalog (idpcat.nsf) 並在導航器中點擊 `OIDC Providers`。

    1. 如果您有現有的 OIDC 提供者,請編輯該文件;否則,建立新文件。
    2. 在 `Host Name or addresses mapped to this site` 中,這應該包含您網站的主機位址,您應該能夠使用下拉選單選擇,但然後新增 `; bearer.vault.{Same host address}`。

        **範例**: `my.site.com; bearer.vault.my.site.com`

        !!!note

            請務必記下 bearer.vault 位址,因為它將在 ID Vault 中使用。
  
    3. Provider name 可以是任何名稱。例如,您可以稱之為 `keycloak`。
    4. Base URL 是您之前從 Keycloak 取得的 URL,通常格式為 `https://keycloakserver/realms/yourrealm`。
    5. `Client ID` 是您之前從 Keycloak 取得的用戶端名稱。
    6. `Client secret` 是您之前從 Keycloak 取得的用戶端金鑰。
    7. 將 `Client authentication type` 設定為 `Private key JWT`。
    8. 儲存並關閉。

4. 開啟 ID Vault 資料庫本身。

    1. 在左側導航器中點擊 Configuration。
    2. 編輯 Vault 設定文件。
    3. 將 `Bearer token (JWT) approved OIDC provider configurations` 設定為您在 IdP 目錄中輸入的相同 `bearer.vault`。

        **範例**: `bearer.vault.my.site.com`

    4. 儲存並關閉。
  
### 4. 設定 Domino REST API {: #4-configure-domino-rest-api}

當您使用文件設定 Keycloak 時,它要求您在 `keepconfig.d` 目錄中進行設定。您將修改此相同檔案,因為它需要根據以下設定進行一些變更。如果您沒有建立此設定,請在 `keepconfig.d` 中建立一個包含以下設定的新 JSON 檔案。

```json
{
  "oidc-idpcat": {
    "yourRealm": {
      "active": true,
      "providerUrl": "https://keycloakserver/realms/yourRealm",
      "scope" : "$DATA",
      "aud" : "Domino",
      "additionalClientIds" : [
         "yourClient"
      ]
    }
  }
}
```

**其中:**

- [Keycloak 文件](../IdP/configuringKeycloak.md)中的 `jwt` 物件變更為 `oidc-idpcat`。
- `providerUrl` 是您之前從 Keycloak 取得的基礎 URL。
- `additionalClientIds` 陣列應包含您之前從 Keycloak 取得的用戶端名稱。

### 5. 重新啟動 Domino {: #5-restart-domino}

您需要重新啟動 Domino。
