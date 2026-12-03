# 使用 Swagger UI

## 概覽 {: #overview}

本教學將引導您使用 Swagger UI 來視覺化並與 Domino REST API 端點進行互動。

Swagger UI 是一個由 [SmartBear](https://swagger.io) 支援和維護的開源元件，並打包成 [WebJar](https://www.webjars.org) 以呈現構成 Domino REST API 的定義集合。它使您能夠在沒有任何實際實作邏輯的情況下視覺化並與 API 進行互動。這些 API 是從 [OpenAPI 規範](https://swagger.io/specification/) 自動生成的，視覺化的文件使得在後續階段實作後端程式碼變得更加容易。

## 開始之前 {: #before-you-begin}

您已經：

- 使用 `Demo.nsf` 資料庫建立了一個 schema。
- 啟用了所建立 schema 的資料庫表單和視圖。
- 建立了一個 scope。

更多資訊，請參閱 [使用 Admin UI](../tutorial/adminui.md)。

## 影片教學 {: #video-tutorial}

您可以觀看影片以獲得使用 Swagger UI 的視覺化逐步引導。影片中的步驟與本主題中的說明密切相關，旨在作為視覺參考以增強您的理解。影片展示了建立用於授權的 JWT 權杖、建立文件、列出視圖以及使用特定 Domino REST API 資料庫的說明。

<div class="iframe-container"><iframe width="600" height="400" src="../assets/video/drapivideo2.mp4" title="Using Admin UI"></iframe></div>

## 使用 JWT 權杖進行授權 {: #authorize-with-jwt-token}

您需要建立一個 JWT 權杖並使用它來獲得適當的授權以試用端點。如果沒有適當的授權，您可以嘗試執行端點，但會收到存取錯誤。

1. 在瀏覽器中導航至 `http://localhost:8880/openapi/index.html` 以開啟 Swagger UI。

      該 URL 指向 Domino REST API 的本地實例。要從您自己的遠端伺服器存取它，請將 `http://localhost` 替換為您的伺服器位址。

2. 從 **Servers** 下拉式選單中選擇您的伺服器。

      ![JwtToken](../assets/images/TokenJwt.png){: style="height:80%;width:80%"}

3. 前往並展開 **authentication**，然後展開 **POST /auth** 端點。

      ![JwtToken](../assets/images/TokenJwt2.png){: style="height:80%;width:80%"}

4. 在 **Request body** 中，將 `username` 和 `password` 的值替換為您的 Domino REST API 使用者名稱和密碼，然後點擊 **Execute**。

      ![Swagger login](../assets/images/ApiSwaggerLogin.png){: style="height:80%;width:80%"}

      如果您的憑證有效，回應將包含一個 JSON 物件，其中 `bearer` 鍵包含 JWT 權杖。

      ![Bearer](../assets/images/Bearer.png){: style="height:80%;width:80%"}

5. 複製 `bearer` 鍵中的 JWT 權杖字串。
6. 回到頁面頂部並點擊 **Authorize**。

      ![JwtToken](../assets/images/TokenJwt.png){: style="height:80%;width:80%"}

7. 在 **Available authorizations** 對話框中，將複製的 JWT 權杖貼上到 **jwt (http, Bearer)** 下的 **Value** 欄位中，然後點擊 **Authorize**。

      ![JwtToken1](../assets/images/TokenJwt1.png){: style="height:60%;width:60%"}

8. 關閉 **Available authorizations** 對話框。

## 建立文件 {: #create-a-document}

1. 前往並展開 **data**，然後前往並展開 **POST /document** 端點。

     ![Data Document](../assets/images/data.png){: style="height:80%;width:80%"}

2. 確保為 **dataSource** 參數提供的 scope 名稱與您為 schema 建立的 scope 名稱相同。

3. 在 **Request body** 中，輸入所有必填欄位值如下所示，然後點擊 **Execute**。

    ```json
    {
     "Form": "Customer",
     "Color": "Red",
     "Pet": "Hamster",
     "email": "me@donotreply.com",
     "first_name": "John",
     "last_name": "Doe"
    }
    ```

    ![SwaggerAPI](../assets/images/ApiSwagger.png){: style="height:80%;width:80%"}

4. 觀察當您提供較少欄位時會發生什麼。

## 列出視圖 {: #list-views}

1. 前往並展開 **data**，然後前往並展開 **GET /lists** 端點。
2. 在 **dataSource** 中，輸入 scope 名稱，然後點擊 **Execute**。

      確保您輸入的 scope 名稱與您為 schema 建立的 scope 名稱相同。

      ![SwaggerAPIViews](../assets/images/ApiSwaggerViews.png){: style="height:80%;width:80%"}

3. 檢查 **Server Response** 以查看有關可用視圖或資料夾的資訊。

      ![SwaggerAPIViews](../assets/images/ApiSwaggerViews1.png){: style="height:80%;width:80%"}

## 探索特定的 Domino REST API 資料庫 {: #explore-specific-domino-rest-api-databases}

1. 從 **Select a definition** 下拉式選單中選擇一個特定的 Domino REST API 資料庫。

      ![SwaggerAPIDatabase](../assets/images/drapidb1.png){: style="height:80%;width:80%"}

      為了舉例說明，將從清單中選擇 Domino REST API 資料庫 `demo`。

2. 檢視端點。

      1. 展開端點類別，例如 **data**、**authentication**。

         ![SwaggerAPIDatabase](../assets/images/drapidb3.png){: style="height:80%;width:80%"}

      2. 檢視端點。

         管理 (admin) 和設計 (design) API 不包括在內，因為它們不適合用於存取資料庫的資料。`dataSource` 參數的值始終對應於所選 Domino REST API 資料庫的名稱。根據範例圖片，`dataSource` 參數的值為 "demo"，因為 OpenAPI 規範是針對該 Domino REST API 資料庫的。

         ![SwaggerAPIDatabase](../assets/images/ApiSwaggerDatabase.png){: style="height:80%;width:80%"}

3. 檢視底部的 schema。如果您尚未在表單上指定讀取/寫入欄位，您將看到 genericFormResponse/genericFormRequest。如果您已指定讀取或寫入欄位，您將看到 `formName-modeName Responses`/`formName-modeName Requests` 的 schema。

      在以下範例圖片中，已指定讀取或寫入欄位，因此您可以看到 `formName-modeName Responses`/`formName-modeName Requests` 的 schema。其中，`formName` 是 *Customer*，`modeName` 是 *default* 和 *odata*。

      ![SwaggerAPIDatabase](../assets/images/drapidb2.png){: style="height:80%;width:80%"}

您可以將特定的 Domino REST API 資料庫分享給其他同樣使用該資料庫 Domino REST API 的開發人員，只需複製 URL 並將其發送給這些開發人員即可。

## 附加資訊 {: #additional-information}

- Swagger UI 首頁: <https://swagger.io/tools/swagger-ui/>
- Swagger UI GitHub 頁面: <https://github.com/swagger-api/swagger-ui>