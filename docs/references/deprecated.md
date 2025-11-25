# 已棄用的功能

以下功能從此版本和未來版本中棄用。

## v1.0.9

|棄用項目|建議|其他資訊|
|:----|:----|:----|
|大多數 admin-v1 端點在 `dataSource` 參數中使用 `dataSource` 或 NSF 路徑。|使用參數 `nsfPath` 指定 NSF 的路徑。|在 `dataSource` 參數中使用 `dataSource` 或 NSF 路徑已被棄用。|

<!--## v1.0.7

|Deprecation|Recommendation|Additional information|
|:----|:----|:----|
|Use of `dataSource` or a path to an NSF in the `dataSource` parameter by most admin-v1 endpoints.|Use the parameter `dataSource` for a valid `dataSource` or the parameter `nsfPath` to specify the path to an NSF.|The use of `dataSource` or path to an NSF in the `dataSource` parameter is still supported but will be removed in **Domino REST API v1.0.9**. Until then, found usage will be logged in the `domino-keep.log` file, and the response for that call will contain the header `X-API-Status : deprecated`.|-->