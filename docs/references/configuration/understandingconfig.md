# 配置管理和覆蓋層次結構

Domino REST API 附帶預設配置設定。管理員可以透過將包含新配置的 JSON 檔案放入 `keepconfig.d` 目錄來覆寫這些設定。此外,在容器化環境中特別有用的環境變數也可以用於覆寫某些設定。

Domino REST API 的配置遵循**覆蓋檔案系統**方法,透過分層合併多個配置來源。這會產生一個最終的有效配置,結合了基礎設定、來自 `keepconfig.d` 的 JSON 檔案以及任何適用的環境變數。

## 配置來源和覆蓋過程

1. **基礎配置**  

    初始配置從安裝目錄或 `jar` 檔案內部載入。當 `jar` 檔案包含資源 `/config/config.json` 時,該檔案會貢獻給基礎配置。

    Domino REST API 附帶儲存在內部檔案 `config.json` 和 `security.json` 中的預設設定

2. **從 `keepconfig.d` 目錄覆蓋**  

    接下來,配置會被 Notes 資料目錄中 `keepconfig.d` 目錄內的 JSON 檔案覆蓋。這些檔案包含提供額外或覆寫設定的新配置。

3. **環境變數**  

    最後,環境變數可以覆寫 JSON 檔案中的任何設定。

![The call hierarchy](../../assets/images/ActualConfiguration.png){: style="height:60%;width:60%"}

## 配置層次結構和合併規則

- 所有配置來源都提供 JSON 資料,這些資料會相互覆蓋。
- 當兩個 JSON 物件包含相同的鍵時:
  - 覆蓋來源的鍵值**替換**較低層的值。
  - 陣列被**完全替換**,不會合併或附加。
- `keepconfig.d` 目錄中的 JSON 檔案按**字母順序**應用,這意味著最後載入的檔案可以覆寫先前的檔案。
- 此順序支援諸如透過將覆寫值放在以 `z-` 開頭的檔案中來臨時停用設定的用例,以確保它最後處理。

有關更多資訊,請參閱 [vert.x 覆寫規則](https://vertx.io/docs/vertx-config/java/#_overloading_rules)。

## 實際範例

假設您有以下配置和環境設定:


**config.json**

這是初始配置的範例。

```json
{
  "PORT": 8880,
  "AllowJwtMail": true,
  "versions": {
    "basis": {
      "path": "/schema/openapi.basis.json",
      "active": true
    }
  }
}
```

**a.json**

這是您儲存在 `keepconfig.d` 目錄中以覆蓋和更新初始配置的 JSON 檔案範例。

```json
{
  "dance": "tango",
  "PORT": 1234,
  "versions": {
    "basis": {
      "active": false
    },
    "special": {
      "path": "/schema/openapi.special.json",
      "active": true
    }
  }
}
```

**環境變數**

這是環境變數的範例。

`PORT=8564`

當範例 JSON 檔案合併並應用環境變數時,產生的合併配置如下所示:


```json
{
  "PORT": 8564,
  "AllowJwtMail": true,
  "dance": "tango",
  "versions": {
    "basis": {
      "path": "/schema/openapi.basis.json",
      "active": false
    },
    "special": {
      "path": "/schema/openapi.special.json",
      "active": true
    }
  }
}
```

## 其他資訊

- 覆蓋系統**不**允許從較低層移除鍵或物件。
- 要停用或取消啟動設定,請使用 `"active": false` 標誌或等效指示器,而不刪除鍵。
- 可以在管理端口上檢索當前配置(敏感資訊已遮罩),例如 `https://keep.yourserver.io:8889/config`。

<!--
# Understanding configuration

The configuration follows the concept of an [Overlay File System](https://en.wikipedia.org/wiki/OverlayFS). The base configuration is retrieved from the installation directory or `jar` files.

When jar files contain a resource `/config/config.json`, that configuration file is added to total configuration.

Then, it's overlaid with any JSON files in the `keepconfig.d` directory within the Notes data directory and then finally, with any environment parameters.

## Hierarchy

![The call hierarchy](../assets/images/ActualConfiguration.png)

All files contribute JSON, which are overlaid on top of each other. JSON elements with same names get overwritten. Arrays are replaced and not overwritten.

The JSON files in `keepconfig.d` are processed in alphabetical order. Last entry wins. This processing order allows you, for example, to disable elements temporarily through settings in a `z-final-words.json` file without impacting the permanent configuration.

For more information, see [vert.x overloading rules](https://vertx.io/docs/vertx-config/java/#_overloading_rules).

## Example

Given the files `config.json`, `a.json` and the environment variable `PORT=8564`, you get the result `result.json` as shown below:

### config.json

```json
{
  "PORT": 8880,
  "AllowJwtMail": true,
  "versions": {
    "basis": {
      "path": "/schema/openapi.basis.json",
      "active": true
    }
  }
}
```

### a.json

```json
{
  "dance": "tango",
  "PORT": 1234,
  "versions": {
    "basis": {
      "active": false
    },
    "special": {
      "path": "/schema/openapi.special.json",
      "active": true
    }
  }
}
```

Merge these 2 files and apply the environment variables.

### result.json

```json
{
  "PORT": 8564,
  "AllowJwtMail": true,
  "dance": "tango",
  "versions": {
    "basis": {
      "path": "/schema/openapi.basis.json",
      "active": false
    },
    "special": {
      "path": "/schema/openapi.special.json",
      "active": true
    }
  }
}
```

The actual result can be inspected on the Domino REST API management API, like [on a local install](http://localhost:8889/config).

## Important notes

> JSON overlay doesn't allow you to **remove** JSON elements. So, most settings have an `active` parameter that
> can be set to false in an overlay.
-->