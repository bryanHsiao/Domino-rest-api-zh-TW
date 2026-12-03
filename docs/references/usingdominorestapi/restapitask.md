# Domino REST API 任務

在 Domino 伺服器上,可以在 Domino 伺服器控制台中執行 `load restapi` 載入 Domino REST API。要確保 REST API 在每次伺服器啟動時自動啟動(建議生產環境採用此方式),請將 `restapi` 新增到 `notes.ini` 檔案中的 `ServerTasks` 條目。Domino REST API 的啟動由 `notes.ini` 中的 `KeepInstallDir` 設定控制,該設定由 Domino REST API 安裝程式設定。

<!-- prettier-ignore -->
!!! caution

    如果您已為 Domino REST API 設定了 `https`,請將 `notes.ini` 設定 `KeepManagementURL` 修改為 `https`。預設情況下,此設定為 `http://localhost:8889`。不這樣做將阻止 restapi 任務啟動。

## Domino REST API 任務命令 {: #domino-rest-api-task-commands}

### 啟動與停止 {: #start-and-stop}

使用這些命令從 Domino 伺服器控制台啟動和停止 Domino REST API。

|命令|用途|
|:---|:---|
|`load restapi`|啟動 Domino REST API。|
|`tell restapi quit`|結束 Domino REST API。|

### 檢視狀態與設定 {: #view-status-and-configuration}

使用這些命令顯示 Domino REST API 的狀態和設定。

|命令|用途|
|:---|:---|
|`tell restapi [show] info`|顯示載入的元件。|
|`tell restapi [show] config`|以 JSON 格式顯示目前生效的設定。</br></br>您可以新增 JSON 指標參數來篩選設定輸出。參數可以是 JSON 設定中的任何第一層 JSON 金鑰。</br></br>例如,執行 `tell restapi config oidc`,其中 `oidc` 是參數,僅顯示設定的 *oidc* 部分的有效設定。|
|`tell restapi [show] status`|顯示版本資訊和執行狀態。|
|`tell restapi idpstatus`|顯示設定的身分提供者的狀態。|

### 動態重新整理與重新啟動 {: #dynamic-refresh-and-restart}

使用這些命令從 Domino 伺服器控制台重新整理和重新啟動 Domino REST API。

|命令|用途|
|:---|:---|
|`tell restapi refresh`|使用新設定重新整理 Domino REST API。<br/><br/>發出此命令時,新的傳入請求會被阻止,傳回 HTTP Error 503 回應。現有的請求佇列會被處理,一旦完成,新設定就會生效,允許接受新請求。|
|`tell restapi refresh cache`|將所有 schema、scope 和應用程式重新載入快取。<br/><br/>手動更新 schema、scope 或應用程式後執行此命令,讓更新立即生效並可供使用。|
|`tell restapi reload`|使用新設定重新啟動 Domino REST API。|

### 建立支援套件 {: #create-support-packages}

使用這些命令產生支援和診斷資料。

|命令|用途|
|:---|:---|
|`tell restapi support`|建立支援套件。|
|`tell restapi support -includensf`|建立支援套件,包括 `KeepConfig.nsf`。|
|`tell restapi support -includedumps`|建立支援套件,包括 Java Dump 檔案、活動 Java 堆的轉儲檔案和活動 JVM 的完整轉儲檔案。|
|`tell restapi support -includensf -includedumps`|建立支援套件,包括 `KeepConfig.nsf`、Java Dump 檔案、活動 Java 堆的轉儲檔案和活動 JVM 的完整轉儲檔案。|

這些命令有助於在排除問題時收集日誌和設定。

### 控制台診斷 {: #console-diagnostics}

需要更深入排除問題時,使用這些命令產生各種診斷轉儲。

|命令|用途|
|:---|:---|
|`tell restapi javadump`|將 Java Dump 檔案寫入資料目錄。該檔案包含有關 Java 虛擬機器 (JVM) 和活動執行緒狀態的人類可讀資訊,使開發人員和管理員能夠分析和排除 JVM 行為故障。|
|`tell restapi heapdump`|將活動 Java 堆的轉儲檔案寫入資料目錄。該檔案以 IBM 的 Portable Heap Dump (PHD) 格式編寫,包含有關 JVM 中所有活動物件的資訊。|
|`tell restapi systemdump`|將活動 JVM 的完整轉儲檔案寫入資料目錄。該檔案包含有關當前 Java 狀態的廣泛資訊。|

### JFR 效能分析命令 {: #jfr-profiling-commands}

使用這些命令啟動和停止 Java Flight Recorder (JFR) 效能分析,以及產生診斷轉儲。

!!! warning "重要"

    請僅在支援團隊建議時才執行這些控制台命令,因為這些命令是供診斷用途使用。

|命令|用途|
|:---|:---|
|`tell restapi jfr start`|開始 JFR 效能分析。|
|`tell restapi jfr stop`|停止 JFR 效能分析。|
|`tell restapi jfr dump`|寫入包含詳細 JFR 效能分析資訊的轉儲檔案。這些轉儲檔案可用於診斷、分析和排除 Java 應用程式與 JVM 的行為問題。|

## notes.ini 的 Domino REST API 設定 {: #domino-rest-api-settings-for-notesini}

### notes.ini 設定 {: #settings-for-notesini}

以下是可以在 `notes.ini` 中設定的設定。

| 設定 | 要求 | 描述 |
| :--- | :---- | :---- |
| `KeepInstallDir` | 必需 | Domino REST API 的安裝位置 |
| `KeepJavaHome` | 可選 | 使用與 {dominoBin}/jvm 中不同的 Java 二進位檔案 |
| `KeepManagementURL` | 可選 | Domino REST API 管理 URL,如果與 http://localhost:8889 不同 |
| `KeepNumAttachAttempts` | 可選 | 取得 Domino REST API 啟動狀態的嘗試次數(預設 10)。嘗試之間有 3 秒的間隔。 |
| `KeepLaunchWaitSecs` | 可選 | 執行 Java 命令之前等待的秒數(預設 0) |

### notes.ini 保留設定 {: #reserved-settings-for-notesini}

以下是保留設定,僅在支援團隊指示時使用。

| 設定 | 要求 | 描述 |
| :--- | :--- | :--- |
| `KeepLogConfigFile` | 可選 | 替代 [Log4j2](https://logging.apache.org/log4j/2.x/index.html) 設定檔的路徑 |
| `KeepCurlLogging` | 可選 | 預設 `false`,將 curl 命令列印到控制台 |
| `KeepAddinLogging` | 可選 | 預設 `false`,為 restapi 任務列印除錯語句 |
| `KeepJavaHeapInMB` | 可選 | 應分配給 Domino REST API 的堆記憶體量(以 MB 為單位)。 |

!!! danger "保持 `KeepManagementURL` 參數最新"

    當設定 REST API 以[直接使用 TLS](../../howto/production/httpsprod.md) 時,您需要將 `KeepManagementURL` 更新為使用 `https://` 和您的 TLS 憑證發給的網網域名稱稱。
