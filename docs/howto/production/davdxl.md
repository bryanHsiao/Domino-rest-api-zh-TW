# 啟用 CalDAV、CardDAV 和 DXL 擴充 API

## 關於此任務 {: #about-this-task}

本任務引導您啟用 CalDAV、CardDAV 和 DXL 擴充 API，讓 Domino REST API 能支援行事曆與聯絡人同步，以及 Domino XML 資料交換。

!!! warning "重要"

    - **CalDAV、CardDAV 和 DXL 擴充 API 屬於實驗性功能，供使用者試用與評估，尚未支援在生產環境中使用。**
    
        如有任何意見回饋、疑問或問題，歡迎到 [OpenNTF Discord 頻道](https://discord.com/invite/jmRHpDRnH4 "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../assets/images/external-link.svg){: style="height:15px;width:15px"}發文。

    - 本任務僅適用於 Domino REST API v1.1.8 及之後的版本。

## 開始之前 {: #before-your-begin}

在啟用及使用這些擴充 API 之前，請先熟悉下列術語：

|術語|說明|
|:---|:---|
|CardDav|一種開放的網際網路協定，可讓您同步與管理通訊錄和聯絡人。CardDAV 擴充 API 僅在 Mozilla Thunderbird 上經過測試並獲得支援。|
|CalDav|一種開放的網際網路協定，可讓您存取、管理及同步行事曆資料。CalDav 擴充 API 僅在 Mozilla Thunderbird 上經過測試並獲得支援。|
|DXL|Domino XML（DXL）是一組用來擷取及操作資料庫設計的 API。|

!!! warning "重要"

    CalDAV、CardDAV 和 DXL 擴充 API 屬於**實驗性功能，未獲正式支援**。CalDAV 和 CardDAV 擴充 API 僅以 Mozilla Thunderbird 郵件客戶端測試過，因此僅限於 Mozilla Thunderbird 客戶端整合的問題可獲得一定程度的支援。請透過 [OpenNTF Discord 頻道](https://discord.com/invite/jmRHpDRnH4 "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../assets/images/external-link.svg){: style="height:15px;width:15px"}與我們聯繫。

## 程序 {: #procedure}

1. 使用文字編輯器建立 JSON 檔案。
2. 加入包含 CalDAV、CardDAV 和 DXL 擴充 API 設定的 JSON 物件。

    ```json
    {
        "versions" : {
            "caldav" : {
                "active" : true
            },
            "carddav" : {
                "active" : true
            },
            "dxl" : {
                "active" : true
            }
        }
    }
    ```

    此設定會啟用 CalDAV、CardDAV 和 DXL 擴充 API。如果只想啟用其中特定的擴充 API，請將其他擴充 API 的 `active` 屬性值改為 `false`。以下範例設定只啟用 CalDAV 和 CardDAV 擴充 API。

    ```json
    {
        "versions" : {
            "caldav" : {
                "active" : true
            },
            "carddav" : {
                "active" : true
            },
            "dxl" : {
                "active" : false
            }
        }
    }
    ```

3. 將 JSON 檔案儲存在 `keepconfig.d` 目錄中。

    !!! tip

        為 JSON 檔案取一個能表明用途的檔名。若要進一步了解 `keepconfig.d` 中的 JSON 檔案如何處理，請參閱[設定管理和覆蓋層次結構](../../references/configuration/understandingconfig.md)。

4. 在所有伺服器上重新啟動 Domino REST API。

重新啟動 Domino REST API 後，您就能在 **General Schemas** 下看到 CalDAV、CardDAV 和 DXL 擴充 API 的磚塊。

![General Schema](../../assets/images/davdxl.png){: style="height:80%;width:80%"}
