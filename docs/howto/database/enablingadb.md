# 啟用資料庫

Domino REST API 預設不會將任何資料庫公開給 HTTP(S)。為 REST 存取啟用資料庫首先需要一些配置:

![From DB to schema to scope](../../assets/images/KeepAPISteps.png)

1. **在要啟用的 NSF 資料庫中建立 Domino REST API Schema**。一個資料庫可以有一個或多個 Domino REST API schema 以滿足不同的存取需求。Domino REST API schema 作為 JSON 檔案儲存在資料庫的設計檔案資源中。

    ![Domino Designer with Domino REST API](../../assets/images/KeepSchemaFileResource1.png)

    ![Domino Designer with Domino REST API](../../assets/images/KeepSchemaFileResource2.png)

    大多數人將使用 [**Schema and Scope Management UI**](../../references/usingwebui/schemaui.md),也稱為 **Admin UI**,來修改 schema。這也可以透過 API 完成。

    勇敢的開發人員可以使用 Domino designer 來建立或更新 schema。如果您手動修改 schema,請確保重新整理 schema 快取,詳細資訊請參閱 [**Domino REST API task**](../../references/usingdominorestapi/restapitask.md#domino-rest-api-task-commands)。

2. **將 schema 連結到 scope** scope 配置儲存在 `KeepConfig.nsf` 資料庫中。`scope` 和 `schema` 的這種分離意味著多個 scope 可以連結到單個 schema。執行所有 CRUD 操作時使用 scope 名稱,它是查詢參數 `dataSource` 的值。您可以使用 API 或 Admin UI 建立 scope。

3. 可選 **建立 OAuth 應用程式** 當您使用 Domino REST API 作為您的 IdP 時,您可以建立一個或多個可以存取一個或多個已定義 scope 的 OAuth 應用程式。

## Domino REST API Schema

schema 定義了可以透過 Domino REST API 存取哪些視圖、資料夾、文件和代理程式。對文件的存取是透過存取其 `Form` 項目並使用該值來查找存取定義來控制的,在 Domino REST API 的術語中稱為 `Mode`,它定義了可讀取或可寫入的項目名稱和屬性。

由於確切的術語冗長,而且通俗地說通常不區分 document/item 和 form/field,簡短的版本是 *Domino REST API schema 控制對表單和欄位的存取*。

![From DB to schema to scope](../../assets/images/KeepSchemaToApp.png)

雖然 Admin UI 有助於從現有表單生成 Domino REST API schema,但在技術上不需要表單存在,除了在 Notes 客戶端中也能開啟 Notes 文件的可能性。建立這樣的 Schema 需要直接 post 到 API。

## Schema 元件

<!-- prettier-ignore -->
!!! tip 
    參考在您的伺服器上執行的 OpenAPI 規範。它是您部署的 Domino REST API 版本可用的 API 的完整參考指南。

高層級項目包含一些屬性以及可用的表單、視圖和代理程式的集合:

![High Level schema components](../../assets/images/SchemaTopLevel.png)

| 項目                       | 描述                                                                              |
| --------------------------- | ---------------------------------------------------------------------------------------- |
| **schemaName**              | 內部名稱,與 Domino 設計中的 JSON 檔案名稱相符                               |
| **description**             | 在 Admin UI 中可見                                                                       |
| **nsfPath**                 | 相對於資料目錄的 nsf 路徑                                                   |
| **iconName**                | UI 中使用的圖示名稱(固定集)。替代 `icon` 可以包含 Base64 svg |
| **isActive**                | API 現在可以使用嗎                                                                  |
| **requireRevisionToUpdate** | 防止覆蓋衝突的措施                                                   |
| **allowDecryption**         | 當使用者也有權限時,解密文件                                |
| **formulaEngine**           | domino(目前唯一選項)                                                             |
| **openAccess**              | true - 當使用者具有 $DATA scope 時允許存取,false: 需要確切的 scope                |
| **allowCode**               | 執行提供的外部程式碼                                                               |
| **dqlAccess**               | 允許 DQL 查詢                                                                        |
| **dqlFormula**              | 具有 @True/@False 結果的 Domino 公式,用於限制 DQL 查詢存取的使用              |
| **views**                   | 可用視圖的集合                                                            |
| **agents**                  | 可用代理程式的集合                                                           |
| **forms**                   | 可用表單的集合                                                            |
| **formAliases**             | 定義的別名以避免重複定義                                           |

### Views

描述名稱、別名(如果有)和視圖設計元素的 UNID 的項目陣列。
視圖將顯示包含的所有欄位。

![Schema component View](../../assets/images/SchemaView.png)

### Agents

可以從 REST 端點呼叫的代理程式名稱陣列。API 不會檢查代理程式是否適合單獨呼叫,確保這一點是開發人員的責任。

### Forms 和 Mode

form 陣列具有包含 2 個元素的 Form 項目:

- **formName**: 理想情況下是儲存在「`Form`」項目中的值。由 `formAliases` 元素提供的別名解析
- **formModes**: 表單的命名 schema,定義欄位和存取條件。表單需要至少一個 FormMode 才能在 Domino REST API 上使用文件。有三個具有特殊含義的模式名稱:
  - **default** : Domino REST API schema 中的第一個(也是最後一個)formMode
  - **odata** : 存取 Domino REST API 的 OData 端點時使用的模式
  - **dql** : 執行 DQL 查詢時使用的模式

![Schema component View](../../assets/images/SchemaFormMode.png)

| 項目               | 描述                                                                                                    |
| ------------------- | -------------------------------------------------------------------------------------------------------------- |
| modeName            | 小寫字母,用於 URL 定址                                                                      |
| fields              | 定義欄位屬性的 KeepFields 陣列(見下文)                                                      |
| readAccessFormula   | 需要計算為 @True/@False 的 Domino 公式,以確定此模式是否可用於讀取存取    |
| writeAccessFormula  | 需要計算為 @True/@False 的 Domino 公式,以確定此模式是否可用於寫入存取   |
| deleteAccessFormula | 需要計算為 @True/@False 的 Domino 公式,以確定此模式是否可用於刪除存取  |
| required            | 在建立或更新時必須提供的欄位名稱陣列。這裡遵循 JSON schema 規範 |

## 存取公式

存取公式的可用性遵循典型的 Notes 開發模式,其中操作根據公式條件(又稱 HideWhen 公式)呈現。通常,這些公式包括對使用者名稱、角色或群組成員資格以及項目值(如 `Status` 或 `Approver`)的引用

## Domino REST API Fields

我們遵循 [JSON schema](https://json-schema.org) 提出的想法,目的是在某個時間點支援那裡可用的大部分約束。

![Domino REST API Fields](../../assets/images/SchemaKeepFields.png)

| 項目       | 描述                                                        |
| ----------- | ------------------------------------------------------------------ |
| name        | 映射到項目名稱的欄位名稱                                    |
| type        | [JSON](https://www.json.org/json-en.html) 允許的類型     |
| items       | 當 type = `array` 時,包含陣列項目的 type/format 的項目      |
| format      | [JSON schema](https://json-schema.org) 中指定的資料格式 |
|             | 加上 Notes 特定的 `names`、`authors`、`readers`  |
| readyOnly\* | 欄位值可以讀取,但不能寫入                           |
| writeOnly\* | 欄位值可以寫入,但不能讀取                           |
|             | \* 一次只能將一個設定為 true                              |
| fieldGroup  | 允許將一組多值分組為記錄                 |

## FieldGroups

典型的 Notes 結構是包含一組多值欄位的文件,其中具有相同索引位置的值形成記錄。在 REST API 上,這是一個奇怪的結構。文件可能會像這樣返回:

![Domino REST API Fields](../../assets/images/SampleJsonNoFieldGroup.png)

<!-- source of SampleJsonNoFieldGroup.png in PlantUML
@startjson
!theme plain
{
   "Customer":"Peter Pan",
   "Location":"Neverland",
   "Name": ["Nibs","Tootles","Curly"],
   "age": ["34","12","7"],
   "fruit": ["Banana","Apple","Banana"]
}
@endjson
-->

透過將欄位 `Name`、`age` 和 `fruit` 指定 **fieldGroup** `LostBoys`,Domino REST API 會將它們呈現為 JSON 物件中的記錄。我們選擇物件以簡化處理和定址,因為陣列可能無法保證順序。結果如下所示:

![Domino REST API Fields](../../assets/images/SampleJsonFieldGroup.png)

<!-- source of SampleJsonFieldGroup.png in PlantUML
@startjson
!theme plain
{
   "Customer":"Peter Pan",
   "Location":"Neverland",
   "LostBoys": 
      {"0": {
         "Name": "Nibs",
         "Age": "34",
         "Fruit": "Banana"
     }, 
     "1": {"Name": "Tootles",
         "Age": "12",
         "Fruit": "Apple"},
     "2": {"Name": "Curly",
         "Age": "7",
         "Fruit": "Banana"}}
}
@endjson
-->

### Form aliases

form aliases 物件允許指定 form 項目中的其他值以映射到 schema 中的 form 配置。Admin UI 將使用從資料庫設計中提取的 form alias 資訊,但 API 不受這些設定的約束

### 範例 Schema

[![Domino REST API Fields](../../assets/images/SchemaComplete.png)](../../assets/images/SchemaComplete.png)

## 透過 Schema 和 Scope 啟用資料庫

按照教學中的說明了解如何使用 [Admin UI](../../tutorial/adminui.md) 或 [Postman 或 curl](../../tutorial/postmancurl.md) 執行此操作。

值得注意的是,您可以使用 Admin UI 執行的所有操作也可以使用 Postman、curl 或任何類似工具來完成。
以下是執行資料庫和應用程式管理的其他操作的一些範例,例如新增資料庫、列出視圖、代理程式和表單,以及列出和新增應用程式。

一組 API 請求稱為集合。每個集合可能有子資料夾和多個請求。請求 URL 或端點用於識別 API 將與之通訊的連結。

<!-- prettier-ignore -->
!!! note
    以下範例需要 `bearer` 令牌,該令牌在 `/api/v1/auth` api 的回應中返回。將以下範例中的 `$Bearer` 替換為該 `bearer` 令牌。

### 新增資料庫 schema

要新增資料庫 schema,請執行以下命令。從 OpenAPI 規範文件中找到適用的請求 URL。為 `POST` 請求提供主體。

![Add database](../../assets/images/adddatabaseschema.png)

???note "cURL 程式碼片段"
    ```bash
    curl --location --request POST 'localhost:8880/api/setup-v1/schema?nsfPath=Demo.nsf&configName=demo' \
    --header 'Authorization: Bearer $Bearer' \
    --header 'Content-Type: application/json' \
    --data-raw '
    {
        "apiName": "demo",
        "name": "demo",
        "description": "Demo database",
        "nsfPath": "Demo.nsf",
        "icon": "Base64 stuff, preferably SVG",
        "iconName": "mountain",
        "isActive": true,
        "requireRevisionToUpdate": false,
        "formulaEngine": "domino",
        "openAccess": true,
        "allowCode": true,
        "dqlAccess": true,
        "dqlFormula": {
            "formulaType": "domino",
            "formula": "@True"
        },
        "views": [
            {
                "name": "Customers",
                "alias": [
                    "Customers"
                ],
                "unid": "86C72C1BF64B6DF04825847100373215"
            },
            {
                "name": "MarketingInfo",
                "alias": [
                    "MarketingInfo"
                ],
                "unid": "10EA9EC66EA748BC4825851100420810"
            },
            {
                "name": "ChineseCustomers",
                "alias": [
                    "ChineseCustomers"
                ],
                "unid": "3FE5CD63E179F21600258680006DB25B"
            },
            {
                "name": "($All)",
                "alias": [
                    "($All)"
                ],
                "unid": "0E35D520A1EBBB5B48258435003E8284"
            },
            {
                "name": "Samples",
                "alias": [
                    "Samples"
                ],
                "unid": "5318911D496571410025860D00544B17"
            }
        ],
        "forms": [
            {
                "formName": "Customer",
                "formModes": [
                    {
                        "modeName": "default",
                        "fields": [
                            {
                                "name": "Form",
                                "type": "string",
                                "readOnly": true,
                                "fieldGroup" : "thing",
                                "multivalue" : true
                            },
                            {
                                "name": "Pet",
                                "type": "string"
                            },
                            {
                                "name": "color",
                                "type": "string"
                            },
                            {
                                "name": "email",
                                "type": "string"
                            },
                            {
                                "name": "employee_count",
                                "type": "integer"
                            },
                            {
                                "name": "first_name",
                                "type": "string"
                            },
                            {
                                "name": "last_name",
                                "type": "string"
                            },
                            {
                                "name": "hobbies",
                                "type": "array",
                                "items": {
                                    "type": "string"
                                }
                            },
                            {
                                "name": "Owner",
                                "type": "string",
                                "format": "authors"
                            },
                            {
                                "name": "Body",
                                "type": "object",
                                "format": "richtext"
                            }
                        ],
                        "required": [
                            "Form",
                            "email",
                            "first_name"
                        ],
                        "readAccessFormula": {
                            "formulaType": "domino",
                            "formula": "@True"
                        },
                        "writeAccessFormula": {
                            "formulaType": "domino",
                            "formula": "@True"
                        },
                        "deleteAccessFormula": {
                            "formulaType": "domino",
                            "formula": "@False"
                        },
                        "computeWithForm": false
                    },
                    {
                        "modeName": "dql",
                        "fields": [
                            {
                                "name": "Form",
                                "type": "string",
                                "readOnly": true
                            },
                            {
                                "name": "Pet",
                                "type": "string"
                            },
                            {
                                "name": "color",
                                "type": "string"
                            },
                            {
                                "name": "email",
                                "type": "string"
                            },
                            {
                                "name": "first_name",
                                "type": "string"
                            },
                            {
                                "name": "last_name",
                                "type": "string"
                            },
                            {
                                "name": "hobbies",
                                "type": "array",
                                "items": {
                                    "type": "string"
                                }
                            }
                        ],
                        "required": [
                            "Form",
                            "email",
                            "first_name"
                        ],
                        "readAccessFormula": {
                            "formulaType": "domino",
                            "formula": "@True"
                        },
                        "writeAccessFormula": {
                            "formulaType": "domino",
                            "formula": "@True"
                        },
                        "deleteAccessFormula": {
                            "formulaType": "domino",
                            "formula": "@False"
                        },
                        "computeWithForm": false
                    }
                ]
            },
            {
                "formName": "Marketing",
                "formModes": [
                    {
                        "modeName": "default",
                        "fields": [
                            {
                                "name": "Form",
                                "type": "string",
                                "readOnly": true
                            },
                            {
                                "name": "Assets",
                                "type": "string"
                            },
                            {
                                "name": "Country",
                                "type": "string"
                            },
                            {
                                "name": "FullName",
                                "type": "string"
                            },
                            {
                                "name": "Industry",
                                "type": "string"
                            },
                            {
                                "name": "Newsletter",
                                "type": "string"
                            },
                            {
                                "name": "email",
                                "type": "string"
                            },
                            {
                                "name": "gender",
                                "type": "string",
                                "writeOnly": true
                            }
                        ],
                        "readAccessFormula": {
                            "formulaType": "domino",
                            "formula": "@True"
                        },
                        "writeAccessFormula": {
                            "formulaType": "domino",
                            "formula": "@True"
                        },
                        "deleteAccessFormula": {
                            "formulaType": "domino",
                            "formula": "@False"
                        },
                        "computeWithForm": false
                    }
                ]
            },
            {
                "formName": "SampleForm",
                "formModes": [
                    {
                        "modeName": "default",
                        "fields": [
                            {
                                "name": "Color",
                                "type": "string"
                            },
                            {
                                "name": "Form",
                                "type": "string"
                            },
                            {
                                "name": "Shape",
                                "type": "string"
                            },
                            {
                                "name": "Taste",
                                "type": "string"
                            }
                        ],
                        "readAccessFormula": {
                            "formulaType": "domino",
                            "formula": "@True"
                        },
                        "writeAccessFormula": {
                            "formulaType": "domino",
                            "formula": "@True"
                        },
                        "deleteAccessFormula": {
                            "formulaType": "domino",
                            "formula": "@False"
                        },
                        "computeWithForm": false
                    },
                    {
                        "modeName": "odata",
                        "fields": [
                            {
                                "name": "Color",
                                "type": "string"
                            },
                            {
                                "name": "Form",
                                "type": "string"
                            },
                            {
                                "name": "Shape",
                                "type": "string"
                            },
                            {
                                "name": "Taste",
                                "type": "string"
                            }
                        ],
                        "readAccessFormula": {
                            "formulaType": "domino",
                            "formula": "@True"
                        },
                        "writeAccessFormula": {
                            "formulaType": "domino",
                            "formula": "@True"
                        },
                        "deleteAccessFormula": {
                            "formulaType": "domino",
                            "formula": "@False"
                        },
                        "computeWithForm": false
                    }
                ]
            }
        ],
        "formAliases": {
            "Entry": "Entry",
            "SampleEntry": "SampleEntry",
            "Customer": "Customer"
        }
    }
    '
    ```

### 新增資料庫 scope

要新增資料庫 scope,請執行以下命令。從 OpenAPI 規範文件中找到適用的請求 URL。為 `POST` 請求提供主體。

![Adddatabase](../../assets/images/adddatabasescope.png)

???note "cURL 程式碼片段"
    ```bash
    curl --location --request POST 'localhost:8880/api/setup-v1/admin/scope' \
    --header 'Authorization: Bearer $Bearer' \
    --header 'Content-Type: application/json' \
    --data-raw '{
        "apiName": "demo",
        "schemaName": "demo",
        "nsfPath": "Demo.nsf",
        "isActive": true
    }
    '
    ```

### 列出可用視圖

要列出透過此 scope 可用的視圖,請執行以下命令。從 OpenAPI 規範文件中找到適用的請求 URL。執行。對於 `GET` 請求,不需要主體。

![ListViews](../../assets/images/listviews.png)


???note "cURL 程式碼片段"
    ```bash
    curl --location --request GET 'localhost:8880/api/v1/lists?dataSource=demo' \
    --header 'Authorization: Bearer $Bearer' \
    --header 'Accept: application/json'
    ```

### 從 Customers 視圖檢索文件

從 OpenAPI 規範文件中找到適用的請求 URL。執行。對於 `GET` 請求,不需要主體。

![RetrieveView](../../assets/images/retrieveview.png)

???note "cURL 程式碼片段"
    ```bash
    curl --location -g --request GET 'localhost:8880/api/v1/lists/Customers?dataSource=demo' \
    --header 'Authorization: Bearer $Bearer' \
    --header 'Content-Type: application/json' \
    --data-raw ''
    ```

### 列出可用代理程式

要列出代理程式,請執行以下命令。從 OpenAPI 規範文件中找到適用的請求 URL。執行。對於 `GET` 請求,不需要主體。

![ListAgents](../../assets/images/listagents.png)

???note "cURL 程式碼片段"
    ```bash
    curl --location --request GET 'localhost:8880/api/setup-v1/design/agents?dataSource=demo' \
    --header 'Authorization: Bearer $Bearer '
    ```

### 列出可用表單

要列出透過此 scope 可用的表單,請執行以下命令。從 OpenAPI 規範文件中找到適用的請求 URL。執行。對於 `GET` 請求,不需要主體。

![ListForms](../../assets/images/ListForms.png)

???note "cURL 程式碼片段"
    ```bash
    curl --location --request GET 'localhost:8880/api/setup-v1/design/forms?dataSource=demo' \
    --header 'Authorization: Bearer $Bearer '
    ```

### 建立文件

從 OpenAPI 規範文件中找到適用的請求 URL。在 Postman 中,為 `POST` 請求包含 JSON 格式的請求主體。

![Create document](../../assets/images/CreateDocument.png)

???note "cURL 程式碼片段"
    ```bash
    curl --location --request POST 'localhost:8880/api/v1/document?dataSource=demo' \
    --header 'Authorization: Bearer $Bearer' \
    --header 'Content-Type: application/json' \
    --data-raw '{
        "first_name": "Madison",
        "last_name": "Branthwaite",
        "email": "mbranthwaite0@nba.com",
        "Color": "Puce",
        "Pet": "Black-capped chickadee",
        "Form": "Customer"
    }'
    ```

### 檢索文件

從 OpenAPI 規範文件中找到適用的請求 URL。執行。對於 `GET` 請求,不需要主體。

<!-- prettier-ignore -->
!!! tip "文件 UniversalID (unid)"
    此 API 需要文件的 UniversalID (`unid`)。`unid` 在 API 的回應中返回,例如建立文件(來自前面的範例)以及從視圖檢索的文件清單(也來自前面的範例)。

![RetrieveDoc](../../assets/images/retrievedoc.png)

<!-- prettier-ignore -->
!!! tip "Postman 變數"
    在上圖中,`{{UNID_0}}` 是一個 Postman 環境變數,如果您執行了 `Create Document` Postman 測試,它會自動建立。這是我們提供的 Postman 集合中內建的功能。
    如果您不使用 Postman,請將其替換為您想要檢索的文件的 `unid`。

???note "cURL 程式碼片段"
    ```bash
    curl --location -g --request GET 'localhost:8880/api/v1/document/$Unid/default?db=demo' \
    --header 'Authorization: Bearer $Bearer' \
    --header 'Content-Type: application/json' \
    --data-raw ''
    ```

### 列出可用應用程式

要列出可用的應用程式,請執行以下命令。從 OpenAPI 規範文件中找到適用的請求 URL。執行。對於 `GET` 請求,不需要主體。

![ListApplications](../../assets/images/ListApplications.png)

???note "cURL 程式碼片段"
    ```bash
    curl --location --request GET 'localhost:8880/api/setup-v1/admin/applications/all' \
    --header 'Authorization: Bearer $Bearer ' \
    --header 'Content-Type: application/json' \
    --data-raw '{
       "appName": "My Second Application",
       "databasesRequested": [
         "keepconfig",
         "demo"
        ]
    }'
    ```

### 新增應用程式

要新增應用程式,請執行以下命令。從 OpenAPI 規範文件中找到適用的請求 URL。為 Post 請求提供主體。

![AddApplicationPostman](../../assets/images/createapplication.PNG)

???note "cURL 程式碼片段"
    ```bash
    curl --location --request POST 'localhost:8880/api/setup-v1/admin/application' \
    --header 'Authorization: Bearer $Bearer ' \
    --header 'Content-Type: application/json' \
    --data-raw '{
      "client_name": "My App",
      "client_uri": "https://www.projectcastle.io/coolapp",
      "contacts": [
        "admin@projectcastle.io"
      ],
      "description": "Super cool demo App",
      "logo_uri": "https://www.projectcastle.io/castle.jpg",
      "redirect_uris": [
        "http://localhost/callback",
        "https://domino.projectcastle.io/identity",
        "https://www.projectcastle.io/oauth"
      ],
      "scope": "demo $DECRYPT",
      "status": "isActive"
    }'
    ```

