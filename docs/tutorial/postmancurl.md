# 使用 Postman 和 curl

本教學示範如何使用 Postman 和 curl 來使用 Domino REST API。請按照以下步驟操作：

- [下載](../references/downloads.md#demonsf) 資料庫 `Demo.nsf`。
- [下載](../references/downloads.md#postman) 並使用 Postman 集合 (collection) 和環境 (environment)。

!!! note

    您必須在工作站上安裝 Postman 和 curl。更多資訊，請參閱 [使用者工具](../references/usertools.md)。

## 準備資料庫存取 {: #prepare-database-access}

- 從 [資源](../references/downloads.md) 下載 `Demo.nsf` 並將其儲存在 Notes data 目錄中。

## 登入 {: #login}

=== "Postman"

    1. 啟動 Postman 並匯入您下載的 Postman 集合和環境。
    2. 點擊 **Environments** 並選擇 `Domino REST API` 以開啟 Domino REST API 環境。
    3. 在您的 Postman 環境中找到並設定 `AdminName` 和 `AdminPassword` 初始值變數為您的使用者名稱和密碼。
    4. 您可能還需要更新 `HOST`、`SETUPHOST`、`ADMINHOST` 和 `METRICSADMINHOST` 為您的 Domino 伺服器的正確 URL。如果您使用的是 Notes 用戶端，預設值 `localhost` 應該可以。
    5. 點擊 **Save**。
    6. 前往 **Collections** 並展開 `Domino REST API`。
    7. 展開 `Authentication` 並選擇 `Admin Login`。
    8. 點擊 **Send** 執行命令。

    ![Login](../assets/images/PostmanLogin.png)

=== "curl"

    將 `$password` 替換為您的密碼值，將 `$username` 替換為您的使用者名稱值。

    ```bash
    curl --location --request POST 'localhost:8880/api/v1/auth' \
    --header 'Content-Type: application/json' \
    --data-raw '{
        "password" : $password,
        "username" : $username
    }'
    ```

    這將傳回一個 bearer token，用於替換本教學中的所有 `$Bearer`。

## 列出可用資料庫 {: #list-available-databases}

使用以下 API 列出所有資料庫：

=== "Postman"

    ![AllDatabases](../assets/images/AllDatabasesPostman.png)

=== "curl"

    將 `$Bearer` 替換為登入時取得的 bearer token。

    ```bash
    curl --location --request POST 'localhost:8880/api/setup-v1/admin/access' \
    --header 'Authorization: Bearer $Bearer' \
    --header 'Content-Type: application/json' \
    --data-raw '{
        "checkAllNsf": true,
        "onlyConfigured": false
    }'
    ```

    如果 `Demo.nsf` 在 Notes data 目錄中，您應該能在資料庫清單中看到它。

## 建立 schema {: #create-a-schema}

使用以下命令建立 schema：

=== "Postman"

    ![PostmanCreateSchema](../assets/images/PostmanCreateSchema.png)

=== "curl"

    將 `$Bearer` 替換為登入時取得的 bearer token。

    ```bash
    curl --location --request POST 'localhost:8880/api/setup-v1/schema?nsfPath=Demo.nsf&configName=demo' \
    --header 'Authorization: Bearer $Bearer' \
    --header 'Content-Type: application/json' \
    --data-raw '{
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
    }'

    ```

    建立的 schema 將包含已設定的表單和視圖。

## 建立 scope {: #create-a-scope}

使用以下命令為已建立的 schema 建立一個 scope：

=== "Postman"

    ![PostmanCreateScope](../assets/images/PostmanCreateScope.png)

=== "curl"

    請將 `$Bearer` 替換為登入時取得的 bearer token。

    ```bash
    curl --location --request POST 'localhost:8880/api/setup-v1/admin/scope?createSchema=true' \
    --header 'Authorization: Bearer $Bearer' \
    --header 'Content-Type: application/json' \
    --data-raw '{
        "apiName": "demo",
        "schemaName": "demo",
        "nsfPath": "Demo.nsf",
        "isActive": true
    }'
    ```

## 驗證 demo 資料庫的表單 {: #verify-the-forms-for-the-demo-database}

使用以下命令檢查資料庫中的表單：

=== "Postman"

    ![PostmanForms](../assets/images/PostmanForms.png)

=== "curl"

    請將 `$Bearer` 替換為登入時取得的 bearer token，將 `$scope` 替換為 demo scope 名稱。

    ```bash
    curl --location --request GET 'localhost:8880/api/setup-v1/design/forms?dataSource=$scope' \
    --header 'Authorization: Bearer $Bearer' \
    --header 'Accept: application/json'
    ```

## 驗證 demo 資料庫的視圖 {: #verify-the-views-for-the-demo-database}

使用以下命令檢查資料庫中的視圖：

=== "Postman"

    ![PostmanViews](../assets/images/PostmanViews.png)

=== "curl"

    將 `$Bearer` 替換為登入時取得的 bearer token，將 `$scope` 替換為 demo scope 名稱。

    ```bash
    curl --location --request GET 'localhost:8880/api/v1/lists?dataSource=$scope' \
    --header 'Authorization: Bearer $Bearer' \
    --header 'Accept: application/json'
    ```

## 建立文件 {: #create-document}

使用以下命令建立文件：

=== "Postman"

    ![CreateDocument](../assets/images/CreateDocument.png)

=== "curl"

    將 `$Bearer` 替換為登入時取得的 bearer token，將 `$scope` 替換為 demo scope 名稱。

    ```bash
    curl --location --request POST 'localhost:8880/api/v1/document?dataSource=$scope' \
    --header 'Authorization: Bearer $Bearer' \
    --header 'Content-Type: application/json' \
    --data-raw '{
        "first_name": "George",
        "last_name": "Branthwaite",
        "email": "gbranthwaite0@nba.com",
        "gender": "Male",
        "ip_address": "91.254.204.27",
        "Color": "Red",
        "Pet": "Black-capped chickadee",
        "Form": "Customer"
    }'
    ```

## 檢索文件 {: #retrieve-document}

使用以下命令檢索文件：

=== "Postman"

    ![RetrieveDocument](../assets/images/retrievedoc.png)

=== "curl"

    將 `$Bearer` 替換為登入時取得的 bearer token，將 `$UNID` 替換為先前建立的文件的 UNID，將 `$scope` 替換為 demo scope 名稱。

    ```bash
    curl --location --request GET 'localhost:8880/api/v1/document/$UNID?dataSource=$scope' \
    --header 'Authorization: Bearer $Bearer'
    ```

## 刪除文件 {: #delete-document}

使用以下命令刪除文件：

=== "Postman"

    ![DeleteDocument](../assets/images/Deletedoc.png)

=== "curl"

    將 `$Bearer` 替換為登入時取得的 bearer token，將 `$UNID` 替換為先前建立的文件的 UNID，將 `$scope` 替換為 demo scope 名稱。

    ```bash
    curl --location --request DELETE 'localhost:8880/api/v1/document/$UNID?dataSource=$scope' \
    --header 'Authorization: Bearer $Bearer'
    ```

使用前面顯示的檢索命令再次取得文件，以驗證文件是否已刪除。檢索應該會失敗。

## 登出 {: #logout}

使用以下命令登出：

=== "Postman"

    ![Logout](../assets/images/Logout.png)

=== "curl"

    將 `$Bearer` 替換為 bearer token。

    ```bash
    curl --location --request POST 'localhost:8880/api/v1/auth/logout' \
    --header 'Content-Type: application/json' \
    --header 'Authorization: Bearer $Bearer' \
    --data-raw '{
        "logout" : "Yes"
    }'
    ```

## 關閉 {: #shutdown}

使用以下命令關閉 Domino REST API 伺服器：

=== "Postman"

    ![Shutdown](../assets/images/Shutdown.png)

=== "curl"

    將 `$Bearer` 替換為 bearer token。

    ```bash
    curl --location --request POST 'localhost:8889/shutdown' \
    --header 'Authorization: Bearer $Bearer' \
    --header 'Content-Type: application/json' \
    --data-raw '{
        "shutdownkey" : "The End is near!!",
        "StopServer" : true
    }'
    ```
