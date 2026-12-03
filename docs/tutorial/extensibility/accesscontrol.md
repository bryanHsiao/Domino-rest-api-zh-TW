# 存取控制

Domino REST API 遵循 Domino 的存取控制，沒有例外。但是，您可以進一步加強安全性，以針對個別存取需求進行非常具體的設定。

## 存取註解 {: #access-annotations}

您可以使用一系列 [Java 註解](https://en.wikipedia.org/wiki/Java_annotation)來裝飾每個請求類別，以記錄並早期強制執行存取需求：

- `@MinimumAcl(AclLevel)` - 指定所需的 ACL 存取權限。雖然 *Editor* 存取權限足以更新文件，但您可以指定此函式需要 *Designer* 存取權限。
- `@AclAttributes(AclAccessFlags)` - 需要特定的旗標，例如 `CreateDocuments` 或 `CreateSharedFoldersViews`，也就是 ACL 中的各個核取方塊。
- `@AclRoles(String[])` - 使用者必須具有其中一個角色才能執行操作。
- `@ServerAclSecurity(ServerAclType)` - 需要伺服器 ACL 項目，例如 `SERVER_ADMIN`、`FULL_ADMIN`、`DATABASE_ADMIN` 等。
- `@ServerEclSecurity(ServerEclType)` - 需要執行權限，例如 `RUN_UNRESTRICTED_CODE`、`RUN_RESTRICTED_CODE` 和 `RUN_FORMULA`。

所以您的類別可能看起來像這樣：

```java
@MinimumAcl(AclLevel.AUTHOR)
@AclAttributes({AclAccessFlags.CreateDocuments})
@AclRoles({"Approver"})
public class SubmitDecision extends AsyncDominoJNXJson {
  public void process(final DbRequestParameters<JsonObject> request) throws Exception {
    request.validate();
    // Your code goes here
  }
}
```

## 輔助方法 {: #helper-methods}

有許多輔助方法可用於執行常見檢查。其中大多數可以在 `KeepJnxSession` 中找到，或者作為 `DocumentFunctions` 中的靜態方法。查看 JavaDoc 以取得詳細資訊：

- `Optional<Document> session.getDocumentByUNID(request.db, unid, DocumentScope.VALID_DOCUMENTS_ONLY)`
- `Document validateDocumentAccessRequest(final Database db, final String unid, final DocumentAccess docAccess, final Optional<KeepRequestId> requestId)`
- `Document createDocFromJson(final Database db, final JsonObject body)`
- `void updateDocumentFromJson(final JsonObject jsonSource, final Document doc)`
- `JsonObject DocumentFunctions.document2Json(doc, includeMeta)`

典型的程式碼模式如下所示：

```java
// Get a specific document
final Optional<Document> optionalNote = request.session.getDocumentByUNID(request.db, unid, DocumentScope.VALID_DOCUMENTS_ONLY);

// Throw an error
final Document note = optionalNote.orElseThrow(() -> new KeepExceptionNotFound(KeepExceptionStrings.NO_DOCUMENT_ACCESS, unid));

// Create a new doc
final Document note = optionalNote.orElse(() -> db.createDocument());
```

## 特權操作 {: #privileged-operations}

Web 應用程式中的典型需求是需要操作特定的提升權限。例如，如果您希望 `ApprovalLog.nsf` 的預設存取權限為 Reader，以便沒有人可以手動建立或更改文件，但 `SubmitDecision` 中的程式碼需要能夠建立。對於這種情況，`KeepJnxSession` 允許使用伺服器權限作為伺服器執行操作。

來自[業務邏輯](./businesslogic.md)的修改後程式碼如下所示：

```java
    try (KeepClient kc = request.session.getClientAsIDUser(); // Session as server
        Database approvalLog = kc.openDatabase("ApprovalLog.nsf")) {
      // Write to log
      Document logEntry = approvalLog.createDocument();
      logEntry.replaceItemValue("Form", "logentry");
      // like before
      logEntry.save();

      // Update document
      // like before
      doc.save();
    } catch (Exception e) {
      logger.error(e.getMessage());
      throw e;
    }
```

!!! failure "重要"

    雖然這允許進行嚴格的存取控制，但如果不仔細實作，可能會適得其反。

## 下一步 {: #next-step}

前往[部署](deployment.md)。
