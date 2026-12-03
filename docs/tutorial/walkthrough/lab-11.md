# Lab 11 - Domino REST API 配置

Domino REST API 提供了廣泛的配置功能，以滿足不同的使用場景。

## 您將學到什麼 {: #what-youll-learn}

- 如何微調 Domino REST API 配置。
- 如何啟用或停用 API 端點。

## 開始之前 {: #before-you-begin}

您的 Domino 伺服器必須正在運行。

## 程序 {: #procedure}

所有配置設定都儲存在放置於 `keepconfig.d` 目錄中的 JSON 檔案中。檔案按字母順序載入，如果有衝突的設定，最後載入的檔案中的項目優先。進行任何更改後，您必須重新啟動 Domino REST API 才能使更新生效。有關更多資訊，請參閱 [配置管理和覆蓋層次結構](../../references/configuration/understandingconfig.md)。

### 更新 CORS 設定 {: #update-cors-settings}

=== "從 Domino REST API v1.1.3 開始"

    **從 Domino REST API v1.1.3 開始**，CORS 使用 Regex。有關更多資訊，請參閱 [CORS 現在使用 Regex](../../whatsnew/v1.1.3.md#cors-is-now-using-regex)。

    ```json
    {
      "CORS": {
        "^https?:\\/\\/localhost$": true,
        "^https?:\\/\\/.*\\.local$": false,
        "^https?:\\/\\/yourDomain\\.com$": true
      }
    }
    ```

    其中：

    - `^` &rarr; 字串開頭
    - `http` &rarr; 文字字串 `http`
    - `s?` &rarr; 可選的字串 `s`
    - `\\/` &rarr; 雙重跳脫字串 `/`
    - `.*` &rarr; 一個或多個任何類型的字元
    - `\\.` &rarr; 雙重跳脫字串 `.`
    - `$` &rarr; 字串結尾

    !!! note

        在 JSON 內部，Regex 的 `\` 會被跳脫為 `\\`。

=== "從 Domino REST API v1.0 到 v1.1.2"

    ```json
    {
      "CORS": {
        "localhost": true,
        ".local": false,
        "yourDomain.com": true
      }
    }
    ```

    ![CORS Settings](img/CORS.png)

### 停用 PIM 存取 {: #disable-pim-access}

```json
{
  "versions": {
    "pim": {
      "active": true
    }
  },
  "verticles": {
    "PIM": {
      "active": false
    },
    "Firehose": {
      "active": false
    }
  }
}
```

![PIM disabled](img/DisablePIM.png)

### 停用管理端點和 UI {: #disable-admin-endpoints-and-ui}

```json
{
  "versions": {
    "setup": {
      "active": false
    }
  },
  "verticles": {
    "Design": {
      "active": false
    },
    "KeepAdmin": {
      "active": false
    }
  },
  "webapps": {
    "webjars": {
      "active": false
    }
  }
}
```

![Disable Setup](img/DisableSetup.png)

### 啟用 OAuth {: #enable-oauth}

```json
{
  "oauth": {
    "active": true,
    "database": "oauth.nsf",
    "authCodeExpiresIn": 120,
    "accessTokenExpiresIn": 3600,
    "refreshTokenExpiresIn": 525600,
    "url": "http://localhost:8880"
  }
}
```

![Enable OAuth](img/EnableOAuth.png)

## 如何驗證 {: #how-to-verify}

- 使用 Swagger UI 檢查可用的 API 端點。
- 使用命令列工具（如 curl）測試端點回應。

## 探索事項 {: #things-to-explore}

- [Domino REST API 文件](https://opensource.hcltechsw.com/Domino-rest-api/index.html)

- [Discord 討論區](https://discord.com/invite/jmRHpDRnH4)

- 嘗試其他配置參數，例如：
    - 停用 Domino 登入
    - 啟用預覽功能
    - 更新 `nsfExclusions`

<!--
## Duration 20 min

## What you will learn

- Fine tune KEEP configuration
- Switch on/off API endpoints

![KEEP configuration](img/ActualConfiguration.svg){: style="height:80%;width:80%"}

## Prerequisites

- Domino running

## Steps

All configuration settings are kept in JSON files you place in `keepcofig.d`. Files are loaded in alphabetical order. When you have conflicting entries, the last one wins. After a change the REST API needs to be reloaded.

### Update CORS settings

=== "Starting Domino REST API v1.1.3"

    **Starting Domino REST API v1.1.3**, CORS uses Regex. For more information, see [CORS is now using Regex](../../whatsnew/v1.1.3.md#cors-is-now-using-regex).

    ```json
    {
      "CORS": {
        "^https?:\\/\\/localhost$": true,
        "^https?:\\/\\/.*\\.local$": false,
        "^https?:\\/\\/yourDomain\\.com$": true
      }
    }
    ```

    wherein:

    - `^` &rarr; beginning of the string
    - `http` &rarr; the literal string `http`
    - `s?` &rarr; optional the string `s`
    - `\\/` &rarr; double escape the string `/`
    - `.*` &rarr; one or more characters of any type
    - `\\.` &rarr; double escape the string `.`
    - `$` &rarr; end of string

    !!! note

        Inside JSON, the `\` of Regex gets escaped to `\\`.

=== "From Domino REST API v1.0 to v1.1.2"

    ```json
    {
      "CORS": {
        "localhost": true,
        ".local": false,
        "yourDomain.com": true
      }
    }
    ```

    ![CORS Settings](img/CORS.png)

### Disable PIM access

```json
{
  "versions": {
    "pim": {
      "active": true
    }
  },
  "verticles": {
    "PIM": {
      "active": false
    },
    "Firehose": {
      "active": false
    }
  }
}
```

![PIM disabled](img/DisablePIM.png)

### Disable Admin Endpoints and UI

```json
{
  "versions": {
    "setup": {
      "active": false
    }
  },
  "verticles": {
    "Design": {
      "active": false
    },
    "KeepAdmin": {
      "active": false
    }
  },
  "webapps": {
    "webjars": {
      "active": false
    }
  }
}
```

![Disable Setup](img/DisableSetup.png)

### Enable OAuth

```json
{
  "oauth": {
    "active": true,
    "database": "oauth.nsf",
    "authCodeExpiresIn": 120,
    "accessTokenExpiresIn": 3600,
    "refreshTokenExpiresIn": 525600,
    "url": "http://localhost:8880"
  }
}
```

![Enable OAuth](img/EnableOAuth.png)

## How to check

- check with swagger
- check with curl

## Things to explore

- [Domino REST API documentation](https://opensource.hcltechsw.com/Domino-rest-api/index.html)

- [Discord discussion](https://discord.com/invite/jmRHpDRnH4)

- Mess with other parameters:
    - disable Domino login
    - enable Preview features
    - update NsfExclusions
-->