# Schema 管理

## 概覽 {: #overview}

**Admin UI** 中的 Schema Management 頁面可讓您定義、查看和修改 schema,schema 決定了哪些資料可以透過 REST API 讀取和寫入。

Schema 是可用資料的形狀,是 Domino 資料庫設計資源中的 JSON 檔案。它由具有 Domino 資料庫 *Designer* 存取權限的開發人員建立。這會建立 schema 的別名。這與 scope 一起,透過 Domino REST API 提供對資料庫的存取。一個 Domino 資料庫可以有多個 schema,這對於提供不同的資料集或不同層級的資料存取很有用。

有關 schema 的更多資訊,請參閱[Schema 與 Scope](../schemacomponents/schemascope.md)。

## 存取 Schema 管理 {: #access-schema-management}

1. 登入 **Admin UI**。
2. 在首頁上,選擇 **Database Management - REST API** 以開啟 **Schema Management** 頁面。

    您也可以點擊側邊導航窗格中的 **Schemas** 來存取 **Schema Management** 頁面。

## 查看 schema {: #view-schemas}

在 **Schema Management** 頁面上,您可以以不同的版面設定查看現有 schema:

- Stack View
- Card View
- Alphabetical View
- NSF View

![List Database](../../assets/images/ListSchemas.PNG)

使用 **Search** 欄位和搜尋篩選器,依 **Schema Name** 或 **NSF Name** 尋找 schema。

## 新增 schema {: #add-a-schema}

您可以透過建立自己的 schema 或匯入 schema 來新增 schema。

=== "建立 schema"

    1. 在 **Schema Management** 頁面上,點擊 **Add Schema**。

        <!--![Add schema](../../assets/images/addSchema.png)-->

    2. 在 **Add New Schema** 對話框中,點擊 **Create Schema**。

        ![Create a schema ](../../assets/images/createSchema.png){: style="height:80%;width:80%"}

    3. 在 **Create Schema** 對話框中:

        1. 從 **Database** 下拉列表中選擇資料庫。

            您也可以在 **Database** 欄位中輸入資料庫名稱以篩選可用資料庫列表。

        2. 選擇 **Icon**。
        3. 輸入 **Schema Name** 和 **Schema Description**。
        4. 點擊 **Save Schema**。

=== "匯入 schema"

    如果您想從透過[將資料庫 schema 匯出為 JSON 檔案](../../howto/database/exportsourcejson.md)產生的 JSON 檔案匯入新 schema,請使用此選項。

    1. 在 **Schema Management** 頁面上,點擊 **Add Schema**。
    2. 在 **Add New Schema** 對話框中,點擊 **Import Schema**。
    3. 選擇 JSON 資料庫檔案並點擊 **Open**。JSON 資料庫檔案是從另一個資料庫或伺服器內匯出的檔案。

    4. 在 **Import Schema** 對話框中:
        1. 從 **Import Into Database** 下拉列表中選擇 `.nsf` 資料庫檔案。預設 `.nsf` 來自匯入的資料庫 JSON 檔案。
        2. 根據需要更新 **Icon**、**Schema Name**、**Schema Description** 和 **Formula Engine**。
        3. 點擊 **Save Schema**。

    `nsf` 資料庫檔案和 schema 已新增到 schema 列表中。

    !!! note

        匯入的 schema 名稱必須是唯一的。如果您嘗試將 schema 儲存到已經具有相同名稱 schema 的資料庫,您將收到警告。

## 編輯 schema {: #edit-a-schema}

1. 在 **Schema Management** 頁面上,選擇您要編輯的 schema。
2. 在 schema 詳細資訊卡中,點擊編輯圖示。

      ![Edit icon](../../assets/images/editschema.png){: style="height:40%;width:40%"}

3. 在 **Edit Schema** 對話框中,您可以:

      - 從下拉圖示列表中選擇新圖示。
      - 更新 **Description** 欄位。
      - 在 **DQL Formula** 中輸入有效的 Notes 公式以限制 DQL 使用。

        公式必須評估為 `@True` 才能允許 DQL。預設為 `@True`,這意味著沒有限制。

      - 更新 **Configuration** 設定。

      |設定|描述|
      |----|----|
      |DQL Access|允許 DQL 查詢針對 schema 的元素執行。必須在每個表單上建立名為 `dql` 的模式,指定該表單允許的欄位。|
      |In $DATA Scope|使 schema 在系統 `$DATA` scope 中可用。停用此設定以將對 schema 的存取限制為具有特定 scope 的使用者。|
      |Enable Code|*功能開發中*|
      |Require Revision|要求提供正確的文件修訂版本,以透過更新端點更新文件。|
      |Prevent Design Refresh|標記寫入資料庫的 schema,以便 Domino 設計任務不會替換或刪除 schema。|

    <!--![Edit schema dialog](../../assets/images/editschema1.png){: style="height:80%;width:80%"}-->

4. 點擊 **Save**。

## 刪除 schema {: #delete-a-schema}

1. 在 **Schema Management** 頁面上,選擇您要刪除的 schema,然後點擊 **Delete Schema** 圖示。
2. 在確認對話框中,點擊 **Yes**。

## 列出資料庫表單 {: #list-database-forms}

在 **Schema Management** 頁面上,選擇 schema。預設會顯示 **Database Forms** 分頁,列出所選 schema 的所有表單。

您可以將 **Show Active** 切換按鈕切換到開啟位置以僅顯示已啟用表單。

![List Forms](../../assets/images/ListOfForms2.png){: style="height:80%;width:80%"}

## 新增新表單 schema {: #add-new-form-schema}

**Add New Form Schema** 功能使您能夠建立新的自訂表單,透過該表單您可以設定 schema。該功能不會在後端建立新表單,因此它不會存在於資料庫中。與新表單相關的所有內容都包含在 schema 中。因此,如果您刪除表單,它只會從 **Database Forms** 分頁上的表單列表中移除。

1. 點擊 **Add New Form Schema**。
2. 在 **Add New Form Schema** 對話框中,輸入您的 schema 名稱並點擊 **Create**。
3. 在 **Schema Management - <schema name\>** 頁面上,從 **Show fields from** 下拉欄位中選擇表單以顯示所選表單的欄位。您也可以從下拉欄位中選擇 **All Fields** 以顯示所有可用表單的所有欄位。
4. 選擇您要新增到模式的欄位。
5. 根據需要為每個新增的欄位設定 **Field Setting** 和 **Mode Settings**。
6. 點擊 **Save**。

新表單現在已新增到表單列表中,並具有 **Active** 狀態。

!!! note

    - 建立的自訂表單無法停用,只能刪除。要刪除,請點擊表單狀態旁邊的選單圖示,選擇 **Delete**,然後在確認對話框中點擊 **Yes**。
    - 您可以透過表單名稱旁邊的標記和表單名稱下方的 *custom form* 文字來識別自訂表單。

## 啟用表單 {: #activate-a-form}

您可以一次啟用一個表單,也可以同時啟用多個表單。

=== "啟用特定表單"

    選擇您要已啟用的表單,點擊表單狀態旁邊對應的選單圖示,然後選擇 **Activate**。已啟用的表單現在具有 **Active** 狀態。

    !!! tip

        要停用表單,請點擊選單圖示並選擇 **Deactivate**。在確認對話框中,點擊 **Yes**。表單現在具有 **Inactive** 狀態。

=== "啟用所有表單"

    點擊 **Activate All**。所有表單現在都以預設設定啟用,並具有 **Active** 狀態。

    !!! tip

        - 點擊 **Deactivate All** 會停用所有已啟用表單,並移除您對每個表單所做的所有設定。在確認對話框中,點擊 **Yes** 確認。所有表單現在都具有 **Inactive** 狀態。

        - 點擊 **Deactivate All** 不會停用使用 [Add New Form Schema](#add-new-form-schema) 功能建立的表單。

## 變更表單設定 {: #change-form-configuration}

1. 在 **Database Forms** 分頁上,點擊對應您要編輯的已啟用表單的鉛筆圖示。

    ![Database forms](../../assets/images/dbforms.png)

    !!!note
        點擊對應未啟用表單的鉛筆圖示會顯示 **Activate Form** 對話框,要求您確認啟用表單。如果您點擊 **OK**,表單將被啟用,您將被導向到表單 **Access Mode** 頁面。

    **Access Mode** 頁面開啟,顯示 `default` 存取模式。

    ![Access mode](../../assets/images/AccessMode.png)

2. 在 **Show fields from** 下,將滑鼠懸停在欄位項目上並點擊 **+** 圖示。這會在表單中新增欄位。對所有要新增的欄位重複此操作。

    ![Add field](../../assets/images/addfield.png){: style="height:60%;width:60%"}

    !!! tip

        - 點擊 **Add All Fields** 圖示以將所有可用欄位新增到表單。
        - 點擊 **Refresh List of Fields** 圖示以重新整理可用欄位列表。
        - 使用 **Search Field** 搜尋框按欄位名稱搜尋欄位。
        - 將滑鼠懸停在欄位名稱旁邊的 **Info** 圖示上以顯示欄位屬性。欄位可以是 *editable*,這意味著欄位具有 **Read/Write** 存取設定。欄位也可以是 *computed*、*computed when composed* 或 *computed for display*,這意味著欄位具有 **Read Only** 存取設定。
        - 在 **Add custom field** 中輸入自訂欄位名稱,然後點擊 **+** 圖示以將自訂欄位新增到表單。
        - 點擊 **Delete Fields**,選擇要移除的欄位,然後點擊 **Remove** 以從表單中移除所選欄位。

3. 在 **Field Setting** 下,您可以設定表單中欄位的 **Field Name**、**Field Type** 以及讀取或寫入存取權限。

    !!! tip

        - 將 **Multi-Value** 切換按鈕切換到開啟位置以指定 **Field Group**。如果您指定了欄位群組,則 **Multi-Value** 切換按鈕無法切換到關閉位置。
        - 將 **Required** 切換按鈕切換到開啟位置以指定該欄位是必填欄位。設定為開啟位置時,*Required* 一詞會新增到新增欄位列表中欄位名稱下方。
        - 將 *datetime* 欄位新增到表單 schema 時,請確保選擇適當的欄位類型。有關更多資訊,請參閱[為 datetime 欄位設定正確的欄位類型](../../howto/production/datetime.md)。

    !!!note "加密功能"

        加密功能從 Domino REST API v1.1.0 版本開始提供。在執行以下加密和簽署步驟之前,請確保[設定 Domino REST API 以進行加密、解密和簽署](../../howto/production/signencrypt.md)。

        將 **Encrypt** 切換按鈕切換到開啟位置以啟用加密。有關加密和簽署的更多資訊,請參閱[在開發期間使用加密、解密和簽署](../usingdominorestapi/encryptsign.md)。

4. 在 **Mode Settings** 下:

      1. 點擊對應模式公式的鉛筆圖示。對話框開啟。

          ![Formula Settings](../../assets/images/modeformula.png)

      2. 在對話框的文字欄位中,編輯 `@True` 或 `@False` 條目並點擊 **Save** 以關閉對話框。

    !!! tip

        - 您可以將 **Formula for Write Access** 設定為使用表單計算。有關更多資訊,請參閱[設定使用表單計算](../../howto/production/computeform.md)。
        - 作為提供的選項,您可以使用[測試公式](../../howto/production/testformulas.md)測試公式。

    !!! note "簽署功能"

        簽署功能從 Domino REST API v1.1.0 版本開始提供。在執行以下加密和簽署步驟之前,請確保[設定 Domino REST API 以進行加密、解密和簽署](../../howto/production/signencrypt.md)。

        將 **Sign Document** 切換按鈕切換到開啟位置以啟用此功能。有關加密和簽署的更多資訊,請參閱[在開發期間使用加密、解密和簽署](../usingdominorestapi/encryptsign.md)。

5. (**可選**) 在 **Validation Rules** 下:

      1. 如果您想新增驗證規則來驗證欄位的值,請點擊 **Add Rule**。**Add Rule** 對話框開啟。
      2. 在 **Formula** 欄位中輸入驗證公式,在 **Error Message** 欄位中輸入錯誤訊息。
      3. 點擊 **Add**。

    ??? example "驗證規則範例"

        圖片顯示了一個新增的驗證規則範例,要求 `first_name` 欄位的值必須是 *Adam*。

        ![validation rule](../../assets/images/validationrule.png){: style="height:70%;width:70%"}

    ??? tip "驗證規則提示"

        - 您可以為新增到資料庫表單的每個欄位新增驗證規則。
        - 要刪除驗證規則,請選擇驗證規則,然後點擊 **Delete Rule**。在確認對話框中,點擊 **Delete**。
        - 您可以前往 [OpenAPI](../../tutorial/swagger.md) 檢查新增的驗證規則是否有效。例如,當建立 `first_name` 欄位值為 *George* 的文件時會發生錯誤,顯示提供的錯誤訊息,因為它不等於公式設定的值 *Adam*。

            圖片顯示正在建立的文件,first_name 欄位的值不正確。點擊圖片可將其放大。

            [![validation rule](../../assets/images/validationrule1.png){: style="height:75%;width:75%"}](../../assets/images/validationrule1.png "Click to open in a new tab"){: target="_blank" rel="noopener noreferrer"}

            圖片顯示錯誤訊息。點擊圖片可將其放大。

            [![validation rule](../../assets/images/validationrule2.png){: style="height:75%;width:75%"}](../../assets/images/validationrule2.png "Click to open in a new tab"){: target="_blank" rel="noopener noreferrer"}

6. 點擊 **Save**。

## 新增模式 {: #add-a-mode}

1. 在 **Database Forms** 分頁上,點擊對應您要新增模式的已啟用表單的鉛筆圖示。表單 **Access Mode** 頁面開啟,顯示 `default` 存取模式。
2. 點擊 **Add Mode**。
3. 在 **Add New Mode** 對話框中,輸入新模式的名稱並點擊 **Save**。新模式已新增到 `Mode` 列表中。

      以下圖片顯示新增模式的範例,即 `dql`。

      ![Mode list](../../assets/images/modeList.png)

4. 新增欄位並為每個新增的欄位設定讀取或寫入存取公式。
5. 點擊 **Save**。

## 複製模式 {: #clone-a-mode}

使用 **Clone Mode** 根據同一 schema 中的現有模式新增新模式。

1. 在 **Database Forms** 分頁上,點擊對應您要複製模式的已啟用表單的鉛筆圖示。表單 **Access Mode** 頁面開啟,顯示 `default` 存取模式。
2. 從 **Mode** 下拉列表中,選擇您要複製的模式,例如 `default` 模式。
3. 點擊 **Clone Mode**。
4. 在 **Clone <mode name\>** 對話框中,輸入模式的名稱並點擊 **Save**。

      從現有模式複製的新模式現在可用。您可以移除或新增欄位到新模式,以及為每個欄位設定讀取或寫入存取公式。

5. 點擊 **Save**。

## 比較模式 {: #compare-modes}

使用此功能查看所選表單模式之間的差異。要使用此功能,您的所選表單中必須至少有兩個模式。

1. 在 **Database Forms** 分頁上,點擊對應您要比較模式的已啟用表單的鉛筆圖示。表單 **Access Mode** 頁面開啟,顯示 `default` 存取模式。
2. 點擊 **Open Mode Compare**。**Mode Compare - <form name\>** 頁面開啟。
3. 從比較欄中的下拉列表中選擇要比較的模式。顯示比較結果。

![Compare Mode](../../assets/images/compareMode.png)

!!! info

    - 僅在一個模式中可用的欄位會被突出顯示,然後在另一個模式中指示為 **Field not existing**。
    - 點擊 **Show only fields and formulas with differences** 切換按鈕以僅顯示有差異的欄位和公式。
    - 有差異的欄位會被突出顯示。
    - 有差異的公式會被突出顯示,並以 <span style="color:red">紅點</span> 標示。
    - 如果欄位太多,並且您想查找特定欄位,可以在 **Search Field** 中輸入欄位名稱,以僅顯示特定欄位(如果可用)。
    - 點擊 **Add New Column** 以在比較中新增更多模式。
    - 點擊關閉圖示以關閉 **Mode Compare - <form name\>** 頁面。

## 列出資料庫視圖 {: #list-database-views}

1. 在 **Schema Management** 頁面上,選擇 schema。
2. 從選單列中選擇 **Database Views**。這會顯示所選資料庫 schema 的所有視圖。

    !!! tip

        將 **Show Active** 切換按鈕切換到開啟位置以僅顯示已啟用視圖。

    ![List Views](../../assets/images/ListOfViews1.png){: style="height:80%;width:80%"}

## 啟用視圖 {: #activate-a-view}

您可以一次啟用一個視圖,也可以同時啟用多個視圖。

=== "啟用特定視圖"

    選擇您要啟用的視圖,然後點擊 **Status** 下對應的 **Active** 選項。

    !!! tip

        點擊對應視圖的 **Inactive** 選項會停用該視圖。在 **Reset Views Columns** 對話框中,點擊 **Yes** 確認停用視圖。

=== "啟用所有視圖"

    點擊 **Activate All**。

    !!! tip

        點擊 **Deactivate All** 會停用所有已啟用視圖,並移除您對每個視圖所做的所有設定。在 **Reset ALL View Columns** 對話框中,點擊 **Yes** 確認停用所有視圖。

## 編輯視圖 {: #edit-a-view}

有關更多資訊,請參閱[編輯 schema 的資料庫視圖](../../howto/database/editviewcolumn.md)。

## 列出資料庫代理程式 {: #list-database-agents}

1. 在 **Management Schema** 頁面上,選擇 schema。
2. 從選單列中選擇 **Database Agents**。這會顯示所選資料庫 schema 的所有代理程式。

    !!! tip

        將 **Show Active** 切換按鈕切換到開啟位置以僅顯示已啟用代理程式。

    ![List Agents](../../assets/images/ListOfAgents.png){: style="height:80%;width:80%"}

## 啟用代理程式 {: #activate-an-agent}

您可以一次啟用一個代理程式,也可以同時啟用多個代理程式。

=== "啟用代理程式"

    選擇您要啟用的代理程式,然後點擊 **Status** 下對應的 **Active** 選項。

    !!! tip

        點擊對應代理程式的 **Inactive** 選項會停用該代理程式。

=== "啟用所有代理程式"

    點擊 **Activate All**。

    !!! tip
    
        點擊 **Deactivate All** 會停用所有已啟用代理程式。在 **Reset ALL Agents** 對話框中,點擊 **Yes** 確認停用所有代理程式。

## 查看來源 {: #view-source}

**Source** 分頁允許您以 JSON 格式查看資料庫 schema 詳細資訊。

1. 在 **Schema Management** 頁面上,從 schema 列表中選擇 schema 以載入 schema 詳細資訊。
2. 從選單列中選擇 **Source** 以在以下檢視模式中顯示所選 schema 的詳細資訊:

      - **Text View** - 以 JSON 格式顯示所選 schema 詳細資訊的文字檢視
      - **Tree View** - 以 JSON 格式顯示所選 schema 詳細資訊的可摺疊檢視

!!! note

    - 要編輯資料庫 schema JSON 詳細資訊,請參閱[編輯資料庫 schema JSON](../../howto/database/editsourcejson.md)。

    - 要將 schema 匯出為 JSON 檔案,請參閱[將 schema 匯出為 JSON 檔案](../../howto/database/exportsourcejson.md)。
