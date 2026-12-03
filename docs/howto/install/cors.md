# 為 Admin UI、OAuth 和您的應用程式設定 CORS

## 關於此任務 {: #about-this-task}

[CORS 協定](https://fetch.spec.whatwg.org/#http-cors-protocol)旨在防止意外的資料洩漏。用戶端(例如瀏覽器、curl、Postman、Bruno)向 Domino REST API 提供 [`origin`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Origin) 以獲得對有效回應的存取權限。當來源的 scheme（通訊協定）、主機名稱或**連接埠**與 Domino REST API 不同時,瀏覽器會自動執行此操作。命令列或開發者工具(如 curl 或 Bruno)不會自動發送 `origin` 標頭,因此不受 CORS 檢查的約束。這同樣適用於伺服器程式碼,如 NodeJS、Java 或 GO。

!!! tip "您可以避免 CORS"

    Domino REST API 允許[託管您的靜態應用程式](../../references/usingdominorestapi/keepapplications.md#hosting-static-applications),除了您的主機之外,不需要額外的 CORS 設定。

## 程序 {: #procedure}

假設以下設定:

- 您的 Domino REST API 主機是 `https://drapi.company.com:8880`。
- 您有多個託管靜態應用程式的伺服器:`https://sales.company.com` 和 `https://***.otherdomain.com`(在不同的連接埠上執行)。
- 對於開發,您想要允許 `http://localhost:5438`。

CORS 對應使用 [Java 正規表示式](https://www.w3schools.com/java/java_regex.asp)(Regex)。

!!! tip "使用 Regex 工具"

    Regex 可能因其語法和靈活性而難以解讀和理解。要測試 Regex 是否符合您的需求,請使用[線上互動工具](https://regex101.com/)進行驗證。確保選擇 Java 風格。

在 `keepconfig.d` 中建立一個 JSON 檔案,例如 `cors.json`,其中包含每個 regex 的一個元素,值為 `true`。如果您需要暫時停用某個項目,可以將其設定為 false。確保您了解 [Domino REST API 設定](../../references/configuration/understandingconfig.md)。

`https://drapi.mycompany.com:8880` 的 regex 是 `https:\\/\\/drapi\\.mycompany\\.com:8880$`

!!! note

    在 JSON 中,Regex 的 `\` 會被跳脫為 `\\`。

### 幾點提示 {: #a-few-pointers}

- `^` &rarr; 字串的開頭
- `http` &rarr; 字面字串 `http`
- `s?` &rarr; 可選的字串 `s`
- `\\/` &rarr; 雙重跳脫字串 `/`
- `.*` &rarr; 零個或多個任何類型的字元
- `\\.` &rarr; 雙重跳脫字串 `.`
- `(?:\\:\\d+)?` &rarr; 雙重跳脫的可選冒號和連接埠號
- `$` &rarr; 字串的結尾

## 預期結果 {: #expected-result}

```json
{
  "CORS": {
    "^https?:\\/\\/localhost(?:\\:\\d+)?$": true,
    "^https?:\\/\\/.*\\.otherdomain\\.com(?:\\:\\d+)?$": true,
    "^https?:\\/\\/drapi\\.company\\.com\\:8880?$": true,
    "^https?:\\/\\/sales\\.company\\.com(?:\\:\\d+)?$": true
  }
}
```

!!! tip "您需要包含您的主機"

    CORS 實作設計為限制性的。任何呈現 `origin` 標頭的 HTTP 請求都將根據您的設定進行檢查,如果找不到匹配項則會被拒絕。[CORS 規範](https://fetch.spec.whatwg.org/#http-cors-protocol)指出:

    *最終,伺服器開發人員在處理 HTTP 回應方面有很大的自由度,這些策略在對 [CORS 預檢請求](https://fetch.spec.whatwg.org/#cors-preflight-request)的回應和隨後的 [CORS 請求](https://fetch.spec.whatwg.org/#cors-request)的回應之間可能有所不同。*

    為了謹慎起見,任何與所呈現的 `origin` 標頭不匹配的請求都會失敗。因此,您必須在 CORS 設定中包含您的 Domino REST API 主機。

!!! tip

    要檢查 Domino REST API 設定,請參閱[檢查 Domino REST API 設定](../management/checksettings.md)。

## 從基於瀏覽器的應用程式呼叫 Domino REST API {: #calling-domino-rest-api-from-your-browser-based-application}

您可以使用瀏覽器內建的 [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch) 與一個簡單的函式:

```js
const drapiFetch = async (url, method, token, body) => {
  const options = {
    method: method,
    mode: 'cors',
    headers: {
      Authorization: `Bearer ${token}`
    }
  };
  if (body) {
    options.body = JSON.stringify(body);
  }
  const response = await fetch(url, options);
  if (!response.ok) {
    throw new Error('Fetch failed');
  }
  const json = await response.body.json();
  return json;
};
```

這只是一個範例,您需要新增錯誤處理。要處理分塊回應,[請查看此內容](https://www.wissel.net/blog/2023/07/handle-http-chunked-responses.html)。

<!--
## Let's connect

"feedback.md"
-->