# 使用 Admin UI

## 概覽 {: #overview}

本教學提供使用 **Admin UI** 設定和管理 Domino 資料庫的逐步說明。內容涵蓋準備資料庫存取、登入、建立 schema 和 scope、設定資料庫表單、視圖和代理 (agents)，以及登出。

## 準備資料庫存取 {: #prepare-database-access}

您可以下載並使用範例 Domino 資料庫 `Demo.nsf` 來完成本教學。

1. 從 [資源](../references/downloads.md) 下載 `Demo.nsf`。
2. 將 `Demo.nsf` 檔案儲存在 Notes data 目錄中。

## 影片教學 {: #video-tutorial}

您可以觀看影片以獲得使用 **Admin UI** 的視覺化逐步引導。影片中的步驟與本主題中的說明密切相關，旨在作為視覺參考以增強您的理解。影片展示了登入 **Admin UI**、建立 schema 和 scope、管理資料庫表單、視圖和代理，以及設定已啟用表單的說明。

<div class="iframe-container"><iframe width="600" height="400" src="../assets/video/drapivideo1.mp4" title="Using Admin UI"></iframe></div>

## 登入 Admin UI {: #log-in-to-admin-ui}

1. 開啟您的網頁瀏覽器並導航至 **Admin UI** URL。

    例如：`http://<your-host>:8880/admin/ui`

    將 `<your-host>` 替換為您的 Domino REST API 伺服器的實際主機名稱或 IP 位址。

2. 在登入頁面上輸入您的管理員使用者名稱和密碼。
3. 點擊 **LOG IN WITH PASSWORD** 繼續。

    有關其他登入選項的更多資訊，請參閱 [登入選項](../references/usingwebui/index.md)。

登入成功後將進入此登陸頁面：

![Landing Page](../assets/images/AdminLanding.png){: style="height:70%;width:70%"}

!!! tip

    從 Domino REST API v1.1.2 版本開始，您可以點擊登陸頁面上的 **DRAPI overview**（如圖中 <span style="color:red">紅框</span> 所示），以開啟互動式的 Domino REST API 概覽圖。點擊概覽圖的各個部分將引導您至文件中的相應主題。

## 建立 schema {: #create-a-schema}

schema 定義了您可以透過 Domino REST API 存取哪些視圖、資料夾、文件和代理。

**建立 schema：**

1. 在登陸頁面上，點擊 **Database Management - Rest API**。這將開啟 **Schema Management** 頁面。
2. 在 **Schema Management** 頁面上，點擊 **Add Schema**。

    ![Add schema](../assets/images/addSchema.png){: style="height:70%;width:70%"}

3. 在 **Add New Schema** 對話框中，點擊 **Create Schema**。

    ![Create Database Configuration](../assets/images/createSchema.png){: style="height:50%;width:50%"}

4. 在 **Create Schema** 對話框中：

    1. 從 **Database** 下拉式選單中選擇 `Demo.nsf`。
    2. 選擇一個 **Icon** (圖示)。
    3. 輸入 **Schema Name** (schema 名稱) 和 **Schema Description** (schema 描述)。
    4. 點擊 **Save Schema**。

建立的 schema 現在顯示在 **Schema Management** 頁面上。

!!! note

    如果開啟了 **Only show schemas configured with scopes** (僅顯示已設定 scope 的 schema) 切換開關，您將無法看到剛建立的 schema，因為它尚未擁有 scope。

## 建立 scope {: #create-a-scope}

scope 允許透過 Domino REST API 存取 schema。一個 Domino 資料庫可以在多個 scope 下使用，例如使用不同的安全設定。

**建立 scope：**

1. 在側邊導覽窗格中，點擊 **Scopes**。
2. 在 **Scope Management** 頁面上，點擊 **Add Scope**。

    ![Scope Management Page](../assets/images/ScopeManagement.png){: style="height:70%;width:70%"}

    這將開啟如下所示的窗格：

    ![Add scope Menu](../assets/images/AddNewScope.png){: style="height:70%;width:70%"}

3. 在 **Available Schema** 下，點擊 `Demo.nsf`。這將顯示使用 `Demo.nsf` 作為資料庫的 schema 清單。
4. 選擇您稍早建立的 schema。
5. 在 **Add New Scope** 下，填寫表單並點擊 **Add**。

    在 **Server** 欄位中，輸入 scope 所在的伺服器名稱，或是留空以代表目前伺服器。輸入的名稱值必須是伺服器的階層名稱或規範格式。請參閱以下範例：

    - MyServer/MyOrg
    - CN=MyServer/O=MyOrg

    --8<-- "scopenote.md"

    對於 **Maximum Access Level** (最大存取層級)，預設值為 **Editor**。您可以將其設定為其他值，以設定使用該 scope 的任何人所擁有的最大存取權限。

!!! note

    **Maximum Access Level** 可防止繼承了使用者存取權限的應用程式（當使用者授予應用程式存取權限時）未經授權更改 schema 或存取控制清單。要了解每個存取層級允許什麼以及存取層級分配給誰，請參閱 [ACL 中的存取層級](https://help.hcltechsw.com/domino/14.0.0/admin/conf_accesslevelsintheacl_c.html)。

## 管理資料庫表單 {: #manage-database-forms}

**啟用表單：**

1. 在側邊導覽窗格中，點擊 **Schemas** 前往 **Schema Management** 頁面。
2. 點擊您稍早建立的 schema。這將帶您進入如下所示的頁面：

    ![Manage Demo Schema](../assets/images/ManageDemoSchema.png){: style="height:70%;width:70%"}

    此頁面允許您對 schema 進行各種設定。

3. 從選單列點擊 **Database Forms**。這將列出該 schema 可用的所有表單。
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

要了解更多資訊，請參閱 [更改表單設定](../references/usingwebui/schemaui.md#change-form-configuration)。

## 管理資料庫視圖 {: #manage-database-views}

1. 從選單列點擊 **Database Views**。這將列出所選資料庫的所有視圖。
2. 選擇您想要啟用的視圖，然後點擊 **Status** 下對應的 **Active** 選項。

    ![List Views](../assets/images/ListOfViews1.png){: style="height:70%;width:70%"}

!!! tip

    點擊對應於視圖的 **Inactive** 選項可停用該視圖。在 **Reset Views Columns** 對話框中，點擊 **Yes** 確認停用視圖。

## 管理資料庫代理 (Agents) {: #manage-database-agents}

1. 從選單列點擊 **Database Agents**。這將列出所選資料庫的所有代理。

    ![List Agents](../assets/images/ListOfAgents.png){: style="height:70%;width:70%"}

2. 選擇您想要啟用的代理，然後點擊 **Status** 下對應的 **Active** 選項。

!!! tip

    點擊對應於代理的 **Inactive** 選項可停用該代理。

## 登出 {: #log-out}

完成設定後，您可以從 **Admin UI** 登出。

1. 在側邊導覽窗格中，點擊個人資料圖示。
2. 選擇 **Sign Out** 以安全地登出 **Admin UI**。

    ![Logout](../assets/images/AdminUILogout.png){: style="height:70%;width:70%"}

## 附加資訊 {: #additional-information}

- 您透過 **Admin UI** 執行的所有操作也可以使用 Postman、curl 或 Swagger UI 完成。更多資訊，請參閱以下教學：

    - [使用 Postman 和 curl](./postmancurl.md)
    - [Swagger UI](./swagger.md)

- UI 中的截圖可能會因您使用的 Domino REST API 版本而異。
