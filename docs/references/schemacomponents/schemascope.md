# Schema 和 scope

要有效使用和操作 Domino REST API,了解其關鍵概念、它們如何應用以及管理它們的相關責任非常重要。

## Schema {: #schema}

Schema 是位於 NSF 資料庫內部的設計元素。它定義了透過 REST API 可以讀取和寫入哪些資料。對於視圖、資料夾和代理程式,schema 從現有的 Domino 設計元素中縮小範圍。

### 表單項目,而非表單設計元素 {: #form-item-not-form-design-element}

在 schema 中提到**表單**時,這是不同的。**表單**定義適用於具有指定值的表單項目的文件。即使 NSF 中沒有表單設計元素,REST API 也能運作;而這樣的 NSF 若在 Notes 用戶端或透過 nhttp 使用,會相當困難。

換句話說:

- 表單設計元素對於用戶端中的文件,就像表單 schema 對於 REST API 一樣。
- 表單 schema 可以做更多,有關更多資訊,請參閱 [The Barbican](../extensibility/barbican.md#form-modes)。
- Schema 是 Domino 開發人員的責任。

## Scope {: #scope}

Scope 是資料庫呈現給 REST API 使用者的名稱。一旦發布,變更 scope 就很困難,因為所有 API 使用者都需要更新其參考。這使得 scope 成為比使用 NSF 檔案路徑或副本 ID 更穩定和可管理的識別碼。

每個 scope 都透過 REST 目錄(目前是 `KeepConfig.nsf`)中的條目映射到 NSF 資料庫。管理 scope 是 Domino 管理員的責任。

有關更多資訊,請參閱 [Scope](scopes.md)。

## 有用的連結 {: #useful-links}

教學

- [使用 Admin UI](../../tutorial/adminui.md)
- [Lab 03 - Schema 探索](../../tutorial/walkthrough/lab-03.md)
- [Lab 04 - 其他 scope 和 schema](../../tutorial/walkthrough/lab-04.md)
- [使用 Postman 和 curl 建立 scope](../../tutorial/postmancurl.md#create-a-scope)
- [使用 Postman 和 curl 建立 schema](../../tutorial/postmancurl.md#create-a-schema)
- [在 Quick Config 中建立 schema 和 scope 的步驟](../../tutorial/walkthrough/lab-02.md#procedure)

操作指南

- [在 schema 定義中使用外部名稱](../../howto/database/externalnames.md)
- [Domino REST API Schema](../../howto/database/enablingadb.md#the-domino-rest-api-schema)
- [透過 Schema 和 Scope 啟用資料庫](../../howto/database/enablingadb.md#enabling-a-database-via-schema-and-scope)
- [新增模式](../usingwebui/schemaui.md#add-a-mode)
- [複製模式](../usingwebui/schemaui.md#clone-a-mode)
- [比較模式](../usingwebui/schemaui.md#compare-modes)

參考資料

- [Schema 管理](../usingwebui/schemaui.md)
- [Scope](../schemacomponents/scopes.md)
- [Scope 管理](../usingwebui/scopeui.md)
- [資料庫、schema 和 scope](../../topicguides/understanding.md#databases-schemas-and-scopes)
- [表單和別名處理](../usingdominorestapi/formnames.md)
