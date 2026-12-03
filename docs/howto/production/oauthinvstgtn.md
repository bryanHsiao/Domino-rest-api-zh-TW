# 調查 OAuth

## 關於此任務 {: #about-this-task}

引導您使用 [Bruno](../../references/usertools.md) 進行 OAuth 身分驗證以使用 Domino REST API。

## 開始之前 {: #before-you-begin}

- 您已安裝 **Bruno**。

    Bruno 可作為 macOS、Windows 和 Linux 的原生桌面應用程式使用。有關更多資訊,請參閱[下載 Bruno 的桌面應用程式](https://docs.usebruno.com/get-started/bruno-basics/download "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../assets/images/external-link.svg){: style="height:15px;width:15px"}。

- 記下*環境變數*。

    在 OAuth 調查中使用的 API 中,您將看到被雙括號包圍的欄位,如 `{{OAUTHHOST}}` 或 `{{AdminName}}`。這些欄位代表使用者輸入,通常不應硬編碼。您可以使用以下內容作為參考:

    ```json
    vars {
      AdminName: John Doe
      OAUTHHOST: http://localhost:8880
      state: someRandomValue
    }
    vars:secret [
      AdminPassword
    ] 
    ```

## 程序 {: #procedure}

### 取得 OAuth 端點 {: #get-oauth-endpoints}

使用以下 API 取得 OAuth 端點。確保在 **Vars** 標籤中新增變數,並在 **Assert** 標籤中新增斷言,如以下圖片所示。

![Bruno Get OAuth endpoint API](../../assets/images/bruno1.png)

![Bruno Get OAuth endpoint API](../../assets/images/bruno2.png)

### 登入以檢查應用程式 {: #log-in-to-check-the-app}

使用以下 API 登入。確保在 **Body** 和 **Headers** 標籤中新增所需的詳細資訊,並在 **Vars** 標籤中新增變數,在 **Assert** 標籤中新增斷言,如以下圖片所示。

![Bruno Post API](../../assets/images/bruno3.png)

![Bruno Post API](../../assets/images/bruno4.png)

![Bruno Post API](../../assets/images/bruno5.png)

![Bruno Post API](../../assets/images/bruno6.png)

### 取得 scope {: #get-the-scopes}

使用以下 API 取得 scope。確保在 **Headers** 標籤中新增所需的詳細資訊,並在 **Assert** 標籤中新增斷言,如以下圖片所示。

![Bruno get scope API](../../assets/images/bruno7.png)

![Bruno get scope API](../../assets/images/bruno8.png)

### 取得應用程式 {: #get-the-app}

使用以下 API 取得應用程式。確保在 **Headers** 標籤中新增所需的詳細資訊,並在 **Vars** 標籤中新增變數,在 **Assert** 標籤中新增斷言,如以下圖片所示。

![Bruno get app API](../../assets/images/bruno9.png)

![Bruno get app API](../../assets/images/bruno10.png)

![Bruno get app API](../../assets/images/bruno11.png)

### 重設用戶端密碼 {: #reset-client-secret}

使用以下 API 重設用戶端密碼。確保在 **Body** 和 **Headers** 標籤中新增所需的詳細資訊。還要在 **Params** 標籤中新增參數,在 **Vars** 標籤中新增變數,在 **Assert** 標籤中新增斷言,如以下圖片所示。

!!! warning "重要!"

    重設用戶端密碼時要格外小心。您必須在使用它的任何地方更新它。否則,您將無法建立與應用程式的連線。此外,請務必記下您將使用的用戶端密碼。

![Bruno reset client secret API](../../assets/images/bruno12.png)

![Bruno reset client secret API](../../assets/images/bruno13.png)

![Bruno reset client secret API](../../assets/images/bruno14.png)

![Bruno reset client secret API](../../assets/images/bruno15.png)

![Bruno reset client secret API](../../assets/images/bruno16.png)

### 發送 OAuth 授權請求 {: #send-oauth-authorization-request}

使用以下 API 發送 OAuth 授權請求。確保在 **Params** 標籤中新增參數,在 **Vars** 標籤中新增變數,在 **Script** 標籤中新增腳本,在 **Assert** 標籤中新增斷言,如以下圖片所示。

![Bruno send OAuth auth request API](../../assets/images/bruno17.png)

![Bruno send OAuth auth request API](../../assets/images/bruno18.png)

![Bruno send OAuth auth request API](../../assets/images/bruno19.png)

![Bruno send OAuth auth request API](../../assets/images/bruno20.png)

### 在 HTTP 302 回應後發送 OAuth 授權請求 {: #send-oauth-authorization-request-after-an-http-302-response}

使用以下 API 在取得 HTTP 302 回應後發送 OAuth 授權請求。

![Bruno send OAuth auth request API after 302](../../assets/images/bruno21.png)

### 登入以接受 OAuth {: #log-in-for-oauth-acceptance}

使用以下 API 登入以接受 OAuth。確保在 **Body** 和 **Headers** 標籤中新增所需的詳細資訊。還要在 **Vars** 標籤中新增變數,在 **Assert** 標籤中新增斷言,如以下圖片所示。

![Bruno login for OAuth acceptance API](../../assets/images/bruno22.png)

![Bruno login for OAuth acceptance API](../../assets/images/bruno23.png)

![Bruno login for OAuth acceptance API](../../assets/images/bruno24.png)

![Bruno login for OAuth acceptance API](../../assets/images/bruno25.png)

### 建立授權決策 {: #create-authorization-decision}

使用以下 API 建立授權決策。確保在 **Body** 和 **Headers** 標籤中新增所需的詳細資訊。還要在 **Vars** 標籤中新增變數,在 **Assert** 標籤中新增斷言,如以下圖片所示。

![Bruno post authorization decision API](../../assets/images/bruno26.png)

![Bruno post authorization decision API](../../assets/images/bruno27.png)

![Bruno post authorization decision API](../../assets/images/bruno28.png)

![Bruno post authorization decision API](../../assets/images/bruno29.png)

### 將授權碼交換為存取權杖 {: #exchange-authorization-code-for-access-token}

使用以下 API 送出（POST）授權決策。確保在 **Body** 標籤中新增所需的詳細資訊。還要在 **Vars** 標籤中新增變數,在 **Assert** 標籤中新增斷言,如以下圖片所示。

![Bruno post exchange authorization code API](../../assets/images/bruno30.png)

![Bruno post exchange authorization code API](../../assets/images/bruno31.png)

![Bruno post exchange authorization code API](../../assets/images/bruno32.png)

### 檢查存取權杖是否有效 {: #check-if-access-token-works}

使用以下 API 取得 scope以檢查存取權杖是否有效。確保在 **Headers** 標籤中新增所需的詳細資訊,並在 **Assert** 標籤中新增斷言,如以下圖片所示。

![Bruno get scope to check access token API](../../assets/images/bruno33.png)

![Bruno get scope to check access token API](../../assets/images/bruno34.png)

### 將重新整理權杖交換為存取權杖 {: #exchange-refresh-token-for-access-token}

使用以下 API 將重新整理權杖交換為存取權杖。確保在 **Body** 標籤中新增所需的詳細資訊。還要在 **Vars** 標籤中新增變數,在 **Assert** 標籤中新增斷言,如以下圖片所示。

![Bruno exchange refresh token to access token API](../../assets/images/bruno35.png)

![Bruno exchange refresh token to access token API](../../assets/images/bruno36.png)

![Bruno exchange refresh token to access token API](../../assets/images/bruno37.png)

### 檢查重新整理權杖是否有效 {: #check-if-the-refresh-token-works}

使用以下 API 取得 scope以檢查重新整理權杖是否有效。確保在 **Headers** 標籤中新增所需的詳細資訊,並在 **Assert** 標籤中新增斷言,如以下圖片所示。

![Bruno get scope to check access token API](../../assets/images/bruno33.png)

![Bruno get scope to check access token API](../../assets/images/bruno34.png)
