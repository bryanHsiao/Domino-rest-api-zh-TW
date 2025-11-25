# 使用 Admin UI

## 概覽

**Admin UI** 為多個 Domino REST API 提供使用者介面。因此,它作為使用 Domino REST API 的 [React](https://reactjs.org/) 應用程式的範例。它涵蓋架構、範圍和應用程式管理。使用 Web UI 可以完成的任何操作也可以使用 Postman、curl、Swagger UI 或類似工具完成。有[教學](../../tutorial/index.md)可以引導您完成相同的操作。

<!-- prettier-ignore -->
!!! note

    本節中的螢幕截圖可能有所不同。螢幕截圖基於最新的 Domino REST API 快照。請確保您是最新的。

這是登入頁面的樣子。

![Domino REST API](../../assets/images/AdminLogin.png){: style="height:70%;width:70%"}

(圖片:德國阿沙芬堡的 [Johannisburg](https://en.wikipedia.org/wiki/Schloss_Johannisburg) 城堡)

您需要管理員使用者名稱和密碼才能存取伺服器。

要在 Domino REST API 中使用 Domino 資料庫,必須將其配置為在 API 中使用。從[資源](../../references/downloads.md)下載 `Demo.nsf` 並將其儲存在 Notes 資料目錄中。然後使用管理員使用者名稱和密碼登入 Domino REST API **Admin UI**。

## 登入選項

有多種選項可以登入 Domino REST API **Admin UI**。

### 使用密碼登入

此選項使用您的 Domino 管理員使用者名稱和密碼。您可以透過在 **Username** 和 **Password** 欄位中輸入管理員使用者名稱和密碼,然後點擊 **LOG IN** 來登入 **Admin UI**。

!!! note

    如果您已設定外部 IdP 來存取 **Admin UI**,則預設情況下 **Username** 和 **Password** 欄位將不可見。要顯示這些欄位,請點擊 **LOG IN WITH PASSWORD**。這允許您輸入憑證並使用*使用密碼登入*選項。

### 使用 passkey 登入

此選項使使用者能夠使用 passkey 登入,該 passkey 使用生物識別感測器、PIN 或圖案登入網站,而無需記住和管理密碼。有關如何使用 passkey 登入的更多資訊,請參閱[使用 passkey 登入 Admin UI](../../howto/install/passkey.md)。

### 使用 OIDC 登入

此選項預設使用 Domino REST API IdP,並實施需要使用者同意登入的 OAuth 流程。您可以透過點擊 **LOG IN WITH OIDC** 來登入 **Admin UI**。**DRAPI** 選項將是下拉欄位中唯一可用的選項。點擊 **LOG IN**。

![HCL Domino Login](../../assets/images/AdminLogin3.png){: style="height:70%;width:70%"}

在 **HCL Domino Login** 頁面的 **Username** 和 **Password** 欄位中輸入您的管理員使用者名稱和密碼,然後點擊 **Login**。

![HCL Domino Login](../../assets/images/AdminLogin2.png){: style="height:70%;width:70%"}

如果您已配置外部 IdP 來登入 Admin UI,則*使用 OIDC 登入*將是預設登入選項。有關所需配置的更多資訊,請參閱[設定 Admin UI 外部 IdP 登入配置](../../howto/IdP/adminuiidp.md)。

您可以透過從下拉列表中選擇您的外部 IdP 並點擊 **LOG IN** 來登入 **Admin UI**。使用您的外部 IdP 身份驗證憑證並遵循後續登入說明。

<!--If you have configured an external IdP to log in to the **Admin UI** and is only available after performing some configurations. For more information on the needed configurations, see [Set up Admin UI external IdP login configuration](../../howto/IdP/adminuiidp.md).

Once configured, a **LOG IN WITH {configured IdP name}** button is available on the **Admin UI** login page. You can log in to the **Admin UI** by clicking **LOG IN WITH {configured IdP name}**, using your IdP authentication credentials to log in, and following succeeding login instructions.-->

以下圖片顯示了當使用者配置自己的外部 IdP 來登入 **Admin UI** 時 **Admin UI** 登入頁面的範例。

![HCL Domino Login](../../assets/images/AdminUiLoginExternalIdP.png){: style="height:70%;width:70%"}

## 連結

從 **Admin UI**,您可以存取以下內容:

- [架構管理](schemaui.md)

- [範圍管理](scopeui.md)

- [Quick Config](quickconfigui.md)

- [應用程式管理](appui.md)

- [OAuth 同意](oauthconsentui.md)

<!--## Database Management - REST API

Select **Database Management - REST API** from the home page.-->