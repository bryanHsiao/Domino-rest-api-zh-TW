### 下載 Domino REST API

!!!note
    **從 Domino REST API 1.0.9 版本開始**，將有四個安裝檔案可供下載。其中兩個用於 Domino 12，另外兩個用於 Domino 14。**例如**：

    對於 Domino 12

    - `Domino_REST_API_V1.0.9_R12_Docker.tar.gz`
    - `Domino_REST_API_V1.0.9_R12_Installer.tar.gz`
    
    對於 Domino 14

    - `Domino_REST_API_V1.0.9_R14_Docker.tar.gz`
    - `Domino_REST_API_V1.0.9_R14_Installer.tar.gz`

!!!warning "重要"
    - 對於 **Domino 客戶**，請透過 [My HCLSoftware Portal](#via-my-hclsoftware-portal) 下載 Domino REST API。
    - 對於 **Volt MX Go 客戶**，請透過 [HCL Software License and Download Portal](#via-hcl-software-license-and-download-portal) 或 [My HCLSoftware Portal](#via-my-hclsoftware-portal) 下載 Domino REST API。

#### 透過 My HCLSoftware Portal

1. 前往 [My HCLSoftware Portal](https://my.hcltechsw.com/ "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../assets/images/external-link.svg){: style="height:15px;width:15px"}。

2. 在登陸頁面上，點擊 **Sign in**。
3. 在登入頁面上，使用您的憑證登入。
4. 在 **Software Downloads** 頁面上，點擊 **HCL Domino**。
5. 在 **HCL Domino** 頁面上，前往 **Tools, Connectors, and Integrators** 區段並點擊 **Domino REST API**。
6. 在 **Releases** 下，點擊您想要下載的版本。
7. 在 **Downloads** 下，點擊您想要下載的檔案對應的 **Direct download** 圖示。

#### 透過 HCL Software License and Download Portal

1. 前往 [HCL Software License and Download Portal](https://hclsoftware.flexnetoperations.com/ "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../assets/images/external-link.svg){: style="height:15px;width:15px"}。

2. 在登入頁面上，輸入您的使用者名稱並點擊 **Next**。**License & Download Portal** 首頁將會開啟。
3. 在 **License & Download Portal** 首頁上，前往 **Your Downloads** 並搜尋並點擊 **HCL Domino**。**Download Packages** 頁面將會開啟。
4. 在 **Download Packages** 頁面的 **New Versions** 頁籤下，選擇您想要下載的 HCL Domino REST API 版本。
5. 在 **Software Terms and Conditions** 頁面上，針對 **EULA Agreement** 點擊 **I agree**。
6. 在 **Downloads** 頁面上，選擇要下載的檔案然後點擊 **Download Selected Files**，或是在 **File Name** 欄位中點擊您想要下載的檔案名稱。

    !!!note
        當第一次點擊 **Download Selected Files** 下載檔案時，您需要安裝一次 **Download Manager Interface**。請按照下載和安裝說明進行操作。安裝 **Download Manager Interface** 後，您可以恢復下載。

--**選項 2**

1. 前往 [HCL Software License and Download Portal](https://hclsoftware.flexnetoperations.com/ "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../assets/images/external-link.svg){: style="height:15px;width:15px"}。

2. 在登入頁面上，輸入您的使用者名稱並點擊 **Next**。**License & Download Portal** 首頁將會開啟。
1. 前往 **Downloads** &rarr; **Search Downloads**。
2. 在 **Download Search** 頁面上，在 **Search for** 欄位中輸入 `HCL Domino REST API`，然後點擊 **Search**。
3. 從搜尋結果中選擇您想要下載的 HCL Domino REST API 版本。
5. 在 **Software Terms and Conditions** 頁面上，針對 **EULA Agreement** 點擊 **I agree**。
6. 在 **Downloads** 頁面上，選擇要下載的檔案然後點擊 **Download Selected Files**，或是在 **File Name** 欄位中點擊您想要下載的檔案名稱。
-- 


!!! tip
      如果您下載了 `Domino REST API Installer`，請在安裝前解壓縮 `.tar.gz` 檔案。

      根據您的作業系統執行以下操作：

      - `macOS` / `linux` - 執行以下命令：
         `tar xvf ./Domino_REST_API_V1_Installer.tar.gz --no-same-owner --no-same-permissions`

      - `Windows` - 較新版本的 Windows 支援透過檔案總管解壓縮 `.tar.gz`，大多數第三方壓縮工具也支援解壓縮 `.tar.gz` -- 請參閱您的第三方工具文件以獲取更多資訊。

      解壓縮 tar.gz 檔案時，您可以忽略任何以 `Ignoring unknown extended header keyword` 開頭的警告。

Domino REST API 可以安裝在：

- [macOS](../installconfig/mac.md) 上的 Notes Client

- [Windows](../installconfig/win.md) 上的 Notes Client

- [Windows](../installconfig/win.md) 上的 Domino Server

- [Linux](../installconfig/linux.md) 上的 Domino Server

- [Docker 或 Kubernetes](../installconfig/docker.md) 上的 Domino Server
-- [Kubernetes](../installconfig/helm.md) 上的 Domino Server--

除了 Kubernetes 或 Docker 使用容器（俗稱 Docker）映像檔外，所有平台都使用基於 Java 的安裝程式。您可以從您的 HCL Software License and Download Portal 或 My HCLSoftware Portal 帳戶下載安裝程式和 Docker 映像檔。如有任何問題，請聯繫您的 HCL 經銷商。

!!! warning "您確實關閉了 Domino，對吧？"

    強烈建議您在執行安裝程式之前關閉您的 Domino 伺服器。安裝程式會更新 `notes.ini`，這可能會與正在運行的 Domino 伺服器發生衝突。

安裝程式需要一系列參數：

```bash
[sudo] java -jar restapiInstall.jar [-ahnsyV] -d=<dataDir> -i=<notesIni> -r=<restapiDir> -p=<programDir>
```

"jarfilename.md"


!!! tip
      Notes 和 Domino 會在您的電腦上安裝 JVM。您可以並且應該使用它來進行安裝。

      - 在 Linux 上，`/opt/hcl/domino/notes/latest/linux/jvm/bin`
      - 在 Windows 上，`<Notes installation directory>/jvm/bin` (例如：`Program Files/HCL/Notes/jvm/bin`)

      您也可以透過開啟命令提示字元，前往安裝位置，然後輸入 `java -version` 來驗證 Java 版本。

### 參數說明

| 簡寫 | 完整參數 | 必要 | 描述 |
| :---: | ----- | :-------: | ----- |
| `-d`  | `--dataDir=<dataDir>`       |     ✓     | 您的 HCL Notes 或 Domino data 目錄。 |
| `-i`  | `--ini=<notesIni>`          |     ✓     | HCL Notes/Domino notes.ini 檔案。                                                                                                                                                                                                                                                           |
| `-r`  | `--restapiDir=<restapiDir>` |     ✓     | 安裝 Domino REST API 檔案的目錄。                                                                                                                                                                                                                                       |
| `-p`  | `--programDir=<programDir>` |     ✓     | 安裝 HCL Notes 或 Domino 的目錄。                                                                                                                                                                                                                                          |
|       |                             |           |                                                                                                                                                                                                                                                                                            |
| `-u`  | `--upgrade`                 |           | 從舊版本執行升級。升級將從 rest API 目錄中移除已知的<br />程式檔案和函式庫，並將新版本安裝到<br />同一目錄中。                                                                                              |
| `-f`  | `--forceUpgrade`            |           | 不考慮舊版本強制執行升級。如果在 rest API 目錄中發現未知<br />版本或意外檔案，此選項將在安裝新版本之前<br />先刪除 rest API 目錄及其子目錄的全部內容。 |
| `-a`  | `--accept`                  |           | 自動接受條款與條件。                                                                                                                                                                                                                                                   |
| `-h`  | `--help`                    |           | 顯示此說明訊息並退出。                                                                                                                                                                                                                                                           |
| `-n`  | `--noIniUpdates`            |           | 安裝檔案，顯示更新的 ini 項目但不寫入。您需要負責自行更新 [`notes.ini`](../../references/usingdominorestapi/restapitask.md)，特別是將 `restapi` 添加到 `servertasks` 以自動啟動 REST API                           |
| `-o`  | `--oneTouchInstall`         |           | 如果將 restapi 作為 Domino One Touch Install 的一部分進行安裝，請使用此選項<br />以防止檢查 Notes / Domino 目錄和 notes.ini。                                                                                                                                        |
| `-y`  | `--dryRun`                  |           | 不實際複製或更改檔案和設定。                                                                                                                                                                                                                                          |
| `-s`  | `--skipDirectoryCheck`      |           | 如果程式和資料目錄包含 Notes 或 Domino，則跳過檢查。                                                                                                                                                                                                         |
| `-V`  | `--version`                 |           | 列印版本資訊並退出。                                                                                                                                                                                                                                                        |

### 安裝回傳代碼

| 代碼 | 說明                                                    |
| :--: | -------------------------------------------------------------- |
|  0   | 操作完成，無已知錯誤。                       |
|  1   | 未接受授權。                                          |
|  2   | 無法確定安裝類型或不支援。 |
|  3   | 檢查/建立安裝目錄失敗。       |
|  4   | 解壓縮 Domino REST API 二進位檔和 JAR 失敗。        |
|  5   | 建立啟動 script/cmd 失敗。                           |
|  6   | 更新 `notes.ini` 失敗。                                  |
|  7   | 使用者中止升級（在繼續升級前錯過了最後的 **A**）。</br></br>要解決此問題，請確保在按 **[Enter]** 繼續升級之前輸入 **A**。|


!!! tip
      您可以使用回應檔（見下文）來提供參數。

### 使用回應檔

除了在命令列上提供所有參數外，還可以使用[回應檔](https://picocli.info/#AtFiles)呼叫 Domino REST API 安裝程式：

```bash
[sudo] java -jar restapiInstaller.jar @responses.txt
```

該檔案每行包含一個參數。以 `#` 開頭的行會被忽略。帶有 `\` 的變數需要轉義為 `\\`：

```properties
# 安裝程式回應檔範例
--dataDir=D:\\Domino\\data
--ini=D:\\Domino\\data\\notes.ini
--restapiDir=C:\\Program Files\\HCL\\restapi
--programDir=C:\\Program Files\\HCL\\Domino
--accept
```

## 配置與安全性

Domino REST API 預先配置了允許您立即開始使用的設定。它將在連接埠 **8880** 上運行 **http**（非 https）。但是，在部署到生產環境之前，您應該熟悉所有[配置參數](../../references/configuration/parameters.md)和[安全性](../../references/security/index.md)設定。


!!!tip
    Domino REST API 遵循所有 Domino 存取控制機制，不允許匿名存取。有關更多資訊，請參閱[存取控制](../../references/accesscontrol.md)。

## 解除安裝

請按照此[指南](../../howto/install/uninstall.md)從您的系統中移除 Domino REST API。

## 接下來閱讀什麼

- 完成 [walkthrough tutorial](../walkthrough/index.md)。

- 了解 [OpenAPI Swagger UI](../swagger.md)。

- [了解配置](../../references/understandingconfig.md)，一旦您準備好調整預設配置，您需要了解如何進行。

- [託管靜態應用程式](../../references/usingdominorestapi/keepapplications.md#hosting-static-applications)，通常稱為單頁應用程式 (SPA) 或瀏覽器應用程式。[教學](../walkthrough/index.md)中有[一個範例](../walkthrough/lab-07.md)。