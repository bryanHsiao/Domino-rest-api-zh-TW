# 將 Microsoft Entra ID 配置為 IdP

## 關於此任務

這些程序將指導您將 Microsoft Entra ID(以前稱為 Azure Active Directory)配置為 IdP。Microsoft Entra ID 對 JWT 相容性有自己的想法:

- `aud` 屬性固定為應用程式的 ID,而不是像通常那樣固定為目標系統的 URL。
- 沒有 `scope` 屬性,而是使用 `scp` 來描述請求的範圍。

--8<-- "onclientids.md"

## Azure 中的配置

### 註冊應用程式

1. 導航到 [Azure Portal](https://portal.azure.com){: target="_blank"} 進行登入,然後選擇 **App registrations**。

      ![Azure landing page](../../assets/images/configuringAD-01.png)

2. 選擇 **New registration**。

      ![Azure app registration](../../assets/images/configuringAD-02.png)

3. 輸入 **Name**,選擇支援的帳戶類型(在大多數情況下 **Single tenant** 就可以了),輸入本地重新導向 URL(以便您可以開發應用程式),然後點擊 **Register**。

      ![Azure app registration](../../assets/images/configuringAD-03.png){: style="height:90%;width:90%"}

!!! tip

    如果您不確定重新導向 URL,請使用 `http://localhost:8080/redirect`。您可以稍後在應用程式頁面的 **Authentication** 中變更此設定。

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
4. 在 **Add a scope** 窗格中指定範圍的屬性。

      確保管理員和使用者可以同意,並且範圍設定為 **Enabled**。有關 Domino REST API 中範圍的更多資訊,請參閱[範圍參考](../../references/schemacomponents/scopes.md)和[範圍主題指南](../../topicguides/understanding.md#databases-schemas-and-scopes)。

      ![Azure app registration](../../assets/images/configuringAD-09.png){: style="height:70%;width:70%"}

5. 點擊 **Add scope**。
6. 對您需要新增的每個範圍重複新增範圍的步驟。

      ![Azure app registration](../../assets/images/configuringAD-10.png){: style="height:90%;width:90%"}

### 配置 API 權限

1. 選擇 **API permissions**。**API permissions** 畫面開啟,其中預先配置了 `User.Read`。
2. 點擊 **Add a permission**。

      ![Azure app registration](../../assets/images/configuringAD-11.png){: style="height:90%;width:90%"}

3. 選擇 **APIs my organization uses**。
4. 開始輸入您的應用程式名稱,然後選擇它。

      ![Azure app registration](../../assets/images/configuringAD-12.png){: style="height:90%;width:90%"}

5. 在 **Select permissions** 下,選擇您之前建立的範圍,然後點擊 **Add permissions**。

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

## Domino REST API 中的配置

1. 在目錄 `[notesdata]/keepconfig.d` 中建立 [json](https://www.json.org/json-en.html) 檔案。

      您可以選擇檔案名稱,只要您將自己限制在數字和 ASCII 字母(`[0-9a-zA-Z]+`)。我們建議使用 `AzureAD01.json`,與您在下面的 json 資料中使用的值相同。

2. 將以下內容新增到 json 檔案中。

      ```json
      {
            "jwt": {
                  "AzureIdP": {
                        "active": true,
                        "providerUrl": "https://login.microsoftonline.com/[your-tennantid-here]/v2.0/.well-known/openid-configuration",
                        "aud": "[your-client-id-here]",
                        "iss": "https://sts.windows.net/[your-tennantid-here]/",
                        "algorithm": "RS256"
                  }
            }
      }
      ```

      備註:

      - `AzureAD01` 不是固定值。選擇任何能讓您清楚的值。也使用該值作為檔案名稱。
      - `aud` 參數是[新增憑證](#新增憑證)中的應用程式 ID。
      - `iss` 參數可能與 `openid-configuration` 報告的不同。比較這些值。已注意到 URL 從 `https://login.microsoftonline.com/[your-tennantid-here]/v2.0` 變更為 `https://sts.windows.net/[your-tennantid-here]/`,如果是這樣,您需要在此處指定它。
      - 目前,Azure AD 不會在 `jwks_uri` 中返回 `alg` 聲明。您必須在此處指定它。

3. 重新啟動 Domino REST API。

!!! danger "Azure AD / Entra ID 是一個移動目標"

    根據您的配置,您需要調整配置檔案中的 `aud` 和 `iss` 值。要確定正確的值,請使用下面的測試應用程式來檢查 Azure 存取令牌實際發送的值。對於 `aud`,您可能會獲得應用程式 ID 和 `iss` 的不同內容。此外,演算法可能包含在某處。使用下面的測試應用程式!

## 測試應用程式

1. 前往[下載](../../references/downloads.md#microsoft-entra-id-formerly-azure-active-directory),然後下載 `AzureTester.zip` 檔案。

    該檔案包含 [expressJS](https://expressjs.com/) 應用程式和相關的靜態檔案(HTML/CSS/JS)。

2. 解壓縮 zip 檔案。
3. 導航到目錄並使用以下命令執行 Web 伺服器:

    !!! note "需要 NodeJS"

        您需要安裝當前的 [NodeJS](https://nodejs.org/en) 版本。

    ```bash
    npm install
    node server.js
    ```

    !!! warning "不要在生產環境中使用此程式碼"

        **不要**在生產環境中使用此程式碼。

4. 開啟 URL [http://localhost:8080/](http://localhost:8080/) 並填寫表單詳細資訊。您將在 Azure 應用程式註冊的概覽頁面中找到大部分值。您應該會看到這樣的頁面:

    ![Azure app registration](../../assets/images/configuringAD-20.png){: style="height:70%;width:70%"}

!!! note "包含應用程式 ID URI"

    當您指定範圍時,您需要在測試表單中包含「包含應用程式 ID URI」。URI 將從生成的 JWT 令牌中剝離。
    因此,要在 JWT 中獲得 `scp : "$DATA MAIL demo"`,您必須指定 `api://dominorest/$DATA api://dominorest/MAIL api://dominorest/demo`,其中 `api://dominorest` 是您指定為 **Application ID URI** 的任何內容。

Azure 將您重新導向到 `/redirect` URL。通常,此頁面會自動處理,但您想要欣賞授權碼。當您點擊 **Exchange token** 時,ExpressJS 伺服器會將程式碼交換為 JWT 並返回配置的端點清單作為範例。您無法僅使用瀏覽器執行此操作,[CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS) 會阻止它。

![Azure app registration](../../assets/images/configuringAD-21.png){: style="height:70%;width:70%"}

檢查結果:

![Azure app registration](../../assets/images/configuringAD-22.png){: style="height:70%;width:70%"}

## 疑難排解

當目標柱已移動時,疑難排解設定的一些提示:

- 抓取 JWT 令牌並將其貼到 [JWT.io](https://jwt.io) 網站以解碼 JSON 有效負載。

- 如果您的公司政策禁止這樣做,則從您的 JWT 令牌中提取兩個 `.` 之間的字串並透過 Base64 解碼器發送它: `echo [the string] | base64 --decode | jq`。請注意,`| jq` 是可選的。
- 將 JWT 令牌中的 `iss` 值與 `openid-configuration` 端點中的 `issuer` 值進行比較。如果它們不匹配,您需要將 `iss` 新增到您在 `keepconfig.d` 中建立或編輯的 JSON 配置檔案中。
- 將 JWT 令牌中的 `aud` 值與配置檔案的 `aud` 值進行比較。如果不同,請調整配置檔案。
- 檢查 `scp`,這是 Microsoft 對 `scope` 的「替代方案」,並確保它具有與 Admin UI 中應用程式配置中的設定相符的預期值。調整 DRAPI 應用程式(Admin UI)或您的 AzureAD IdP 設定中的範圍。

## 沖洗並重複

- [為 Office Round Trip Experience 設定外部 IdP](roundtripidp.md)

- [為 Admin UI 登入設定外部 IdP](adminuiidp.md)

<!--
## Let's connect

"feedback.md"
-->
