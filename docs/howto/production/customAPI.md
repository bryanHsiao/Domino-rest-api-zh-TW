# 自訂可用的 API schema 和端點

## 關於此任務 {: #about-this-task}

引導您如何自訂哪些 API schema 和端點可用或可見,以滿足您的特定需求或使用案例。

## 開始之前 {: #before-you-begin}

!!! note

    此先決條件適用於[自訂特定 API schema 中的可用端點](#customize-available-endpoints-in-a-specific-api-schema)。

您必須記下特定 API schema 中您希望不可用的端點的 `operationId`。

**要了解 operationId**:

1. 前往 [OpenAPI (Swagger UI)](http://localhost:8880/openapi/index.html)。
2. 選擇包含您不希望可用的端點的 API schema。

    ![API schemas](../../assets/images/apischema2.png)

    例如,選擇了 **basis** API schema。

3. 選擇您不希望可用的一個或多個端點。您將在端點描述後看到 `operationId` 的值。

    在範例圖片中,每個列出的端點的 `operationId` 都用紅框框起來。

    ![API endpoint operationId](../../assets/images/opID.png)

4. 記下您不希望可用的每個端點的 `operationId`。

## 程序 {: #procedure}

### 自訂可用的 API schema {: #customize-available-api-schemas}

此程序使您能夠自訂哪些 API schema 對最終使用者不可用。

1. 使用文字編輯器建立 JSON 檔案。
2. 新增 `versions` JSON 物件,包含您希望不可用的 API schema 的條目名稱和 `active` 屬性。

    ``` json
    {
        "versions" : {
            "entry name" : {
                "active" : true
            }
        }

    }
    ```

    請參考表格以了解 API schema 的條目名稱:

    |entry name|API schema|
    |:---|:---|
    |basis|HCL Domino REST API basis|
    |setup|HCL Domino REST API setup|
    |admin|HCL Domino REST API admin|
    |admin-server|HCL Domino REST API admin-server|
    |poi|HCL Domino REST API poi|
    |pim|HCL Domino REST API pim|
    |webdav|HCL Domino REST API webdav|
    |wopi|Online collaborative editing|

3. 將 `active` 屬性的值設定為 `false` 以使 API schema 不可用。

    ``` json
    {
        "versions" : {
            "entry name" : {
                "active" : false
            }
        }

    }
    ```

    例如,如果您想使 *HCL Domino REST API admin 1.0.2* API schema 不可用,您將在 JSON 檔案中新增以下內容:

    ``` json
    {
        "versions" : {
            "admin" : {
                "active" : false
            }
        }

    }
    ```

4. 將 JSON 檔案儲存在 `keepconfig.d` 目錄中。
5. 在所有伺服器上重新啟動 Domino REST API。

以下圖片顯示在將使 *HCL Domino REST API admin* API schema 不可用的範例 JSON 檔案儲存到 `keepconfig.d` 目錄**之前**的可用 API schema。

![API schemas before admin is unavailable](../../assets/images/apischema2.png)

以下圖片顯示在將使 *HCL Domino REST API admin* API schema 不可用的範例 JSON 檔案儲存到 `keepconfig.d` 目錄**之後**的可用 API schema。

![API schemas after admin is unavailable](../../assets/images/apischema1.png)

### 自訂特定 API schema 中的可用端點 {: #customize-available-endpoints-in-a-specific-api-schema}

此程序使您能夠透過使用端點的 `operationId` 來自訂特定 API schema 中哪些端點對最終使用者不可用。

1. 使用文字編輯器建立 JSON 檔案。
2. 新增 `versions` JSON 物件,包含您要自訂的 API schema 的條目名稱和 `disabledOperationIds` 屬性。

    ``` json
    {
        "versions" : {
            "entry name" : {
                "disabledOperationIds" : ["value1","value2"]
            }
        }

    }
    ```

    !!! note

        `disabledOperationIds` 是一個陣列。

3. 將您希望不可用的每個端點的 `operationID` 作為 `disabledOperationIds` 屬性的陣列值輸入。

    例如,如果您想使 *HCL Domino REST API basis* API schema 上的 `POST v1/document` 和 `GET v1/document/{unid}` 端點,以及 *HCL Domino REST API setup* API schema 上的 `GET setup-v1/schema` 端點不可用,請在 JSON 檔案中將這些端點的 `operationId` 新增為 `disabledOperationIds` 屬性的陣列值。

    ``` json
    {
        "versions" : {
            "basis" : {
                "disabledOperationIds" : ["createDocument","getDocument"]
            },
            "setup" : {
                "disabledOperationIds" : ["getSchema"]
            }
        }

    }
    ```

4. 將 JSON 檔案儲存在 `keepconfig.d` 目錄中。
5. 在所有伺服器上重新啟動 Domino REST API。

以下圖片顯示在將範例 JSON 檔案儲存到 `keepconfig.d` 目錄**之前**,*HCL Domino REST API basis* API schema 上的 `POST v1/document` 和 `GET v1/document/{unid}` 端點,以及 *HCL Domino REST API setup* API schema 上的 `GET setup-v1/schema` 端點的可用性。

??? example "使端點不可用之前的範例圖片"

    ![API schemas before admin is unavailable](../../assets/images/apischema4.png)

    ![API schemas before admin is unavailable](../../assets/images/apischema6.png)

以下圖片顯示在將範例 JSON 檔案儲存到 `keepconfig.d` 目錄**之後**,*HCL Domino REST API basis* API schema 上的 `POST v1/document` 和 `GET v1/document/{unid}` 端點,以及 *HCL Domino REST API setup* API schema 上的 `GET setup-v1/schema` 端點的可用性。

??? example "使端點不可用之後的範例圖片"

    ![API schemas before admin is unavailable](../../assets/images/apischema3.png)

    ![API schemas before admin is unavailable](../../assets/images/apischema5.png)

### 根據 API 版本自訂可存取的端點 {: #customize-accessible-endpoints-according-to-the-api-version}

此程序使您能夠根據 `keepVersion` 參數使 API schema 中的端點對最終使用者可用。API schema 中的每個端點都有一個 `x-keep-version` 屬性,其值對應於由 `keepVersion` 參數定義的受支援 API 版本。透過修改 `keepVersion` 參數的值,您可以使實驗性端點或正在開發中可能在未來版本中受支援的端點可用,以滿足您的特定使用案例。

!!! warning "重要"

    即使可以使實驗性端點或未來版本中將受支援的端點可用,也不能保證它們會按預期運作。

1. 使用文字編輯器建立 JSON 檔案。
2. 新增 `keepVersion` 參數,值為 `5`。

    ``` json
    {
        "keepVersion" : 5
    }
    ```

3. 將 JSON 檔案儲存在 `keepconfig.d` 目錄中。
4. 在所有伺服器上重新啟動 Domino REST API。

以下圖片顯示在使實驗性端點或正在開發中的端點可用**之前**,目前支援的針對資料執行程式碼的端點。

 ![Supported endpoints for running code against data](../../assets/images/apischema7.png)

以下圖片顯示在使實驗性端點或正在開發中的端點可用**之後**,一些受支援和實驗性的針對資料執行程式碼的端點。

 ![Supported and experimental endpoints for running code against data](../../assets/images/apischema8.png)

