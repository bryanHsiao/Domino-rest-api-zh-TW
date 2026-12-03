# 自訂 OAuth 同意畫面

!!! warning "重要"

    修改同意畫面的外觀和感覺是一個複雜的過程,只應在企業識別要求的情況下嘗試。請謹慎進行,並確保您精通 HTML、CSS、CSP 和 JavaScript。

![Consent Screen](../../assets/images/consentscreen.png){: style="height:60%;width:60%"}

OAuth 同意畫面(如上面的範例圖片所示)使用 3 個檔案:

- `authorization.html` 位於 `resources/oauth`
- `authorization.css` 位於 `resources/webroot`
- `authorization.js` 位於 `resources/webroot`

它們位於 jar 或容器內部,需要從那裡[提取](https://www.wikihow.com/Extract-a-JAR-File)。您無法修改原始檔案。

最可能的變更可能是調整 CSS 值。您必須在 CSS 檔案中執行此操作。[CSP](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP) 不會接受內聯樣式。在 `keepweb.d` 中託管您的自訂 CSS,以便可以在同一主機上存取它。

HTML 檔案使用 [Mustache](https://mustache.github.io/) 範本系統來填入當前同意請求的值。簡而言之:Mustache 變數看起來像這樣:**&#123;&#123;&nbsp;&#125;&#125;**。一個很好的入門教學[可以在這裡找到](https://www.baeldung.com/mustache)。

## 關於此任務 {: #about-this-task}

變更同意畫面外觀和感覺所需採取的步驟

## 先決條件 {: #prerequisites}

- 精通 HTML、CSS、CSP 和 JavaScript

- 了解 [Mustache](https://mustache.github.io/)
- 了解 Domino REST API 的 URL 以及檔案位置與其 URL 之間的差異

!!! error "內容安全政策已就位!"

    同意畫面使用嚴格的 [CSP](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP)。您不能使用內聯 CSS 或 JavaScript,也不能從不同的伺服器載入 CSS 或 JavaScript。

## 程序 {: #procedure}

需要兩個步驟。第一步是設定 REST API 以載入替代畫面，第二步是建立修改後的畫面。在最簡單的情況下，只需編輯 HTML 檔案，並指向不同或額外的 CSS 檔案。最壞的情況是也修改 JavaScript，這雖然可行，但強烈不建議。

### 指向不同的 HTML 檔案 {: #pointing-to-a-different-html-file}

您需要在 `keepconfig.d` 中建立或編輯具有 `oauth` 鍵的 JSON 檔案。這可以是具有 `oauth` 的現有檔案或新的且其他為空的檔案

```json
{
  "oauth": {
    "alternateConsentDir": "some-directory-that-must-exist"
  }
}
```

該目錄必須包含您的自訂 `authorization.html`。它不需要能透過 HTTP 或 HTTPS 存取，因為 REST 任務會讀取它。您可以為此使用 `keepconfig.d`。對於 CSS 和 JavaScript 檔案，您需要可透過 HTTP 或 HTTPS 存取的位置，例如 `keepweb.d`，它[可見](../../references/usingdominorestapi/keepapplications.md#hosting-static-applications)為 `/keepweb`。

!!! tip "使用符合目的的名稱"

    使用能夠顯示其用途的檔案名稱作為 JSON 檔案。要了解更多關於如何處理 `keepconfig.d` 中的 JSON 檔案,請參閱[設定管理和覆蓋層次結構](../../references/configuration/understandingconfig.md)。

### 修改 HTML 檔案 {: #modifying-the-html-files}

HTML 檔案僅包含 HTML 以及 CSS 和 JavaScript 的連結。它不包含內聯 CSS 或內聯 JS。HTML 主體由 4 個主要部分組成:

- error `<div>`：通常隱藏，在出現問題時顯示
- `splashScreen`：在同意流程檢查是否有作用中的使用者工作階段或既有同意時顯示的初始畫面
- `loginScreen`：最初隱藏，在使用者需要登入時顯示
- `consentScreen`：最初隱藏，在使用者需要提供同意時顯示。包含 `{{ mustache }}` 變數。

### Mustache 變數清單 {: #list-of-mustache-variables}

| 名稱 | 用途 |
| --- | --- |
| `{{ client_name }}` | 在 **Admin UI** 中設定的應用程式名稱。 |
| `{{ claims }}` | 為每個請求的 scope 重複的元素。使用結尾的 `{{ claims }}` 標籤標示元素結束。 |
| `{{ logoURL }}` | 指向在 **Admin UI** 中設定的 scope 圖示。 |
| `{{ claim }}` | 在 **Admin UI** 中設定的 scope 名稱。 |
| `{{ description }}` | 在 **Admin UI** 中設定的 scope 描述。 |
| `{{ client_id }}` | 請求應用程式的 `UniqueId`。 |
| `{{ state }}` | OAuth 流程所需的應用程式狀態。請勿修改。 |
| `{{ redirect_uri }}` | 在 **Admin UI** 中設定的重新導向 URI，用來將使用者導回應用程式。請勿修改。 |
| `{{ scope }}` | 請求的 scope，會與應用程式設定比對。請勿修改。 |
| `{{ response_type }}` | OAuth 流程所需的回應類型。請勿修改。 |

不要更改任何輸入欄位或按鈕 ID。您可以修改第一個 `input` 元素之前 `form` 標籤內的任何內容。

!!! tip

    如果您在 OAuth 同意畫面遇到任何問題,可以透過在 JSON 設定檔的 `oauth` 部分中移除 `alternateConsentDir` 來恢復到預設設定。
