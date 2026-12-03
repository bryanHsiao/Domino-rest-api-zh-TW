# 架構和範圍

要有效使用和操作 Domino REST API,了解其關鍵概念、它們如何應用以及管理它們的相關責任非常重要。

## 架構 {: #schema}

架構是位於 NSF 資料庫內部的設計元素。它定義了透過 REST API 可以讀取和寫入哪些資料。對於視圖、資料夾和代理程式,架構從現有的 Domino 設計元素中縮小範圍。

### 表單項目,而非表單設計元素 {: #form-item-not-form-design-element}

在架構中提到**表單**時,這是不同的。**表單**定義適用於具有指定值的表單項目的文件。即使 NSF 中沒有表單設計元素,REST API 也能運作,否則在 Notes 客戶端或使用 nhttp 時將難以使用。

換句話說:

- 表單設計元素對於客戶端中的文件,就像表單架構對於 REST API 一樣。
- 表單架構可以做更多,有關更多資訊,請參閱 [The Barbican](../extensibility/barbican.md#form-modes)。
- 架構是 Domino 開發人員的責任。

## 範圍 {: #scope}

範圍是資料庫呈現給 REST API 使用者的名稱。一旦發布,變更範圍就很困難,因為所有 API 使用者都需要更新其參考。這使得範圍成為比使用 NSF 檔案路徑或副本 ID 更穩定和可管理的識別碼。

每個範圍都透過 REST 目錄中的條目映射到 NSF 資料庫,目前是 `KeepConfig.nsf`。管理範圍是 Domino 管理員的責任。

有關更多資訊,請參閱 [範圍](scopes.md)。

## 有用的連結 {: #useful-links}

教學

- [使用 Admin UI](../../tutorial/adminui.md)
- [Lab 03 - 架構探索](../../tutorial/walkthrough/lab-03.md)
- [Lab 04 - 其他範圍和架構](../../tutorial/walkthrough/lab-04.md)
- [使用 Postman 和 curl 建立範圍](../../tutorial/postmancurl.md#create-a-scope)
- [使用 Postman 和 curl 建立架構](../../tutorial/postmancurl.md#create-a-schema)
- [在 Quick Config 中建立架構和範圍的步驟](../../tutorial/walkthrough/lab-02.md#procedure)

操作指南

- [在架構定義中使用外部名稱](../../howto/database/externalnames.md)
- [Domino REST API 架構](../../howto/database/enablingadb.md#the-domino-rest-api-schema)
- [透過架構和範圍啟用資料庫](../../howto/database/enablingadb.md#enabling-a-database-via-schema-and-scope)
- [新增模式](../usingwebui/schemaui.md#add-a-mode)
- [複製模式](../usingwebui/schemaui.md#clone-a-mode)
- [比較模式](../usingwebui/schemaui.md#compare-modes)

參考資料

- [架構管理](../usingwebui/schemaui.md)
- [範圍](../schemacomponents/scopes.md)
- [範圍管理](../usingwebui/scopeui.md)
- [資料庫、架構和範圍](../../topicguides/understanding.md#databases-schemas-and-scopes)
- [表單和別名處理](../usingdominorestapi/formnames.md)
