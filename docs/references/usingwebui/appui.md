# 應用程式管理

## 概觀 {: #overview}

**Admin UI** 中的 **Application Management** 頁面可讓您建立*應用程式*,也就是使用 Domino 內建身分提供者(IdP)功能時所需的設定。

## 存取 Application Management {: #access-application-management}

1. 登入 **Admin UI**。
2. 在首頁上,選擇 **Application Management - OAUTH** 以開啟 **Application Management** 頁面。

    您也可以點擊側邊導航窗格中的 **Applications** 來存取 **Application Management** 頁面。

## 查看應用程式 {: #view-applications}

在 **Application Management** 頁面上,您可以看到所有可用的應用程式。

![List of Applications](../../assets/images/ListOfApplications.png)

在此頁面上,您可以:

- 點擊播放按鈕以啟動應用程式。
- 點擊 **Edit Application** 圖示以編輯應用程式的詳細資訊。
- 點擊 **Delete Application** 圖示以刪除應用程式。
- 使用 **Search App Name** 欄位按應用程式名稱搜尋。
- 調整每頁顯示的列數,並使用分頁箭頭瀏覽頁面。

## 新增應用程式 {: #add-an-application}

1. 在 **Application Management** 頁面上,點擊 **Add Application**。
2. 在開啟的 **Add New Application** 側邊抽屜中:

    - 在 **Application Name** 欄位中輸入應用程式的名稱。
    - 在 **Description** 欄位中提供說明其用途的詳細資訊。
    - 提供回呼 URL。
    - 在 **Startup Page** 欄位中輸入應用程式的啟動頁面。
    - 選擇 **Scope**。
    - 輸入聯絡資訊。
    - 選擇 **App Icon**,以便從外觀上辨識應用程式。
    - 點擊 **Add**。

    ![Application Form](../../assets/images/AddApplicationForm.png){: style="height:50%;width:50%"}

新應用程式會顯示在 **Application Management** 頁面中。

!!! tip

    - 回呼 URL 必須由開發人員或管理員提供,而且必須相符。
    - 您可以視需要新增 scope。您可以指定尚不存在的 scope,只要確保在使用應用程式之前已建立並正確設定這些 scope 即可。
    - 新增 scope 時,從 **Scope** 下拉列表中選擇 scope 並點擊 **Add Scope** 圖示。
    - **當您的應用程式存取在 `/setup-v1/` URL 路徑中執行寫入操作的端點時,請確保除了 `$DATA` scope 外還新增 `$SETUP` scope**,以增強與應用程式在使用者授予應用程式存取權限時繼承使用者存取權限相關的存取控制。
    - 如果您想使用 PKCE 或 Proof Key for Code Exchange,請選擇 **use PKCE** 核取方塊,這是授權碼流程的擴充,用於防止跨站請求偽造和授權碼注入攻擊。有關 PKCE 如何工作以及如何實作 PKCE 的更多資訊,請參閱[使用 Proof Key for Code Exchange (PKCE) 的授權碼流程](https://auth0.com/docs/get-started/authentication-and-authorization-flow/authorization-code-flow-with-pkce "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../assets/images/external-link.svg){: style="height:15px;width:15px"}。

## 產生或重新產生應用程式密碼 {: #generate-or-regenerate-an-app-secret}

!!! note

    這僅適用於使用應用程式密碼作為身分驗證方法的應用程式。如果您使用 PKCE 作為身分驗證方法,則不需要此操作。

- 如果您要為尚未設定應用程式密碼的應用程式產生應用程式密碼,請點擊 **Click to Generate Secret** 文字。
- 如果您要重新產生應用程式的應用程式密碼,請點擊圖示&nbsp;![app secret icon](../../assets/images/appsecreticon.png){: style="height:2%;width:2%"},然後在確認對話框中點擊 **Yes**。

## 篩選應用程式 {: #filter-applications}

使用 Filter(漏斗圖示)依下列主要屬性縮小顯示的應用程式清單:

|篩選器|控制項目|
|:---|:---|
|Status|顯示啟用中、未啟用或所有應用程式|
|Authentication Method|顯示所有應用程式、使用應用程式密碼的應用程式、使用應用程式密碼且已產生密碼的應用程式、使用應用程式密碼但尚未產生密碼的應用程式,或使用 PKCE 的應用程式。|

點擊 **Reset** 以清除所有篩選器。

## 存取 OAuth 同意 {: #access-oauth-consents}

在 **Application Management** 頁面上,點擊 **OAuth Consents**。**OAuth Consents** 對話框開啟。

**OAuth Consents** 對話框中的所有資訊和功能與 **OAuth Consents** 頁面中的資訊和功能相同。有關更多資訊,請參閱 [OAuth 同意](oauthconsentui.md)。
