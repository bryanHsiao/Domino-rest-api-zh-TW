# Domino REST API 流程

## Domino REST API 架構中的選定流程 {: #selected-flows-in-the-domino-rest-api-architecture}

要完全了解 Domino REST API,了解主要流程很有幫助,Domino REST API 有三個主要流程:

- Domino REST API 啟動
- 載入 OpenAPI 定義的路由
- 在載入的路由上提供請求

## Domino REST API 啟動 {: #domino-rest-api-boot}

[![Domino REST API Boot](../../assets/images/LaunchFlow.png){: style="height:40%;width:40%"}](../../assets/images/LaunchFlow.png){: target="_blank" rel="noopener noreferrer"}

[![DBVerticle](../../assets/images/DBVerticleFlow.png){: style="height:40%;width:40%"}](../../assets/images/DBVerticleFlow.png){: target="_blank" rel="noopener noreferrer"}

## 載入 OpenAPI 定義的路由 {: #loading-of-openapi-defined-routes}

[![OpenAPI](../../assets/images/HttpLaunchFlow.png){: style="height:40%;width:40%"}](../../assets/images/HttpLaunchFlow.png){: target="_blank" rel="noopener noreferrer"}

## 在載入的路由上提供請求 {: #serving-requests-on-the-loaded-routes}

### 在 HTTP 上接受請求 {: #accepting-requests-on-http}

請求在成功接受後被放到 EventBus 上。

[![HTTPRequest](../../assets/images/HttpRequestFlow.png){: style="height:40%;width:40%"}](../../assets/images/HttpRequestFlow.png){: target="_blank" rel="noopener noreferrer"}

### 從 EventBus 處理請求 {: #processing-requests-from-eventbus}

實際的資料庫通訊在這裡發生:

[![DBRequest](../../assets/images/DBRequestFlow.png){: style="height:40%;width:40%"}](../../assets/images/DBRequestFlow.png){: target="_blank" rel="noopener noreferrer"}

[![DBRequest2](../../assets/images/DBRequestFlow2.png){: style="height:40%;width:40%"}](../../assets/images/DBRequestFlow2.png){: target="_blank" rel="noopener noreferrer"}
