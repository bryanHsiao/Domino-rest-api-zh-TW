# 配置指標

指標在由配置設定 `METRICSPORT` 指定的專用端口上公開。如果未定義此設定,則使用的預設端口為 `8890`。Domino REST API 以 [Prometheus](https://prometheus.io/) 相容格式公開由 [MicroMeter](https://micrometer.io) 產生的指標,可以透過此指標端口進行輪詢。

## 關於此任務

本程序將引導您配置 Domino REST API,以在專用端口上公開指標。

## 開始之前

查看[指標參數](../../references/configuration/parameters.md#metrics-parameters)以了解和理解您可以在配置 Domino REST API 以公開指標時使用的參數。

## 程序

1. 使用文字編輯器建立 JSON 檔案。
2. 將 JSON 物件新增到 JSON 檔案中。

    ```json
        {
        "metrics" : {
            "enabled" : true,
            "jvmMetricsEnabled" : false
            } 
        }
    ```

    !!! note

        - 透過將 `jvmMetricsEnabled` 設定為 `true` 來啟用它會增加收集的指標資料量,並可能影響系統效能。僅在必要進行疑難排解時啟用此選項。
        - 將 `enabled` 變更為 `false` 會阻止在專用端口上公開指標。

3. 根據需要在 JSON 物件中新增指標參數以修改配置。有關參數詳細資訊,請參閱[指標參數](../../references/configuration/parameters.md#metrics-parameters)。

4. 將 JSON 檔案儲存在 `keepconfig.d` 目錄中。

    !!! tip

        為 JSON 檔案使用能夠顯示其用途的檔案名稱。要了解更多關於如何處理 `keepconfig.d` 中的 JSON 檔案,請參閱[配置管理和覆蓋層次結構](../../references/configuration/understandingconfig.md)。

5. 在所有伺服器上重新啟動 Domino REST API。

## 其他資訊

### 收集的指標

開箱即用,Vert.x 自動收集與 JVM、CPU、執行緒池、HTTP 伺服器和事件匯流排相關的各種指標。

除了這些標準的 Vert.x 指標外,還有特定於 Domino REST API 的指標。收集以下指標和標籤:

- 未經身份驗證或身份驗證錯誤的請求計數器 (`keep.unauthenticated.request.count`)

    標籤:

    - `className`(來源類別名稱)
    - `errorClassName`(錯誤類別名稱)

- API 請求計數器 (`keep.web.handler.requests.total`)

    標籤:

    - `route`(例如 `api.v1`、`api.admin.v1`)
    - `operationId`(例如 `fetchjwt`)

- 面向資料庫的處理程序請求計數器 (`keep.database.handler.count`)

    標籤:

    - `className`(來源類別名稱)
    - `keepDatabase`(查詢的 Domino REST API 資料庫)
    - `type`(請求類型:application、basic auth、user token)

- 面向資料庫的處理程序錯誤請求計數器 (`keep.database.handler.errors.count`)

    標籤:

    - `classname`(來源類別名稱)
    - `keepdatabase`(查詢的 Domino REST API 資料庫)
    - `type`(請求類型:application、basic auth、user token)

- 面向資料庫的處理程序請求持續時間計時器 (`keep.database.handler.duration`)

    標籤:

    - `className`(來源類別名稱)
    - `keepDatabase`(查詢的 Domino REST API 資料庫)

- 伺服器端應用程式請求計數器 (`keep.application.requests.count`)

    標籤:

    - `className`(來源類別名稱)
    - `keepDatabase`(查詢的 Domino REST API 資料庫)
    - `appId`(發出請求的 Domino REST API 應用程式的 ID)

- 請求的視圖條目計數器 (`keep.database.handler.entries.count`)

    標籤:
  
    - `className`(來源類別名稱)
    - `keepDatabase`(查詢的 Domino REST API 資料庫)
    - `type`(請求類型:application、basic auth、user token)
