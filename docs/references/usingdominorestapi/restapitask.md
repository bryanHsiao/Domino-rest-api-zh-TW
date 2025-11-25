# Domino REST API 任務

在 Domino 伺服器上,可以在 Domino 伺服器控制台中使用 `load restapi` 載入 Domino REST API。

要在伺服器啟動時自動啟動 Domino REST API(您希望用於生產系統的操作模式),請將 `restapi` 新增到 `notes.ini` 條目 `ServerTasks` 的值中。

Domino REST API 的啟動由 `notes.ini` 金鑰 `KeepInstallDir` 控制,該金鑰由 Domino REST API 安裝程式設定。

<!-- prettier-ignore -->
!!! caution
    如果您已為 Domino REST API 配置了 `https`,請將 `notes.ini` 設定 `KeepManagementURL` 修改為 `https`。預設情況下,此設定為 `http://localhost:8889`。不這樣做將阻止 restapi 任務啟動。

## Domino REST API 任務命令

一旦在 Domino 控制台中載入 restapi 任務,您可以使用以下命令進行互動:

|命令|效果|
|:---|:---|
|`load restapi`|啟動 Domino REST API。|
|`tell restapi quit`|結束 Domino REST API。|
|`tell restapi reload`|使用新配置重新啟動。|
|`tell restapi [show] info`|顯示載入的元件。|
|`tell restapi [show] config`|顯示當前配置。</br></br>您可以將 JSON 指標參數與控制台命令一起新增,以顯示特定配置值而不是整個 JSON 配置。參數可以是 JSON 配置中的任何第一層 JSON 金鑰。</br></br>例如,執行 `tell restapi config oidc`,其中 `oidc` 是參數,僅顯示配置的 *oidc* 部分的有效配置。|
|`tell restapi [show] status`|顯示版本資訊和狀態。|
|`tell restapi refresh`|使用新配置重新整理 Domino REST API。<br/><br/> 發出此命令後,新的傳入請求將被阻止,返回 HTTP Error 503 回應。現有的請求佇列將被處理,一旦完成,新配置將生效,允許接受新請求。|
|`tell restapi idpstatus`|顯示配置的身份提供者的狀態。|
|`tell restapi support`|建立支援套件。|
|`tell restapi support -includensf`|建立支援套件,包括 `KeepConfig.nsf`。|
|`tell restapi support -includedumps`|建立支援套件,包括 Java Dump 檔案、活動 Java 堆的轉儲檔案和活動 JVM 的完整轉儲檔案。|
|`tell restapi support -includensf -includedumps`|建立支援套件,包括 `KeepConfig.nsf`、Java Dump 檔案、活動 Java 堆的轉儲檔案和活動 JVM 的完整轉儲檔案。|
|`tell restapi javadump`|將 Java Dump 檔案寫入資料目錄。該檔案包含有關 Java 虛擬機器 (JVM) 和活動執行緒狀態的人類可讀資訊,使開發人員和管理員能夠分析和排除 JVM 行為故障。|
|`tell restapi heapdump`|將活動 Java 堆的轉儲檔案寫入資料目錄。該檔案以 IBM 的 Portable Heap Dump (PHD) 格式編寫,包含有關 JVM 中所有活動物件的資訊。|
|`tell restapi systemdump`|將活動 JVM 的完整轉儲檔案寫入資料目錄。該檔案包含有關當前 Java 狀態的廣泛資訊。|

<!--|`tell restapi refresh cache [database] [application]`|Refreshes Domino REST API's database and application cache. Leave off optional parameters for both.|-->

## notes.ini 的 Domino REST API 設定

以下是可以在 notes.ini 中設定的設定

| 設定 | 要求 | 描述 |
| ----------------------- | ----------- | ------------------------------------------------------------------------------------------------- |
| `KeepInstallDir` | 必需 | Domino REST API 的安裝位置 |
| `KeepJavaHome` | 可選 | 使用與 {dominoBin}/jvm 中不同的 Java 二進位檔案 |
| `KeepManagementURL` | 可選 | Domino REST API 管理 URL,如果與 http://localhost:8889 不同 |
| `KeepNumAttachAttempts` | 可選 | 獲取 Domino REST API 啟動狀態的嘗試次數(預設 10)。嘗試之間有 3 秒的間隔。 |
| `KeepLaunchWaitSecs` | 可選 | 執行 java 命令之前等待的秒數(預設 0) |
| **保留** |             | 僅在支援指示時使用 |
| `KeepLogConfigFile` | 可選 | 替代 [Log4j2](https://logging.apache.org/log4j/2.x/index.html) 配置檔案的路徑 |
| `KeepCurlLogging` | 可選 | 預設 `false`,將 curl 命令列印到控制台 |
| `KeepAddinLogging` | 可選 | 預設 `false`,為 restapi 任務列印除錯語句 |
| `KeepJavaHeapInMB` | 可選 | 應分配給 Domino REST API 的堆記憶體量(以 MB 為單位)。 |


!!! danger "保持 KeepManagementURL 參數最新"

    當配置 REST API 以[直接使用 TLS](../../howto/production/httpsprod.md) 時,您需要將 `KeepManagementURL` 更新為使用 `https://` 和您的 TLS 憑證發給的網域名稱
