# 自訂 OAuth 同意畫面

!!! warning "需要專家理解!"

    修改同意畫面的外觀和感覺是一個複雜的過程,只應在企業識別要求的情況下嘗試。請謹慎進行,並確保您精通 HTML、CSS、CSP 和 JavaScript。

![Consent Screen](../../assets/images/consentscreen.png){: style="height:60%;width:60%"}

OAuth 同意畫面(如上面的範例圖片所示)使用 3 個檔案:

- `authorization.html` 位於 `resources/oauth`
- `authorization.css` 位於 `resources/webroot`
- `authorization.js` 位於 `resources/webroot`

它們位於 jar 或容器內部,需要從那裡[提取](https://www.wikihow.com/Extract-a-JAR-File)。您無法修改原始檔案。

最可能的變更可能是調整 CSS 值。您必須在 CSS 檔案中執行此操作。[CSP](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP) 不會接受內聯樣式。在 `keepweb.d` 中託管您的自訂 CSS,以便可以在同一主機上存取它。

HTML 檔案使用 [Mustache](https://mustache.github.io/) 範本系統來填入當前同意請求的值。簡而言之:Mustache 變數看起來像這樣:**&#123;&#123;&nbsp;&#125;&#125;**。一個很好的入門教學[可以在這裡找到](https://www.baeldung.com/mustache/)。

## 關於此任務

變更同意畫面外觀和感覺所需採取的步驟

## 先決條件

- 您必須精通使用 HTML、CSS、CSP 和 Javascript

- 您必須了解 [Mustache](https://mustache.github.io/)。
- 您必須了解 Domino REST API 的 URL 以及檔案位置與其 URL 之間的差異

!!! error "內容安全政策已就位!"

    同意畫面使用嚴格的 [CSP](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP)。您不能使用內聯 CSS 或 JavaScript,也不能從不同的伺服器載入 CSS 或 JavaScript。

## 程序

需要 2 個步驟:配置 REST API 以載入替代畫面並建立修改後的畫面。在最簡單的情況下,編輯 html 檔案並指向不同或額外的 CSS 檔案。最壞的情況:您嘗試處理 JavaScript,我們強烈不建議這樣做。

### 指向不同的 HTML 檔案

您需要在 `keepconfig.d` 中建立或編輯具有 `oauth` 鍵的 json 檔案。這可以是具有 `oauth` 的現有檔案或新的且其他為空的檔案

```json
{
  "oauth": {
    "alternateConsentDir": "some-directory-that-must-exist"
  }
}
```

該目錄必須包含您的自訂 `authorization.html`。它不需要透過 http(s) 存取,因為 REST 任務會取得它。您可以為此使用 `keepconfig.d`。對於 CSS 和 JS,您需要 http(s) 可存取的位置,例如 `keepweb.d`,它[可見](../../references/usingdominorestapi/keepapplications.md#hosting-static-applications)為 `/keepweb`。

!!! tip "使用符合目的的名稱"

    使用能夠顯示其用途的檔案名稱作為 JSON 檔案。要了解更多關於如何處理 `keepconfig.d` 中的 JSON 檔案,請參閱[配置管理和覆蓋層次結構](../../references/configuration/understandingconfig.md)。

### 修改 HTML 檔案

HTML 檔案僅包含 HTML 以及 CSS 和 JavaScript 的連結。它不包含內聯 CSS 或內聯 JS。HTML 主體由 4 個主要部分組成:

- error DIV:通常隱藏,在出現問題時顯示
- `splashScreen`:在同意檢查是否有活動使用者會話或現有同意時顯示的初始畫面
- `loginScreen`:最初隱藏,在使用者需要登入時顯示
- `consentScreen`:最初隱藏,在使用者需要提供同意時顯示。包含 `{{ mustache }}` 變數

### Mustache 變數清單

| 名稱                  | 用途                                                             |
| --------------------- | ------------------------------------------------------------------- |
| `{{ client_name }}`   | 在 Admin UI 中配置的應用程式名稱                       |
| `{{ claims }}`        | 為每個請求的範圍重複元素,以 `{{ claims }}` 結束 |
| `{{ logoURL }}`       | 指向在 Admin UI 中配置的範圍圖示                  |
| `{{ claim }}`         | 在 Admin UI 中配置的範圍名稱                             |
| `{{ description }}`   | 在 Admin UI 中配置的範圍描述                       |
| `{{ client_id }}`     | 請求應用程式的唯一 ID                              |
| `{{ state }}`         | 應用程式狀態,OAUTH 流程所需(不要觸碰)             |
| `{{ redirect_uri }}`  | 將您發送到您的應用程式,在 Admin UI 中配置(不要觸碰)          |
| `{{ scope }}`         | 請求的範圍,與應用程式配置匹配(不要觸碰)     |
| `{{ response_type }}` | 回應類型,OAUTH 流程所需(不要觸碰)                 |

不要更改任何輸入欄位(它們無論如何都是隱藏的)或按鈕 ID。您可以修改第一個 `input` 元素之前 `form` 標籤內的任何內容。

祝您變更順利。

!!! tip "當出現問題時"

    如果您在 OAuth 同意畫面遇到任何問題,可以透過在 JSON 配置檔案的 `oauth` 部分中移除 `alternateConsentDir` 來恢復到預設設定。
