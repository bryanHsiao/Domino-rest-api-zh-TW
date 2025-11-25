# 編輯資料庫 schema JSON

## 關於此任務

這些程序將指導您在 **Schema Management** 下 **Source** 標籤的 **Tree View** 模式和 **Text view** 模式中編輯資料庫 schema JSON,以便您可以:

- 將新的 JSON 物件新增到資料庫 schema
- 將 JSON 物件新增到現有的 JSON 物件
- 編輯 JSON 物件的值和資料類型
- 從資料庫 schema 中刪除 JSON 物件
- 複製 JSON 物件

## 開始之前

- 您已在 **Schema Management** 頁面上選擇了一個 schema。
- 您已從選單列中選擇 **Source** 並處於 **Tree View** 模式。  

## Tree View 程序

### 將 JSON 物件新增到資料庫 schema

1. 將滑鼠懸停在任何 JSON 物件上,然後點擊向下箭頭圖示以開啟內容選單。

    ![Source tab context menu](../../assets/images/SrcCntxtMenu.png)

    !!! tip
        您也可以在 JSON 物件的值中按右鍵以開啟內容選單。此選項不適用於資料類型為 *Object* 或 *Array* 的 JSON 物件。 

2. 選擇 **Add**。 

3. 輸入 **Key**,選擇 **Type**,然後輸入 **Value**。

    ![Insert Object](../../assets/images/insertjsonobject1.png)
 
    !!!note
        - 可用的值 **Types** 為 *String*、*Boolean*、*Number*、*Array* 和 *Object*。
        - 如果您要新增 *Array* 或 *Object*,則必須在 **Value** 文字方塊中輸入鍵值對。
        - 輸入的值會根據選定的類型進行驗證。如果值與該類型的預期格式不匹配,**Value** 欄位會以紅色突出顯示。會出現錯誤訊息,指導您遵循正確的格式並提供範例以進行澄清。

            以下圖片顯示了正確和不正確輸入值的範例。

            ![Correct value format](../../assets/images/validate2.png)

            ![Incorrect value format](../../assets/images/validate1.png)

3. 點擊 **Insert**。新增的 JSON 物件會放置在清單的末尾。 

4. 點擊 **Save** 圖示以儲存變更。 

    ![Save icon in the Source tab](../../assets/images/SrcSaveIcn.png)


### 將 JSON 物件新增到現有的 JSON 物件

!!!note
    您只能將新的 JSON 物件新增到資料類型為 *Object* 或 *Array* 的現有 JSON 物件。 

1. 將滑鼠懸停在您想要新增新物件的物件上,然後點擊向下箭頭圖示以開啟內容選單。

2. 選擇 **Add**。 

3. 輸入 **Key**,選擇 **Type**,然後輸入 **Value**。

    !!!note
        - 如果您要新增 *Array* 或 *Object*,則必須在 **Value** 文字方塊中輸入鍵值對。
        - 輸入的值會根據選定的類型進行驗證。如果值與該類型的預期格式不匹配,**Value** 欄位會以紅色突出顯示。會出現錯誤訊息,指導您遵循正確的格式並提供範例以進行澄清。

4. 點擊 **Insert**。新增的 JSON 物件會放置在 JSON 物件清單的末尾。 

4. 點擊 **Save** 圖示以儲存變更。

### 更新 JSON 物件

!!!note
    您只能更新資料類型不是 *Object* 或 *Array* 的 JSON 物件。

1. 將滑鼠懸停在任何 JSON 物件上,然後點擊向下箭頭圖示以開啟內容選單。

    !!! tip
        您也可以在 JSON 物件的值中按右鍵以開啟內容選單。

2. 選擇 **Edit**。 

3. 根據需要更新 **Key**、**Type** 和 **Value**。

3. 點擊 **Insert**。 

4. 點擊 **Save** 圖示以儲存變更。

### 從資料庫 schema 中刪除 JSON 物件

1. 將滑鼠懸停在您想要刪除的 JSON 物件上,然後點擊向下箭頭圖示以開啟內容選單。   

2. 選擇 **Remove**。 

3. 點擊 **Save** 圖示以儲存變更。

### 複製 JSON 物件

!!!note
    您只能複製資料類型為 *Object* 或 *Array* 的 JSON 物件。

1. 將滑鼠懸停在任何 JSON 物件上,然後點擊向下箭頭圖示以開啟內容選單。

2. 選擇 **Duplicate**。複製的 JSON 物件會放置在清單的末尾。

3. 點擊 **Save** 圖示以儲存變更。

## Text View 程序

透過在 **Source** 標籤的 **Text View** 模式中實作 Monaco Editor,您現在可以像使用普通文字編輯器一樣編輯資料庫 schema JSON。

例如,您可以編輯鍵的值。如圖片所示,視圖的名稱從 `Customers` 變更為 `Customer1`。

=== "編輯前"

    ![View name change](../../assets/images/sourcetext1.png)

=== "編輯後"

    ![View name change](../../assets/images/sourcetext2.png)

您也可以輸入其他資料。如圖片所示,以下內容已新增到 `agents`:

```json
{
   "name": "Fix Body",
   "alias": [],
   "unid": "3F8E64B529DA6CF848258435004A37CC"
  }
```

=== "編輯前"

    ![Add agent](../../assets/images/sourcetext3.png)

=== "編輯後"

    ![Add agent](../../assets/images/sourcetext4.png)


!!!tip
    - 確保點擊 **Save** 圖示,然後在 **Save changes** 對話框中選擇 **Yes** 以儲存您的變更。
    - 確保在新增資料時遵循正確的語法。  