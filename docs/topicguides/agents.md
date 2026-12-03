# 代理程式處理

<!--## Agents - One of Domino's Differentiators

One of the differentiators for Domino compared to some other NoSQL databases is the ability for agents to store business logic, workflow processing logic or ad hoc data processing. Moreover, this can be stored in Domino's Formula Language, LotusScript (Lotus's VB-like generic scripting language, only surviving in HCL Notes) or Java. A context document can be passed into the agent, a selection formula can be set via simple settings, or the agent itself can define the document set to run on.

!!! note "About triggers"
    Certain triggers like selected documents or programmatic collections like `unprocessedDocuments` only make sense in Notes Client. Other triggers like "Before Mail Arrives" only make sense in the context of server scheduling. LotusScript UI classes for interacting with the Notes Client will cause an agent to error if you attempt to run it from outside the context of the Notes Client.

    For further clarification, a developer can use the `/design/agents?dataSource=` endpoint to get full information about properties of an agent. The **@validForKeep** property will confirm whether or not the agent can be used from Domino REST API. ***This does not (currently) introspect the LotusScript to check for NotesUI classes. It only uses the triggers to identify agents that cannot be called from outside the Notes Client.***
-->
## 執行代理程式 {: #running-agents}

透過 Domino REST API 執行代理程式有 2 種方式：

### **POST: /run/agent**

此端點用於即時執行代理程式。

!!! note

    呼叫的 HTTP 執行緒將被佔用,直到代理程式完成,因此這應該僅用於短時間執行的代理程式。這旨在模擬使用 "?OpenAgent" URL 端點執行代理程式。

要在請求主體中設定代理程式名稱,請參考以下範例：

範例：`{ "agentName" : "myAgent" }`

代理程式完成時,回應會是 `{"agentResponse":"done"}`。

要傳回不同的回應：

- 在 LotusScript 中使用 Print 指令。

    範例：`Print "LotusScript agent was successful."`

- 在 Java 中輸出到附加於代理程式輸出的 PrintWriter。

    範例：

    ```java
    PrintWriter pw = getAgentOutput();
    pw.println("Java agent was successful.");
    ```

列印輸出會以 JSON 值的形式儲存在回應的 `agentResponse` 鍵中,因此您必須為 JSON 正確跳脫列印陳述式。

範例：

- LotusScript：`Print "{""jsonkey"" : ""Some json value""}"`
- Java：`pw.println("{\"jsonkey\" : \"Some json value\"}");`

如果您沒有正確跳脫輸出,回應會是 `{"agentResponse":"done"}`。

此外,`NotesSession.documentContext` 會獲得一個記憶體中的文件,具有以下屬性：

- **REQUEST_METHOD** 設定為 "KEEP"。這可用於識別代理程式的觸發方式,以進行上下文處理。
- **CONTENT_TYPE** 設定為 "application/json"。
- **SERVER_NAME** 設定為 ""。
- **HTTPS** 設定為 "ON"。
- **SERVER_PORT** 設定為 "443"。
- **QUERY_STRING** 設定為 "openagent"
- **REQUEST_CONTENT** 設定為 payload 中的任何其他內容。

### **POST: /run/agentWithContext**

!!! warning "注意"

    當前版本可能不支援。

這用於即時執行代理程式,傳遞要用作上下文的文件的 `unid` 和用於生成代理程式回應的 `returnMode`。如果未指定 `returnMode` 或不存在,則傳回預設的 `{"agentResponse":"done"}` 回應。

!!! note

    呼叫的 HTTP 執行緒將被佔用,直到代理程式完成,因此這應該僅用於短時間執行的代理程式。

<!--### **POST:/run/agentAsync**

!!! warning "注意"

    當前版本可能不支援。

這用於透過 Domino REST API 非同步執行代理程式。成功的回應包含 "processing" 狀態和請求的 uuid。uuid 可用於檢查代理程式的狀態（GET **/run/agentAsync/{uuid}**）或取消代理程式（DELETE **/run/agentAsync/{uuid}**）。payload 的格式為：

```json
{
  "agentName": "processJson",
  "runAsServer": false,
  "callbackUrl": "https://www.acme.com/api/callback",
  "method": "POST",
  "payload": {
    "FirstName": "Adrian",
    "TestBoolean": false,
    "TestVal": "20"
  }
}
```

屬性包括：

| 屬性 | 描述 |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `agentName`        | 要在此 Domino REST API 資料庫中執行的代理程式名稱                                                                                  |
| `runAsServer`      | 如果代理程式應在伺服器的存取權限下執行,則為 True。**_注意：如果代理程式設定了「以 Web 使用者身分執行」旗標,則無法使用此選項。_** |
| `callbackUrl`      | Domino REST API 在代理程式完成後發送回應的 URL。                                                              |
| `callbackUrlError` | 如果代理程式失敗,Domino REST API 要發送到的 URL。                                                                                   |
| `method`           | 用於 callbackUrl 和 callbackUrlError 的 HTTP 方法。                                                                               |
| `payload`          | 要傳遞給代理程式的 JSON 物件。這可以包含代理程式需要使用的任何其他資訊。                                 |

此流程在 **KeepAgents.nsf** 中建立一個文件來追蹤代理程式的處理。您可以在 Notes 客戶端中使用 UUID 檢查,或使用 API 查詢。-->

<!--
## 非同步代理程式排程器

非同步代理程式排程器會拾取並處理非同步代理程式。config.json 中的 **threads** 屬性定義了可以非同步執行多少個代理程式,預設為 **10**。同一資料庫中的多個代理程式,甚至同一代理程式的多個實例都可以同時執行。任何其他代理程式都會排隊等待處理,一旦執行緒可用。

Domino REST API 仍然可以在代理程式執行或排隊時停止。在這種情況下,正在執行的代理程式將被取消並設定為 "CANCELLED" 狀態。因為我們無法知道重新啟動代理程式是否會導致問題,所以您需要手動檢查,並在必要時再次啟動代理程式或完成任何補救資料修復。

任何排隊的代理程式將在伺服器重新啟動時被拾取以進行處理。
-->

## 觸發器 {: #triggers}

某些觸發器（如選定的文件或程式化集合,如 `unprocessedDocuments`）僅在 Notes 用戶端中有意義。其他觸發器（如 "Before Mail Arrives"）僅在伺服器排程的上下文中有意義。如果您嘗試從 Notes 用戶端上下文之外執行代理程式,用於與 Notes 用戶端互動的 LotusScript UI 類別將導致代理程式出錯。

為了進一步澄清,開發人員可以使用 `/design/agents?dataSource=` 端點來取得有關代理程式屬性的完整資訊。**@validForKeep** 屬性將確認代理程式是否可以從 Domino REST API 使用。***這（目前）不會內省 LotusScript 以檢查 NotesUI 類別。它僅使用觸發器來識別無法從 Notes 用戶端外部呼叫的代理程式。***
