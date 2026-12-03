# 保留的表單模式名稱

在 Domino REST API 中，表單模式（Form Mode）用來指定可以使用表單項目中的表單名稱讀取或寫入文件的哪些資料。只要是小寫且不含特殊字元，您可以取任何名稱，但有某些表單模式名稱是保留的，具有特定用途。

## default

`default` 模式是在以下情況使用的標準模式：

- 讀取或建立文件
- 沒有明確指定 `mode=` 參數

## dql

`dql` 模式指定使用 [DQL](https://help.hcltechsw.com/dom_designer/12.0.1/basic/dql_overview.html) 查詢文件時要傳回哪些欄位。如果表單沒有 `dql` 模式，DQL 查詢就不會傳回該表單的任何資料。

## odata

`odata` 模式定義 OData 端點為該表單公開哪些資料。Domino REST API 支援 [Open Data Protocol (OData)](https://www.odata.org)，如果表單沒有 `odata` 模式，OData 查詢就不會傳回該表單的任何資料。

## raw

`raw` 模式供 `/api/v1/raw` 端點使用。用戶端透過 `/api/v1/raw` 請求資料時，表單必須定義 `raw` 模式，而且目前使用者必須具有 `raw` 模式定義中 `@formula` 所表達的存取權限。由於此模式可能未經轉換就公開所有欄位，通常只限管理員或支援人員使用。

!!! note

    `raw` 會完全依照儲存的樣子傳回所有欄位，不做任何轉換或調整。

## vsheet

`vsheet` 模式供[虛擬試算表](../../howto/production/virtualsheet.md)功能使用。它必須包含表單上的所有欄位，因為它允許類似視圖的編輯方式，並將變更儲存回文件。如果缺少 `vsheet` 模式，虛擬試算表功能就無法儲存編輯內容。

<!--
使用表單模式來指定可以使用表單項目中的表單名稱讀取或寫入文件的資料。雖然您可以自由選擇任何名稱(小寫,無特殊字元),但有些名稱具有特殊用途,即:

## default

`default` 模式,顧名思義,是在建立或讀取文件時的預設值,並且在沒有明確指定 `mode=` 參數的情況下使用

## dql

當透過 [DQL](https://help.hcltechsw.com/dom_designer/12.0.1/basic/dql_overview.html) 查詢資料時,表單需要 `dql` 模式來傳回值。該模式指定傳回哪些資料。如果表單沒有 `dql` 模式,則在 DQL 查詢中不會為該表單傳回任何資料。

## odata

`odata` 模式讓您定義透過 OData 端點傳遞的資料。API 支援 OData 標準 [Open Data Protocol(OData)](https://www.odata.org)。如果表單沒有 `odata` 模式,則 OData 不會為該表單傳回任何資料。

## raw

`/api/v1/raw` 端點需要。端點 `/api/v1/raw` 僅在請求的表單存在模式 `raw` 且使用者具有在 raw 模式定義的 @formula 中表達的權限時才會傳回資料。通常,您希望將 raw 存取限制為管理員和支援使用者。

## vsheet

[虛擬試算表功能](../../howto/production/virtualsheet.md)使用 `vsheet` 模式將對每個視圖條目所做的變更儲存到其各自的文件中。建議此模式包含表單具有的所有欄位。沒有此模式,虛擬試算表功能將無法儲存任何變更。

!!!note
    `raw` 模式傳回所有欄位,無需轉換或調整。

-->
