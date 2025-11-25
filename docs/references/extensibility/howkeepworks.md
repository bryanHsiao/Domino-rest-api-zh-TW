# HCL Domino REST API 如何運作

Domino REST API 具有分層架構。HTTP 監聽器接收傳入請求並將其轉發到處理器。處理器將請求發送到 EventBus,EventBus 將它們分發給工作 verticle。_dbrequests_ 類別處理這些請求的處理。

![Domino REST API Classes](../../assets/images/KEEPclasses.png){: style="height:80%;width:80%"}

- 請求到達 HTTP 監聽器。
- 基於 OpenAPI 規範,監聽器載入路由,所需的類別從 OpenAPI 規範的 OperationId 衍生。
- 大多數請求和回應都是 JSON 資料,HTTP 監聽器根據 OpenAPI 規範識別它。
- 提供和期望 JSON 的請求由預設程式碼處理,例如 _defaultJsonHandler class_。當 content-type 不同時,會提供 HTTP 端處理器。此處理器根據 OpenAPI 規範中的 operationID 命名。執行時指示缺少哪些處理器類別。
- 然後,這些類別將訊息發送到 EventBus。
- EventBus 然後將工作分發給工作 verticle,即 _DominoDefaultVerticle_ 類別。
- Domino REST API 系統的基本配置具有用於程式碼、資料、設計和個人資訊管理 (PIM) 的工作 verticle。由於 Domino REST API 是可擴展的,因此您可以根據需要新增工作 verticle。
- _DominoDefault Verticle_ 類別知道要載入哪個處理器類別。
- 然後,適當的 _dbrequests_ 處理器類別接管並處理請求,例如,與 Notes 資料庫通訊、檢索或更新資訊等。

以下圖表顯示 Domino REST API 如何處理不同的錯誤。

![Domino REST API Errors](../../assets/images/KeepErrors.png){: style="height:80%;width:80%"}
