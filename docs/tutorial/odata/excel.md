# 在 MS-Excel 中存取 Domino OData

Domino REST API 允許將 Notes 資料庫中的資料匯出為 [OData](https://www.odata.org) 格式,然後可以由 Excel for Windows 和 Mac、Salesforce、SAP 和商業智慧等應用程式讀取。
這意味著 Notes 資料庫中的資料只需點擊幾下即可顯示在像 Excel 這樣簡單的應用程式中。

## Windows 版本 {: #for-windows}

1. 開啟 Microsoft Excel[^1] 並建立空白活頁簿。
2. 選擇 **資料** &rarr; **取得資料** &rarr; **從其他來源** &rarr; **從 OData 摘要**。

      ![FromODataFeed](../../assets/images/FromODataFeed.png)

3. 將其指向 Domino 伺服器上的應用程式。在此範例中,它指向待辦事項應用程式。

      ![serverURL](../../assets/images/serverURL.png)

4. 點擊 **確定**。

      ![NotesDatabase](../../assets/images/NotesDatabase.png)

5. 選擇 **載入** 以在 Excel 中顯示 Notes 資料。Excel 能辨識 Notes 資料庫的結構。

      ![NotesDataInExcel](../../assets/images/NotesDataInExcel.png)

## Mac 版本 {: #for-mac}

1. 開啟 Microsoft Excel[^1] 並建立空白活頁簿。
2. 前往 **資料**&nbsp;&rarr;&nbsp;**取得資料 (Power Query)**&nbsp;&rarr;&nbsp;**其他**,然後選擇 **OData**。

      ![MacExcelFromODataFeed](../../assets/images/MacExcelODataFeed.png)

3. 在 **連線設定** 中,將您的 Domino REST API OData 端點輸入到 **URL** 欄位。

      例如: `https://restapi.myhost.com/api/v1/odata/scopename`

      其中:

      - `https://restapi.myhost.com` 應替換為您的 Domino REST API 主機
      - `scopename` 應替換為您特定 Domino REST API 資料庫的名稱

4. 在 **連線憑證** 中,將 **驗證類型** 設定為 **基本**,並將您的 Domino REST API 使用者名稱和密碼輸入到相應的 **使用者名稱** 和 **密碼** 欄位。

      ![MacExcelODataFeedConfiguration](../../assets/images/MacExcelODataFeedConfiguration.png)

5. 點擊 **下一步**。
6. 選擇您想要載入的表單,Excel 表格的預覽會顯示在右側。

      ![MacExcelODataFeedForm](../../assets/images/MacExcelODataFeedForm.png)

7. 點擊 **載入**。您現在可以在活頁簿中看到 Notes 資料。

      載入 Notes 資料可能需要一些時間,具體取決於列數。

      ![MacExcelODataFeedLoaded](../../assets/images/MacExcelODataFeedLoaded.png)

!!! info

    - Excel 工作表是即時文件。當您點擊 **重新整理** 時,可以看到 Notes 資料庫的任何更新。
    - 目前僅支援基本驗證。

## 其他資訊 {: #additional-information}

MS Excel 的 OData 摘要是唯讀的,如果您想使用 MS Excel 進行讀取和寫入,可以嘗試 [Virtual Spreadsheet](../../howto/production/virtualsheet.md)。

[^1]: Microsoft 和 Microsoft Excel 是 Microsoft Corporation 在美國和/或其他國家/地區的註冊商標或商標。
