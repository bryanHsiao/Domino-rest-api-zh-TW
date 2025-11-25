# 在 schema 定義中使用外部名稱

<!--External names enable you to specify the names of the matching configured forms used in the Domino REST API service URL. **Customer** is one of the configured forms that can deliver the same data using multiple cases from different clients and schemas. Data is sent and received using the `default` mode if no schema mode is identified.-->

外部名稱允許您透過為欄位提供外部或特定名稱來使用配置表單中的欄位。 

例如,如果表單或文件上的欄位名稱是 `date`,您可以將其 `ExternalName` 設定為 `orderDate` 以更具體。如果您取得該文件,JSON 中的結果欄位將是 `orderDate`。如果您透過指定 `orderDate = "2023/12/6"` 來更新該欄位,即使您根據其外部名稱指定欄位,它也會將日期寫回文件作為 `date`。  

## 關於此任務

這些程序將指導您在 schema 定義中使用外部名稱以及在 Postman 中測試外部名稱結果。

## 使用外部名稱

### 開始之前

- 您必須具有使用服務使用者介面的憑證。
- 配置的 schema 和範圍

### 程序

1. 登入 HCL Domino REST API。
2. 點擊 **Database Management - REST API** 選項。
3. 在 **Schema Management** 頁面上,將 **Only show schemas configured with scopes** 切換按鈕切換到開啟位置。 
4. 選擇一個 schema。
5. 在 **Database Forms** 標籤下,點擊與您想要使用的配置表單對應的鉛筆圖示。這會載入顯示 `default` 存取模式的表單 **Access Mode** 頁面。
6. 點擊 **Add Mode**。 
7. 在 **Add New Mode** 對話框中輸入名稱,然後點擊 **Save**。新模式會顯示,並且也可以從 **Mode** 下拉清單中選擇。 
8. 對於 **Show fields from** 下您想要新增到新模式的每個欄位,將滑鼠懸停在該欄位上並點擊 **+** 圖示以將欄位新增到新模式。
9. 對於新增到新模式的每個您想要使用外部名稱的欄位,選擇該欄位並在 **Field Setting** 下的 **Field Name** 中輸入名稱。 

      您為新模式中的欄位輸入的名稱將用作 `default` 模式中相同欄位名稱的翻譯。當使用新模式透過 API 建立、取得或更新資料時,新模式中的欄位將參考 `default` 模式中的欄位名稱。無論使用哪種模式,情況都是如此。

10. 點擊 **Save**。 


<!--7. Enter the new mode name (i.e. test) and click **_Save_**. The new mode will be available. The customer fields can be seen in the left pane.

      The new mode will be added on the schema **Mode** dropdown menu. Click the dropdown menu to see the schema modes.

8. Hover over the available field name and click "+" to add the field to your newly created mode.

      This customer field on the left pane came from the schema **default** mode. You can include these fields in your newly created mode. You can modify the field name from the schema **default** mode and use it as your field name in the new mode.

9. The field name added is available on the right pane. Modify the name displayed in the `Field Name` field (i.e., email, `field name`= Sulatroniko).

      
      The field name you change will be used as the translation for the **default** field name on the mode you created. When using this new schema mode to create, get, or update data through API, this field will refer to the default customer field name. This is the case regardless of which mode is being used.

10. Click **Save**. You can add more fields to your new mode using the fields in the **default** mode.-->

### 預期結果

以下圖片顯示了選擇欄位 `email` 並具有欄位名稱 `email` 的 **default** 模式。 

![Default External Name](../../assets/images/SchemaExternalname1.png)

以下圖片顯示了名為 **test** 的新模式,選擇欄位 `email` 並具有變更後的欄位名稱 `Sulatroniko`。

![test External Name](../../assets/images/SchemaExternalname2.png)

服務 UI 將返回您在新 test 模式中放入的欄位名稱。

## 在 Postman 中測試外部名稱結果

### 開始之前

- 配置的 Postman

### 程序

- 透過使用 `GET` 命令根據您在服務 URL 中定義的模式修改 schema 模式。

      - 當使用 **default** 模式時,將 `mode` 設定為 `default`:

      ```
      {{HOST}}/document/{{UNID_0}}?dataSource=demo&<mark style="background-color: #FFFF00">mode=default</mark>&meta=false
      ```      

      - 當使用 **test** 模式時,將 `mode` 設定為 `test`:

      ```
      {{HOST}}/document/{{UNID_0}}?dataSource=demo&<mark style="background-color: #FFFF00">mode=test</mark>&meta=false
      ```

它檢索相同的資料結果,但欄位名稱翻譯不同。如果您想要編輯資料,也會發生同樣的情況。它會傳遞到不同 schema 模式的欄位名稱。

### 預期結果

`default` 模式

```json
{
  "email": "mbranthwaite0@nba.com",
  "first_name": "Madisons",
  "last_name": "Branthwaite",
  "Pet": "Black-capped chickadee",
  "Form": "Customer"
}
```

`test` 模式

```json
{
  "Sulatroniko": "mbranthwaite0@nba.com",
  "Pangalan": "Madisons",
  "Apelyido": "Branthwaite",
  "AlagangHayop": "Black-capped chickadee",
  "Form": "Customer"
}
```
