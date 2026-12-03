# 資料格式

## Domino 和 JSON 資料格式 {: #domino-and-json-data-formats}

Domino REST API 在原生 Domino 結構和 JSON schema 衍生格式之間轉換資料。由於此轉換不是一對一映射,請參閱以下表格以了解支援的轉換詳細資訊:
<!--The Domino REST API translates between native Domino and JSON schema derived data. Since it isn't a 1:1 mapping, refer to the following tables:-->

### 單一值,JSON 到 Domino {: #single-values-json-to-domino}

| Schema     | JSON 原生 | Text[^1] | Number | Date | RichText |
| :---- | :---- | :---- | :---- | :---- | :---- |
| String       | String      | &#10003; | &#10003;| &#10003;| &#10003;|
| Password     | String      | &#10003; | &#10003;| &#10003;| &#10003;|
| int32        | Number      | &#10003; | &#10003;| &#10003;| &#10003;|
| int64        | Number      | &#10003; | &#10003;| &#10003;| &#10003;|
| Float        | Number      | &#10003; | &#10003;| &#10003;| &#10003;|
| Double       | Number      | &#10003; | &#10003;| &#10003;| &#10003;|
| Date         | String      | &#10003; | &#10003;| &#10003;| &#10003;|
| DateTime     | String      | &#10003; | &#10003;| &#10003;| &#10003;|
| Byte         | String      | &#10003; | &#10003;| &#10003;| &#10003;|
| Boolean      | Boolean     | &#10003; | &#10003;| &#10003;| &#10003;|
| Names        | String      | &#10003; | &#10003;| &#10003;| &#10003;|
| Readers      | String      | &#10003; | &#10003;| &#10003;| &#10003;|
| Authors      | String      | &#10003; | &#10003;| &#10003;| &#10003;|
| RichText[^2] | String      | &#10003; | &#10003;| &#10003;| &#10003;|
| RichText[^2] | Object      | &#10003; | &#10003;| &#10003;| &#10003;|

[^1]: Text 包括 Names、Authors、Readers
[^2]: RichText 可以是 Base64 中的 MIME、純文字或物件

![Notes field hierarchy](../../assets/images/FieldStructure.png)

### 多值 JSON 到 Domino {: #multi-values-json-to-domino}

傳入的 JSON 資料作為 JSON 陣列接收,並轉換為多值 Notes 項目。上表中概述的規則適用。

### 單一值,Domino 到 JSON {: #single-values-domino-to-json}

Domino 文件可能包含或不包含預期的項目,並且這些項目可能並不總是符合預期的資料格式。下表總結了支援哪些情況:

| Schema     | JSON 原生 | Text | Number | Date | RichText |
| :---- | :---- | :---- | :---- | :---- | :---- |
| String       | String      | &#10003; | &#10003;| &#10003;| &#10003;|
| Password     | String      | &#10003; | &#10003;| &#10003;| &#10003;|
| int32        | Number      | &#10003; | &#10003;| &#10003;| &#10003;|
| int64        | Number      | &#10003; | &#10003;| &#10003;| &#10003;|
| Float        | Number      | &#10003; | &#10003;| &#10003;| &#10003;|
| Double       | Number      | &#10003; | &#10003;| &#10003;| &#10003;|
| Date         | String      | &#120;   | &#120;  | &#10003;| &#120;  |
| DateTime     | String      | &#120;   | &#120;  | &#10003;| &#120;  |
| Byte         | String      | &#10003; | &#10003;| &#10003;| &#10003;|
| Boolean      | Boolean     | &#10003; | &#10003;| &#10003;| &#10003;|
| Names        | String      | &#10003; | &#10003;| &#10003;| &#10003;|
| Readers      | String      | &#10003; | &#10003;| &#10003;| &#10003;|
| Authors      | String      | &#10003; | &#10003;| &#10003;| &#10003;|
| RichText[^3] | Object      | &#10003; | &#10003;| &#10003;| &#10003;|

[^3]: RichText 始終作為 JSON 物件傳回。有關更多資訊,請參閱 [Rich Text](./richtext/index.md)。

### 多值,Domino 到 JSON {: #multi-values-domino-to-json}

- 多值作為 JSON 陣列檢索。
- 當在 schema 中定義為單一值,但包含超過 1 個值時,僅傳回第一個值。
