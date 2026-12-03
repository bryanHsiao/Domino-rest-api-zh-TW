# 變更檔案大小限制

## 關於此任務 {: #about-this-task}

本程序將引導您如何變更 Domino REST API 中的檔案大小限制。本程序解決了嘗試將附件 POST 到 Domino REST API 時出現的 *413 Request Entity Too Large* 錯誤。

## 程序 {: #procedure}

1. 使用文字編輯器建立 JSON 檔案。
2. 將 JSON 物件複製到 JSON 檔案中。

    ```json
    {
      "bodyHandler": {
        "uploadsDirectory": "keep-file-uploads.d",
        "bodyLimit": 10000000
      }
    }
    ```

3. 將 `bodyLimit` 參數的值變更為您偏好的檔案大小限制(以位元組為單位)。
在範例中,檔案大小限制設定為 128 MB。

    ```json
    {
      "bodyHandler": {
        "uploadsDirectory": "keep-file-uploads.d",
        "bodyLimit": 128000000
      }
    }  
    ```

    !!! tip

        您可以將 bodyLimit 參數的值設定為 `-1` 以移除檔案大小限制。

4. 將 JSON 檔案儲存在 `keepconfig.d` 目錄中。

    !!! tip

        為 JSON 檔案使用能夠顯示其用途的檔案名稱。要了解更多關於如何處理 `keepconfig.d` 中的 JSON 檔案,請參閱[配置管理和覆蓋層次結構](../../references/configuration/understandingconfig.md)。

5. 在所有伺服器上重新啟動 Domino REST API。
