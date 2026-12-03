# 擴充性教學

本教學將引導您建立一個自訂 URL 端點，用於處理一般請求的批准和拒絕。要繼續進行，您需要熟悉 Java 和 Domino。

!!! warning "未來版本和重大變更"

    雖然目的是讓 Java 擴充性 API 隨著時間的推移保持穩定，但與已發布的 REST API 端點相比，細節更有可能在主要版本之間發生變化。請務必查看發行說明，以了解版本之間可能影響 Java 擴充功能的任何變更。

## [設定 Maven Java 專案](javaproject.md) {: #set-up-the-maven-java-project}

第一步是設定 Java 專案。它將使用已發布的父專案和隨 Domino REST API 安裝一起安裝的函式庫。

## [建立 OpenAPI 3.0.x 規範](openapi.md) {: #create-openapi-30x-specification}

第二步是建立 OpenAPI 3.0.x 規範。可以使用記事本完成，但您會想要使用[可用的工具](https://openapi.tools/#gui-editors)。您可以使用 [Swagger Editor](https://editor.swagger.io/)、Redhat 的 [Apicurio](https://www.apicur.io/) 或 [APIGit](https://apigit.com/)。

## [建立 config.json](configjson.md) {: #create-configjson}

Domino REST API 由[動態設定](../../references/configuration/understandingconfig.md)驅動。要讓您的擴充功能被識別，您必須提供有關哪個 verticle 將執行您的程式碼以及哪些類別實作您的業務邏輯的資訊。為此，需要一個 `resources/config/config.json` 檔案。

## [實作業務邏輯](businesslogic.md) {: #implement-business-logic}

為了實作該功能，涉及兩個 Java 類別。一個是處理程序類別，用於接收 HTTP 請求並將其轉發到 Eventbus 上。另一個是 dbrequest 類別，用於執行資料庫互動。

對於 JSON 輸入/輸出的最常見用例，預設處理程序執行所有必要的操作，不需要自訂程式碼。

## [存取控制](accesscontrol.md) {: #access-control}

Domino REST API 遵循 Domino 的存取控制，沒有例外。但是，您可以進一步加強安全性，以針對個別存取需求進行非常具體的設定。

## [部署](deployment.md) {: #deployment}

## [設定 dev container](devcontainer.md) {: #set-up-a-dev-container}

此步驟完全是可選的。在初始設定步驟之後，它可以透過建立一個明確已知的開發環境來改善您的開發人員體驗。
