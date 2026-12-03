# EventBus

[Vert.x](https://vertx.io) EventBus 是 Domino REST API 的神經系統。Vert.x 依賴於可以在請求/回覆或廣播模式下運作的內部 EventBus。為了模擬 flowable(來自反應式原則),我們遵循一個模式:

- 當 HttpListener 從 HttpClient 接收請求時,它根據 OperationId 將其轉發到 WebHandler。
- WebHandler 產生一個臨時位址來監聽結果,並將請求轉發到 EventBus。
- EventBus 將請求中繼到 WorkerVerticle。
- WorkerVerticle 向 EventBus 發送確認,並請求 DbHandler 執行操作。
- DbHandler 以批次方式將資料發送到臨時位址,直到所有資料都發送到 HttpListener。
- HttpClient 一旦接收到資料就開始與資料互動。資料以批次方式接收。
- 標頭確定它是資料、錯誤還是完成。(見下文。)
- 一旦發送了所有資料,DbHandler 就會將「資料結束」通知發送回 EventBus。

## 流程圖 {: #flowchart}

![FlowChart of eventbus](../../assets/images/EventBus.png)

```bash
title EventBus use in KEEP

participant HttpClient
participant HttpListener
participant WebHandler
participant EventBus
participant WorkerVerticles
participant DbHandler
opt Startup
   HttpListener->WebHandler: load known handlers
   WorkerVerticles->DbHandler: load known handlers
   WorkerVerticles->EventBus: Subscribe to events\nbased on tags
end

HttpClient->HttpListener: GET/POST/PUT\nPATCH/DELETE
HttpListener->HttpListener: Validate against OpenAPI
HttpListener->WebHandler: forward request\nbased on operationId
note right of WebHandler: Transforms request\ngenerate Temp address
WebHandler->EventBus: subscribe to TEMP address
WebHandler->EventBus: forward request
EventBus->WorkerVerticles: forward request
WorkerVerticles->EventBus: acknowledge request
EventBus->WebHandler: acknowledge request
WebHandler->HttpListener: Set response headers
WorkerVerticles->DbHandler: request data
loop Response data
    DbHandler->WorkerVerticles: provide data
    WorkerVerticles->EventBus: publish data\nto TEMP address
    EventBus->WebHandler: forward data
    WebHandler->HttpListener: forward data
    HttpListener->HttpClient: chunked response
end
DbHandler->WorkerVerticles:End of data
WorkerVerticles->EventBus: publish end\nto TEMP address
EventBus->WebHandler: notify end
WebHandler->EventBus: unsubscribe TEMP address
WebHandler->HttpListener: notify end
HttpListener->HttpClient: response end
```

### EventBus 訊息的結構 {: #anatomy-of-the-eventbus-message}

EventBus 使用標頭值來傳輸中繼資料。
主體(通常是 JSON)具有包含請求資料的「payload」屬性。

![FlowChart of Eventbus](../../assets/images/HTTPtoEventBus.png)

## 初始請求標頭 {: #initial-request-header}

以下是使用 [`EventBus.request()`](https://vertx.io/docs/apidocs/io/vertx/core/eventbus/EventBus.html#request-java.lang.String-java.lang.Object-io.vertx.core.eventbus.DeliveryOptions-io.vertx.core.Handler-) 透過 EventBus 發送的初始請求中的值

- db: 請求資料庫的 Domino REST API 別名名稱(Quattro 為 `MAIL`)
- jwtclaim: 使用者進行身份驗證的 JWT 字串
- appId: (可選) 呼叫伺服器應用程式的 ID
- appSecret: (可選) 呼叫伺服器應用程式的密鑰
- operationId: OpenApiSpec 中定義的 `operationId`
- replyAddress: 處理器將監聽回覆的位址

## 初始回覆 {: #initial-reply}

- status: 可以是「failure」或「success」
- cause: 解釋潛在失敗的字串
- statuscode: 建議的 HTTP 回應代碼
- ErrorClass: 基於 `com.hcl.domino.keep.exceptions` 的錯誤類型

另請參閱 `DeliveryOpts` 類別

## 資料回覆 {: #data-replies}

資料回覆類似於初始回覆,但 `status` 中有更多選項:

- `data`: 主體中的實際資料
- `complete`: 不再期待更多資料,主體中沒有資料
- `failure` : 如上所述,說明出了什麼問題

## 反應式包裝器 {: #reactive-wrapper}

為了簡化處理器和請求者的建立,建立了輔助類別。
它們封裝了 EventBus 上來回的過程,遵循 [Reactive](http://reactivex.io/) 模式。這允許靈活地對透過 EventBus 發送的資料進行前/後處理。

!!! note

    包裝器類別可以在套件 `com.hcl.domino.keep.eventbus` 中找到。
