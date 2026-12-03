# 使用 Collabora 容器執行 Domino REST API WOPI

Domino REST API 可以作為 [WOPI](https://learn.microsoft.com/en-us/microsoft-365/cloud-storage-partner-program/rest/ "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../assets/images/external-link.svg){: style="height:15px;width:15px"} 主機運作,允許 WOPI 用戶端連線。其中一個 WOPI 用戶端是 Collabora[^1],這是一個基於 LibreOffice[^2] 的開源辦公套件,可在網頁瀏覽器中實現即時協作文件編輯。

[^1]: Collabora 是 Collabora Productivity Ltd 或 Collabora Ltd 在各個國家的商標或註冊商標。
[^2]: LibreOffice 和 The Document Foundation 是其相應註冊所有者的註冊商標,或在一個或多個國家實際用作商標。

## 關於此任務 {: #about-this-task}

引導您如何設定本地 Collabora 容器並使用它在網頁瀏覽器中實現即時協作文件編輯。

## 開始之前 {: #before-you-begin}

下載 [Collabora.zip](../../assets/downloads/collabora.zip) 檔案以提取設定 Collabora 容器所需的檔案。

## 程序 {: #procedures}

以下程序將引導您設定本地 Collabora 容器並設定它以與 Domino REST API 一起使用。

### 設定 Collabora 容器 {: #set-up-the-collabora-container}

1. 導航到您下載 zip 檔案的目錄,然後提取下載的 zip 檔案。您應該會看到一個 `config` 資料夾、一個 `docker-compose.yml` 檔案和一個 `readme.md` 檔案。
2. 使用文字編輯器建立 `.env` 檔案,並包含以下設定參數。

    ```env
    COLLABORA_DOMAIN=office.demo.io:9980
    COLLABORA_USER=admin
    COLLABORA_PASSWORD=secret
    ```

3. 儲存建立的 `.env` 檔案。
4. 執行 `docker compose up` 命令以建立並啟動您的 Collabora 容器。
5. 容器執行後,開啟您的網頁瀏覽器並導航到 `office.demo.io:9980`。您應該會看到 **OK** 回應,表示服務正在運作。

    ![Pinging Collabora](../../assets/images/wopi_ping.png){: style="height:80%;width:80%"}

!!! tip

    - 如果容器正在執行但服務無法運作,請在您的 `hosts` 檔案中新增以下行,然後重試。

        ```text
        127.0.0.1 office.demo.io:9980
        ```
    - 有關更多資訊,請參閱 [Collabora 安裝指南](https://sdk.collaboraonline.com/docs/installation/index.html)。

### 設定 Collabora 用戶端以與 Domino REST API 一起使用 {: #configure-collabora-client-to-work-with-domino-rest-api}

1. 建立一個帶有檔案附件的文件,例如 `.pptx` 檔案或 `.docx` 檔案。確保記下您建立的文件的 **UNID** 和 **dataSource**。

2. 向您的 Domino REST API 主機 `/api/wopi/filetoken?dataSource={dataSource}` 發送 POST 請求,包含以下主體:

    ```json
    {
      "fileName": "{fileName}",
      "unid": "{unid}"
    }
    ```

    其中:

    - `{dataSource}` 是包含檔案附件的文件所在的 **dataSource** 的名稱。
    - `{fileName}` 是附件檔案名稱。
    - `{unid}` 是包含檔案附件的文件的 UNID。

3. 檢查回應並記下 `access_token`、`file_id` 和 `access_token_ttl` 的值。

    回應應包含附件檔案的詳細資訊,如以下範例回應所示。

    ```json
    {
      "dataSource": "testdb",
      "unid": "A3A40F96234F592A00258CE4002F7E57",
      "fileName": "sample.docx",
      "access_token": "3bbf9765cc149c283a37f8ea786269be0cdd63b94f4955da9b054c82bca9ce9caaa0893e37be842b4259baf8bb1eab97c742ab9a66422937cc6d57be9d8841f82b37b98eb0295d0bab0994f322b57efbc6f2f252b346258704af29f4b75bedf4e4737aa2",
      "file_id": "testdb%7CA3A40F96234F592A00258CE4002F7E57%7Csample.docx",
      "access_token_ttl": 1755024046000
    }
    ```

4. 開啟您的瀏覽器並前往 `office.demo.io:9980/hosting/discovery`,您將看到一個 XML,其中包含格式為 `office.demo.io:9980/browser/{hash}/cool.html?` 的 URL。記下 `{hash}` 值。

    在以下範例圖片中,`{hash}` 的值是 `3dc280be53`。

    ![Collabora /hosting/discovery](../../assets/images/wopi_hosting_discovery.png){: style="height:80%;width:80%"}

5. 使用格式 `{DRAPI_HOST}/api/wopi/files/{file_id}` 構建 URL,按照以下指示替換變數:

    - 將 `{DRAPI_HOST}` 替換為您的 Domino REST API 主機名稱。
    - 將 `{file_id}` 替換為您從 POST 請求回應中記下的 `file_id`。

    產生的 URL 將作為分配給變數 `WOPISrc` 的值。

6. 向 `office.demo.io:9980/browser/{hash}/cool.html?WOPISrc={UrlEncodedWOPISrc}` 發送 POST 請求。

    其中:

    - `{hash}` 是您在前面步驟中記下的值。
    - `{UrlEncodedWOPISrc}` 是 URL 編碼格式的 `WOPISrc` 變數的值。

    請求主體應為 `multipart/form-data` 格式,並包含以下內容:

    - 從您向 Domino REST API 主機發出的 POST 請求的回應中獲得的 `access_token`。
    - **可選**: 也可以從您向 Domino REST API 主機發出的 POST 請求的回應中獲得的 `access_token_ttl`。

    !!! tip

        如果您無法執行 `multipart/form-data` 請求主體,請向同一 URL 發送 GET 請求,將 `access_token` 和*可選的* `access_token_ttl` 作為查詢參數。

    成功的請求使您能夠使用 Collabora 檢視和編輯文件。

    ![WOPI Session](../../assets/images/wopi_session.png){: style="height:80%;width:80%"}
