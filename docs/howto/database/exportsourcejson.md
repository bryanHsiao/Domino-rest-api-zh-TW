# 將資料庫 schema 匯出為 JSON 檔案

## 關於此任務

此程序將指導您從 **Schema Management** 頁面的 **Source** 標籤以 JSON 格式匯出資料庫 schema,以便您可以跨資料庫共享資料庫 schema。

## 開始之前

- 您已在 **Schema Management** 頁面上選擇了一個 schema。

## 程序

### 下載 JSON 檔案

1. 前往 **Source** 標籤,然後點擊 **Download** 圖示。

    === "從 Text View"

        ![Export Source](../../assets/images/exportjson.png)


    === "從 Tree View"

        ![Export Source](../../assets/images/exportjson1.png)

2. 在指示 schema 已下載為 `schema.json` 的對話框中,點擊 **OK**。

包含 `schema.json` 檔案名稱和包含來源文字的 JSON 檔案將下載到您的預設下載位置。 

### 建立 JSON 檔案

1. 前往 **Source** 標籤,然後點擊 **Copy** 圖示。 

    === "從 Text View"

        ![Export Source](../../assets/images/exportjson2.png)


    === "從 Tree View"

        ![Export Source](../../assets/images/exportjson3.png)

2. 在指示 schema 已複製到剪貼簿的對話框中,點擊 **OK**。
3. 使用文字編輯器建立 JSON 檔案,然後貼上複製的資料庫 schema。
4. 儲存 JSON 檔案。   

!!!tip
    有關匯入 schema 的資訊,請參閱[匯入 schema](../../references/usingwebui/schemaui.md#import-a-schema)。
