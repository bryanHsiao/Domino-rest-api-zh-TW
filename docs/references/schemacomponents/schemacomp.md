# Schema 元件

<!--Make yourself familiar with [Schema and Scope](schemascope.md) to make full use of this article.-->

schema 儲存中繼資料、表單定義、視圖定義和代理程式定義。所有這些都以 JSON 表示,盡可能基於 [OpenAPI 規範](https://swagger.io/specification/)。

## 表單定義 {: #form-definitions}

表單定義與*具有給定值的表單項目的文件*相關,而不是*具有給定名稱的表單設計元素*。[Admin UI](../usingwebui/index.md) 使用表單設計元素中列出的欄位,因此建立表單定義很方便。在執行時,REST API 不使用任何表單設計元素。

### 有用的連結 {: #useful-links}

教學

- [管理資料庫表單](../../tutorial/adminui.md#manage-database-forms)

參考資料

- [列出可用的資料庫表單](../usingwebui/schemaui.md#list-database-forms)
- [新增新表單 schema](../usingwebui/schemaui.md#add-new-form-schema)
- [啟用表單](../usingwebui/schemaui.md#activate-a-form)
- [變更表單設定](../usingwebui/schemaui.md#change-form-configuration)

## 視圖定義 {: #view-definitions}

視圖定義設定視圖可見性以及視圖欄的選擇和命名。它是一個條目陣列,描述視圖設計元素的名稱或別名(如果有)以及 UNID。視圖顯示包含的所有欄。

教學

- [管理資料庫視圖](../../tutorial/adminui.md#manage-database-views)
- [驗證示範資料庫的視圖](../../tutorial/postmancurl.md#verify-the-views-for-the-demo-database)
- [使用 Swagger UI 列出視圖](../../tutorial/swagger.md#list-views)

操作指南

- [編輯 schema 的資料庫視圖](../../howto/database/editviewcolumn.md)

參考資料

- [列出可用的資料庫視圖](../usingwebui/schemaui.md#list-database-views)
- [啟用視圖](../usingwebui/schemaui.md#activate-a-view)
- [編輯視圖](../usingwebui/schemaui.md#edit-a-view)

## 代理程式定義 {: #agent-definitions}

可以從 Domino REST API 呼叫合適的代理程式。

!!! note

    API 不檢查代理程式是否適合單獨呼叫。確保這一點是開發人員的責任。

教學

- [管理資料庫代理程式](../../tutorial/adminui.md#manage-database-agents)

操作指南

- [在 Admin UI 中列出可用的代理程式](../usingwebui/schemaui.md#list-database-agents)
- [在 Admin UI 中啟用代理程式](../usingwebui/schemaui.md#activate-an-agent)

參考資料

- [代理程式](https://help.hcl-software.com/dom_designer/14.0.0/basic/H_ABOUT_DESIGNING_AGENTS.html)
- [代理程式處理](../../topicguides/agents.md)
- [執行代理程式](../../topicguides/agents.md#running-agents)

<!--
## 中繼資料

!!! info

    章節開發中
-->
