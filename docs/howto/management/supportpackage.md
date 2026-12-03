# 建立支援套件

## 關於此任務 {: #about-this-task}

指導您如何從 **Management console** 建立支援套件。支援套件可以幫助支援團隊更好地識別、疑難排解和解決遇到的問題。支援套件是一個 zip 檔案,包括:

- `IBM_TECHNICAL_SUPPORT` 目錄中的所有檔案
- `keepconfig.d` 目錄中的 JSON 檔案
- 包含 `keepconfig.d` 中所有檔案清單的文字檔案
- 包含 **Management console** 中 **Config** 的資料輸出的 `config.json` 檔案 
- 包含 **Management console** 中 **Config scr** 的資料輸出的 `configSrc.json` 檔案
- 包含 **Management console** 中 **Info** 的資料輸出的 `info.json` 檔案
- 包含 **Management console** 中 **Threads** 的資料輸出的 `threads.json` 檔案

還有一個選項可以在支援套件中包含 `KeepConfig.nsf`。   

## 開始之前 {: #before-you-begin}

您必須有權存取 **Management console**。

!!! note
     - 確保 **Management console** 是安全的。有關更多資訊,請參閱[功能帳戶](../../references/functionalUsers.md)。
     - **Management console** 的憑證不是由配置的 IdP 管理,而是從[功能帳戶的配置](../../references/functionalUsers.md)衍生的。

## 程序 {: #procedure}

1. 登入 **Management console**(連接埠 8889)。
2. 在 **Management console** 頁面上,點擊 **Support package** 部分中的 **Create**。 

    ![Management console](../../assets/images/mngmntconsole.png)

    !!!tip
        預設選擇 **Include KeepConfig.nsf** 核取方塊以在支援套件中包含 `KeepConfig.nsf`。清除核取方塊以從支援套件中排除 `KeepConfig.nsf`。

    然後您會收到通知,支援套件已在 `IBM_TECHNICAL_SUPPORT` 目錄中以特定檔案名稱建立。

    ![Management console after support package is created](../../assets/images/supportpack1.png)

## 其他資訊 {: #additional-information}

### 檔案名稱 {: #filename}

支援套件是一個 zip 檔案,其檔案名稱格式為 `support-package-<datetime\>.zip`。`<datetime\>` 變數指示支援套件建立的時間,格式為 *YYYYMMDDTHHMMSSZ*。*YYYY* 是四位數年份,*MM* 是兩位數月份,*DD* 是兩位數日期,*T* 是時間指示符,*HH* 是兩位數小時,*MM* 是兩位數分鐘,*SS* 是兩位數秒,*Z* 是時間為 Zulu Time 或格林威治標準時間的指示符。

### 控制台命令 {: #console-command}

您還可以透過在 Domino 控制台上執行控制台命令 `tell restapi support` 或 `tell restapi support -includensf` 來生成支援套件。控制台命令 `tell restapi support` 建立不包含 `KeepConfig.nsf` 的支援套件,而 `tell restapi support -includensf` 建立包含 `KeepConfig.nsf` 的支援套件。

