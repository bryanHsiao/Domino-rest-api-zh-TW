# Domino REST API 應用程式

## 將您的應用程式連接到 Domino REST API {: #connecting-your-application-to-domino-rest-api}

任何程式語言都能夠連接到 REST API。根據您的方法,有一些特殊性需要注意。

基於用戶端和基於伺服器的應用程式會分開處理。**基於用戶端的應用程式**可以存取已標記為 **Open Access** 的資料庫,而**基於伺服器的應用程式**可以提供應用程式 ID 和應用程式金鑰以獲得不同層級的存取權限。

### 基於瀏覽器的應用程式 {: #browser-based-applications}

基於瀏覽器的應用程式(ReactJS、Angular、Vue、VanillaJS)可以託管在與 Domino REST API 的 URL 不同的伺服器上。要啟用對 Domino REST API 的存取(除了使用者的憑證之外),需要設定 [CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS) 以允許從提供靜態檔案的伺服器存取 Domino REST API。這在 `security.json` 的 `CORS` 部分中設定。您需要新增您的網域並將其設定為 `true`。為了簡化企業部署,僅檢查網域結尾。這意味著 `acme.com` 涵蓋 `www.acme.com`、`hr.acme.com` 甚至 `one.two.three.acme.com`。

=== "從 Domino REST API v1.1.3 開始"

    **從 Domino REST API v1.1.3 開始**,CORS 使用 Regex。有關更多資訊,請參閱 [CORS is now using Regex](../../whatsnew/v1.1.3.md#cors-is-now-using-regex)。

    `security.json` 中的預設條目應如下所示:

    ```json
    {
      "CORS": {
        "^https?:\\/\\/localhost$": true,
        "^https?:\\/\\/hcl\\.com$": true,
        "^https?:\\/\\/.*\\.local$": true
        
      }
    }
    ```

    如果您停用預設並啟用 `acme.com`,您可以建立具有此內容的 `security.json`:

    ```json
    {
      "CORS": {
        "^https?:\\/\\/localhost$": false,
        "^https?:\\/\\/hcl\\.com$": false,
        "^https?:\\/\\/.*\\.local$": false,
        "^https?:\\/\\/acme\\.com$": true
      }
    }
    ```

    其中:

    - `^` &rarr; 字串的開頭
    - `http` &rarr; 文字字串 `http`
    - `s?` &rarr; 可選字串 `s`
    - `\\/` &rarr; 雙重跳脫字串 `/`
    - `.*` &rarr; 任何類型的一個或多個字元
    - `\\.` &rarr; 雙重跳脫字串 `.`
    - `$` &rarr; 字串結尾

    !!! note

        在 JSON 中,Regex 的 `\` 被跳脫為 `\\`。
        
=== "從 Domino REST API v1.0 到 v1.1.2"

    `security.json` 中的預設條目如下:

    ```json
    {
      "CORS": {
        "localhost": true,
        "hcl.com": true,
        ".local": true
      }
    }   
    ```

    假設您想停用預設並啟用 `acme.com`,您可以建立具有此內容的 `security.json`:

    ```json
    {
      "CORS": {
        "localhost": false,
        "hcl.com": false,
        ".local": false,
        "acme.com": true
      }
    }
    ```

### 託管靜態應用程式 {: #hosting-static-applications}

Domino REST API 的典型用例是使用現代 Web 開發框架(如 Angular、ReactJS 或 Svelte)建立 Web 使用者介面。這些框架通常會產生包含一組靜態檔案的 `build` 目錄。

您可以將此目錄複製到 Domino 資料目錄中的 `keepweb.d` 目錄,Domino REST API 將在 `/keepweb/` URL 路徑上提供這些檔案。這種方法消除了對 [CORS](#browser-based-applications) 設定的需求。

此功能類似於 Domino 從其 `domino/html` 目錄提供靜態檔案的方式。

### 基於伺服器的應用程式 {: #server-based-applications}

在 **Admin UI** 或 [Admin API](../../references/usingwebui/index.md) 中,您可以定義一個「應用程式」,其中包括:

<!--[![Application](../../assets/images/Application.png)](../../assets/images/Application.png "CLick to open in a new tab"){: target="_blank" rel="noopener noreferrer"}-->

![List of Applications](../../assets/images/ListOfApplications.png)

- App Name 或 Application Name
- Application description
- App ID 或 Application ID
- App Secret

在 **Admin UI** 中,您還可以:

- 編輯應用程式。
- 產生或重新產生應用程式金鑰。
- 刪除應用程式。
- 啟動應用程式。

有關更多資訊,請參閱[應用程式管理](../usingwebui/appui.md)。

建立新應用程式時,輸入應用程式名稱、應用程式描述、回呼 URL 或 URL 以及一個或多個 scope。scope 提供對應用程式想要從中取得資料的 Domino REST API schema 的存取。

當應用程式在請求的標頭中呈現 App ID 和 App Secret 時,即使資料庫未定義為 *Open Access*,它也可以存取資料庫。應用程式使用 OAuth 流程獲得對資料的存取需要此資訊。因此,應用程式伺服器可以比瀏覽器應用程式擁有更多存取權限。

Domino REST API 提供 OAuth/OIDC 控制的存取。

### 桌面應用程式 {: #desktop-applications}

這些是使用 Java 或 .NET、Electron 或帶有 curl 的 shell 腳本設計的應用程式。

由於桌面應用程式無法保守秘密,它們會被視為瀏覽器應用程式。它們只能存取標記為 *Open Access* 的 Domino 資料庫。您不需要擔心 CORS 設定,除非您執行本地 HTTP 伺服器。這就是為什麼 localhost 在預設 CORS 權限列表中的原因。
