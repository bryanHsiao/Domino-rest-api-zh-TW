# 在生產環境中設定連接埠

Domino REST API 使用具有不同用途的連接埠。每個連接埠都有預設的連接埠號。例如,主 API 連接埠的預設連接埠號為 8880,Prometheus 指標連接埠的預設連接埠號為 8890。

## 關於此任務 {: #about-this-task}

本程序將引導您如何建立新的設定來變更連接埠的預設連接埠號。

## 開始之前 {: #before-you-begin}

查看[設定參數](../../references/configuration/parameters.md)以了解在新設定中使用的參數和允許的連接埠號。

## 程序 {: #procedure}

1. 使用文字編輯器建立 JSON 檔案。
2. 將 JSON 物件新增到 JSON 檔案中。JSON 物件包含對應於要設定的連接埠的參數和新連接埠號。

    例如:

    ```json
    {
    "PORT": 8857,
    "MANAGEMENTPORT": 9000,
    "METRICSPORT": 8877,
    "HEALTHCHECKPORT": 8865
    }
    ```

    範例 JSON 物件會變更以下連接埠號:

    - 主 API 連接埠:從 8880(預設)變更為 8857
    - 管理控制台連接埠:從 8889(預設)變更為 9000
    - Prometheus 指標連接埠:從 8890(預設)變更為 8877
    - 健康檢查連接埠:從 8890(預設)變更為 8865

3. 將 JSON 檔案儲存在 `keepconfig.d` 目錄中。

    !!! tip

        為 JSON 檔案使用能夠顯示其用途的檔案名稱。要了解更多關於如何處理 `keepconfig.d` 中的 JSON 檔案,請參閱[設定管理和覆蓋層次結構](../../references/configuration/understandingconfig.md)。

4. 在所有伺服器上重新啟動 Domino REST API。

<!--By default, the [ports](../../topicguides/configuringPorts.md) are set in Domino REST API and there's no supported way to change them other than creating a new configuration setting as specified in the [parameters](../../references/configuration/parameters.md).

## Procedure

1. Go to the `keepconfig.d` directory on your Domino Data directory.
    - on Linux `/local/notesdata/keepconfig.d` 
    - on Windows `C:\Program Files\HCL\Domino\Data\keepconfig.d`
2. The default configuration is stored in a `config.json`. 
    You may know that someone change the configuration if there are other `.json` files in the `config.json`. For example, `sample.json`.
3. Open each `.json` file and see if the ports are being changed. To know that there are changes, the following settings are modified.

    - "PORT" for the main API port
    - "MANAGEMENTPORT" for the Management page port
    - "METRICSPORT" for the Metrics port
    - "HEALTHCHECKPORT" for the Health Check port

    ```json    
        {
        "PORT": 8857,
        "MANAGEMENTPORT": 8889,
        "METRICSPORT": 8890,
        "HEALTHCHECKPORT": 8886,
        "FIREHOSEPORT": 42424
        }
    ``` 

4. Copy the function where you need to change a certain port in `config.json` values in any text/code app such as VSCode, Notepad, Notepad++ etc, and save the file in `.json` format inside the `keepconfig.d` directory.

    !!! note "Naming your json files"

        The config loader processes json files in alphabetical order, so when you have conflicting entries, the last one wins. Use a name that reveals its purpose such as `management-port.json`.

5. Restart Domino REST API on all servers with this new configuration.
-->
