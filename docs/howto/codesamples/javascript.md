# JavaScript

在 JavaScript 中與 Domino REST API 互動的範例程式碼。<!--No additional libraries have been harmed.-->

!!! note

    **了解您的執行時環境。**

    [`fetch`](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch) API 可在所有現代瀏覽器中使用。不過在伺服器端 JavaScript 環境(如 NodeJS)中,只有較新的版本才提供此 API,因此請務必查看相關文件。

我們將查看三個可以讓您快速入門的函數。

## URL 集合 {: #url-collection}

與其在 JS 函數中散佈 URL,不如使用全域物件將它們抽象化:

```js
const urls = {
  login: '/api/v1/auth',
  list: '/api/v1/query?dataSource=approvals&action=execute'
};
```

您需要根據需要調整清單。

## 登入函數 {: #login-function}

該函數返回 bearer 或拋出錯誤。

```js
const login = async (user, pwd) => {
  try {
    const response = await fetch(urls.login, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({ username: user, password: pwd })
    });
    const jBody = await response.json();
    if (jBody.bearer) {
      return jBody.bearer;
    }
    throw new Error('No bearer returned');
  } catch (err) {
    console.err(err);
    throw err;
  }
};
```

## 呼叫 API {: #calling-an-api}

在此範例中,您呼叫查詢端點並在成功時返回 JSON。

```js
const loadApprovals = async (bearer, status) => {
  const query = {
    query: `form = 'equipment' and status = '${status}'`,
    viewRefresh: true,
    noViews: false
  };

  const options = {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      Authorization: `Bearer ${bearer}`
    },
    body: JSON.stringify(query)
  };

  try {
    const response = await fetch(urls.list, options);
    if (response.status != 200) {
      throw new Error(
        `Query returned failure status ${response.status}: ${response.statusText}`
      );
    }
    const jBody = await response.json();
    // Add additional checks here
    return jBody;
  } catch (err) {
    console.error(err);
    throw err;
  }
};
```

## 處理清單結果 {: #processing-list-results}

Domino REST API 對任何返回陣列的內容使用分塊返回([RFC9112](https://tools.ietf.org/html/rfc9112#section-7.1)),因此可能返回大量資料。我們不使用 `await response.json()`,而是使用 [HTTP Streams API](https://developer.mozilla.org/en-US/docs/Web/API/Streams_API)。瀏覽器在原生程式碼中實作該 API 以實現快速處理。fetch 請求返回一個[可讀流](https://developer.mozilla.org/en-US/docs/Web/API/ReadableStream),可以使用 [TransformStream](https://developer.mozilla.org/en-US/docs/Web/API/TransformStream)(既可讀又可寫的流)進行處理,然後由[可寫流](https://developer.mozilla.org/en-US/docs/Web/API/WritableStream)使用。涉及幾個步驟:

![Stream Steps](../../assets/images/StreamSteps.jpg)

所有這些步驟都使用 `pipeThrough` 方法呼叫綁定在一起。讓我們逐步查看:

### 位元組到字串 {: #byte-to-string}

第一部分「**Byte to String**」是使用 [`TextDecoderStream`](https://developer.mozilla.org/en-US/docs/Web/API/TextDecoderStream) 內建的。結果,我們得到一個字元流,現在我們將其切成部分。

### 字串到行 {: #string-to-lines}

字串到行是我們的第一個 [`TransformStream`](https://developer.mozilla.org/en-US/docs/Web/API/TransformStream)。實例需要實作兩個方法:

- `transform(incoming, controller)` 讀取傳入資料並最終呼叫控制器的 `enqueue(output)` 方法 0:n 次
- `flush(controller)` 呼叫以進行清理

在我們的情況下,傳入的字元流被切成行。

```js
/* Chops arriving chunks along new lines,
    takes into account that a chunk might end middle of line */
const splitStream = () => {
  const splitOn = '\n';
  let buffer = '';
  return new TransformStream({
    transform(chunk, controller) {
      buffer += chunk;
      const parts = buffer.split(splitOn);
      parts.slice(0, -1).forEach((part) => controller.enqueue(part));
      buffer = parts[parts.length - 1];
    },
    flush(controller) {
      if (buffer) controller.enqueue(buffer);
    }
  });
};
```

### 字串到 JSON {: #string-to-json}

我們切掉前導 `[` 和尾隨 `]` 並使用 `JSON.parse()`。在生產程式碼中,您可以將解析打包在 try/catch 區塊中。

```js
/* Parses JSON if row looks like JSON (with eventual comma at end of line) */
const parseJSON = () => {
  return new TransformStream({
    transform(chunk, controller) {
      // IGNORES THE [ and ]
      if (chunk.endsWith(',')) {
        controller.enqueue(JSON.parse(chunk.slice(0, -1)));
      } else if (chunk.endsWith('}')) {
        controller.enqueue(JSON.parse(part));
      }
    }
  });
};
```

### JSON 到 HTML {: #json-to-html}

這在很大程度上取決於您的預期輸出,表格、卡片、圖形等。對於我們的範例,我們建立表格行。您可以使用更複雜的方法,使用參數來驅動表格形狀,您的 JS 技能將有所幫助。

```js
const rowMaker = () => {
  return new TransformStream({
    transform(json, controller) {
      const row = document.createElement('tr');
      const col1 = document.createElement('td');
      col1.innerText = json.name ?? 'n/a';
      const col2 = document.createElement('td');
      col2.innerText = json.age ?? 'unknown';
      row.appendChild(col1);
      row.appendChild(col2);
      controller.enqueue(row));
    },
    flush(controller) {
      // No action here
    }
  });
};
```

### 更新 UI {: #update-the-ui}

我們使用 [`WritableStream`](https://developer.mozilla.org/en-US/docs/Web/API/WritableStream) 來更新 UI。

```js
const updateUI = (parent) => {
  return new WritableStream({
    write(child, controller) {
      parent.appendChild(child);
    }
  });
};
```

### 將所有內容組合在一起 {: #putting-it-all-together}

有了物件實例,我們可以依照[這篇文章](https://wissel.net/blog/2023/07/handle-http-chunked-responses.html)將管道粘在一起以執行流程。

```js
const insertPoint = document.getElementById('resultTableBody');
await httpResponse = fetch(url, options);
await httpResponse.body
  .pipeThrough(new TextDecoderStream())
  .pipeThrough(splitStream())
  .pipeThrough(parseJSON())
  .pipeThrough(rowMaker())
  .pipeTo(updateUI(insertPoint));
```

## 考慮因素 {: #considerations}

- 一旦您檢索到 bearer,您需要將其儲存在某個地方。一個簡單但不太安全的選項是將其儲存到 `window.bearer` 中。

  - 優點:視窗關閉時消失
  - 挑戰:除非您的 [CSP](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP) 受到嚴格管理,否則可以從其他地方讀取

    一種常見的方法是使用[本地儲存](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage),這也需要[小心](https://auth0.com/docs/secure/security-guidance/data-security/token-storage)處理。

- 加強您的 [CSP](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP),並且**只**使用 HTTP**S**。
- 除了提取 bearer 之外,您還可以獲取到期時間並建立一個函數,在進行呼叫之前首先驗證令牌的生命週期。
