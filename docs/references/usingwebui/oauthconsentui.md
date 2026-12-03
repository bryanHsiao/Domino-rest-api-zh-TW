# OAuth 同意 {: #oauth-consents}

## 概覽 {: #overview}

**Admin UI** 中的 **OAuth Consents** 頁面讓使用者能夠查看、篩選、檢視和撤銷授予與 Domino REST API 整合之應用程式的 OAuth 授權。這對於有效管理使用者同意和應用程式權限至關重要。

在 Domino REST API 的脈絡中，*OAuth 同意*是一筆紀錄，表示特定使用者已透過標準 OAuth/OIDC 授權流程，授權某個應用程式存取特定的 Domino 資源。

## 存取 OAuth Consents 頁面 {: #access-oauth-consents-page}

1. 登入 **Admin UI**。
2. 在首頁上選擇 **Consents Management - OAUTH** 以開啟 **OAuth Consents** 頁面。您也可以點擊側邊導航窗格中的 **Consents** 來存取 **OAuth Consents** 頁面。

    **OAuth Consents** 頁面會顯示目前所有可見的 OAuth 同意清單。

!!! note

    屬於 `LocalKeepAdmins` 群組或在 `oauth.nsf` ACL 中具有 *Manager* 存取層級的使用者，可以查看並撤銷所有同意。

## 查看 OAuth 同意 {: #view-oauth-consents}

**OAuth Consents** 頁面會顯示現有的 OAuth 同意以及相關詳細資訊，例如使用者身分、應用程式名稱和到期資訊。

![OAuth Consent page](../../assets/images/oauthConsent.png)

您可以：

- 使用 **Search User** 依使用者名稱尋找同意。
- 使用 **Search App Name** 依應用程式名稱尋找同意。
- 使用排序箭頭圖示，依使用者或應用程式名稱以字母順序或反向字母順序排序。
- 調整每頁顯示的列數。
- 使用分頁箭頭瀏覽頁面。
- 點擊 OAuth 同意旁的展開箭頭圖示，以顯示其 scope 和回呼 URL。
- 點擊 **Expand all** 以顯示所有現有 OAuth 同意的 scope 和回呼 URL，點擊 **Collapse all** 則可隱藏。

## 篩選 OAuth 同意 {: #filter-oauth-consents}

**Filter** 窗格讓您可以根據下列主要屬性，篩選要顯示的 OAuth 同意：

|篩選器|控制內容|
|:----|:----|
|Status|顯示所有同意或僅顯示有效的同意。|
|App name|僅顯示具有應用程式的同意。|
|Expiration|顯示不論到期時間的同意、有到期時間的同意，或與特定到期日期相符的同意。|
|Token Expiration|顯示不論權杖到期時間的同意、有權杖到期時間的同意，或與特定權杖到期日期相符的同意。|
|Scopes|顯示與所選 scope 相符的同意。|

使用篩選器：

1. 點擊 **All filters** 以開啟 **Filter** 窗格。
2. 設定所需的條件。
3. 點擊 **Show Results**。

若要清除所有篩選器，請點擊 **Reset**。

## 撤銷授權使用者的同意 {: #revoke-authorized-user-consent}

當應用程式不應再存取使用者的資源時：

1. 在清單中找到對應的 OAuth 同意。
2. 針對該使用者／應用程式組合點擊 **Revoke**。
3. 在 **Revoke Consent** 對話框中點擊 **Yes** 以確認。

該同意會立即被移除，應用程式將不再擁有持續的委派存取權。
