# 可擴充性

Domino REST API 從一開始就被設計為可擴充的。雖然已經花費了努力來簡化可擴充性,但仍需要對架構、工具和擴充點有一些基本的了解。本頁將作為介紹。

## 涉及的元件 {: #components-involved}

DRAPI 是用 [Java](https://www.java.com/en/) 編寫的,在 [JVM 上執行,該 JVM 是](https://support.hcl-software.com/csm?id=kb_article&sysparm_article=KB0037886) Domino 安裝的一部分:Domino 12 使用 Java8,Domino 14 使用 Java17,Domino 14.5 使用 Java 21。

它使用 [DominoJNX](https://opensource.hcltechsw.com/domino-jnx/) 和用 RUST 編寫的伺服器任務 `restapi` 連接到 Domino 的核心 C 函式庫。

網路連接、應用程式邏輯、存取控制和事件處理由 [Eclipse vert.x](https://vertx.io/) 框架提供(該框架也是 [Quarkus](https://quarkus.io/) 的底層基礎)。需要了解的重要概念是 [Verticles](https://vertx.io/docs/vertx-core/java/#_verticles)、[The Event Bus](https://vertx.io/docs/vertx-core/java/#event_bus) 和使用 [Futures](https://vertx.io/docs/vertx-core/java/#_future_results) 的非同步程式設計。

!!! note "Domino 的 C API 是嚴格同步的"

    我們為您解決了 vert.x 的基於事件循環的高效能非同步模型與 Domino API 的同步呼叫之間的轉換

程式碼風格大量依賴現代 Java,使用[函式式介面](https://www.baeldung.com/java-8-functional-interfaces)、[Optional](https://www.baeldung.com/java-optional) 和 [Stream API](https://www.baeldung.com/java-8-streams)

測試使用 [JUnit5](https://www.baeldung.com/junit-5)、[Mockito](https://site.mockito.org/)、vert.x 測試擴充和 [Rest-assured](https://rest-assured.io/) 完成

最後但同樣重要的是,所有介面定義都以 JSON 格式維護為 [OpenAPI 3.0.x](https://spec.openapis.org/oas/v3.0.4.html) 規範。

![Keep block layout](../../assets/images/KEEPLayout.png)

## 您需要的技能和工具 {: #skills-and-tools-you-need}

- Java 技能,良好的技能
- 了解 OpenAPI(我喜歡 [APIGit](https://apigit.com/) 作為工具)
- 熟悉 Domino
- IDE,例如 VSCode、IntelliJ 或 Eclipse
- 可選,但強烈建議:容器技能

## 規劃您的擴充 {: #planning-your-extension}

有三個起點可以編寫擴充(複雜性遞增):

- 建立自訂 [RichText 處理器](../../references/richtextension.md)
- 建立您自己的 API 端點,例如用於批准的端點:`/api/v1-workflow/approve`。
- 使用可以執行任何操作的自訂 [Verticle](https://vertx.io/docs/vertx-core/java/#_verticles),例如定期呼叫 Web 服務。

### RichText 處理器 {: #richtext-processors}

建立您自己的 RichText 處理器在[此參考條目](../../references/richtextension.md)中介紹。簡而言之:您建立一個 `jar` 檔案放入 DRAPI 的 `libs/` 目錄,實作介面 `IncomingRichtextProcessor` 和 `OutgoingRichtextProcessor`,並在 `resources/META-INF/services` 中宣告它們

### API 端點 {: #api-endpoints}

建立您自己的 API 端點需要更多規劃和更多步驟:

1. 以 JSON 格式建立您的 OpenAPI 3.0.x 規範。請注意,OpenAPI 規範的最新版本是 3.1.x,由於 Java8 限制,DRAPI 1.1.x 目前不支援該版本。您需要以 JSON 格式儲存規範,不支援 YAML。有關檔案位置和命名的詳細資訊可以在[教學中](../../tutorial/extensibility/index.md)找到。
2. 建立遵循標準 Maven 佈局的 Java [Maven](https://maven.apache.org/) 專案。您將使用 [JNX 提供的父模組](https://central.sonatype.com/artifact/com.hcl.domino/domino-jnx-parent)。詳細資訊可以在[教學中](../../tutorial/extensibility/index.md)找到
3. 建立 `src/main/resources/config/config.json`。在該檔案中,您指向您的 OpenAPI 檔案,指定端點如何處理。雖然您可以稍後在 `keepconfig.d` 中覆寫設定,但您希望在該 `config.json` 中有合理的預設值。確保您了解[設定如何運作](../../references/configuration/understandingconfig.md)。詳細資訊可以在[教學中](../../tutorial/extensibility/index.md)找到
4. 實作執行您的業務邏輯的類別。只要您的 API 只發送和接收 JSON,您只需要實作一個擴充抽象類別 `AsyncDominoJNXJson` 的類別,並在該類別中實作單個方法 `process`,該方法使您可以存取會話、資料庫和傳入請求。您可以使用 `@Annotations` 來定義存取要求。詳細資訊可以在[教學中](../../tutorial/extensibility/index.md)找到
5. 部署就像將您的 jar 放入 `libs/` 目錄一樣簡單。對於容器化部署,您可以使用利用 [jib](https://github.com/GoogleContainerTools/jib) 的自訂 Domino 容器。詳細資訊可以在[教學中](../../tutorial/extensibility/index.md)找到

### 自訂 Verticle {: #custom-verticles}

[vert.x](https://vertx.io/) 執行時允許部署您自己的 [verticle](https://vertx.io/docs/vertx-core/java/#_verticles) 作為計算單元。您可以實作甚至與核心 REST 功能無關的功能。一些範例:

- 自訂快取
- 排程處理,如 Agtmgr
- 呼叫 Web 服務 (REST / SOAP)
- 基於 Websocket 的功能

## 教學 {: #tutorial}

[教學](../../tutorial/extensibility/index.md)引導您完成基礎批准服務的範例,該服務可以在多個資料相容的資料庫上工作。
