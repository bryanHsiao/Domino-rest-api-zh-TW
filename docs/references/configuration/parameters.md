# 配置參數

本主題詳細說明了可用的廣泛配置參數範圍,以及一組環境參數。了解這些參數及其用法對於自訂、保護和優化 Domino REST API 至關重要。

<!--The configuration is assembled from JSON files and a few selected environment parameters.-->環境參數被使用是因為它們是在虛擬環境(如 Docker、IBM Cloud 和 Kubernetes)中配置實例的常見且方便的方法。

Domino REST API 附帶儲存在內部檔案 `config.json` 和 `security.json` 中的預設設定。**這些檔案不受使用者修改**。

要變更配置參數,您可以設定環境參數或在 `keepconfig.d` 目錄中建立 JSON 檔案。有關詳細說明,請參閱[修改 Domino REST API 的配置](../../howto/install/configparam.md)。

!!! warning

    參數區分大小寫。

<!--
The configuration is assembled from JSON files and a few selected environment parameters. We use those environment parameters because they're a commonly used way to configure instances in virtual environments such as Docker, IBM Cloud, and Kubernetes.

The Domino REST API ships with default settings in internal files `config.json` and `security.json`. **These are internal files and not subject to user modifications**.

!!! warning "CaSe SeNsItIvE"

    Parameters are **case sensitive**

To alter a parameter, either set an environment parameter, if one exists (there aren't that many) or create a JSON file in `keepconfig.d` by following the the steps in [Modify configuration of Domino REST API](../howto/install/configparam.md).
-->
## 環境

--8<-- "environmentparam.md"

## JSON 檔案中的參數

配置可以具有以下頂層屬性。這些屬性區分大小寫。

| 屬性                     | 類型                                              | 描述                                                                                                                                                                                                             |
| :----------------------- | :------------------------------------------------ | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| HOST                     | String                                            | 要綁定的主機名稱或 IP 位址,預設未設定                                                                                                                                                                                   |
| MANAGEMENTPORT           | int (0 to 65353)                                  | (預設 8889) 有關執行時的命令,例如配置和關閉,應僅向管理網路工作站公開。                                                                                 |
| METRICSPORT              | int (0 to 65353)                                  | (預設 8890) Prometheus 指標的端口。                                                                                                                                                                             |
| Firehoseport             | int (0 to 65353)                                  | (預設 42424) Firehose 成功將資料傳遞到自訂 HTTP 端點的端口。                                                                                                                                |
| PORT                     | int (0 to 65353)                                  | (預設 8880) 常規 API 存取的端口。                                                                                                                                                                                         |
| prometheusMetrics        | [prometheusParameters](#prometheus-parameters)    | 從 vert.x 傳遞給 Prometheus 任務的參數。                                                                                                                                                             |
| versions                 | [versionParameters](#version-parameters)          | 要載入的 OpenAPI 定義檔案列表。                                                                                                                                                                           |
| verticles                | [verticlesParameters](#restapi-verticle)          | 要載入的 verticle。                                                                                                                                                                                                  |
| vertx                    | [vertxParameters](#vertx-parameters)              | 傳遞給 vert.x 啟動的參數,詳細資訊請參閱 [vert.x 文件](https://vertx.io/docs/apidocs/io/vertx/core/VertxOptions.html)。                                                                   |
| ServerDirectDBAccess     | Boolean                                           | 設定為 `true` 以允許伺服器的直接資料庫存取。                                                                                                                                                               |
| createKeepDBfromTemplate | Boolean                                           | 設定為 `true` 以允許從範本建立 Domino REST API 資料庫。                                                                                                                                                   |
| useJnxDesigns            | Boolean                                           | 設定為 `false` 以停止使用 Jnx 設計。                                                                                                                                                                          |
| AllowJwtMail             | Boolean                                           | 設定為 `true` 以允許透過 JWT 權杖發送電子郵件。                                                                                                                                                                                |
| AllowLocalMailFile       | Boolean                                           | 設定為 `true` 以允許本地郵件檔案                                                                                                                                                                                  |
| ⁠showDeprecatedEndpoints | Boolean                                           | True 以允許存取已棄用的端點 / API                                                                                                                                                                                     |
| ⁠showPreviewFeatures     | Boolean                                           | True 以允許預覽存取新功能、端點或 API                                                                                                                                                                        |
| bodyHandler              | [bodyHandler parameters](#bodyhandler-parameters) | 處理 HTTP 檔案上傳並用於限制主體大小                                                                                                                                                                  |
| webAuthnActive           | Boolean                                           | 設定為 `true` 以啟用 WebAuthn。                                                                                                                                                                          |
| jwt                      | [JWT parameters](#jwt-parameters)                 | 用於啟用 Domino REST API 接受來自外部提供者的 JWT 權杖的參數                                                                                                                                    |
| LandingPageRedirect      | String                                            | 適用於偏好不同於平鋪登陸頁面佈局的使用者的替代登陸頁面。確保提供的 URL 有效且完整。                                                                            |
| TokenCookie              | Boolean                                           | (預設 `false`) 設定為 `true` 以允許 Domino REST API 將 JWT 作為名為 `KeepToken` 的 cookie 發送回來。cookie 到期時間與 JWT 到期時間相同。呼叫登出時立即到期。                   |
| AdminUIKeepLogin         | Boolean                                           | (預設 `true`) 如果設定為 `true`,在 Admin UI 登入頁面中顯示使用者名稱和密碼登入。如果此項和 `AdminUIOIDCLogin` 都設定為 `false`,Admin UI 登入頁面的行為就像此項設定為 `true`。 |
| AdminUIOIDCLogin         | Boolean                                           | (預設 `true`) 如果設定為 `true`,在 Admin UI 登入頁面中顯示 IdP 登入。                                                                                                                                  |
| WopiSessionSeconds       | int                                               | WOPI 會話持續時間(秒)。預設為 `36000`(10 小時)。                                                                                                                                                                     |
| WebdavSessionSeconds     | int                                               | Webdav 會話持續時間(秒)。預設為 `300`(5 分鐘)。                                                                                                                                                                    |
| WopiLockSeconds          | int                                               | WOPI 鎖定持續時間(秒)。應小於或等於 `WopiSessionSeconds`。預設為 `1800`(15 分鐘)。                                                                                                              |
| WebdavLockSeconds        | int                                               | Webdav 鎖定持續時間(秒)。應小於或等於 `WebdavSessionSeconds`。預設為 `300`(5 分鐘)。                                                                                                            |

## 背壓處理參數

這些參數控制對 Domino 的請求流,以塑造可接受的負載

| 屬性                      | 類型 | 描述                                                                  |
| :------------------------ | :--- | :--------------------------------------------------------------------------- |
| concurrentRequestMaxCount | int  | 可以同時向 Domino 核心開啟多少個請求 `-1` = 無限制 |
| concurrentRequestDelay    | int  | 重試操作的毫秒數(預設 = `42`)               |
| concurrentRequestRetries  | int  | 拒絕請求之前的重試次數(預設 = `100`)               |

## Prometheus 參數

| 屬性             | 類型    | 描述                        |
| :--------------- | :------ | :--------------------------------- |
| Endpoint         | String  | 指標的路由路徑。             |
| enabled          | Boolean | true 以啟用指標收集。 |
| publishQuantiles | Boolean | true 以發布分位數。         |

## 版本參數

版本具有帶有兩個參數的命名條目列表:

| 屬性                 | 類型    | 描述                                                                                                                                                                       |
| :------------------- | :------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| path                 | String  | [`getResourceAsStream`](https://docs.oracle.com/javase/8/docs/api/java/lang/Class.html#getResourceAsStream-java.lang.String-) 用於載入 OpenAPI 規範檔案的路徑。 |
| active               | Boolean | 是否載入規範。                                                                                                                                                       |
| disabledOperationIds | Array   | 接收 API 架構中端點或多個端點的 `operationID` 作為值,以使這些端點不可用                                                              |

條目的名稱必須與 [RestAPI verticle](#restapi-verticle) 的版本中使用的名稱相符。

## Vert.x 參數

| 屬性     | 類型                                     | 描述                   |
| :------- | :--------------------------------------- | :---------------------------- |
| metric   | [metricsParameters](#metrics-parameters) | vert.x 指標的參數。 |

### 指標參數
<!--
Here is a JSON representation of the resource:

```json
{
  "enabled": true,
  "jvmMetricsEnabled": true
}
```
-->
| 屬性                      | 類型             | 描述                                                                                                                                                                                        |
| :------------------------ | :--------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| disabledMetricsCategories | Array of Strings | 在 [MetricsDomain Java 類別](https://github.com/vert-x3/vertx-micrometer-metrics/blob/master/src/main/java/io/vertx/micrometer/MetricsDomain.java)中指定,例如 `vertx.http.server` |
| enabled                   | Boolean          | 是否在 Vert.x 實例上啟用指標。                                                                                                                                                                |
| jvmMetricsEnabled         | Boolean          | 是否收集 JVM 指標。                                                                                                                                                                 |
| labels                    | Array of Strings | 要啟用/停用的標籤列表。                                                                                                                                                                |
| labelMatches              | Array of Match   | 標籤匹配規則列表。                                                                                                                                                                  |
| registryName              | String           | 指標註冊表的名稱,以便建立新註冊表並與此名稱關聯。留空表示預設。                                                                           |

## Verticle 參數

Verticle 為特定標籤定義單獨的工作單元。對於 Rest API verticle,請參閱[下文](#restapi-verticle)。其餘的具有一組標準參數:

| 屬性           | 類型    | 描述                                                                                                                                                                                                                                                                                                                      |
| :------------- | :------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| active         | Boolean | 是否載入此 verticle。這可用於限制可用操作。例如,在面向外部的伺服器上,將除 [`basis`](https://redocly.github.io/redoc/?url=https://opensource.hcltechsw.com/Domino-rest-api/assets/downloads/openapi.basis.json) API 之外的所有 API 設定為 false                                       |
| className      | String  | 用於 verticle 的類別。通常這是 `com.hcl.domino.keep.verticles.DominoDefaultVerticle`,除非您需要擴展該類別。                                                                                                                                                                                    |
| tags           | Object  | 從 OpenAPI 規範分配給此 verticle 的標籤以及用於查找 NSFHandler 的套件。                                                                                                                                                                                                           |
| instances      | int     | 僅與 RestAPI verticle 相關,載入每個使用執行緒池的多個實例。您需要了解可用核心數和可擴展性,請參閱 [Vert.x 文件](https://vertx.io/docs/vertx-core/java/#_specifying_number_of_verticle_instances)。                                           |
| threadPoolName | String  | 當 verticle 應該為 `executeBlocking` 操作(即對 Domino C API 的所有呼叫)使用專用池時,執行緒池的名稱。預設情況下,它分配 10 個執行緒,但這可以用 `threadPoolSize` 覆寫。不要讓多個 verticle 使用相同的 `threadPoolName`,不支援共享。 |
| threads        | int     | 僅用於具有特定 `threadPoolName` 的工作執行緒。預設為 10,但可以覆寫。                                                                                                                                                                                                   |
| worker         | Boolean | 使其成為 [worker verticle](https://medium.com/@levon_t/java-vert-x-starter-guide-part-2-worker-verticles-c49866df44ab)。Worker verticle 在自己的事件循環執行緒上執行,從預配置的 20 個執行緒池中提取。用於重型 verticle。                                                                 |
| threadTimeout  | long    | 預設為 2。[`executeBlocking`](https://vertx.io/docs/vertx-core/java/#blocking_code) 逾時的分鐘數。僅在指定 `threadPoolName` 時有效。                                                                                                                                              |

以下是具有其他參數的 verticle 類型:

### AsyncAgentScheduler verticle

這是用於執行非同步代理程式的 verticle - 在有效負載中將 `async` 設定為 `true` 的 `/run/agent` 呼叫。在 Notes 客戶端中,您可以查看 `KeepAgents.nsf` 以了解正在執行或已執行的非同步代理程式。此 verticle 的屬性包括[上述](#verticle-parameters),以及這些:

| 屬性                           | 類型 | 描述                                                                                                        |
| :----------------------------- | :--- | :----------------------------------------------------------------------------------------------------------------- |
| agentDefaultMaxDurationSeconds | int  | 非同步代理程式的逾時時間(秒)。值為 -1 允許所有代理程式執行完成而不逾時。 |
| logFrequencyMs                 | int  | 將執行中的非同步代理程式的訊息記錄到控制台的頻率。                                                  |

### RestAPI verticle

這是用於管理 WebHandler 的 verticle。`worker`、`threadPoolName`、`threadPoolSize`、`className` 和 `active` 參數與其他 verticle 相同。此 verticle 還有一個 `versions` 參數。這映射到頂層 `versions` 參數,並具有以下屬性:

| 屬性            | 類型   | 描述                                                                                                                                                                                                                                                                        |
| :-------------- | :----- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| defaultClass    | String | 如果未定義類別,則用於 WebHandler 的類別。`com.hcl.domino.keep.handlers.v1.DefaultJsonHandler` 處理任何經過身份驗證的端點,該端點不接收主體或接收 ContentType 為 `application/json` 的主體,並以 ContentType 為 `application/json` 回應。 |
| defaultDatabase | String | 如果沒有傳遞 "db" 的查詢參數,則使用的 Domino REST API 資料庫。                                                                                                                                                                                                    |
| package         | String | 用於查找此版本的 WebHandler 的套件。                                                                                                                                                                                                                         |
| route           | String | 此規範的所有 OpenAPI 端點的 URL 路徑。                                                                                                                                                                                                                  |

<!--
| filesBodyLimit  | int    | Maximum size of the body if including files. |
| jsonBodyLimit   | int    | Maximum size of the request body as JSON.|
-->

## BodyHandler 參數

| 屬性             | 類型   | 描述                                                                    |
| :--------------- | :----- | :----------------------------------------------------------------------------- |
| uploadsDirectory | String | 設定要使用的上傳目錄。預設值為 `keep-file-uploads.d`      |
| bodyLimit        | int    | 設定最大主體大小(位元組)。將值設定為 `-1` 表示無限制。 |

## JWT 參數

| 屬性            | 類型                                                | 描述                                                                                                                                                                                                   |
| :-------------- | :-------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| active          | Boolean                                             | 設定為 `true` 以載入 JWT                                                                                                                                                                                 |
| providerURL     | String                                              | 外部 JWT 提供者端點的基本或完整 URI                                                                                                                                                                                 |
| algorithm / alg | String                                              | 正在使用的簽名演算法                                                                                                                                                                                  |
| kid             | String                                              | 代表 _key ID_,是一個提示,指示使用哪個金鑰來保護 JWS。                                                                                                                            |
| keyFile         | String                                              | JWT 公鑰的路徑                                                                                                                                                                                    |
| iss             | String                                              | 識別發出 JWT 的主體。該值是包含字串或 URI 值的區分大小寫的字串。                                                                                          |
| aud             | String                                              | 識別 JWT 的預期接收者。將 Microsoft Entra ID(以前稱為 Azure Active Directory)配置為 IdP 時,此參數的值是您配置的應用程式 ID URI。 |
| adminui         | [JWT Admin UI parameters](#jwt-admin-ui-parameters) | 用於啟用此外部 IdP 用於 Admin UI 登入的參數。                                                                                                                                          |
| ofba            | [JWT OFBA parameters](#jwt-ofba-parameters)         | 用於啟用此外部 IdP 用於 OFBA 的參數。                                                                                                                                                    |

## JWT Admin UI 參數

| 屬性               | 類型    | 描述                                                                                                                  |
| ------------------ | ------- | ---------------------------------------------------------------------------------------------------------------------------- |
| active             | Boolean | 設定為 `true` 以啟用在 Admin UI 登入中使用外部 IdP。                                                           |
| client_id          | String  | 用於 Admin UI 登入的外部 IdP 客戶端 ID,預設為 `keepadminui`。                                                 |
| application_id_uri | String  | 可選屬性。當外部 IdP 是 **Microsoft Entra ID(以前稱為 Azure Active Directory)** 時需要。以 `/` 結尾。 |

## JWT OFBA 參數

| 屬性               | 類型    | 描述                                                                                                                  |
| ------------------ | ------- | ---------------------------------------------------------------------------------------------------------------------------- |
| active             | Boolean | 設定為 `true` 以啟用在 OFBA 中使用外部 IdP。                                                                     |
| client_id          | String  | 用於 OFBA 的外部 IdP 客戶端 ID,預設為 `keepofba`。                                                              |
| application_id_uri | String  | 可選屬性。當外部 IdP 是 **Microsoft Entra ID(以前稱為 Azure Active Directory)** 時需要。以 `/` 結尾。 |

## 其他資訊

### 命名元素與陣列

所有配置條目都是**命名**條目而不是陣列,因為命名條目可以在配置中合併,而陣列只能被覆寫。

### 停用條目

Jar 中的 `config.json` 具有 `setup` API 的條目,如下所示:

```json
    "versions": {
    "setup": {
            "path": "/schema/openapi.setup.json",
            "active": true
        }
    }
```

當您在 `config.d` 目錄中提供自己的 `some.json` 時:

```json
    "versions": {
    "setup": {
            "active": false
        }
    }
```

Domino REST API 可用的結果配置為:

```json
    "versions": {
    "setup": {
            "path": "/schema/openapi.setup.json",
            "active": false
        }
    }
```

總之,`setup` API 未載入。這是在不必更新 Jar 的情況下停用預設元件的機制。

### 覆寫值

所有值都可以透過位於 Notes/Domino 資料目錄中的 `keepconfig.d` 中的條目[覆寫](https://vertx.io/docs/vertx-config/java/#_overloading_rules)。如果此目錄不存在,請建立它。結構需要與預設檔案中的相同,但只需要您要變更的條目。

### 使排除的資料庫檔案和目錄可用

要了解更多資訊,請參閱[啟用排除的資料庫檔案和目錄](../../howto/database/excludeddb.md)。

<!--
`config.json` includes the following JSON object that defines the excluded NSF files and directories.

```json
"nsfExclusions": {
    "mail/": true,
    "KeepConfig.nsf": true,
    "KeepConfig.ntf": true,
    "KeepAgents.nsf": true,
    "KeepAgents.ntf": true,
    "KeepOAuth.ntf": true,
    "oauth.nsf": true,
    "names.nsf": true,
    "*.ntf": true,
    "help/": true,
    "as_": true,
    "MJ": true,
    "domino/": true
   }
```

To make an NSF file or directory, defined in the JSON object, available in the list of databases available when you define a schema in the **Admin UI**, see [Enable excluded database files and directories](../../howto/database/excludeddb.md).
-->