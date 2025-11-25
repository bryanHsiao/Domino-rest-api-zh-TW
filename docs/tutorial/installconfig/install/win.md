<!--# Windows-->

# 在 Windows 上安裝

<!-- prettier-ignore -->
!!! caution

    - Domino REST API 支援安裝在 Windows 上的 *HCL Notes client* 或 *HCL Domino server*，**但不能同時安裝在同一台機器上**。
    - Notes 客戶端支援是實驗性的，不支援任何生產用途。提供它是為了方便評估 Domino REST API 和進行實驗，而無需配置 Domino 伺服器。

## 開始之前

- Domino 必須已[安裝](https://www.hcltechsw.com/domino)。

- Domino REST API 安裝程式需要以管理員身分執行。

- 從下載的 tar 檔案中解壓縮安裝程式 jar 檔案。較新版本的 Windows 支援透過 Windows 檔案總管進行解壓縮。此外，大多數第三方壓縮工具也支援解壓縮 tar 檔案。請參閱您的第三方工具文件以獲取更多資訊。

  解壓縮 tar 檔案時，您可以忽略任何以 `Ignoring unknown extended header keyword` 開頭的警告。

--8<-- "jarfilename.md"

## 在 Windows Domino 伺服器上安裝

!!! warning "重要"

    強烈建議您在執行安裝程式之前關閉您的 Domino 伺服器。安裝程式會更新 `notes.ini`，這可能會與正在運行的 Domino 伺服器發生衝突。

要進行安裝，請執行以下命令：

```bash
java -jar <installer jar filename> ^
 -d="C:\Program Files\HCL\Domino\Data" ^
 -i="C:\Program Files\HCL\Domino\notes.ini" ^
 -p="C:\Program Files\HCL\Domino" ^
 -r="C:\Program Files\HCL\Domino\restapi" ^
 -a
```

範例：

```bash
java -jar restapiInstall-r14.jar ^
 -d="C:\Program Files\HCL\Domino\Data" ^
 -i="C:\Program Files\HCL\Domino\notes.ini" ^
 -p="C:\Program Files\HCL\Domino" ^
 -r="C:\Program Files\HCL\Domino\restapi" ^
 -a
```

??? tip "展開以查看安裝命令參數的說明"

    --8<-- "installparameters.md"

安裝程式會將 `restapi` 任務添加到自動啟動任務中。如果使用 `-n` 選擇退出，您必須手動將 `KeepInstallDir` 鍵值添加到您的 `notes.ini` 中，然後可以在 Domino 控制台中手動發出 `load restapi` 命令。

有關更多資訊，請參閱 [Domino REST API 任務](../../../references/usingdominorestapi/restapitask.md)。

!!! note "Domino REST API 和 Domino 14"

    從 v1.0.9 開始，Domino REST API 安裝程式針對 Windows 上 Domino REST API 和 Domino 14.0 之間的問題提供了解決方法。有關更多資訊或如果在安裝過程中收到錯誤，請參閱[為 Domino 14 和 Domino Rest API 建立符號連結](../../../howto/install/symlink.md)。

<!--
### Verify the installation
 
 On a new Domino REST API installation, the following actions are performed:
 
 - create the Domino REST API directory (if necessary)
 - copy all binary files needed by Domino REST API to that directory
 - copy `restapi` into the Domino directory
 - update the `ServerTasks` variable in `notes.ini` with `restapi`
 - add a variable `KeepInstallDir` to the `notes.ini` pointing to the Domino REST API directory
 
 If an existing installation is found at the location you specified as the restapi directory, the following additional actions are performed:
 
 - The installer checks for a file in your Domino REST API directory named `installerFiles.txt`.
   - If this file exists, the installer uses this list as the list of files to remove before proceeding.
     - If you specified `-u` on the command line, removal of the old files and installation of the new are performed.
     - If you didn't specify `-u`, you will be asked if you want to upgrade. Answering `A <enter>` continues removal of the old files and installation of the new is performed.
   - If this file doesn't exist (which it didn't with `Domino REST API V1`), the installer checks if this is V1 by checking for the existence of the `keep-core-1.9.5.jar` file in the Domino REST API directory.
     - If this is V1, the installer will use the list of known V1 files before proceeding.
         - If you specified `-u` on the command line, removal of the old files and installation of the new are performed.
         - If you didn't specify `-u`, you will be asked if you want to upgrade. Answering `A <enter>` continues removal of the old files and installation of the new is performed. Pressing any other key aborts.
     - If this isn't V1, you will be notified that an unknown version has been found and if you want to proceed you will need to force an upgrade to continue. Forcing an upgrade removes ALL files from the Domino REST API directory and it's subdirectories, so take care that any files you may have put there will be removed. Domino REST API doesn't store any configuration or user files in the Domino REST API directory, only it's runtime and libraries.
         - If you specified `-f` on the command line, all files in the Domino REST API directory structure are removed and installation of the new version is performed.
         - If you didn't specify `-f`, you will be asked if you want to force an upgrade. Answering `A <enter>` continues, all files in the REST API directory structure are removed and installation of the new is performed. Pressing any other key aborts.
 -->

## 在 Windows Notes 客戶端上安裝

要進行安裝，請執行以下命令：

```bash
java -jar <installer jar filename> ^
 -d="C:\Program Files\HCL\Notes\Data" ^
 -i="C:\Program Files\HCL\Notes\notes.ini" ^
 -r="C:\Program Files\HCL\Notes\restapi" ^
 -p="C:\Program Files\HCL\Notes" ^
 -a
```

範例：

```bash
java -jar restapiInstall-r14.jar ^
 -d="C:\Program Files\HCL\Notes\Data" ^
 -i="C:\Program Files\HCL\Notes\notes.ini" ^
 -r="C:\Program Files\HCL\Notes\restapi" ^
 -p="C:\Program Files\HCL\Notes" ^
 -a
```

安裝程式會在 Domino REST API 安裝目錄中建立一個 `runrestapi.cmd` 腳本。執行該腳本以啟動 Domino REST API。
<!--
### Verify the client installation
 
 The installer conducts a series of actions:
 
 - Create the Domino REST API directory.
 - Copy all binary files needed by Domino REST API to that directory.
 - Create `runrestapi.cmd` in the Domino REST API directory.
 -->
### 客戶端使用的限制

--8<-- "limitclientuse.md"

有關更多資訊，請參閱[將 HCL Domino REST API 部署到 HCL Notes Client](../../../howto/install/notesclient.md) 以了解使用 Notes 客戶端所需的額外步驟。

## 檢查 Domino REST API 是否正在運行

--8<-- "iskeeprunning.md"

## 額外資訊

### Windows Domino 伺服器上的安裝說明

以下詳細資訊解釋了安裝 Domino REST API 時會發生什麼。

新的 Domino REST API 安裝會：

- 建立 Domino REST API 目錄（如有必要）。
- 將 Domino REST API 所需的所有二進位檔案複製到該目錄。
- 將 `restapi` 複製到 Domino 目錄中。
- 使用 `restapi` 更新 `notes.ini` 中的 `ServerTasks` 變數。
- 在 `notes.ini` 中添加變數 `KeepInstallDir`，指向 Domino REST API 目錄。

如果在您指定為 `restapi` 目錄的位置發現現有安裝：

- 安裝程式會檢查您的 Domino REST API 目錄中是否存在名為 `installerFiles.txt` 的檔案。
  
  - 如果此檔案存在，安裝程式將使用此清單作為在繼續之前要刪除的檔案清單。

    - 如果您在命令列上指定了 `-u`，則會執行舊檔案的移除和新版本的安裝。
    - 如果您沒有指定 `-u`，系統會詢問您是否要升級。回答 `A <enter>` 繼續移除舊檔案並安裝新版本。

  - 如果此檔案不存在（`Domino REST API V1` 中沒有此檔案），安裝程式會透過檢查 Domino REST API 目錄中是否存在 `keep-core-1.9.5.jar` 檔案來檢查這是否為 V1。

    - 如果這是 V1，安裝程式會在繼續之前使用已知的 V1 檔案清單。

        - 如果您在命令列上指定了 `-u`，則會移除舊檔案並執行新版本的安裝。
        - 如果您沒有指定 `-u`，系統會詢問您是否要升級。回答 `A <enter>` 繼續移除舊檔案並安裝新版本。按任何其他鍵將中止該過程。

    - 如果這不是 V1，您將收到通知發現未知版本，如果您想繼續，則需要強制升級才能繼續。強制升級會從 Domino REST API 目錄及其子目錄中移除**所有**檔案，因此請注意，您放在那裡的任何檔案都將被移除。Domino REST API 不會在 Domino REST API 目錄中儲存任何配置或使用者檔案，只會儲存其執行環境和函式庫。

        - 如果您在命令列上指定了 `-f`，則會移除 Domino REST API 目錄結構中的所有檔案並執行新版本的安裝。
        - 如果您沒有指定 `-f`，系統會詢問您是否要強制升級。回答 `A <enter>` 繼續移除 REST API 目錄結構中的所有檔案並安裝新版本。按任何其他鍵將中止該過程。

### Windows Notes 客戶端上的安裝說明

以下詳細資訊解釋了安裝 Domino REST API 時會發生什麼。

安裝程式執行一系列操作：

- 建立 Domino REST API 目錄。
- 將 Domino REST API 所需的所有二進位檔案複製到該目錄。
- 在 Domino REST API 目錄中建立 `runrestapi.cmd`。

## 下一步

執行[安裝後任務](../configuration/index.md)。