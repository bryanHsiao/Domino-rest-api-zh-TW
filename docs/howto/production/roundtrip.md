# 設定 Office 往返體驗

Microsoft[^1] Office 往返體驗是 Domino REST API 中的一項功能,可簡化對附加到 Domino 文件的受支援 Microsoft Office 檔案的編輯。此功能使您能夠使用適用的 Microsoft Office 應用程式存取、編輯和儲存對附加檔案的變更,而無需下載並重新附加檔案到 Domino 文件。

[^1]: Microsoft、Windows、Microsoft Office、Office 365、Microsoft Word、Microsoft PowerPoint、Microsoft Excel、Microsoft Visio、Microsoft Access、Microsoft Project、Microsoft Publisher 和 Microsoft InfoPath 是 Microsoft Corporation 在美國和/或其他國家的註冊商標或商標。

## 關於此任務 {: #about-this-task}

本程序將引導您如何在 Domino REST API 中設定和使用 Microsoft Office 往返體驗。

## 開始之前 {: #before-you-begin}

- 確保您的電腦上安裝了 Microsoft Office 或您可以存取 Office 365。
- Domino REST API 必須透過 HTTPS 執行。

## 程序 {: #procedures}

### 新增 MS Office 附件並建立連結 {: #add-an-ms-office-attachment-and-create-a-link}

1. 將 Microsoft Office 檔案作為附件新增到 Domino 文件。

    !!! tip

        您可以使用 [Swagger UI](../../tutorial/swagger.md) 中的 `POST /attachments/{unid}` 端點將檔案新增為附件。

2. 透過以下任一方式建立存取附加檔案的連結:

    - 使用以下格式手動建立連結:

        ```text
        <scheme name>:<command name>|u|<DRAPI HTTPS hostname>/api/webdav-v1/attachment/<dataSource>/<document UNID>/<filename>
        ```

        其中:

        | 屬性 | 描述 |
        | :--- | :--- |
        | scheme name | Microsoft Office 應用程式的方案名稱</br></br>當安裝 Microsoft Office 時,每個方案名稱都會在作業系統中註冊,由同名的 Office 產品處理。以下是方案名稱列表:</br></br>ms-word</br>ms-powerpoint</br>ms-excel</br>ms-visio</br>ms-access</br>ms-project</br>ms-publisher</br>ms-infopath |
        | command name | 描述應用程式應執行的動作。</br></br>**ofv** - 檢視檔案附件</br>**ofe** - 編輯檔案附件</br> |
        | DRAPI HTTPS hostname | Domino REST API HTTPS 主機名稱 |
        | dataSource | 您當前文件上傳或附加到的 Domino 資料庫。 |
        | document UNID | Domino 文件的通用 ID。 |
        | filename | 附加到 Domino 文件的 Microsoft Office 檔案的檔案名稱。 |

        **範例連結**:</br>
        `ms-word:ofv|u|whitepalace.keepproject.io:8880/api/webdav-v1/attachment/attachmentdb/2D88CDF9549379C700258A9F002797CA/sample.docx`

        !!! info

            連結格式基於 [Office URI Schemes](https://learn.microsoft.com/en-us/office/client-developer/office-uri-schemes)。

    - 或使用 `GET /attachmentnames/{unid}` 端點檢索存取附加檔案的 URL。

        !!! caution "重要"

            確保將 `includeProtocolUrl` 查詢參數的值設定為 `true`,以在查詢回應中包含附件 URL。

        查詢回應顯示附件的檔案名稱以及具有受支援副檔名的附件的 URL。每個附件有兩個 URL,一個用於檢視(由 URL 中包含的 `ofv` 命令名稱指示),一個用於編輯(由 `ofe` 命令名稱指示)。具有不受支援副檔名的附件將沒有 URL。

        下面的查詢回應範例顯示名為 `document.docx` 的附件檔案有兩個 URL,因為副檔名 `.docx` 受支援。但是,名為 `sample.png` 的附件檔案沒有可用的 URL,因為副檔名 `.png` 尚未受支援。

        ```json
        {
        "Files": [
            {
            "filename": "document.docx",
            "urls": [
                "ms-word:ofv|u|http://localhost:8880/api/webdav-v1/attachment/dataSource/documentUNID/document.docx",
                "ms-word:ofe|u|http://localhost:8880/api/webdav-v1/attachment/dataSource/documentUNID/document.docx"
                    ]
            },
            {
            "filename": "sample.png",
            "urls": []
            }
                ]
        } 
        ```

### 存取和編輯 MS Office 檔案附件 {: #access-and-edit-the-ms-office-file-attachment}

??? tip "Windows 上往返編輯的建議"

    為了在 Windows 上成功執行往返編輯,建議在執行此程序之前停用來自網際網路的檔案的受保護檢視。要執行此操作:

    1. 開啟用於往返編輯的 Microsoft 應用程式。
    2. 前往 **File** &rarr; **Options**。
    3. 選擇 **Trust Center** &rarr; **Trust Center Settings** &rarr; **Protected View**。
    4. 清除 **Enable Protected View for files originating from the Internet** 核取方塊,然後點擊 **OK**。

1. 在網頁瀏覽器中開啟建立的 MS Office 檔案附件連結。
2. 在 Open MS Office application 對話框中,點擊 **Open**。

    以下圖片顯示嘗試開啟 Microsoft Word 附件時的 **Open Microsoft Word** 對話框範例。

    ![Open MS Office application](../../assets/images/SaveMSW.png){: style="height:50%;width:50%"}

3. 在登入對話框中,輸入您的 Domino REST API 登入憑證並點擊 **Login**。

    身份驗證基於 [Office Forms Based Authentication (OFBA)](https://learn.microsoft.com/en-us/openspecs/sharepoint_protocols/ms-ofba/30c7bbe9-b284-421f-b866-4e7ed4866027) 協定。這是必要的,因為瀏覽器和 Office 應用程式目前不支援 Cookie 和標頭共享。

    ![Login dialog](../../assets/images/ofbalogin.png){: style="height:50%;width:50%"}

    !!! note

        在 **Windows** 上執行此操作時,您可能會看到功能較少的不同 OFBA 登入對話框。這是因為 **Windows** 中的某些 Microsoft 應用程式仍在使用 **Internet Explorer**,而我們在原始登入對話框中使用的許多功能都不受支援。

    MS Office 檔案附件現在在適用的 MS Office 應用程式中開啟。在以下圖片中,您可以看到開啟的 MS Word 文件範例。

    ![Example of opened Microsoft Word attachment](../../assets/images/rtmodify.png){: style="height:80%;width:80%"}

4. 根據需要編輯附件。

    !!! note

        只有在建立的連結中指定的命令名稱為 `ofe` 時才能進行編輯。

    例如,開啟的 MS Word 文件的內容從 *Nothing to see here* 變更為 *Hello Sprint playback 114!!*。

5. 儲存您的變更並關閉應用程式。您現在已經編輯了附件,而無需下載並重新附加到 Domino 文件。

### 驗證檔案附件的更新 {: #verify-updates-to-the-file-attachment}

1. 在網頁瀏覽器中開啟建立的已編輯 MS Office 檔案附件連結。
2. 在 Open MS Office application 對話框中,點擊 Open。
3. 在登入對話框中,輸入您的 Domino REST API 登入憑證並點擊 **Login**。附件在適用的 MS Office 應用程式中開啟,使您能夠驗證更新。

    例如,以下圖片顯示已編輯的 Microsoft Word 附件的內容已更新。

    ![Example of edited content](../../assets/images/rtsave.png){: style="height:80%;width:80%"}

## 其他資訊 {: #additional-information}

本節列出 Domino REST API 為 Office Forms Based Authentication 識別的副檔名。

| 應用程式 | 副檔名 |
| :--- | :--- |
| Microsoft Word | `.doc`, `.docm`, `.docx`, `.dot`, `.dotm`, `.dotx` |
| Microsoft PowerPoint | `.pot`, `.potm`, `.potx`, `.ppt`, `.pptm`, `.pptx`, `.pps`, `.ppsm`, `.ppsx`, `.sldm`, `.sldx` |
| Microsoft Excel | `.xla`, `.xla`, `.xlm`, `.xls`, `.xlsb`, `.xlsm`, `.xlsx`, `.xlt`, `.xltm`, `.xltx`, `.xlw`, `.csv` |
| Microsoft Visio | `.vdx`, `.vsd`, `.vsdx`, `.vss`, `.vst`, `.vsw`, `.vsx`, `.vtx` |
| Microsoft Access | `.accda`, `.accdb`, `.accdc`, `.accde`, `.accdp`, `.accdr`, `.accdt`, `.accdu`, `.mdb` |
| Microsoft Project | `.mpd`, `.mpp`, `.mpt` |
| Microsoft Publisher | `.pub` |
| Microsoft InfoPath | `.xsn`, `.xsf` |
