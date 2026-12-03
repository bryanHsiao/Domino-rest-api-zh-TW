# 使用者工具

## 概覽 {: #overview}

本主題介紹您可以用於與 HCL Domino REST API 互動和測試的工具。這些工具包括命令列用戶端、API 測試平台、資料產生器和版本控制系統。它們支援各種工作流程,增強您的開發和整合體驗。

## 工具列表 {: #tool-list}

這些工具建議供個別開發人員使用,不會安裝在 Domino REST API 伺服器上。選擇最適合您的工作流程和偏好的工具。

### 命令列工具 {: #command-line-tools}

| 工具名稱 | 描述 |
|:---|:---|
|[curl](https://curl.haxx.se/ "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../assets/images/external-link.svg){: style="height:15px;width:15px"}|一個多功能的命令列工具,用於使用 URL 傳輸資料。非常適合從終端機編寫 REST API 呼叫腳本和快速測試。</br></br>有關更多資訊,請參閱[其他資訊](#curl)。|
|[jq](https://stedolan.github.io/jq/ "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../assets/images/external-link.svg){: style="height:15px;width:15px"}|一個命令列 JSON 處理器,與 curl 配合使用效果很好,用於過濾、解析和操作 JSON 資料。|

### API 用戶端 {: #api-clients}

| 工具名稱 | 描述 |
|:---|:---|
|[Postman](https://www.postman.com/ "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../assets/images/external-link.svg){: style="height:15px;width:15px"}|跨平台圖形化 API 用戶端,用於互動式探索和測試 API。</br></br>提供範例 Domino REST API 集合。有關更多資訊,請參閱[其他資訊](#postman)。|
|[Bruno](https://www.usebruno.com/ "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../assets/images/external-link.svg){: style="height:15px;width:15px"}|一個開源、Git 整合、完全離線的 API 用戶端,支援 REST 互動。適用於 macOS、Windows 和 Linux。<br/><br/>要了解更多關於 Bruno 的資訊,請查看 [Bruno 文件](https://docs.usebruno.com/ "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../assets/images/external-link.svg){: style="height:15px;width:15px"}。<br/><br/>Bruno 可作為 macOS、Windows 和 Linux 的原生桌面應用程式使用。有關更多資訊,請參閱[下載 Bruno 的桌面應用程式](https://docs.usebruno.com/get-started/bruno-basics/download "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../assets/images/external-link.svg){: style="height:15px;width:15px"}。|

### 除錯和代理工具 {: #debugging-and-proxy-tools}

| 工具名稱 | 描述 |
|:---|:---|
|[Charles Proxy](https://www.charlesproxy.com/ "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../assets/images/external-link.svg){: style="height:15px;width:15px"}|用於除錯 API 流量的 HTTP(S) 代理,特別適用於用戶端應用程式不是瀏覽器的情況。|

### 資料產生和安全性 {: #data-generation-and-security}

| 工具名稱 | 描述 |
|:---|:---|
|[Mockaroo](https://www.mockaroo.com/ "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../assets/images/external-link.svg){: style="height:15px;width:15px"}|用於產生範例 JSON 或 CSV 資料以進行 API 測試的線上工具。|
|[Let's Encrypt](https://letsencrypt.org/ "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../assets/images/external-link.svg){: style="height:15px;width:15px"}|提供免費的 SSL 憑證以保護您的 API 端點。|

### 版本控制 {: #version-control}

| 工具名稱 | 描述 |
|:---|:---|
|[SourceTree for GIT](https://www.sourcetreeapp.com/ "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../assets/images/external-link.svg){: style="height:15px;width:15px"}|圖形化 Git 版本控制用戶端,用於管理程式碼儲存庫。|

### 文件和支援工具 {: #documentation-and-supporting-tools}

Domino REST API 文件使用 [Markdown](https://en.wikipedia.org/wiki/Markdown "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../assets/images/external-link.svg){: style="height:15px;width:15px"} 在 [GitHub Pages](https://pages.github.com/ "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../assets/images/external-link.svg){: style="height:15px;width:15px"} 上呈現,使用 [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/ "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../assets/images/external-link.svg){: style="height:15px;width:15px"} 設計樣式,並由多個外掛程式增強。圖片使用各種視覺化工具建立,例如 [OmniGraffle](https://www.omnigroup.com/omnigraffle/ "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../assets/images/external-link.svg){: style="height:15px;width:15px"}、[SmartDraw](https://www.smartdraw.com/ "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../assets/images/external-link.svg){: style="height:15px;width:15px"}、[PlantUML](https://plantuml.com/ "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../assets/images/external-link.svg){: style="height:15px;width:15px"}、[Balsamiq](https://balsamiq.com/ "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../assets/images/external-link.svg){: style="height:15px;width:15px"} 和 [GIMP](https://www.gimp.org/ "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../assets/images/external-link.svg){: style="height:15px;width:15px"}。

## 其他資訊 {: #additional-information}

### curl

curl 可用於與 Domino REST API 互動以進行實作練習。此外,[JSONPlaceholder](https://jsonplaceholder.typicode.com/ "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../assets/images/external-link.svg){: style="height:15px;width:15px"} 網站提供了一個安全的線上 REST API,具有假資料,允許您測試和磨練您的 curl 技能而沒有任何風險。

curl 預設安裝在最新的 Mac 和 Windows 系統中。如果您在系統上安裝了 **Git Bash**,您可以直接從 Git Bash 視窗執行 curl 命令,而無需安裝任何其他應用程式。如果您需要為 Windows 下載 curl,請查看 [curl 下載網站](https://curl.haxx.se/windows/)。

curl 命令的基本佈局是 `curl [options] [URL]`,其中:

- `[options]` - 修改 curl 命令行為的可選標誌。
- `[URL]` - 指定一個或多個要從中檢索或發送資料的 URL。

要查看所有選項,請使用 `curl --help`。

??? tip "常用選項"

    | 命令選項                     | 描述                                                          |
    | :--------------------------- | :-------------------------------------------------------------------- |
    | -d, --data \<data\>          | HTTP POST 資料(即 post 請求的資料 payload)                    |
    | -i, --include                | 在輸出中包含回應標頭                                          |
    | -I, --head                   | 僅顯示文件資訊(即僅標頭)                                      |
    | -K, --config \<file\>        | 從檔案讀取設定(即從檔案取得選項)                              |
    | -o, --output \<file\>        | 將回應寫入檔案而不是 stdout                                   |
    | -O, --remote-name            | 將輸出寫入以遠端檔案命名的檔案(即下載檔案)                    |
    | -u, --user \<user:password\> | 伺服器使用者和密碼(身分驗證)                                  |
    | -v, --verbose                | 使操作更詳細                                                  |
    | -X, --request \<command\>    | 指定要使用的請求命令(即 PUT 命令是: -X PUT)                   |

您也可以查看以下連結以了解更多關於 curl 的資訊:

- [curl 首頁](https://curl.se/)

- [curl 文件頁面](https://curl.se/docs/)

- [基本 cURL 教學](https://www.youtube.com/watch?v=7XUibDYw4mc)

- [使用 cURL 命令測試 API](https://www.youtube.com/watch?v=iLVoA1DTE60)

### Postman

安裝 Postman 後,您需要透過匯入 Collection 和 Environment 檔案來設定它以使用 Domino REST API。

從[下載](downloads.md#postman)頁面下載 Collection 和 Environment 檔案,然後將它們匯入 Postman。有關匯入到 Postman 的更多資訊,請參閱 [Postman 中的資料匯入和匯出](https://learning.postman.com/docs/getting-started/importing-and-exporting/importing-and-exporting-overview/ "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../assets/images/external-link.svg){: style="height:15px;width:15px"}。匯入檔案後,您需要進行身分驗證,因為大多數 Domino REST API 呼叫都需要身分驗證。要執行此操作:

- 前往 **Collections** 分頁,然後選擇 **Domino REST API** &rarr; **Authentication** &rarr; **Admin Login**。

    ![Auth Example](../assets/images/AuthExample.png)

- 在 **Body** 部分中,輸入 *John Doe* 作為 `"username"` 的值,輸入 *password* 作為 `"password"` 的值,然後點擊 **Send** 登入。

或者,您可以使用環境變數 `AdminName` 和 `AdminPassword` 設定您的憑證。有關更多資訊,請參閱 [在 Postman 中使用變數和環境重複使用資料](https://learning.postman.com/docs/sending-requests/variables/variables-intro/ "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../assets/images/external-link.svg){: style="height:15px;width:15px"}。

您也可以查看以下連結以了解更多關於 Postman 的資訊:

- [Postman 首頁](https://www.postman.com/)

- [Postman 學習中心](https://learning.postman.com/)

- [Postman 關鍵概念](https://learning.postman.com/concepts/)

- [使用 Postman 進行 API 測試的基礎知識](https://www.youtube.com/watch?v=t5n07Ybz7yI)