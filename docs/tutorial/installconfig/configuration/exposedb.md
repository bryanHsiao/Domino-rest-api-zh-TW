# 讓 Domino 資料庫可透過 REST API 存取

預設情況下，沒有資料庫可透過 Domino REST API 存取。您決定要公開哪些 Domino 資料庫。對於您想要公開的資料庫，您可以選擇特定的設計元素並定義允許的操作，以防止潛在的濫用。讓 Domino 資料庫可透過 REST API 存取是[管理員和開發人員](../../../references/usingdominorestapi/roles.md)之間的共同活動。如下圖所示，開發人員建立 schema，而管理員啟用 schema 並建立 scope 和 OAuth 應用程式。

![From DB to schema to scope](../../../assets/images/KeepAPISteps.png){: style="height:70%;width:70%"}

## 關於此任務 {: #about-this-task}

本程序引導您建立將 Domino 資料庫公開的元件，以使外部應用程式能夠安全地存取 Domino 應用程式、其資料和設計元素。

## 登入 Admin UI {: #log-in-to-admin-ui}

**Admin UI** 提供了一個易於使用的介面，用於建立和管理 schema、scope 和 OAuth 應用程式，以便透過 Domino REST API 存取 Domino 應用程式。

1. 使用網頁瀏覽器，前往 `http://serverhostname:8880/admin/ui`。

    其中：`serverhostname` 是您的 Domino 伺服器的主機名稱。

2. 在登入頁面上，輸入管理員使用者名稱和密碼，然後點擊 **LOG IN WITH PASSWORD**。

!!! tip

    有關登入 **Admin UI** 的更多資訊，請參閱[其他登入選項](../../../references/usingwebui/index.md#log-in-options)。

## 建立 schema {: #create-a-schema}

Schema 是在您想要公開的 Domino 資料庫中建立的。Domino 資料庫可以有多個 schema，以提供不同的資料集或不同層級的資料存取權限。

!!! note

    Schema 是由對要公開的 Domino 資料庫具有 Designer 存取層級的開發人員建立的。

### 新增 schema {: #add-schema}

1. 從首頁選擇 **Database Management - REST API** 或從側邊導航窗格選擇 **Schemas** 以存取 **Schema Management** 頁面。
2. 在 **Schema Management** 頁面上，點擊 **Add Schema**。

      ![Add schema](../../../assets/images/addSchema.png){: style="height:80%;width:80%"}

3. 在 **Add New Schema** 對話框中，點擊 **Create Schema**。

      ![Create a schema ](../../../assets/images/createSchema.png){: style="height:70%;width:70%"}

4. 在 **Create Schema** 對話框中：

      1. 從 **Database** 下拉式選單中選擇一個資料庫。

         您也可以在 **Database** 欄位中輸入資料庫名稱以過濾可用資料庫的清單。

      2. 選擇一個 **Icon**。
      3. 輸入 **Schema Name** 和 **Schema Description**。
      4. 點擊 **Save Schema**。

新 schema 現在可用並顯示在 **Schema Management** 頁面上。如果不可見，請確保將 **Only show schemas configured with scopes** 切換開關切換到關閉位置。

!!! tip

    您也可以選擇匯入 schema。有關更多資訊，請參閱[新增 schema](../../../references/usingwebui/schemaui.md#add-a-schema)。

### 啟用 form {: #activate-a-form}

1. 在 **Schema Management** 頁面上，點擊您剛建立的 schema。
2. 在 Database Forms 頁籤上，選擇您想要啟用的 form，點擊 form 狀態旁邊的相應選單圖示，然後選擇 **Activate**。
3. 對您想要啟用的所有 form 重複上一步驟。

已啟用的 form 現在具有 **Active** 狀態。

!!! tip

    點擊 **Activate All** 以使用預設設定啟用所有 form。

### 設定 form {: #configure-a-form}

1. 在 **Database Forms** 頁籤上，點擊您想要設定的已啟用 form 對應的鉛筆圖示。

    [![dbforms](../../../assets/images/dbforms.png)](../../../assets/images/dbforms.png "Click to open in a new tab"){: target="_blank" rel="noopener noreferrer"}

    **Access Mode** 頁面開啟，顯示 `default` 存取模式。

    [![Access mode](../../../assets/images/AccessMode.png)](../../../assets/images/AccessMode.png "Click to open in a new tab"){: target="_blank" rel="noopener noreferrer"}

2. 在 **Show fields from** 下，將滑鼠懸停在欄位項目上並點擊 **+** 圖示。這會在 form 中新增欄位。對所有要新增的欄位重複此操作。

    [![Add field](../../../assets/images/addfield.png){: style="height:50%;width:50%"}](../../../assets/images/addfield.png "Click to open in a new tab"){: target="_blank" rel="noopener noreferrer"}

    !!! tip

        - 點擊 **Add All Fields** 圖示以將所有可用欄位新增到 form 中。
        - 點擊 **Refresh List of Fields** 圖示以重新整理可用欄位清單。
        - 使用 **Search Field** 搜尋框按欄位名稱搜尋欄位。
        - 將滑鼠懸停在欄位名稱旁邊的 **Info** 圖示上以顯示欄位屬性。欄位可以是 *editable*，這意味著該欄位具有 **Read/Write** 存取設定。欄位也可以是 *computed*、*computed when composed* 或 *computed for display*，這意味著該欄位具有 **Read Only** 存取設定。
        - 在 **Add custom field** 中輸入自訂欄位名稱，然後點擊 **+** 圖示以將自訂欄位新增到 form 中。
        - 點擊 **Delete Fields**，選擇要移除的欄位，然後點擊 **Remove** 以從 form 中移除選定的欄位。

3. 在 **Field Setting** 下，您可以設定 **Field Name**、**Field Type** 以及 form 中欄位的讀取或寫入存取權限。

    !!! tip

        - 將 **Multi-Value** 切換開關切換到開啟位置以指定 **Field Group**。如果您指定了欄位群組，則 **Multi-Value** 切換開關無法點擊切換到關閉位置。
        - 將 **Required** 切換開關切換到開啟位置以指定該欄位為必填欄位。當設定為開啟位置時，*Required* 一詞會新增到已新增欄位清單中欄位名稱的下方。

    !!! note "加密功能"

        加密功能從 Domino REST API v1.1.0 版本開始提供。在執行以下加密和簽署步驟之前，請確保[設定 Domino REST API 進行加密、解密和簽署](../../../howto/production/signencrypt.md)。

        將 **Encrypt** 切換開關切換到開啟位置以啟用加密。有關加密和簽署的更多資訊，請參閱[在開發期間使用加密、解密和簽署](../../../references/usingdominorestapi/encryptsign.md)。

4. 在 **Mode Settings** 下：

      1. 點擊模式公式對應的鉛筆圖示。一個對話框會開啟。

          下圖顯示了開啟的 **Formula for Delete Access** 對話框。

          [![Formula Settings](../../../assets/images/modeformula.png)](../../../assets/images/modeformula.png "Click to open in a new tab"){: target="_blank" rel="noopener noreferrer"}

      2. 在對話框中的文字欄位中，編輯 `@True` 或 `@False` 項目，然後點擊 **Save** 以關閉對話框。

    !!! note "簽署功能"

        簽署功能從 Domino REST API v1.1.0 版本開始提供。在執行以下加密和簽署步驟之前，請確保[設定 Domino REST API 進行加密、解密和簽署](../../../howto/production/signencrypt.md)。

        將 **Sign Document** 切換開關切換到開啟位置以啟用此功能。有關加密和簽署的更多資訊，請參閱[在開發期間使用加密、解密和簽署](../../../references/usingdominorestapi/encryptsign.md)。

5. (**可選**) 在 **Validation Rules** 下：

      1. 如果您想新增驗證規則以驗證欄位的值，請點擊 **Add Rule**。**Add Rule** 對話框會開啟。
      2. 在 **Formula** 欄位中輸入驗證公式，在 **Error Message** 欄位中輸入錯誤訊息。
      3. 點擊 **Add**。

6. 點擊 **Save**。

!!! note

    - Form 模式指定對於 form 項目中使用該 form 名稱的文件，可以讀取或寫入哪些資料。**Admin UI** 列出了四種提供特殊用途的模式。它們是 default、dql、odata 和 raw。根據使用案例，開發人員可能會定義除預設模式之外的更多模式。
    - 有關設定 form 的更多資訊，請參閱[更改 form 設定](../../../references/usingwebui/schemaui.md#change-form-configuration)。

### 啟用 view {: #activate-a-view}

1. 從麵包屑導航選單中點擊您的 schema 名稱以返回 Schema Management 頁面。
2. 從選單欄中選擇 **Database Views**。這會列出所選 schema 的所有 view。

      ![List Views](../../../assets/images/ListOfViews1.png){: style="height:70%;width:70%"}

3. 選擇您想要啟用的 view，然後點擊 **Status** 下相應的 **Active** 選項。
4. 對您想要啟用的所有 view 重複上一步驟。

### 啟用 agent {: #activate-an-agent}

1. 從選單欄中選擇 **Database Agents**。這會列出所選資料庫的所有 Agent。

      ![List Agents](../../../assets/images/ListOfAgents.png){: style="height:70%;width:70%"}

2. 選擇您想要啟用的 agent，然後點擊 **Status** 下相應的 **Active** 選項。
3. 對您想要啟用的所有 agent 重複上一步驟。

## 建立 scope {: #create-a-scope}

Scope 設定儲存在 `keepconfig.nsf` 資料庫中。這種 scope 和 schema 的分離意味著多個 scope 可以連結到單個 schema。執行所有 CRUD 操作時，您使用 scope 名稱。

1. 從首頁選擇 **Database Management - Activation** 或從側邊導航窗格選擇 **Scopes** 以存取 **Scope Management** 頁面。
2. 在 **Scope Management** 頁面上，點擊 **Add Scope**。

      ![Create Database Scope](../../../assets/images/ScopeManagement.png)

3. 在 **Available Schema** 下，選擇您建立的 schema。
4. 在 **Add New Scope** 下，填寫表單並點擊 **Add**。

    - 對於 **Server** 欄位，輸入 scope 可用的伺服器名稱，或將其留空以表示目前伺服器。輸入名稱的值必須是伺服器的階層名稱或正規格式。請參閱以下範例以供參考：

        - MyServer/MyOrg
        - CN=MyServer/O=MyOrg

        --8<-- "scopenote.md"

    - 對於 **Maximum Access Level**，預設值為 **Editor**。您可以將其設定為其他值，以設定使用該 scope 的任何人所擁有的 scope 最大存取權限。

![Configure Database](../../../assets/images/AddNewDatabase.png){: style="height:60%;width:60%"}

!!! note

    **Maximum Access Level** 可防止在使用者授予應用程式存取權限時繼承了該使用者存取權限的應用程式，未經授權更改 schema 或存取控制清單。要了解有關每個存取層級允許的內容以及存取層級分配給誰的更多資訊，請參閱[ ACL 中的存取層級](https://help.hcltechsw.com/domino/14.0.0/admin/conf_accesslevelsintheacl_c.html)。

## 建立 OAuth 應用程式 {: #create-an-oauth-application}

!!! note

    此步驟是可選的，僅在您使用 Domino REST API 作為身分提供者時適用。

您可以建立一個或多個 OAuth 應用程式，這些應用程式可以存取一個或多個已定義的 scope。

### 新增應用程式 {: #add-application}

1. 從首頁選擇 **Application Management - OAUTH** 或從側邊導航窗格選擇 **Applications** 以存取 **Application Management** 頁面。
2. 在 **Application Management** 頁面上，點擊 **Add Application**。
3. 在 **Add New Application** 下，填寫表單並點擊 **Add**。

      ![Application Form](../../../assets/images/AddApplicationForm.png){: style="height:60%;width:60%"}

      新應用程式現在顯示在 **Application Management** 頁面上。

!!! note

    - 新增 scope 時，從 **Scope** 下拉式選單中選擇 scope，然後點擊 **Add Scope** 圖示。
    - Callback URL 將由將透過 Domino REST API 存取 Domino 的外部應用程式提供，這是 OAuth 驗證後的重新導向。
    - **當您的應用程式存取在 `/setup-v1/` URL 路徑中執行寫入操作的端點時，請確保除了 `$DATA` scope 之外還新增 `$SETUP` scope**，以增強與應用程式在使用者授予應用程式存取權限時繼承使用者存取權限相關的存取控制。
    - 如果您想使用 PKCE 或 Proof Key for Code Exchange（授權碼流程的擴充功能，用於防止跨站請求偽造和授權碼注入攻擊），請選取 **use PKCE** 核取方塊。有關 PKCE 如何運作以及如何實作 PKCE 的更多資訊，請參閱[使用 Proof Key for Code Exchange (PKCE) 的授權碼流程](https://auth0.com/docs/get-started/authentication-and-authorization-flow/authorization-code-flow-with-pkce "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../../assets/images/external-link.svg){: style="height:15px;width:15px"}。

### 產生應用程式密碼 {: #generate-an-app-secret}

!!! note

    這僅適用於使用應用程式密碼作為驗證方法的應用程式。如果您使用 PKCE 作為驗證方法，則不需要此操作。有關更多資訊，請參閱[應用程式管理](../../../references/usingwebui/appui.md)。

點擊新 OAuth 應用程式對應的 **Click to Generate Secret** 文字以產生 **App Secret**。

您將向將透過 Domino REST API 存取相關 Domino 資料庫的外部應用程式提供 **App ID** 和 **App Secret**。

請務必記下 **App Secret**。一旦您切換離開 **App Management** 頁面，**App Secret** 將被加鹽和雜湊，然後儲存。它無法轉換回來。如果您忘記了它，則需要產生一個新的。
