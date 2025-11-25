# 設定虛擬試算表

虛擬試算表使您能夠使用 Microsoft Excel[^1] 開啟和編輯視圖條目。此功能使用 Domino REST API 針對 Microsoft Office 應用程式的[往返編輯功能](roundtrip.md)。

[^1]: Microsoft 和 Microsoft Excel 是 Microsoft Corporation 在美國和/或其他國家的註冊商標或商標。

來自「虛擬」一詞,虛擬試算表並不作為試算表檔案存在於任何地方。它僅在需要時建立並作為試算表檔案返回給使用者。它也不會作為整個試算表檔案儲存回去。相反,Domino REST API 讀取每一行並更新與其各自視圖條目相關聯的每個文件。

虛擬試算表最適合用於使用 Microsoft Excel 檢視列表視圖並執行批量更新。

## 關於此任務

本程序將引導您如何設定和使用虛擬試算表功能。

## 開始之前

- 確保您的電腦已安裝 Microsoft Excel。
- 您必須透過 HTTPs 執行 Domino REST API。

## 程序

1. 選擇您要開啟的活動視圖。

    !!!tip
        - 要從目標架構取得視圖列表,請參閱[列出可用的資料庫視圖](../../references/usingwebui/schemaui.md#list-available-database-views)。
        - 您可以隨意設定視圖架構,因為虛擬試算表會遵循已配置的視圖架構。

2. 透過遵循[新增模式](../../references/usingwebui/schemaui.md#add-a-mode)的步驟,為視圖公開的每個表單建立 [`vsheet`](../../references/usingdominorestapi/modenames.md#vsheet) 模式。

    如果您不確定視圖中有哪些表單可用,您可以使用視圖的選擇公式。要執行此操作:

    - 您可以使用 Domino Designer 開啟視圖並查看其選擇公式。
    - 您可以使用 `GET /design/{designType}/{designName}` 端點,將 `designType` 參數設定為 *views*,將 `designName` 參數設定為您的視圖名稱,然後在回應中找到 `selectionFormula`。

        例如,如果您的視圖選擇公式指出 `SELECT Form = 'Customers' | Form = 'Leads'`,則 `Customers` 表單和 `Leads` 表單都需要具有 `vsheet` 模式。

    如果您的選擇公式不包含表單名稱,請確定視圖中有哪些表單可用,並將 `vsheet` 模式新增到這些表單。

    建立 `vsheet` 模式後,建議在 `vsheet` 模式中新增表單中的所有欄位。這樣,您可以確保每個欄位都可以使用虛擬試算表進行更新。

3. 使用以下格式形成您需要開啟虛擬試算表的 MS Office Excel URI 方案:

    `ms-excel:<command name>|u|<DRAPI HTTPs hostname>/api/webdav-v1/view/<dataSource>/<view name>.xlsx`

    | 屬性                 | 描述                                                                                                                             |
    |----------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
    | command name         | 描述應用程式應執行的動作。<br><br>ofv - 檢視試算表<br>ofe - 編輯試算表 |
    | DRAPI HTTPs hostname | Domino REST API HTTPS 主機名稱。                                                                                                         |
    | dataSource           | 您的視圖所在的 Domino 資料庫。                                                                                                  |
    | view name            | 您的視圖的 URL 編碼名稱。                                                                                                        |

    **範例連結**:
    `ms-excel:ofe|u|https://whitepalace.projectkeep.io:8880/api/webdav-v1/view/sales/Customers.xlsx`

4. 在瀏覽器中輸入 URI,並在提示您是否要開啟 Microsoft Excel 時批准。
5. 在登入對話框中,輸入您的 Domino REST API 登入憑證並點擊 **Login**。

    如果成功,您可以看到類似以下範例圖片的試算表:

    ![Virtual Spreadsheet in MS Excel](../../assets/images/VirtualSpreadsheet.png)

    !!!note
        - 受保護的儲存格具有彩色背景。這些儲存格是公式欄或視圖條目中繼資料。儲存格保護也適用於主表格外部的儲存格。
        - 可編輯的儲存格是主表格內部的儲存格,具有白色背景。

6. 根據需要實施更新,並使用 Microsoft Excel 儲存命令儲存它們。您應該會看到一個提示,指示 *Saving...*。如果提示變更為 *Saved.*,則表示您的更新已儲存。

!!!warning "重要"
    導致更新視圖條目對應文件時出錯的變更將不會被儲存。

    例如,如果您編輯了 10 行,其中 1 行遇到錯誤,Microsoft Excel 會提示儲存成功,但實際上,該 1 行的變更不會反映回其對應的文件中。

    這也包括嘗試儲存在沒有 `vsheet` 模式的情況下所做的變更,Microsoft Excel 會顯示已儲存,但實際上並未儲存。

## 其他資訊

- MS Excel 的虛擬試算表是讀寫的。如果您希望使用 MS Excel 將其設定為唯讀,您可以嘗試 [MS Excel 的 OData Feed](../../tutorial/odata/excel.md)。
