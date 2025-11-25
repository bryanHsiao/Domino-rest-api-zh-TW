# 在 Linux Domino 伺服器上安裝

在 Linux 上，安裝程式會安裝 Domino REST API 以供 HCL Domino 伺服器使用。**強烈**建議在 Linux 上使用預設目錄。

!!! note

    不要使用 `/opt/hcl/domino/bin/` 中的 `java` 執行檔進行安裝。如果您的系統沒有安裝 Java，您可以使用 `/opt/hcl/domino/notes/latest/linux/jvm/bin/` 目錄中的 `java` 執行檔。

## 開始之前

執行以下命令從下載的 tar 檔案中解壓縮安裝程式 jar 檔案：

`tar xvf ./<installer file name> --no-same-owner --no-same-permissions`

*範例*：

`tar xvf ./Domino_REST_API_V1.0.9_R14_Installer.tar.gz --no-same-owner --no-same-permissions`

解壓縮 tar 檔案時，您可以忽略任何以 `Ignoring unknown extended header keyword` 開頭的警告。

--8<-- "jarfilename.md"

## 安裝 Domino REST API

!!! warning "重要"

    強烈建議您在執行安裝程式之前關閉您的 Domino 伺服器。安裝程式會更新 `notes.ini`，這可能會與正在運行的 Domino 伺服器發生衝突。

要進行安裝，請執行以下命令：

```bash
sudo java -jar <installer jar file name> \
 -d="/local/notesdata" \
 -i="/local/notesdata/notes.ini" \
 -r="/opt/hcl/restapi" \
 -p="/opt/hcl/domino/notes/latest/linux" \
 -a
```

*範例*：

```bash
sudo java -jar restapiInstall-r14.jar \
 -d="/local/notesdata" \
 -i="/local/notesdata/notes.ini" \
 -r="/opt/hcl/restapi" \
 -p="/opt/hcl/domino/notes/latest/linux" \
 -a
```

??? tip "展開以查看安裝命令參數的說明"

    --8<-- "installparameters.md"

安裝程式會將 `restapi` 任務添加到自動啟動任務中。如果使用 `-n` 選擇退出，您必須手動將 `KeepInstallDir` 鍵值添加到您的 `notes.ini` 中，然後可以在 Domino 控制台中手動發出 `load restapi` 命令。

有關更多資訊，請參閱 [Domino REST API 任務](../../../references/usingdominorestapi/restapitask.md)。

<!--## Verify the installation
 
 On a new Domino REST API installation, perform the following actions:
 
 - Create the Domino REST API directory.
 - Copy all binary files needed by Domino REST API to that directory.
 - Copy `restapi` into the Domino directory.
 - Update the `ServerTasks` variable in `notes.ini` with `restapi`.
 - Add a variable `KeepInstallDir` to the `notes.ini` pointing to the Domino REST API directory.
 
 If an exiting installation is found at the location you specified as the `restapi` directory, the following additional actions are performed:
 
 - The installer checks for a file in your Domino REST API directory named `installerFiles.txt`.
 
   - If this file exists, the installer uses this list as the list of files to remove before proceeding.
 
     - If you specified `-u` on the command line, removal of the old files and installation of the new are performed.
     - If you didn't specify `-u`, you will be asked if you want to upgrade, answering `A <enter>` continues, removal of the old files and installation of the new is performed.
 
   - If this file doesn't exist, which it didn't with `Domino REST API V1`, the installer checks to see if this is V1 by checking for the existence of the `keep-core-1.9.5.jar` file in the Domino REST API directory.
 
     - If this is V1, the installer uses the list of known V1 files before proceeding.
         - If you specified `-u` on the command line, old files are removed and installation of the new is performed.
         - If you didn't specify `-u`, you'll be asked if you want to upgrade. Answering `A <enter>` continues the removal of the old files and the installation of the new. Pressing any other key aborts.
 
     - If this isn't V1, you will be notified that an unknown version has been found and if you want to proceed you will need to force an upgrade to continue. Forcing an upgrade removes ALL files from the Domino REST API directory and it's subdirectories, so take care that any files you may have put there will be removed. Domino REST API doesn't store any configuration or user files in the Domino REST API directory, only it's runtime and libraries.
         - If you specified `-f` on the command line, all files in the Domino REST API directory structure are removed and installation of the new version is performed.
         - If you didn't specify `-f`, you will be asked if you want to force an upgrade, answering `A <enter>` continues, all files in the REST API directory structure are remove and installation of the new is performed. Pressing any other key aborts.
 -->
## 更新環境

- `restapi` 任務需要在啟動 Domino 之前設定 2 個環境變數。

  - 如果尚未存在，請將以下目錄添加到您的 PATH 中：

    - 您的 notesdata 目錄
    - Domino 二進位檔目錄
    - Domino 二進位檔目錄中的 res/C 目錄。

    例如：

    `PATH=/local/notesdata:/opt/hcl/domino/notes/latest/linux:/opt/hcl/domino/notes/latest/linux/res/C:$PATH`

  - 如果尚未存在，請將以下內容添加到您的 LD_LIBRARY_PATH 環境變數中：

    - 您的 Domino 二進位檔目錄
    - Domino 二進位檔目錄中的 `jvm/bin` 目錄
    - Domino 二進位檔目錄中的 `jvm/bin/classic` 目錄

    例如：

    `LD_LIBRARY_PATH=/opt/hcl/domino/notes/latest/linux:/opt/hcl/domino/notes/latest/linux/jvm/bin:/opt/hcl/domino/notes/latest/linux/jvm/bin/classic:$LD_LIBRARY_PATH`

## 檢查檔案擁有權和存取權限

在 Linux 上，您需要仔細檢查您的檔案和目錄擁有權以及存取權限是否設定正確。**強烈**建議的慣例是：
{: .alert .alert-danger}

- 運行 Domino 伺服器的使用者：`notes`。
- 安裝在 `/opt/hcl/domino` 的 Domino -> 由 `root` 擁有。
- 安裝在 `/opt/hcl/restapi` 的 Domino REST API -> 由 `root` 擁有。
- Domino data 目錄 `/local/notesdata` -> 由 `notes` 擁有。
- `/opt` 中檔案和目錄的存取權限設定為 `755`。
- `/local/notesdata` 中目錄的存取權限設定為 `770`。
- `/local/notesdata` 中檔案的存取權限設定為 `660`。
- 注意：目錄需要執行標誌 (1)，否則無法存取，因此目錄的存取權限必須始終是奇數。
- 不要在任何地方將存取權限設定為 777。

## 檢查 Domino REST API 是否正在運行

--8<-- "iskeeprunning.md"

## 額外資訊

### 安裝說明

以下詳細資訊解釋了安裝 Domino REST API 時會發生什麼。

新的 Domino REST API 安裝會：

- 建立 Domino REST API 目錄。
- 將 Domino REST API 所需的所有二進位檔案複製到該目錄。
- 將 `restapi` 複製到 Domino 目錄中。
- 使用 `restapi` 更新 `notes.ini` 中的 `ServerTasks` 變數。
- 在 `notes.ini` 中添加一個指向 Domino REST API 目錄的變數 `KeepInstallDir`。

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

## 下一步

執行[安裝後任務](../configuration/index.md)。