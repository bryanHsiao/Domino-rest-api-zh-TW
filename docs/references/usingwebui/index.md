# 使用 Admin UI

## 概覽 {: #overview}

**Admin UI** 為多個 Domino REST API 提供以瀏覽器為基礎的使用者介面。它展示了使用 Domino REST API 的 [React](https://reactjs.org/) 應用程式能做到什麼，並包含以下功能：

- [Schema 管理](schemaui.md)

- [Scope 管理](scopeui.md)

- [Quick Config](quickconfigui.md)

- [應用程式管理](appui.md)

- [OAuth 同意](oauthconsentui.md)

凡是可以用 **Admin UI** 執行的操作，也都可以用 Postman、curl、Swagger UI 等工具完成。[教學](../../tutorial/index.md)會逐步說明如何使用不同工具執行這些工作。

要在 Domino REST API 中使用 Domino 資料庫,必須將其設定為在 API 中使用。舉例來說,從[資源](../../references/downloads.md)下載範例 Domino 資料庫 `Demo.nsf`,並將其儲存在 Domino 伺服器的 Notes 資料目錄中。然後使用管理員帳號登入 **Admin UI**,並設定該 Domino 資料庫。

## 登入選項 {: #log-in-options}

依系統的設定方式而定，有多種選項可以登入 Domino REST API **Admin UI**。

![Domino REST API](../../assets/images/AdminLogin.png){: style="height:70%;width:70%"}

(圖片:德國阿沙芬堡的 [Johannisburg](https://en.wikipedia.org/wiki/Schloss_Johannisburg) 城堡)

### 使用密碼登入 {: #log-in-with-password}

要使用此選項，請在 **Username** 和 **Password** 欄位中輸入您的 Domino 管理員憑證，然後點擊 **LOG IN**。

!!! note

    如果已設定外部身分提供者（IdP）來存取 **Admin UI**，預設情況下可能看不到 **Username** 和 **Password** 欄位。要使用這個登入選項，請點擊 **LOG IN WITH PASSWORD** 來顯示這些欄位。

### 使用 passkey 登入 {: #log-in-with-passkey}

這個登入選項讓您以 passkey 取代密碼登入。您的裝置會透過生物辨識、PIN 或圖案等方式驗證您的身分。要了解如何使用 passkey 登入，請參閱[使用 passkey 登入 Admin UI](../../howto/install/passkey.md)。

### 使用 OIDC 登入 {: #log-in-with-oidc}

OIDC 登入選項預設使用 Domino REST API IdP（身分提供者），並實作需要使用者同意的 OAuth 登入流程。

!!! info

    如果已設定外部身分提供者來登入 **Admin UI**，*使用 OIDC 登入*會是預設的登入選項。有關設定外部 IdP 來登入 **Admin UI** 的資訊，請參閱[設定 Admin UI 外部 IdP 登入設定](../../howto/IdP/adminuiidp.md)。

**登入方式**：

1. 點擊 **LOG IN WITH OIDC**。
2. 選擇身分提供者。

    - 如果只有預設的 Domino REST API IdP 選項可用：

        1. 點擊 **LOG IN**。

            ![HCL Domino Login](../../assets/images/AdminLogin3.png){: style="height:70%;width:70%"}

        2. 在 **HCL Domino Login** 畫面輸入您的管理員使用者名稱和密碼。

            ![HCL Domino Login](../../assets/images/AdminLogin2.png){: style="height:70%;width:70%"}

        3. 點擊 **Login**。

    - 如果已設定外部身分提供者：

        1. 從下拉清單中選擇要使用的 IdP。

            ![HCL Domino Login](../../assets/images/AdminUiLoginExternalIdP.png){: style="height:70%;width:70%"}

        2. 點擊 **LOG IN**。
        3. 使用您的外部 IdP 驗證憑證，並依照該提供者的登入說明操作。
