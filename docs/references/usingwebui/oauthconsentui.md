# OAuth 同意

從側邊導航窗格選擇 **Consents** 以存取 **OAuth Consents** 頁面,該頁面允許當前使用者查看和撤銷可用的 OAuth 同意。

## 查看 OAuth 同意

**OAuth Consents** 頁面顯示可用的 OAuth 同意。

!!! note

    登入 Admin UI 且屬於 `LocalKeepAdmins` 群組或在 `oauth.nsf` ACL 中是管理員的使用者將看到所有使用者同意,並且也可以撤銷它們。

[![OAuth Consent page](../../assets/images/oauthConsent.png)](../../assets/images/oauthConsent.png "Click to open in a new tab"){: target="_blank" rel="noopener noreferrer"}

!!! tip

    - 使用 **Search User** 或 **Search App Name** 搜尋欄位搜尋特定的 OAuth 同意。
    - 使用 **User** 和 **App Name** 排序箭頭圖示按使用者或應用程式名稱以字母順序或反向字母順序對 OAuth 同意進行排序。
    - 透過從 **Rows per page** 中選擇一個值來設定頁面上顯示的 OAuth 同意數量。
    - 使用分頁箭頭在頁面之間前後移動。
    <!-- Click the **Go to Applications** icon on the upper right side of the **OAuth Consents** page to return to the **Application Management** page.--> 

## 查看 OAuth 同意詳細資訊

**顯示特定 OAuth 同意的詳細資訊**

- 點擊列表中對應使用者的展開箭頭圖示以顯示 OAuth 同意詳細資訊,例如範圍和 URL。

!!! tip

    點擊列表中顯示 OAuth 同意詳細資訊的使用者對應的摺疊箭頭圖示會隱藏顯示的詳細資訊。

**顯示所有 OAuth 同意的詳細資訊**

- 點擊 **Expand all** 以顯示所有 OAuth 同意的詳細資訊。

!!! tip

    點擊 **Collapse all** 會隱藏所有 OAuth 同意的詳細資訊。

## 篩選 OAuth 同意

您可以使用篩選功能來篩選要顯示的 OAuth 同意。

**使用篩選器**

1. 點擊 **All filters**。這會開啟 **Filter** 窗格。
2. 根據需要使用任何或所有篩選器,然後點擊 **Show Results**。

有關篩選器的更多資訊,請參閱下表:

|篩選器|描述
|:----|:----|
|Status| 選擇 **All** 以顯示活動和過期的 OAuth 同意。<br/><br/>選擇 **Active** 僅顯示活動的 OAuth 同意。|
|App name|點擊切換以僅顯示具有應用程式的同意。|
|Expiration|選擇 **All** 以顯示所有 OAuth 同意,無論到期時間如何。<br/><br/>選擇 **None** 以顯示沒有到期時間的 OAuth 同意。<br/><br/>選擇 **Custom** 然後從日期選擇器中選擇特定的到期日期,以僅顯示到期時間與所選到期日期相符的 OAuth 同意。|
|Token Expiration|選擇 All 以顯示所有 OAuth 同意,無論權杖到期時間如何。<br/><br/>選擇 **None** 以顯示沒有權杖到期時間的 OAuth 同意。<br/><br/>選擇 **Custom** 然後從日期選擇器中選擇特定的權杖到期日期,以僅顯示權杖到期時間與所選權杖到期日期相符的 OAuth 同意。|
|Scopes|選擇範圍以僅顯示範圍與所選範圍相符的 OAuth 同意。|

!!! tip

    點擊 **Reset** 以清除所有篩選器。

## 撤銷授權使用者

1. 點擊列表中您要撤銷授權的授權使用者對應的 **Revoke**。
2. 在 **Revoke Consent** 對話框中,點擊 **Yes**。

使用者現在已從授權使用者列表中移除。
