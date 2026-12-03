# Rich Text 擴充

## 概述 {: #overview}

Rich Text 擴充讓您能夠實作自訂的 Rich Text 處理器,以便依特定需求進行客製化,並改善 Rich Text 的呈現方式。**從 Domino REST API 版本 1.0.12 開始**,您可以為 Domino REST API 新增 Rich Text 處理器。

### 傳出 Rich Text 處理器 {: #outgoing-rich-text-processor}

傳出 Rich Text 處理器負責處理 `richtext` 欄位中儲存的資料在作為 `GET` 請求的回應傳回時如何顯示。系統會依據 `richTextAs` 查詢參數的值來決定要使用哪個傳出 Rich Text 處理器。Domino REST API 包含以下內建的傳出 Rich Text 處理器:

- mime
- html
- markdown
- plain

### 傳入 Rich Text 處理器 {: #incoming-rich-text-processor}

傳入 Rich Text 處理器負責處理傳入的 Rich Text JSON 如何儲存在 `richtext` 欄位中。系統會依據 Rich Text JSON 中 `type` 屬性的值來決定要使用哪個傳入 Rich Text 處理器。Domino REST API 包含以下內建的傳入 Rich Text 處理器:

- multipart/mixed [^1]
- text/plain
- text/markdown
- text/html

[^1]:如果 Rich Text JSON 中 `type` 屬性的值不等於任何現有的 Rich Text 處理器,則預設使用。

## 建立 Rich Text 擴充 {: #create-a-rich-text-extension}

### 安裝 KEEP core 和 extension JAR {: #install-keep-core-and-extension-jars}

建立 Rich Text 擴充之前,請先將 **KEEP Core** 和 extension JAR 安裝到您的本地 Maven 儲存庫。

1. 使用 Domino REST API 安裝程式安裝 Domino REST API。
2. 在 Domino REST API 安裝目錄中找到 `keep-core-<version>.jar` 和 `keep-extension-<version>.jar`。
3. 使用以下命令將這兩個 JAR 安裝到您的本地 Maven M2 儲存庫:

    ```shell
    mvn install:install-file -Dfile=<path-to-keep-core-jar>
    mvn install:install-file -Dfile=<path-to-keep-extension-jar>
    ```

    !!! note

        將 `<path-to-keep-core-jar>` 替換為 `keep-core-<version>.jar` 的路徑,並將 `<path-to-keep-extension-jar>` 替換為 `keep-extension-<version>.jar` 的路徑。

這會將 **KEEP Core** 和擴充模組新增到您的本地 Maven M2 儲存庫。

### 建立 Rich Text 擴充專案 {: #create-a-rich-text-extension-project}

為您的 Rich Text 擴充建立 Maven 專案。

1. 執行以下命令建立新的 Maven 專案:

    ```shell
    mvn archetype:generate -DgroupId=com.example -DartifactId=richtext-extension -DarchetypeArtifactId=maven-archetype-quickstart -DarchetypeVersion=1.4 -DinteractiveMode=false
    ```

    這會建立 `richtext-extension` 目錄,其中包括 `src` 資料夾和 `pom.xml` 檔案。

2. 更新 `pom.xml` 檔案。

    1. 將 `maven.compiler.source` 和 `maven.compiler.target` 設定為:
        - `1.8`(適用於 Domino r12)
        - `17`(適用於 Domino r14)

    2. 在 `dependency` 下,包含您先前安裝的擴充 JAR:

        ```xml
        <dependency>
          <groupId>com.hcl.domino.keep</groupId>
          <artifactId>keep-extension</artifactId>
          <version>1.33.0</version> <!-- your Domino REST API version -->
          <scope>provided</scope>
        </dependency>
        ```

        !!! note

            - `scope` 設定為 `provided`,使相依性不會與您的 Rich Text 擴充一起編譯,因為您將把擴充 JAR 與 Domino REST API JAR 放在一起。Domino REST API JAR 包含您的擴充 JAR 所需的所有相依性。

            - 雖然 Domino REST API 有許多傳遞相依性,但只有 `keep-extension` 中直接列出的那些可以安全依賴。其他的可能在版本之間變更。

3. 儲存變更。

### 建立您的 Rich Text 處理器 {: #create-your-rich-text-processor}

您可以實作 `IncomingRichtextProcessor` 和 `OutgoingRichtextProcessor` 兩個介面來建立自己的 Rich Text 處理器。

??? info "`IncomingRichtextProcessor` 方法"

    `IncomingRichtextProcessor` 有三個方法:

    - `getProcessorName` 傳回一個*字串*,表示傳入 Rich Text 處理器的名稱。它會將傳入 Rich Text 處理器的名稱與 Rich Text JSON 中 `type` 屬性的值比對,以確定是否應該使用此傳入 Rich Text 處理器。
    - `process` 檢查 Rich Text JSON 的傳入內容是否為 MIME,若是則將其作為 `Buffer` 傳回。若不是,則使用 Rich Text JSON 屬性構建 MIME,並將構建的 MIME 作為 `Buffer` 傳回。您可以覆寫此方法來控制如何儲存傳入的 Rich Text。
    - `getPriority` 預設傳回 `0`。當多個處理器名稱相同時,您可以覆寫此方法來設定要使用哪個傳入 Rich Text 處理器。設定的值越高,優先順序越高。

??? info "`OutgoingRichtextProcessor` 方法"

    `OutgoingRichtextProcessor` 有三個方法:

    - `getProcessorName` 傳回一個*字串*,表示傳出 Rich Text 處理器的名稱。它會將傳出 Rich Text 處理器的名稱與 GET 請求的 `richTextAs` 查詢參數值比對,以確定是否應該使用此傳出 Rich Text 處理器。

    - `process` 是一個可以覆寫的抽象方法,用於指定如何在回應中表示 Rich Text 內容。

    - `getPriority` 預設傳回 0。當多個處理器名稱相同時,您可以覆寫此方法來設定要使用哪個傳出 Rich Text 處理器。設定的值越高,優先順序越高。

#### 建立傳入 Rich Text 處理器 {: #create-incoming-rich-text-processor}

1. 建立一個實作 `IncomingRichtextProcessor` 的類別。

    ??? example
  
        以下程式碼示範一個實作 `IncomingRichtextProcessor` 介面以建立傳入 Rich Text 處理器的 Java 類別範例。此自訂處理器會覆寫傳入 Rich Text JSON 資料的一般處理方式,將收到的 Rich Text JSON 內容轉換,並在 `richtext` 欄位中將 "Hi!" 儲存為 text/plain MIME 部分。

        ```java
        package com.example;

        import java.util.Optional;
        import java.util.Set;

        import com.hcl.domino.keep.info.richtext.CreateAdditional;
        import com.hcl.domino.keep.info.richtext.RichtextMimeHelper;
        import com.hcl.domino.keep.info.richtext.spi.IncomingRichtextProcessor;

        import io.vertx.core.buffer.Buffer;
        import io.vertx.core.json.JsonObject;

        /**
         * Always saves "Hi!" as a text/plain mime regardless of what's inside the Rich Text JSON
        */
        public class AlwaysHiIncomingRichtextProcessor implements IncomingRichtextProcessor {

          @Override
          public String getProcessorName() {
            return "alwayshi";
          }

          @Override
          public Optional<Buffer> process(JsonObject richJson, byte[] contentBytes,
              final Set<CreateAdditional> createAdditional) {
            final Optional<String> mime = RichtextMimeHelper.plain2mime("Hi!".getBytes());

            if (!mime.isPresent()) {
              return Optional.empty();
            }
            return Optional.of(Buffer.buffer(mime.get()));
          }

        }
        ```

2. 在 `src/main/resources/META-INF/services` 目錄中建立一個名為 `com.hcl.domino.keep.info.richtext.spi.IncomingRichtextProcessor` 的檔案。

3. 編輯建立的檔案,加入您建立的所有 Rich Text 處理器。例如:

    ```text
    com.example.AlwaysHiIncomingRichtextProcessor
    ```

    !!! warning "重要"

        此檔案中宣告的所有類別都必須存在並實作 `IncomingRichtextProcessor` 介面。否則,Domino REST API 將無法載入這些類別,並導致錯誤。

#### 建立傳出 Rich Text 處理器 {: #create-outgoing-rich-text-processor}

1. 建立一個實作 `OutgoingRichtextProcessor` 的類別。

    ??? example

        以下程式碼示範一個實作 `OutgoingRichtextProcessor` 以建立自訂傳出 Rich Text 處理器的 Java 類別範例。此自訂處理器會攔截 Domino 文件中的 Rich Text 項目,並一律傳回包含純文字 “Hello!” 的固定 JSON 回應,忽略實際的文件內容。

        ```java
        package com.example;

        import com.hcl.domino.DominoClient;
        import com.hcl.domino.data.Document;
        import com.hcl.domino.keep.info.richtext.spi.OutgoingRichtextProcessor;

        import io.vertx.core.json.JsonObject;

        /**
         * Always returns "Hello!" in the content of the Rich Text JSON response.
        */
        public class AlwaysHelloRichtextProcessor implements OutgoingRichtextProcessor {

          @Override
          public String getProcessorName() {
            return "alwayshello";
          }

          @Override
          public JsonObject process(DominoClient client, Document doc, String itemName) {
            return new JsonObject()
                .put("type", "text/plain")
                .put("encoding", "plain")
                .put("content", "Hello!");
          }

        }
        ```

2. 在 `src/main/resources/META-INF/services` 目錄中建立一個名為 `com.hcl.domino.keep.info.richtext.spi.OutgoingRichtextProcessor` 的檔案。

3. 編輯建立的檔案,加入您建立的所有 Rich Text 處理器。例如:

    ```text
    com.example.AlwaysHelloRichtextProcessor
    ```

    !!! warning "重要"

        此檔案中宣告的所有類別都必須存在並實作 `OutgoingRichtextProcessor` 介面。否則,Domino REST API 將無法載入這些類別,並導致錯誤。

## 套用 Rich Text 擴充 {: #apply-the-rich-text-extension}

建立 Rich Text 擴充後,接下來需要建置並部署它。

1. 在專案根目錄中執行以下命令,為 Rich Text 擴充建置 JAR 檔案:

    ```shell
    mvn clean package
    ```

    這會在 `target/` 目錄中產生 `richtext-extension-1.0-SNAPSHOT.jar`。

2. 將產生的 JAR 檔案複製到您的 Domino REST API 安裝目錄,也就是 KEEP JAR 所在的位置。
  
## 測試您的 Rich Text 擴充 {: #test-your-rich-text-extension}

建置並部署 Rich Text 擴充後,就可以進行測試了。

### 測試您的傳入 Rich Text 處理器 {: #test-your-incoming-rich-text-processor}

建立一個具有 `richtext` 欄位的表單,並確保 type 屬性的值與您的傳入 Rich Text 處理器名稱相符。如以下範例所示,`richtext` 欄位為 `rtfield`,`type` 屬性的值設定為 `alwayshi`,也就是範例傳入 Rich Text 處理器的 `getProcessorName()` 方法所傳回的值。

```json
{
  ...
  "Form": "SampleForm",
  "rtField": {
    "type": "alwayshi",
    "encoding": "plain",
    "content": "my content"
  },
  ...
}
```

在執行請求之前,請務必將 `richTextAs` 查詢參數的值設定為 `plain`,以便您可以以純文字驗證 `richtext` 欄位的值。執行請求後,您應該為 `richtext` 欄位獲得以下 JSON:

```json
{
  "type": "text/plain",
  "encoding": "plain",
  "content": "Hi!"
}
```

### 測試您的傳出 Rich Text 處理器 {: #test-your-outgoing-rich-text-processor}

要測試您的傳出 Rich Text 處理器,您可以呼叫任何具有 `richTextAs` 查詢參數的 API。您只需確保 `richTextAs` 查詢參數的值設定為您的處理器名稱即可。

例如,使用 `getProcessorName()` 方法傳回 `alwayshello` 的 `AlwaysHelloRichtextProcessor`,並以 `richTextAs=alwayshello` 執行 API 呼叫,您應該為 `richtext` 欄位獲得以下 JSON 值:

```json
{
  "type": "text/plain",
  "encoding": "plain",
  "content": "Hello!"
}
```

<!--
富文本擴展適用於偏好擁有或使用自己的富文本處理器實作的客戶或使用者。使用者將能夠調整它以滿足自己的需求,從而更好地表示其富文本。

## 擴展 Domino REST API 富文本

從 Domino REST API 版本 `1.0.12` 開始,您現在可以為 Domino REST API 新增富文本處理器。

## 內建富文本處理器

現有處理器沒有變化,即:

- mime
- html
- markdown
- plain

## 設定擴展富文本

在建立擴展之前,您應該設定一些事項。

### 安裝 KEEP core 和 extension JAR

1. 使用 Domino REST API 安裝程式安裝 Domino REST API。
2. 在 Domino REST API 安裝目錄中找到 `keep-core-<version>.jar` 和 `keep-extension-<version>.jar`,並使用以下命令執行 **Maven** 安裝:

  ```shell
  mvn install:install-file -Dfile=<path-to-keep-core-jar>
  mvn install:install-file -Dfile=<path-to-keep-extension-jar>
  ```

這會將 **KEEP Core** 和擴展模組新增到您的本地 Maven M2 儲存庫。

## 擴展富文本

### 設定富文本擴展專案

1. 使用以下命令建立新的 Maven 專案,為富文本擴展建立新專案:

    ```shell
    mvn archetype:generate -DgroupId=com.example -DartifactId=richtext-extension -DarchetypeArtifactId=maven-archetype-quickstart -DarchetypeVersion=1.4 -DinteractiveMode=false
    ```

    該命令產生一個名為 `richtext-extension` 的目錄,包括 `src` 資料夾和 `pom.xml` 檔案。

2. 開啟 `pom.xml` 檔案並將 `maven.compiler.source` 和 `maven.compiler.target` 的設定變更為 `1.8`(適用於 Domino r12)。對於 Domino r14,將其變更為 `17`。
3. 在 dependencies 部分下,包含您先前安裝的擴展 JAR:

    ```xml
    <dependency>
      <groupId>com.hcl.domino.keep</groupId>
      <artifactId>keep-extension</artifactId>
      <version>1.33.0</version> -- your Keep version --
      <scope>provided</scope>
    </dependency>
    ```

4. 新增相依性後儲存 `pom.xml`。

!!! note

    - **`scope`** 設定為 **`provided`**,因為您不希望相依性與您的富文本擴展一起編譯,因為您將把擴展 JAR 與 Domino REST API JAR 檔案放在一起。Domino REST API JAR 檔案包含您的擴展 JAR 所需的所有相依性。

    - 雖然 Domino REST API 有許多傳遞相依性,但 `keep-extension` 模組中直接列出的那些被認為是安全可靠的。其他的可能在任何版本中變更。

### 建立您自己的富文本處理器

您可以實作兩個不同的介面來建立自己的富文本處理器,`IncomingRichtextProcessor` 和 `OutgoingRichtextProcessor`。

#### 傳入富文本處理器

這處理傳入的富文本 JSON 如何儲存在 `richtext` 欄位中。此處理器使用富文本 JSON 中的 `type` 屬性來確定要使用哪個傳入富文本處理器。

##### 內建傳入富文本處理器

有四個內建的傳入富文本處理器:

- `multipart/mixed`[^1]
- `text/plain`
- `text/markdown`
- `text/html`

[^1]: 如果富文本 JSON 中的 `type` 不符合任何現有的富文本處理器,則預設使用。

##### 建立您自己的傳入富文本處理器

1. 建立一個實作 `IncomingRichtextProcessor` 的類別。

    目前,`IncomingRichtextProcessor` 有三個方法。其中兩個有預設實作。

    `getProcessorName` 是一個抽象方法,應該傳回一個 `String`,表示傳入富文本處理器的名稱。它根據富文本 JSON 的 `type` 屬性檢查這個名稱,以確定是否應該使用此傳入處理器。

    `process` 是一個具有預設實作的方法。預設情況下,它檢查富文本 JSON 的傳入 `content` 是否看起來像 mime,並直接將其作為 `Buffer` 傳回。如果不是,它使用富文本 JSON 屬性手動構建 mime,並將構建的 mime 作為 `Buffer` 傳回。您也可以自由覆寫此方法並控制如何儲存傳入的富文本。

    `getPriority` 是一個傳回 `0` 的預設方法。您可以保留此方法,除非您有一個傳入富文本處理器與其他現有傳入富文本處理器的 `getProcessorName` 傳回值相同。數字越高,優先順序越高。

    範例傳入富文本處理器如下:

    ```java
    package com.example;

    import java.util.Optional;
    import java.util.Set;

    import com.hcl.domino.keep.info.richtext.CreateAdditional;
    import com.hcl.domino.keep.info.richtext.RichtextMimeHelper;
    import com.hcl.domino.keep.info.richtext.spi.IncomingRichtextProcessor;

    import io.vertx.core.buffer.Buffer;
    import io.vertx.core.json.JsonObject;

    /**
     * Always saves "Hi!" as a text/plain mime regardless of what's inside the Rich Text JSON
     */
    public class AlwaysHiIncomingRichtextProcessor implements IncomingRichtextProcessor {

      @Override
      public String getProcessorName() {
        return "alwayshi";
      }

      @Override
      public Optional<Buffer> process(JsonObject richJson, byte[] contentBytes,
          final Set<CreateAdditional> createAdditional) {
        final Optional<String> mime = RichtextMimeHelper.plain2mime("Hi!".getBytes());

        if (!mime.isPresent()) {
          return Optional.empty();
        }
        return Optional.of(Buffer.buffer(mime.get()));
      }

    }
    ```

2. 在 `src/main/resources/META-INF/services` 目錄中建立一個檔案,並將檔案命名為 `com.hcl.domino.keep.info.richtext.spi.IncomingRichtextProcessor`。

3. 編輯檔案 `com.hcl.domino.keep.info.richtext.spi.IncomingRichtextProcessor` 並包含您建立的所有富文本擴展,例如:

    ```text
    com.example.AlwaysHiIncomingRichtextProcessor
    ```

!!!warning "重要"
    此檔案中宣告的所有類別都必須存在並實作 `IncomingRichtextProcessor` 類別。否則,嘗試使用 Domino REST API 載入時會發生錯誤。

#### 傳出富文本處理器

這處理當作為 GET 請求的回應傳回時,`richtext` 欄位中儲存的資料如何顯示。此處理器使用 `richTextAs` 查詢參數的值來知道要使用哪個傳出富文本處理器。

##### 內建傳出富文本處理器

有四個內建的傳出富文本處理器:

- `mime`
- `plain`
- `markdown`
- `html`

##### 建立您自己的傳出富文本處理器

1. 建立一個實作 `OutgoingRichtextProcessor` 的類別。

    目前,`OutgoingRichtextProcessor` 有三個方法。其中一個有預設實作。

    `getProcessorName` 是一個抽象方法,應該傳回一個 `String`,表示此傳入富文本處理器的名稱。它根據 GET 請求的 `richTextAs` 查詢參數檢查這個名稱,以知道要使用哪個傳出富文本處理器。

    `process` 是一個可以覆寫的抽象方法,用於指定如何在回應中表示富文本內容。

    `getPriority` 是一個傳回 `0` 的預設方法。您可以保留此方法,除非您有一個傳出富文本處理器與其他現有傳出富文本處理器的 `getProcessorName` 傳回值相同。數字越高,優先順序越高。

    範例傳出富文本處理器如下:

    ```java
    package com.example;

    import com.hcl.domino.DominoClient;
    import com.hcl.domino.data.Document;
    import com.hcl.domino.keep.info.richtext.spi.OutgoingRichtextProcessor;

    import io.vertx.core.json.JsonObject;

    /**
     * Always returns "Hello!" in the content of the Rich Text JSON response.
     */
    public class AlwaysHelloRichtextProcessor implements OutgoingRichtextProcessor {

      @Override
      public String getProcessorName() {
        return "alwayshello";
      }

      @Override
      public JsonObject process(DominoClient client, Document doc, String itemName) {
        return new JsonObject()
            .put("type", "text/plain")
            .put("encoding", "plain")
            .put("content", "Hello!");
      }

    }
    ```

2. 在 `src/main/resources/META-INF/services` 目錄中建立一個檔案,並將檔案命名為 `com.hcl.domino.keep.info.richtext.spi.OutgoingRichtextProcessor`。

3. 編輯檔案 `com.hcl.domino.keep.info.richtext.spi.OutgoingRichtextProcessor` 並包含您建立的所有富文本擴展,例如:

    ```text
    com.example.AlwaysHelloRichtextProcessor
    ```

!!!warning "重要"
    此檔案中宣告的所有類別都必須存在並實作 `OutgoingRichtextProcessor` 類別。否則,嘗試使用 Domino REST API 載入時會發生錯誤。

### 套用富文本擴展

完成建立富文本擴展後,就可以使用它了。透過執行以下命令為富文本擴展建立 JAR 檔案:

  ```shell
  mvn clean package
  ```

這會在 target 目錄中建立一個名為 `richtext-extension-1.0-SNAPSHOT.jar` 的 JAR 檔案。複製此 JAR 檔案並將其貼上到您的 KEEP JAR 所在的位置(Domino REST API 目錄)。

### 試用

#### 試用傳入富文本處理器

建立一個具有 `richtext` 欄位的表單。範例回應主體如下:

```json
{
  ...
  "Form": "SampleForm",
  "rtField": {
    "type": "alwayshi",
    "encoding": "plain",
    "content": "my content"
  },
  ...
}
```

請注意,富文本 JSON 中的 `type` 設定為您自己的傳入富文本處理器的名稱 `alwayshi`。

在執行請求之前,您應該將 `richTextAs` 查詢參數的值設定為 `plain`,以便您可以以純文字驗證 `richtext` 欄位的值。

執行請求後,您應該為 `richtext` 欄位獲得以下 JSON:

```json
{
  "type": "text/plain",
  "encoding": "plain",
  "content": "Hi!"
}
```

#### 試用傳出富文本處理器

要試用它,您可以呼叫任何具有 `richTextAs` 查詢參數的 API,並將其值設定為您的處理器名稱。

例如,如果您使用 `AlwaysHelloRichtextProcessor`,由於其 `getProcessorName` 方法傳回 `alwayshello`,如果您執行 API 並設定 `richTextAs=alwayshello`,您應該為 `richtext` 欄位獲得以下 JSON 值:

```json
{
  "type": "text/plain",
  "encoding": "plain",
  "content": "Hello!"
}
```
-->
