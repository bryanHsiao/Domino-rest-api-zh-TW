# HTTP 處理器

HTTP 處理器接受 OpenAPI 規範中定義的傳入請求,如果它們符合規範,則將它們發送到 [EventBus](eventbus.md)。

![Data from HTTP to eventBus](../../assets/images/HTTPtoEventBus.png)

所有傳入請求部分都會被映射:

- 標頭
- Cookie
- 路徑參數
- 查詢參數
- 主體
