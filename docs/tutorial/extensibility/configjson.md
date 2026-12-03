# 建立 config.json

Domino REST API 由[動態設定](../../references/configuration/understandingconfig.md)驅動。要讓您的擴充功能被識別，您必須提供有關哪個 verticle 將執行您的程式碼以及哪些類別實作您的業務邏輯的資訊。為此，需要一個 `resources/config/config.json` 檔案：

```json
{
  "versions": {
    "eoffice": {
      "path": "/schema/openapi.eoffice.json",
      "active": true
    }
  },
  "verticles": {
    "MyOffice": {
      "worker": false,
      "className": "com.hcl.domino.keep.verticles.DominoDefaultVerticle",
      "tags": {
        "approval": "io.projectkeep.domino.keep.dbrequests.approval"
      },
      "active": true
    },
    "RestAPI": {
      "versions": {
        "eoffice": {
          "package": "io.projectkeep.domino.keep.handlers",
          "route": "/api/eoffice-v1",
          "defaultClass": "com.hcl.domino.keep.handlers.core.DefaultJsonHandler",
          "defaultDatabase": "names"
        }
      }
    }
  }
}
```

## 說明 {: #explanation}

![Extension Config](../../assets/images/ExtensionConfig.png)

|項目|描述|
|:---|:---|
|1|`versions` 包含所有活動的 API 集合。|
|2|名稱必須與您的 OpenAPI 檔案的中間部分相符 (`openapi.eoffice.json`)。|
|3|verticle 鍵中的項目決定了 HTTP 端（固定名稱 `RestAPI`）和資料庫端（選擇您自己的名稱）如何處理您的 API。|
|4|指定在資料庫端使用的 verticle。預設項目適用於所有常規 API 呼叫。|
|5|tags 項目用於確定您的實作類別的套件名稱（見下文）。|
|6|這必須與項目 2 和您的 OpenAPI 檔案名稱的中間部分相符。|
|7|可能用到的 HTTP 端處理程序的套件名稱，只要您處理 JSON 輸入/輸出就不相關。|
|8|route 需要與您的 OpenAPI 檔案相符，並且是實際使用的路由。如果不匹配，互動式 Swagger 將無法運作。|
|9|保持預設項目不變。進階用例不是本教學的主題。|

## 確定業務邏輯的類別名稱 {: #determine-the-class-names-for-the-business-logic}

![Keep Classes](../../assets/images/RequestClassNames.png){: style="height:80%;width:80%"}

類別名稱源自標籤和 OpenAPI 檔案中指定的 OperationID。標籤映射到 Java 套件名稱，而 OperationID 在第一個字母大寫後形成類別名稱。

## 下一步 {: #next-step}

前往[實作業務邏輯](businesslogic.md)。
