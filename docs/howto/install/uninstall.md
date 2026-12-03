# 從 Domino 伺服器或 Notes Client 移除 Domino REST API

## 關於此任務 {: #about-this-task}

Domino REST API 沒有解除安裝程式。如果您想從系統中移除它,請遵循以下程序。

<!-- prettier-ignore -->
!!! caution
    以下程序將永久移除 *Domino REST API*,包括所有設定和自訂設定。在繼續之前請進行完整備份。

## Domino 伺服器 {: #domino-server}

### 開始之前 {: #before-you-begin}

您必須具有此程序的正確權限,Windows 通常為 `Administrator`,Linux 為 `root`。

<!-- prettier-ignore -->
!!! tip

    - 使用以下慣例:

        - *Domino 程式目錄*是指特定系統上可執行檔的位置。例如:

            - **Windows** - `C:\Program Files\HCL\Domino`

            - **Linux** - `/opt/hcl/domino/notes/latest/linux`

        - *Domino 資料目錄*是指通常儲存資料庫的位置。例如:

            - **Windows** - `C:\Program Files\HCL\Domino\Data`

            - **Linux** - `/local/notesdata`
    - 透過記下 `notes.ini` 中 `KeepInstallDir=` 設定的值來記下 *Domino REST API* 的安裝位置。

### 程序 {: #procedure}

1. 關閉您的 Domino 伺服器。
2. 對您的系統進行完整備份。
3. 編輯您的 Domino 伺服器的 `notes.ini` 檔案並移除:

      - 從 `ServerTasks=` 行中移除 `,restapi`
      - 移除整個 `KeepInstallDir=` 行
      - 移除整個 `KeepManagementURL=` 行

4. 移除 Domino 程式目錄中的執行時檔案:

      - Windows:

         - `nrestapi.*`
         - `nkeepevents.*`

      - Linux:

         - `restapi`
         - `libkeepevents.so`
         - `libidvaultapi.so`

5. 從您的 Domino 資料目錄中移除資料庫:

      - `KeepConfig.nsf`
      - `KeepConfig.ntf`
      - `KeepAgents.nsf`
      - `KeepAgents.ntf`
      - `KeepOAuth.ntf`
      - `oauth.nsf`

6. 從您的 Domino 資料目錄中移除以下目錄及其內容:

      - `keepconfig.d`
      - `keepweb.d`

7. 移除 `Domino REST API` 目錄及其所有內容。

## Notes Client

<!-- prettier-ignore -->
!!! tip

    使用以下慣例:

    *Notes 資料目錄*是指通常儲存資料庫的位置。例如:

     - **Windows** - `C:\Program Files\HCL\Notes\Data`

     - **mac** - `/Users/[your user name]/Library/Application Support/HCL Notes Data`

### 程序 {: #procedure_1}

1. 從您的 Notes 資料目錄中移除資料庫:

      - `KeepConfig.nsf`
      - `KeepConfig.ntf`
      - `KeepAgents.nsf`
      - `KeepAgents.ntf`
      - `KeepOAuth.ntf`
      - `oauth.nsf`

2. 從您的 Notes 資料目錄中移除以下目錄及其內容:

      - `keepconfig.d`
      - `keepweb.d`

3. 移除 `Domino REST API` 目錄及其所有內容。
