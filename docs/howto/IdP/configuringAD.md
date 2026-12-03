# 將 Microsoft Entra ID 設定為 IdP

## 關於此任務 {: #about-this-task}

這些程序將指導您將 Microsoft Entra ID(以前稱為 Azure Active Directory)設定為 IdP。

## 用戶端 ID {: #client-ids}

將 Microsoft Entra ID 設定為外部身分提供者(IdP)時,您必須指定用戶端 ID。此值必須與您在 Microsoft Entra ID 中設定的用戶端應用程式的應用程式(用戶端)ID 相符。

此處所述的用戶端 ID 僅適用於 Domino REST API 伺服器。要支援 **Admin UI** 和 Office Forms Based Authentication (OFBA),需要另外的用戶端 ID(應用程式註冊)。

要進一步了解如何為 **Admin UI** 或 Office Forms Based Authentication (OFBA) 設定 Microsoft Entra ID,請參閱相關主題:

- [為 Office Round Trip Experience 設定外部 IdP](roundtripidp.md)

- [為 Admin UI 登入設定外部 IdP](adminuiidp.md)

<!--8<-- "onclientids.md"-->

## Azure 入口網站中的設定 {: #configuration-in-azure-portal}

### 註冊應用程式 {: #register-an-application}

1. 前往 [Azure 入口網站](https://portal.azure.com "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../assets/images/external-link.svg){: style="height:15px;width:15px"} 並登入。

    !!! tip

        確認您位於正確的目錄。選擇 Azure 入口網站右上角的個人資料圖示,然後選擇 **Switch directory**。請使用位於您打算註冊應用程式之目錄中的帳戶。

2. 在 **Microsoft Entra ID** 中,選擇 **App registrations**,然後選擇 **New registration**。
3. 在 **App registrations** 頁面上,輸入下表所述的應用程式註冊詳細資訊。

      |表單輸入名稱|描述|
      |:---|:---|
      |Name|輸入應用程式的描述性名稱。|
      |Supported account types|選擇可以登入的物件。|
      |Redirect URI|指定驗證回應應傳送到的位置。<br/><br/>選擇 **Web** 作為平台,並使用 `{{origin}}/redirect/` 作為 Redirect URI。<br/>其中:`{{origin}}` 是範本預留位置,代表託管 Domino REST API 伺服器的基礎 URL。<br/><br/>如果您不確定要使用什麼值,請使用 `http://localhost:8080/redirect/`。您可以稍後在 **Authentication** 頁面上變更。|

      ![Azure app registration](../../assets/images/entraID1.png){: style="height:70%;width:70%"}

4. 點擊 **Register**。

註冊完成後,您會看到 **Overview** 頁面。請記下顯示的值,設定應用程式時可能會用到。

![Overview page](../../assets/images/entraID2.png){: style="height:70%;width:70%"}

### 新增用戶端憑證 {: #add-client-credentials}

1. 在 **Manage** 下,選擇 **Certificates &amp; secrets** &rarr; **Client secrets** &rarr; **New client secret**。
2. 為您的用戶端金鑰新增描述,並為金鑰選擇到期時間或指定自訂的有效期限。

      ![Azure app registration](../../assets/images/entraID4.png){: style="height:70%;width:70%"}

3. 點擊 **Add**。
4. 記錄用戶端金鑰的 Value。離開此頁面後,此金鑰值將不再顯示。

      ![Azure app registration](../../assets/images/entraID5.png){: style="height:70%;width:70%"}

### 新增 scope {: #add-a-scope}

1. 在 **Manage** 下,選擇 **Expose an API**。
2. 在頁面頂端,選擇 **Application ID URI** 旁邊的 **Add**。

      預設值為 `api://<application-client-id>`。App ID URI 會作為您在 API 程式碼中參照之 scope 的前置詞,而且必須是全域唯一的。

      ![Azure app registration](../../assets/images/entraID3.png){: style="height:70%;width:70%"}

3. 點擊 **Save**。

    !!! note

        如果您的應用程式已有 **Application ID URI**,而您想要新增 scope,請略過前一個步驟,點擊 **Add a scope** 開啟 **Add a scope** 窗格。

4. 點擊 **Add a scope**,在 **Add a scope** 窗格中指定 scope 的屬性,然後點擊 **Add scope**。

      確保管理員和使用者可以同意,並且 scope 設定為 **Enabled**。有關 Domino REST API 中 scope 的更多資訊,請參閱[scope 參考](../../references/schemacomponents/scopes.md)和[scope 主題指南](../../topicguides/understanding.md#databases-schemas-and-scopes)。

      ![Azure app registration](../../assets/images/entraID6.png){: style="height:70%;width:70%"}

5. 重複上述步驟以新增所需的 scope。

    !!! tip

        如果您打算使用 Microsoft Entra ID 作為登入 **Admin UI** 的 IdP,則必須新增 `$SETUP` scope。

下面的範例圖片顯示新增 scope 後的樣子。

![Azure app registration](../../assets/images/entraID7.png){: style="height:70%;width:70%"}

### 設定 API 權限 {: #configure-api-permissions}

1. 在 **Manage** 下,選擇 **API permissions**。**API permissions** 頁面隨即開啟,其中已設定 `User.Read` 權限。

      ![Azure app registration](../../assets/images/entraID20.png){: style="height:70%;width:70%"}

2. 點擊 **Add a permission**。**Request API permissions** 窗格隨即開啟。
3. 選擇 **APIs my organization uses** 頁籤,然後從清單中選擇應用程式。

      ![Azure app registration](../../assets/images/entraID8.png){: style="height:70%;width:70%"}

4. 在 **Select permissions** 下,選擇所需的 scope,然後點擊 **Add permissions**。

      ![Azure app registration](../../assets/images/entraID9.png){: style="height:70%;width:70%"}

      新增權限後,您應該會在 **API permissions** 頁面的 **Configured permissions** 下看到所選權限。

5. 點擊 **Grant admin consent for {your tenant}**,為應用程式設定的權限授予管理員同意。
6. 在 **Grant admin consent confirmation** 對話方塊中,點擊 **Yes**。

      授予同意後,需要管理員同意的權限會顯示為已授予同意。

      ![Azure app registration](../../assets/images/entraID10.png){: style="height:70%;width:70%"}

### 指派擁有者 {: #assign-an-owner}

1. 在 **Manage** 下,選擇 **Owners**,然後選擇 **Add owners**。**Owners** 窗格隨即開啟。
2. 搜尋並選擇您想要成為應用程式擁有者的使用者帳戶。

      ![Azure app registration](../../assets/images/entraID11.png){: style="height:70%;width:70%"}

3. 點擊 **Select**,將您選擇的使用者帳戶新增為應用程式擁有者。

### 檢查驗證 {: #check-authentication}

1. 在 **Manage** 下,選擇 **Authentication**。
2. 在 **Redirect URI configuration** 頁籤上:

      - 確保您為本地開發指定了 localhost,並為您的測試、預備和/或生產系統指定了基於 https 的 URL。
      - 使用 `{{origin}}/redirect/` 作為 Redirect URI。`{{origin}}` 是範本預留位置,代表託管 Domino REST API 伺服器的基礎 URL。

      ![Azure app registration](../../assets/images/entraID12.png){: style="height:70%;width:70%"}

3. 在 **Supported accounts** 頁籤上,確認已選擇正確的支援帳戶類型。
4. 在 **Settings** 頁籤上,確認已選擇 **Access token**。

      ![Azure app registration](../../assets/images/entraID13.png){: style="height:70%;width:70%"}

5. 如果您做了任何變更,請點擊 **Save**。

### 調整應用程式清單 {: #adjust-app-manifest}

1. 在 **Manage** 下,選擇 **Manifest**。基於 Web 的清單編輯器開啟,允許您編輯清單。
2. 將 `accessTokenAcceptedVersion` 的值從 `null` 變更為 `2`,然後點擊 **Save**。

=== "變更前"

      ![Azure app registration](../../assets/images/configuringAD-16.png){: style="height:50%;width:50%"}

=== "變更後"

      ![Azure app registration](../../assets/images/configuringAD-17.png){: style="height:50%;width:50%"}

### 檢查應用程式端點 {: #check-application-endpoints}

1. 在 **Manage** 下,選擇 **Overview**。
2. 選擇頂端選單中的 **Endpoints** 以開啟 **Endpoints** 頁面,其中顯示應用程式的驗證端點。記下以下端點:

      - `OpenID Connect metadata document`
      - `OAuth 2.0 authorization endpoint (v2)`
      - `OAuth 2.0 token endpoint (v2)`

![Azure app registration](../../assets/images/entraID14.png){: style="height:70%;width:70%"}

<!--
## Azure 中的配置

### 註冊應用程式

1. 導航到 [Microsoft Azure Portal](https://portal.azure.com){: target="_blank"} 進行登入,然後選擇 **App registrations**。

      ![Azure landing page](../../assets/images/configuringAD-01.png)

2. 選擇 **New registration**。

      ![Azure app registration](../../assets/images/configuringAD-02.png)

3. 輸入 **Name**,選擇支援的帳戶類型(在大多數情況下 **Single tenant** 就可以了),輸入本地重新導向 URL(以便您可以開發應用程式),然後點擊 **Register**。

      ![Azure app registration](../../assets/images/configuringAD-03.png){: style="height:90%;width:90%"}

!!! tip

    如果您不確定重新導向 URL,請使用 `http://localhost:8080/redirect/`。您可以稍後在 **Authentication** 頁面上變更此設定。

### 新增憑證

下一步是新增客戶端憑證。您的應用程式將需要 **Application (client) ID** 和 **Client credentials**。

![Azure app registration](../../assets/images/configuringAD-04.png){: style="height:90%;width:90%"}

1. 選擇 **Certificates & secrets** &rarr; **Client secrets** &rarr; **New client secret**。

      ![Azure app registration](../../assets/images/configuringAD-05.png){: style="height:90%;width:90%"}

2. 新增描述,為您的客戶端密鑰選擇到期時間,然後點擊 **Add**。

      ![Azure app registration](../../assets/images/configuringAD-06.png){: style="height:90%;width:90%"}

3. 複製密鑰的值以在您的客戶端應用程式程式碼中使用。

      ![Azure app registration](../../assets/images/configuringAD-07.png){: style="height:90%;width:90%"}

!!! note

    密鑰值僅顯示一次,離開此頁面後將不再顯示。

### API 定義

1. 選擇 **Expose an API**。
2. 選擇 **Application ID URI** 旁邊的 **Add**。URI 必須以 `api://` 開頭。您可以使用一些清晰的文字名稱覆蓋 UUID。

      ![Azure app registration](../../assets/images/configuringAD-08.png){: style="height:90%;width:90%"}

3. 選擇 **Add a scope**。
4. 在 **Add a scope** 窗格中指定 scope 的屬性。

      確保管理員和使用者可以同意,並且 scope 設定為 **Enabled**。有關 Domino REST API 中 scope 的更多資訊,請參閱[scope 參考](../../references/schemacomponents/scopes.md)和[scope 主題指南](../../topicguides/understanding.md#databases-schemas-and-scopes)。

      ![Azure app registration](../../assets/images/configuringAD-09.png){: style="height:70%;width:70%"}

5. 點擊 **Add scope**。
6. 對您需要新增的每個 scope 重複新增 scope 的步驟。

      ![Azure app registration](../../assets/images/configuringAD-10.png){: style="height:90%;width:90%"}

### 配置 API 權限

1. 選擇 **API permissions**。**API permissions** 畫面開啟,其中預先配置了 `User.Read`。
2. 點擊 **Add a permission**。

      ![Azure app registration](../../assets/images/configuringAD-11.png){: style="height:90%;width:90%"}

3. 選擇 **APIs my organization uses**。
4. 開始輸入您的應用程式名稱,然後選擇它。

      ![Azure app registration](../../assets/images/configuringAD-12.png){: style="height:90%;width:90%"}

5. 在 **Select permissions** 下,選擇您之前建立的 scope,然後點擊 **Add permissions**。

      ![Azure app registration](../../assets/images/configuringAD-13.png){: style="height:90%;width:90%"}

新增權限後,您應該在 **Configured permissions** 下看到所選權限。

![Azure app registration](../../assets/images/configuringAD-14.png){: style="height:90%;width:90%"}

### 更新應用程式擁有者

1. 在 **Manage** 下,選擇 **Owners**,然後選擇 **Add owners**。

      ![Azure app registration](../../assets/images/configuringAD-15.png){: style="width:90%"}

2. 搜尋並選擇您想要成為應用程式擁有者的使用者帳戶,然後點擊 **Select**。

### 調整驗證

在 **Authentication** 中,確保您為本地開發指定了 localhost,並為您的測試、預備和/或生產系統指定了基於 https 的 URL。僅選擇 **Access token** 並確保重新導向以 `/` 結尾。

![Azure app registration](../../assets/images/configuringAD-15a.png){: style="height:90%;width:90%"}

### 調整應用程式清單

1. 在 **Manage** 頁面下,選擇 **Manifest**。基於 Web 的清單編輯器開啟,允許您在入口網站中編輯清單。
2. 將 `accessTokenAcceptedVersion` 的值從 `null` 變更為 `2`。

變更前:

![Azure app registration](../../assets/images/configuringAD-16.png){: style="height:80%;width:80%"}

變更後:

![Azure app registration](../../assets/images/configuringAD-17.png){: style="height:80%;width:80%"}

### 要注意的 URL

1. 從應用程式的 **Overview** 頁面,選擇 **Endpoints**。

      ![Azure app registration](../../assets/images/configuringAD-18.png){: style="height:90%;width:90%"}

2. 記下以下 URL。

      ![Azure app registration](../../assets/images/configuringAD-19.png){: style="height:90%;width:90%"}

所有 URL 都可以透過存取 _OpenID Connect_ 中繼資料文件來檢索,通俗地稱為 `.well-known`。這些是涉及的 URL:

- OpenID Connect metadata document
- OAuth 2.0 authorization endpoint (v2)
- OAuth 2.0 token endpoint (v2)

-->

## Domino REST API 中的設定 {: #configuration-in-domino-rest-api}

1. 在 `keepconfig.d` 目錄中建立 [JSON](https://www.json.org/json-en.html) 檔案。

      JSON 檔案請使用能顯示其用途的檔案名稱。確保檔案名稱只包含數字和 ASCII 字母(`[0-9a-zA-Z]+`)。

2. 將以下內容新增到 JSON 檔案中。

      ```json
      {
            "jwt": {
                  "AzureIdP": {
                        "active": true,
                        "providerUrl": "[value of the OpenID Connect metadata document endpoint]",
                        "aud": "[value of the Application (client) ID]",
                        "iss": "[iss value]",
                        "algorithm": "RS256"
                  }
            }
      }
      ```

      備註:

      - `AzureIdP` 不是固定值。選擇任何能讓您清楚的值。您也可以將它用作檔案名稱。
      - `providerUrl` 參數應為 `OpenID Connect metadata document` 端點的值。
      - `aud` 參數應為 **Application (client) ID** 的值,可在 Azure 入口網站中該應用程式的 **Overview** 頁面上查看。
      - `iss` 參數應為去掉 `/.well-known/openid-configuration` 後綴的 `OpenID Connect metadata document` 端點值。

           您也可以將 `OpenID Connect metadata document` 端點值貼到瀏覽器中並查看 `issuer` 鍵,來確認 `iss` 參數的值。issuer 鍵的值就是 `iss` 參數要使用的值。

           ![Azure app registration](../../assets/images/entraID15.png){: style="height:70%;width:70%"}

      - 目前,Azure AD 不會在 `jwks_uri` 中傳回 `alg` 聲明。您必須在此處指定它。

3. 儲存變更並重新啟動 Domino REST API。

!!! danger "Azure AD / Entra ID 是一個移動目標"

    根據您的設定,您需要調整設定檔中的 `aud` 和 `iss` 值。要確定正確的值,請使用下面的測試應用程式來檢查 Azure 存取權杖實際發送的值。對於 `aud`,您可能會獲得應用程式 ID 和 `iss` 的不同內容。此外,演算法可能包含在某處。使用下面的測試應用程式!

## 測試應用程式 {: #test-the-application}

1. 前往[下載](../../references/downloads.md#microsoft-entra-id-formerly-azure-active-directory),然後下載 `AzureTester.zip` 檔案。

    該檔案包含 [expressJS](https://expressjs.com/) 應用程式和相關的靜態檔案(HTML/CSS/JS)。

2. 解壓縮 zip 檔案。
3. 導航到目錄並使用以下命令執行 Web 伺服器:

    !!! note

        您需要安裝當前的 [NodeJS](https://nodejs.org/en) 版本。

    ```bash
    npm install
    node server.js
    ```

    !!! warning

        **不要**在生產環境中使用此程式碼。

4. 開啟 URL [http://localhost:8080/](http://localhost:8080/) 並填寫表單詳細資訊。您將在 Azure 應用程式註冊的概覽頁面中找到大部分值。您應該會看到這樣的頁面:

    ![Azure app registration](../../assets/images/configuringAD-20.png){: style="height:70%;width:70%"}

!!! note

    指定 scope 時,請在測試表單中包含 **Include the Application ID URI**。URI 會從產生的 JWT 權杖中移除。

    因此,要在 JWT 中獲得 `scp : "$DATA MAIL demo"`,請指定 `api://dominorest/$DATA api://dominorest/MAIL api://dominorest/demo`,其中 `api://dominorest` 是您指定為 **Application ID URI** 的任何內容。

Azure 將您重新導向到 `/redirect` URL。通常,此頁面會自動處理,但您想要欣賞授權碼。當您點擊 **Exchange token** 時,ExpressJS 伺服器會將程式碼交換為 JWT 並傳回設定的端點清單作為範例。您無法僅使用瀏覽器執行此操作,[CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS) 會阻止它。

![Azure app registration](../../assets/images/configuringAD-21.png){: style="height:70%;width:70%"}

檢查結果:

![Azure app registration](../../assets/images/configuringAD-22.png){: style="height:70%;width:70%"}

## JWT 和 IdP 疑難排解 {: #troubleshooting-jwt-and-idp}

--8<-- "jwttroubleshoot.md"

<!--當目標柱已移動時,疑難排解設定的一些提示:

- 抓取 JWT 令牌並將其貼到 [JWT.io](https://jwt.io) 網站以解碼 JSON 有效負載。

- 如果您的公司政策禁止這樣做,則從您的 JWT 令牌中提取兩個 `.` 之間的字串並透過 Base64 解碼器發送它: `echo [the string] | base64 --decode | jq`。請注意,`| jq` 是可選的。
- 將 JWT 令牌中的 `iss` 值與 `openid-configuration` 端點中的 `issuer` 值進行比較。如果它們不匹配,您需要將 `iss` 新增到您在 `keepconfig.d` 中建立或編輯的 JSON 配置檔案中。
- 將 JWT 令牌中的 `aud` 值與配置檔案的 `aud` 值進行比較。如果不同,請調整配置檔案。
- 檢查 `scp`,這是 Microsoft 對 `scope` 的「替代方案」,並確保它具有與 Admin UI 中應用程式配置中的設定相符的預期值。調整 DRAPI 應用程式(Admin UI)或您的 AzureAD IdP 設定中的 scope。
-->
## 其他資訊 {: #additional-information}

Microsoft Entra ID 遵循 OAuth 2.0 和 OpenID Connect 標準,但對 JWT 聲明使用了一些 Microsoft 特有的慣例:

- `aud` 聲明用來識別目標 API,通常設定為應用程式 ID、App ID URI(例如 `api://<client-id>`)或資源 URL。
- 存取權杖不使用 `scope` 聲明,而是使用 `scp` 聲明來表示委派的權限。

<!--
Microsoft Entra ID 對 JWT 相容性有自己的想法:

- `aud` 屬性固定為應用程式的 ID,而不是像通常那樣固定為目標系統的 URL。
- 沒有 `scope` 屬性,而是使用 `scp` 來描述請求的 scope。
-->
## 沖洗並重複 {: #rinse-and-repeat}

- [為 Office Round Trip Experience 設定外部 IdP](roundtripidp.md)

- [為 Admin UI 登入設定外部 IdP](adminuiidp.md)

<!--
## Let's connect

"feedback.md"
-->
