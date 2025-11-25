# 應用程式管理

從首頁選擇 **Application Management - OAUTH** 或從側邊導航窗格選擇 **Applications** 以存取 **Application Management** 頁面。

## 查看可用應用程式

**Application Management** 頁面顯示所有可用的應用程式。

![List of Applications](../../assets/images/ListOfApplications.png)

!!! tip

    - 點擊播放按鈕以啟動應用程式。
    - 點擊 **Edit Application** 圖示以更新應用程式的詳細資訊。
    - 點擊 **Delete Application** 圖示以刪除應用程式。
    - 使用 **Search App Name** 搜尋欄位按名稱搜尋應用程式。
    - 透過從 **Rows per page** 中選擇一個值來設定頁面上顯示的應用程式數量。
    - 使用分頁箭頭在頁面之間前後移動。

## 新增應用程式

1. 在 **Application Management** 頁面上,點擊 **Add Application**。
2. 在 **Add New Application** 下,填寫表單並點擊 **Add**。

      ![Application Form](../../assets/images/AddApplicationForm.png)

      新應用程式現在顯示在 **Application Management** 頁面中。

!!! note

    - 新增範圍時,從 **Scope** 下拉列表中選擇範圍並點擊 **Add Scope** 圖示。
    - **當您的應用程式存取在 `/setup-v1/` URL 路徑中執行寫入操作的端點時,請確保除了 `$DATA` 範圍外還新增 `$SETUP` 範圍**,以增強與應用程式在使用者授予應用程式存取權限時繼承使用者存取權限相關的存取控制。
    - 如果您想使用 PKCE 或 Proof Key for Code Exchange,請選擇 **use PKCE** 核取方塊,這是授權碼流程的擴展,用於防止跨站請求偽造和授權碼注入攻擊。有關 PKCE 如何工作以及如何實作 PKCE 的更多資訊,請參閱[使用 Proof Key for Code Exchange (PKCE) 的授權碼流程](https://auth0.com/docs/get-started/authentication-and-authorization-flow/authorization-code-flow-with-pkce "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../assets/images/external-link.svg){: style="height:15px;width:15px"}。

## 產生應用程式密鑰

!!! note

    這僅適用於使用應用程式密鑰作為身份驗證方法的應用程式。如果您使用 PKCE 作為身份驗證方法,則不需要此操作。

- 對於沒有配置應用程式密鑰的應用程式,點擊 **Click to Generate Secret** 文字。
- 對於已配置應用程式密鑰的應用程式,點擊 **Click to Generate Secret** 圖示&nbsp;![app secret icon](../../assets/images/appsecreticon.png){: style="height:2%;width:2%"}。

## 篩選應用程式

您可以使用篩選功能來篩選要顯示的應用程式。

1. 點擊篩選圖示。這會開啟 **Filter** 窗格。
2. 根據需要使用任何或所有篩選器,然後點擊 **Show Results**。

有關篩選器的更多資訊,請參閱下表:

|篩選器|描述|
|:----|:----|
|Status| 選擇 **All** 以顯示活動和非活動應用程式。<br/><br/>選擇 **Active** 僅顯示活動應用程式。<br/><br/>選擇 **Inactive** 僅顯示非活動應用程式。|
|Authentication method|選擇 **All** 以顯示所有應用程式。<br/><br/>選擇 **App secret** 以顯示使用應用程式密鑰作為身份驗證方法的所有應用程式。<br/><br/>選擇 **App secret generated** 以顯示使用應用程式密鑰作為身份驗證方法且已產生應用程式密鑰的所有應用程式。<br/><br/>選擇 **App secret not generated** 以顯示使用應用程式密鑰作為身份驗證方法但尚未產生應用程式密鑰的所有應用程式。<br/><br/>選擇 **PKCE** 以顯示使用 PKCE 的所有應用程式。|

!!! tip

    在 **Filter** 窗格中點擊 **Reset** 以清除所有篩選器。

## 存取 OAuth 同意

在 **Application Management** 頁面上,點擊 **OAuth Consents**。**OAuth Consents** 對話框開啟。

**OAuth Consents** 對話框中的所有資訊和功能與 **OAuth Consents** 頁面中的資訊和功能相同。有關更多資訊,請參閱 [OAuth 同意](oauthconsentui.md)。
