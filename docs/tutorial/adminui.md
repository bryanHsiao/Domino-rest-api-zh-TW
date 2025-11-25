# 使用 Admin UI

## 概覽

本教學提供使用 Admin UI 配置和管理 Domino 資料庫的逐步說明。內容涵蓋準備資料庫存取、登入、建立架構 (schemas) 和範圍 (scopes)、配置資料庫表單、視圖和代理 (agents)，以及登出。

## 準備資料庫存取

您可以下載並使用範例 Domino 資料庫 `Demo.nsf` 來完成本教學。

1. 從 [資源](../references/downloads.md) 下載 `Demo.nsf`。
2. 將 `Demo.nsf` 檔案儲存在 Notes data 目錄中。

## 影片教學

您可以觀看影片以獲得使用 Admin UI 的視覺化逐步引導。影片中的步驟與本主題中的說明密切相關，旨在作為視覺參考以增強您的理解。影片展示了登入 Admin UI、建立架構和範圍、管理資料庫表單、視圖和代理，以及配置已啟用表單的說明。

<div class="iframe-container"><iframe width="600" height="400" src="../assets/video/drapivideo1.mp4" title="Using Admin UI"></iframe></div>

## 登入 Admin UI

1. 開啟您的網頁瀏覽器並導航至 Admin UI URL。

    例如：`http://<your-host>:8880/admin/ui`

    將 `<your-host>` 替換為您的 Domino REST API 伺服器的實際主機名稱或 IP 位址。

2. 在登入頁面上輸入您的管理員使用者名稱和密碼。
3. 點擊 **LOG IN WITH PASSWORD** 繼續。

    有關其他登入選項的更多資訊，請參閱 [登入選項](../references/usingwebui/index.md)。

登入成功後將進入此登陸頁面：

![Landing Page](../assets/images/AdminLanding.png){: style="height:70%;width:70%"}

!!! tip

    從 Domino REST API v1.1.2 版本開始，您可以點擊登陸頁面上的 **Overview**（如圖中 <span style="color:red">紅色箭頭</span> 所示），以開啟 Domino REST API 功能圖。點擊功能圖的各個部分將引導您至文件中的相應主題。

## 建立架構 (Schema)

架構定義了您可以透過 Domino REST API 存取哪些視圖、資料夾、文件和代理。

**建立架構：**

1. 在登陸頁面上，點擊 **Database Management - Rest API**。這將開啟 **Schema Management** 頁面。
2. 在 **Schema Management** 頁面上，點擊 **Add Schema**。

    ![Add schema](../assets/images/addSchema.png){: style="height:70%;width:70%"}

3. 在 **Add New Schema** 對話框中，點擊 **Create Schema**。

    ![Create Database Configuration](../assets/images/createSchema.png){: style="height:50%;width:50%"}

4. 在 **Create Schema** 對話框中：

    1. 從 **Database** 下拉式選單中選擇 `Demo.nsf`。
    2. 選擇一個 **Icon** (圖示)。
    3. 輸入 **Schema Name** (架構名稱) 和 **Schema Description** (架構描述)。
    4. 點擊 **Save Schema**。

建立的架構現在顯示在 **Schema Management** 頁面上。

!!! note

    如果開啟了 **Only show schemas configured with scopes** (僅顯示已配置範圍的架構) 切換開關，您將無法看到剛建立的架構，因為它尚未擁有範圍。

## 建立範圍 (Scope)

範圍允許透過 Domino REST API 存取架構。一個 Domino 資料庫可以在多個範圍下使用，例如使用不同的安全設定。

**建立範圍：**

1. 在側邊選單中，點擊 **Scopes**。

    ![Overview](../assets/images/overview.png){: style="height:70%;width:70%"}

2. 在 **Scope Management** 頁面上，點擊 **Add Scope**。

    ![Scope Management Page](../assets/images/ScopeManagement.png){: style="height:70%;width:70%"}

    這將開啟如下所示的窗格：

    ![Add scope Menu](../assets/images/AddNewScope.png){: style="height:70%;width:70%"}

3. 在 **Available Schema** 下，點擊 `Demo.nsf`。這將顯示使用 `Demo.nsf` 作為資料庫的架構清單。
4. 選擇您稍早建立的架構。
5. 在 **Add New Scope** 下，填寫表單並點擊 **Add**。

    在 **Server** 欄位中，輸入範圍所在的伺服器名稱，或是留空以代表目前伺服器。輸入的名稱值必須是伺服器的階層名稱或規範格式。請參閱以下範例：

    - MyServer/MyOrg
    - CN=MyServer/O=MyOrg

    --8<-- "scopenote.md"

    對於 **Maximum Access Level** (最大存取層級)，預設值為 **Editor**。您可以將其設定為其他值，以設定使用該範圍的任何人所擁有的最大存取權限。

![Configure New Scope](../assets/images/ConfigureNewScope.png){: style="height:70%;width:70%"}

!!! note

    **Maximum Access Level** 可防止繼承了使用者存取權限的應用程式（當使用者授予應用程式存取權限時）未經授權更改架構或存取控制清單。要了解每個存取層級允許什麼以及存取層級分配給誰，請參閱 [ACL 中的存取層級](https://help.hcltechsw.com/domino/14.0.0/admin/conf_accesslevelsintheacl_c.html)。

## 管理資料庫表單

**啟用表單：**

1. 在側邊選單中，點擊 **Schemas** 前往 **Schema Management** 頁面。
2. 點擊您稍早建立的架構。這將帶您進入如下所示的頁面：

    ![Manage Demo Schema](../assets/images/ManageDemoSchema.png){: style="height:70%;width:70%"}

    此頁面允許您對架構進行各種配置。

3. 從選單列點擊 **Database Forms**。這將列出該架構可用的所有表單。
4. 選擇您想要啟用的表單，點擊表單狀態旁邊的對應選單圖示，然後選擇 **Activate**。

    ![List Forms](../assets/images/ListOfForms2.png){: style="height:70%;width:70%"}

!!! tip

    點擊選單圖示並選擇對應表單的 **Deactivate** 可停用該表單。在 **Reset Form** 對話框中，點擊 **Yes** 確認。

**更改已啟用的表單：**

1. 在 **Database Forms** 頁籤上，點擊對應於您想要編輯的已啟用表單的鉛筆圖示，以載入顯示 `default` 存取模式的表單 **Access Mode** 頁面。
2. 在 **Show fields from** 下，將滑鼠懸停在欄位項目上並點擊 **+** 圖示以將欄位新增至表單中。對您想要新增的所有欄位重複此步驟。

    [![Access Mode](../assets/images/AccessMode1.png){: style="height:70%;width:70%"}](../assets/images/AccessMode1.png "Click to open in a new tab"){: target="_blank" rel="noopener noreferrer"}

3. 為表單中的每個欄位設定讀取 (Read) 或寫入 (Write) 存取公式。
4. 點擊 **Save**。

要了解更多資訊，請參閱 [更改表單配置](../references/usingwebui/schemaui.md#change-form-configuration)。

## 管理資料庫視圖

1. 從選單列點擊 **Database Views**。這將列出所選資料庫的所有視圖。
2. 選擇您想要啟用的視圖，然後點擊 **Status** 下對應的 **Active** 選項。

    ![List Views](../assets/images/ListOfViews1.png){: style="height:70%;width:70%"}

!!! tip

    點擊對應於視圖的 **Inactive** 選項可停用該視圖。在 **Reset Views Columns** 對話框中，點擊 **Yes** 確認停用視圖。

## 管理資料庫代理 (Agents)

1. 從選單列點擊 **Database Agents**。這將列出所選資料庫的所有代理。

    ![List Agents](../assets/images/ListOfAgents.png){: style="height:70%;width:70%"}

2. 選擇您想要啟用的代理，然後點擊 **Status** 下對應的 **Active** 選項。

!!! tip

    點擊對應於代理的 **Inactive** 選項可停用該代理。

## 登出

完成配置後，您可以從 **Admin UI** 登出。

1. 在側邊選單中，點擊個人資料圖示。
2. 選擇 **Sign Out** 以安全地登出 **Admin UI**。

    ![Logout](../assets/images/AdminUILogout.png){: style="height:70%;width:70%"}

## 附加資訊

- 您透過 Admin UI 執行的所有操作也可以使用 Postman、curl 或 Swagger UI 完成。更多資訊，請參閱以下教學：

    - [使用 Postman 和 curl](./postmancurl.md)
    - [Swagger UI](./swagger.md)

- UI 中的截圖可能會因您使用的 Domino REST API 版本而異。


<!--
This tutorial shows how to use the Admin UI to configure and use a database for Domino REST API. Download the database `Demo.nsf` from [Resources](../references/downloads.md) and follow along. Anything you can do with the Admin UI you can also do using Postman, curl, Swagger UI, or similar tools. See how to do each of the tasks in this tutorial using [Postman and Curl](./postmancurl.md) and using [Swagger UI](./swagger.md).

!!! note
    The screenshots may vary. The screenshots are based on latest Domino REST API snapshots. Make sure you're up-to-date.

[![Login Page](../assets/images/AdminLogin.png)](../assets/video/drapivideo1.mp4){: target="_blank" rel="noopener noreferrer"}


<div><iframe width="600" height="400" src="../assets/video/drapivideo1.mp4" allowfullscreen="true" title="Using Admin UI"></iframe></div>

## Prepare database access

Download `Demo.nsf` from [Resources](../references/downloads.md) and save it in the Notes data directory.

## Login

Go to the Domino REST API Admin UI.<br>

> _For example `http://restapi.myhost.com:8880/admin/ui`, replacing the host with your Domino REST API's host._

On the login page, enter the administrator username and password, and then click **LOG IN WITH PASSWORD**.

![Login Page](../assets/images/AdminLogin.png)

See other [log in options](../references/usingwebui/index.md) to learn more.

## Landing

A successful login would lead to this landing page:

![Landing Page](../assets/images/AdminLanding.png)

!!!tip
    Starting with the Domino REST API v1.1.2 release, you can click **Overview** on the landing page, indicated by the <span style="color:red">red arrow</span> in the image, to open the Domino REST API functional diagram. Clicking parts of the functional diagram directs you to corresponding topics in the documentation.

## List available schemas

Click **Database Management - Rest API** in the landing page. This opens the **Schema Management** page.

![Schema Management Page](../assets/images/AllSchemas.png)

## Add a schema

1. In the **Schema Management** page, click **Add Schema**.

    ![Add schema](../assets/images/addSchema.png)

2. In the **Add New Schema** dialog, click **Create Schema**.

    ![Create Database Configuration](../assets/images/createSchema.png){: style="height:70%;width:70%"}

3. In the **Create Schema** dialog:

    1. Select `Demo.nsf` from the **Database** drop-down list.
    2. Select an **Icon**.
    3. Enter a **Schema Name** and a **Schema Description**.
    4. Click **Save Schema**.

This creates a schema that defines what views, folders, document, and agents you can access through the Domino REST API.


!!! note
    If the **Only show schemas configured with scopes** toggle is turned on, you can't see the created schema because it doesn't have a scope yet.

## Create a scope

1. Go back to the landing page by clicking **Overview**.

    ![Overview](../assets/images/overview.png)

2. Click **Database Management - Activation**. This opens the **Scope Management** page.

    ![Scope Management Page](../assets/images/ScopeManagement.png)

3. Click **Add Scope**. This opens a pane as shown below:

    ![Add scope Menu](../assets/images/AddNewScope.png)

4. Under **Available Schema**, click `Demo.nsf`. This shows a list of schemas that uses `Demo.nsf` as a database.
5. Select the schema you created earlier.
6. Under **Add New Scope**, fill in the form and click **Add**.

    For the **Server** field, enter the name of the server the scope is available on, or leave it blank for the current server. The value of the entered name must be either the server's hierarchical name or in canonical format. See the following examples for reference:

    - MyServer/MyOrg
    - CN=MyServer/O=MyOrg

    --8<-- "scopenote.md"

    For the **Maximum Access Level**, the default is **Editor**. You can set it to another value to set the scope's maximum access anyone using the scope has.

![Configure New Scope](../assets/images/ConfigureNewScope.png)

!!!note
    The **Maximum Access Level** prevents an app that has inherited a user's access rights when the user grants the app access from unauthorized altering of schemas or access control lists.  To know more about what each access level allows and to whom the access level is assigned, see [Access levels in the ACL](https://help.hcltechsw.com/domino/14.0.0/admin/conf_accesslevelsintheacl_c.html).

You can use the scope to access a schema via the Domino REST API. One NSF can be made available under more than one scope, such as with different security settings.

## Manage created schema

Go back to the **Schema Management** page, and click the schema you created earlier. This takes you to the page shown below:

![Manage Demo Schema](../assets/images/ManageDemoSchema.png)

This page allows you to set various configurations to your schema.

## Manage database forms

1. Click **Database Forms** from the menu bar. This lists all the forms available for the schema.
2. Select the form that you want to activate, click the corresponding menu icon beside the form's status, and then select **Activate**.

    ![List Forms](../assets/images/ListOfForms2.png)


!!!tip
    Clicking the menu icon and selecting **Deactivate** corresponding to a form deactivates the form. In the **Reset Form** dialog, click **Yes** to confirm.

**To make changes to the configured form:**

1. On the **Database Forms** tab, click the pencil icon corresponding to the configured form that you want to edit to load the form **Access Mode** page showing the `default` access mode.
2. Under **Show fields from**, hover over a field item and click the **+** icon to add the field in the form. Repeat this for all the fields you want to add.

    [![Access Mode](../assets/images/AccessMode1.png)](../assets/images/AccessMode1.png "Click to open in a new tab"){: target="_blank" rel="noopener noreferrer"}

3. Set the Read or Write access formula for each of the fields in the form.
4. Click **Save**.

To learn more, see [Schema Management](../references/usingwebui/schemaui.md#change-form-configuration).

## Manage database views

1. Click **Database Views** from the menu bar. This lists all the views for the selected database.
2. Select the view that you want to activate, and then click the corresponding **Active** option under **Status**.

    ![List Views](../assets/images/ListOfViews1.png)


!!!tip
    Clicking the **Inactive** option corresponding to a view deactivates the view. On the **Reset Views Columns** dialog, click **Yes** to confirm deactivation of the view.

## Manage database agents

1. Click **Database Agents** from the menu bar. This lists all the agents for the selected database.

    ![List Agents](../assets/images/ListOfAgents.png)

2. Select the agent you want to activate, and then click the corresponding **Active** option under **Status**.


!!! tip
    Clicking the **Inactive** option corresponding to an agent deactivates the agent.

## Logout

To log out, click the profile icon and then select **Sign Out**.

![Logout](../assets/images/AdminUILogout.png)

## Additional information

Refer to the [Swagger UI tutorial](./swagger.md) for a UI-driven tutorial for creating a document and more.

-->