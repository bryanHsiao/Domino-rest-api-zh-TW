# 變更從 Domino 擷取資料的逾時時間

## 關於此任務 {: #about-this-task}

本程序引導您變更從 Domino 擷取資料的逾時時間，讓長時間執行的作業（例如複雜的 DQL 查詢）在逾時前有更多時間完成。

## 程序 {: #procedure}

1. 使用文字編輯器建立 JSON 檔案。
2. 將 JSON 物件複製到 JSON 檔案中。

    ```json
    {
        "httpIdleTimeout": [timeout value in seconds]
    }
    ```

    !!! warning "重要"

        `httpIdleTimeout` 參數必須是其專屬設定 JSON 檔案中的唯一項目。不可將它加入含有其他設定參數的 JSON 檔案，否則可能導致設定錯誤。

3. 將 `httpIdleTimeout` 參數的值變更為您偏好的逾時時間（以秒為單位）。
在範例中，逾時時間設為 300 秒，也就是 5 分鐘。

    ```json
    {
        "httpIdleTimeout" : 300
    }
    ```

4. 將 JSON 檔案儲存在 `keepconfig.d` 目錄中。

    !!! tip

        JSON 檔案請使用能看出用途的檔名。若要進一步了解 `keepconfig.d` 中的 JSON 檔案如何處理，請參閱[設定管理與覆蓋階層](../../references/configuration/understandingconfig.md)。

5. 在所有伺服器上重新啟動 Domino REST API。
