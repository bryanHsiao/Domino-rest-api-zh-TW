# 設定 `computeTotalCount` 查詢參數

## 關於此任務 {: #about-this-task}

本程序引導您在 `keepconfig.d` 的設定檔中，修改 `GET v1/lists/{name}` 端點的 `computeTotalCount` 查詢參數預設值。

`computeTotalCount` 查詢參數控制是否計算 x-total-count 標頭並隨結果一併傳回，預設值為 `true`。將其設為 `false` 可省去計算 x-total-count 標頭及隨結果傳回的步驟，大幅縮短處理時間。

## 程序 {: #procedure}

1. 使用文字編輯器建立 JSON 檔案。
2. 將 JSON 物件複製到 JSON 檔案中。

    ```json
    {
        "views": { "computeTotalCount": false }
    }
    ```

3. 將 JSON 檔案儲存在 `keepconfig.d` 目錄中。

    !!! tip

        為 JSON 檔案取一個能表明用途的檔名。若要進一步了解 `keepconfig.d` 中的 JSON 檔案如何處理，請參閱[設定管理和覆蓋層次結構](../../references/configuration/understandingconfig.md)。

4. 在所有伺服器上重新啟動 Domino REST API。
