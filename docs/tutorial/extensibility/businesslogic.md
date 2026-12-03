# 實作業務邏輯

為了實作該功能，涉及兩個 Java 類別。一個是處理程序類別，用於接收 HTTP 請求並將其轉發到 Eventbus 上。另一個是 dbrequest 類別，用於執行資料庫互動。

對於 JSON 輸入/輸出的最常見用例，預設處理程序執行所有必要的操作，不需要自訂程式碼。

![Default handler](../../assets/images/HTTPtoEventBus.png)

## 處理程序 (Handlers)

處理程序是初始 REST 處理的一部分，其中包括：

- 檢查 JWT Token 的有效性
- 檢查是否符合 API 規範（所有必填欄位都存在，如果 API 中有指定，則拒絕額外欄位）
- 收集 EventBus 的所有參數和主體
- 為陣列或 blob 傳回準備分塊回應類型

所有這些都已處理完畢。

## DBRequests

有兩個 OperationID 需要處理：`getApprovals` 和 `submitDecision`。它們都作用於 `dataSource` 查詢參數中指定的資料庫，並接受/傳回 JSON 資料。<!--There is some overlap in utility methods needed, we shall entertain a utility class for that.-->鑑於所需的實用方法有所重疊，可考慮為此使用一個實用類別。兩者都繼承抽象類別 `AsyncDominoJNXJson`，該類別只需要實作 `process` 方法。

## DbRequestParameters<?> 入門 {: #primer-on-dbrequestparameters}

該類別提供了對實作自訂功能所需的一切的便捷存取：

| 屬性 / 方法 | 類型 | 用途 |
| ------------------------ | -------------- | -------------------------------------------------- |
| `client`                 | DominoClient   | 存取 Domino API                           |
| `db` or `db()`           | DominoDatabase | dataSource 中指定的資料庫               |
| `incoming`               | JSON Object    | 所有參數、標頭、主體                      |
| `factory`                | Keepfactory    | 存取輔助物件和方法                 |
| `session` or `session()` | KeepJNXSession | 常規操作、使用者、其他資料庫的進入點 |
| emit(JsonObject)         | void           | 發送資料回傳，可以被呼叫多次    |

還有更多，請查看 JavaDoc 以取得詳細資訊。

簡而言之，`process` 方法需要至少呼叫 `emit()` 一次或拋出錯誤。當傳回類型是陣列時，它可以多次呼叫 `emit()`。

### 要拋出的錯誤 {: #errors-to-throw}

雖然您可以拋出任何 [Exception](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Exception.html) 來終止失敗的操作，但 DRAPI 有一組 Exception 類別，用於確定異常如何映射到 HTTP 狀態碼。

![KEEP Exceptions](../../assets/images/KeepErrors.png){: style="height:80%;width:80%"}

### GetApprovals

`process` 方法可能如下所示：

```java

final static String APPROVAL_VIEW_NAME = "PendingApprovalByApprover";

  @Override
  public void process(DbRequestParameters<JsonObject> request) throws Exception {

    final String approver = request.session.getUserName();
    final DominoCollection view = request.db.openCollection(APPROVAL_VIEW_NAME)
        .orElseThrow(() -> new KeepExceptionWrongDataRequest("database is not approval enabled"));

    final CollectionSearchQuery searchQuery = view.query()
        .readColumnValues()
        .selectByKey(approver, true);

    List<CollectionEntry> result = searchQuery.collectEntries(0, Integer.MAX_VALUE);

    result.stream()
        .map(this::entryToJson)
        .filter(Optional::isPresent)
        .map(Optional::get)
        .forEach(request::emit);

  }
```

輔助方法 `entryToJson` 將 `CollectionEntry` 轉換為 JsonObject，作為結果陣列的一部分發送回 HTTP。

??? tip "風格：Optional 優於 null"

    沒有人喜歡 [null](https://www.infoq.com/presentations/Null-References-The-Billion-Dollar-Mistake-Tony-Hoare/)(PointerExceptions)。因此，作為一種風格決策，DRAPI 不傳回 `null`（除非它壞了），而是傳回 Java 的 [Optional](https://www.baeldung.com/java-optional)，這使得程式碼中的意圖更加明顯。

    而不是

    ```java
    SomeObject some = someFunction();
    if (some == null) {
        doTheNullCase();
    } else {
        doTheGoodCase(some);
    }
    ```

    您會編寫更清晰的程式碼：

    ```java
    // When you have a default fallback
    SomeObject some = someOptional().orElse(makeDefault());
    // When no value raises an error
    SomeObject some = someOptional().orElseThrow(new ShitHappenedException());
    // When you only are interested in an existing result
    someOptional().ifPresent(this::doTheGoodCase);
    // Java > 8 has more options, check them out
    ```

```java
  static final List<String> COLUMN_NAMES =
      Arrays.asList("requestor", "value", "status", "subject", "submission");

   Optional<JsonObject> entryToJson(final CollectionEntry source) {
    final JsonObject result = new JsonObject();
    final List<String> missing = new ArrayList<>();
    final String unid = source.getUNID();
    result.put("unid", unid);
    COLUMN_NAMES.forEach(colName -> {
      final Object colValue = source.get(colName);
      if (colValue != null) {
        result.put(colName, colValue);
      } else {
        missing.add(colName);
      }
    });
    // We don't send incomplete records
    if (missing.isEmpty()) {
      logger.trace("Record {} processed {}", unid, source.toString());
      return Optional.of(result);
    }
    logger.error("record {} has missing columns: {}", unid, missing);
    return Optional.empty();
  }
```

### SubmitDecision

程式碼類似。您檢查文件是否存在並且處於當前使用者可以批准的狀態，在 ApprovalLog 中央資料庫中記錄決定，並更新文件。

```java
 @Override
  public void process(DbRequestParameters<JsonObject> request) throws Exception {

    request.validate();

    final String unid = request.incoming.getString("unid");
    final String status = request.incoming.getString("status");
    final Optional<String> delegee = Optional.ofNullable(request.incoming.getString("delegee"));

    final Document doc = this.isTheRequestGoodToGo(request.session, request.db, unid, status);
    final Date now = new Date();

    try (Database approvalLog = request.session.getDatabaseDomino("ApprovalLog.nsf")) {
      // Write to log
      Document logEntry = approvalLog.createDocument();
      logEntry.replaceItemValue("Form", "logentry");
      logEntry.replaceItemValue("unid",unid);
      logEntry.replaceItemValue("StatusOld",doc.getItemValue("status"));
      logEntry.replaceItemValue("StatusNew",status);
      logEntry.replaceItemValue("Approver",request.session.getUserName());
      delegee.ifPresent(d -> logEntry.replaceItemValue("Delegee", delegee));
      logEntry.replaceItemValue("TransactionDate",now);
      logEntry.save();

      // Now update document
      if (delegee.isPresent() && "delegated".equals(status)) {
        doc.replaceItemValue("Approver",delegee.get());
        doc.replaceItemValue("Status","pending");
      } else {
        doc.replaceItemValue("Approver",request.session.getUserName());
        doc.replaceItemValue("Status",status);
      }
      doc.save()
    } catch (Exception e) {
      logger.error(e.getMessage());
      throw e;
    }

    JsonObject happyResult = new JsonObject()
        .put("StatusCode", "200")
        .put("Status", String.format("Decision %s recorded for %s",status,unid));

    request.emit(happyResult);

  }

    Document isTheRequestGoodToGo(final KeepJnxSession session, final Database db, final String unid, final String status)
      throws KeepException {
    Document doc = session.validateDocumentAccessRequest(db, unid, DocumentAccess.WRITE, this.getRequestId());
    String docStatus = doc.get("Status", String.class, "Unknown");
    String approver = doc.get("Approver", String.class, "Unknown");
    if ("approved".equals(docStatus) || "rejected".equals(docStatus)) {
      throw new KeepExceptionWrongDataRequest("Request is already %s", docStatus);
    }
    if (!session.getUserName().equals(approver)) {
      throw new KeepExceptionWrongDataRequest("Request can only be approved by %s", approver);
    }
    return doc;
  }
```

## 測試 {: #testing}

編譯 Jar 並將其放入 Domino REST API 的 `libs` 資料夾中。重新啟動 Domino REST API，它應該會出現，然後使用 curl 或 Bruno 進行測試。

## 下一步 {: #next-step}

前往[存取控制](accesscontrol.md)。

<!--## Let's connect

"feedback.md"-->
