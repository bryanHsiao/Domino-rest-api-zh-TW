# 調整拉取視圖資料時檢索的項目數

## 關於此任務 {: #about-this-task}

此程序將指導您調整從具有超過 1000 個項目的視圖中可以檢索的視圖項目或文件數。目前,檢索視圖資料時最多傳回 1000 個項目。

## 程序 {: #procedure}

### 使用 `count` 參數 {: #using-count-parameter}

要調整從視圖中可以檢索的項目或文件數,請使用 `count` 參數。如果未指定 `count` 參數,則預設傳回 1000 個項目。將 `count` 參數新增到您的 API 請求中並指定一個值以設定要傳回多少項目。

例如,要從具有 1350 個項目的視圖中檢索所有項目,請將 `count` 參數的值設定為 1350 或更多以檢索所有視圖項目。

`(hostName)/api/v1/lists/(viewName)?dataSource=(scope)&count=1350`

**使用 Swagger UI**

1. 前往 [Swagger UI](http://localhost:8880/openapi/index.html)。

2. 遵循[建立用於授權的 JWT 權杖](../../tutorial/swagger.md#authorize-with-jwt-token)中的授權步驟。

3. 前往並展開 **data**,然後展開 **GET /lists/{name}** 端點。
4. 在 **dataSource** 中輸入 scope 名稱。
5. 在 **count** 中輸入要傳回的項目數。使用上述要求作為範例,輸入 `1350`。  
6. 在 **name** 中輸入視圖的名稱,然後點擊 **Execute**。

### 使用 `start` 參數 {: #using-start-parameter}

您也可以使用 `start` 參數。將 `start` 參數新增到您的 API 請求中並指定應從哪個項目開始傳回值。

例如,要從具有 1350 個項目的視圖中檢索所有項目,請執行 API 請求以傳回 1000 個項目。執行另一個 API 請求,但將 `start` 參數的值設定為 1000,如下所示。

`(hostName)/api/v1/lists/(viewName)?dataSource=(scope)&start=1000`

這將傳回第一個 API 請求中傳回的項目中未包含的剩餘 350 個項目。 

**使用 Swagger UI**

1. 前往 [Swagger UI](http://localhost:8880/openapi/index.html)。

2. 遵循[建立用於授權的 JWT 權杖](../../tutorial/swagger.md#authorize-with-jwt-token)中的授權步驟。

3. 前往並展開 **data**,然後展開 **GET /lists/{name}** 端點。
4. 在 **dataSource** 中輸入 scope 名稱,在 **name** 中輸入視圖名稱,然後點擊 **Execute**。
您現在已檢索了視圖的 1000 個項目。
5. 再次輸入 scope 名稱和視圖名稱,然後在 **start** 中輸入一個值。使用上述要求作為範例,輸入 1000。  
6. 點擊 **Execute**。您現在已檢索了從第 1001 個項目開始的剩餘視圖項目。  
