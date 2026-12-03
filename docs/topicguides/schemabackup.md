# Schema 備份

Domino REST API 支援 schema 備份。以下圖表解釋了不同情境的流程。

![Schema backup diagram](../assets/images/SchemaBackups.png)

## 建立或編輯 Schema {: #create-or-edit-schema}

- 當開發人員建立或編輯 schema 時,Domino REST API 將 schema 儲存在應用程式資料庫中,並將 schema 提交給 schema 服務進行備份。
- Schema 服務計算每個資料庫或範本的校驗和,然後根據新的校驗和將 schema 儲存到 SchemaStore。

## 按計劃 {: #on-schedule}

- Domino REST API 按設定的計劃從應用程式資料庫讀取 schema,然後將 schema 提交給 Schema 服務進行檢查。
- Schema 服務計算校驗和,然後根據新的校驗和將 schema 儲存到 SchemaStore。

## 匯入 Schema {: #import-schema}

- Domino REST API 根據接收到的 schema 清單從 SchemaStore 讀取 schema,然後向開發人員呈現 schema 清單。
- 然後,Domino REST API 將呈現的 schema 儲存在應用程式資料庫中。
