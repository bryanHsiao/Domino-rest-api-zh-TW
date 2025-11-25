<!--# Mac-->
# 在 macOS 上安裝

<!-- prettier-ignore -->
!!! caution

    - Domino 伺服器不支援 macOS，因此您只能將 Domino REST API 與 Notes 客戶端一起使用。
    - Notes 客戶端支援是實驗性的，不支援任何生產用途。提供它是為了方便評估 Domino REST API 和進行實驗，而無需配置 Domino 伺服器。

## 開始之前

執行以下命令從下載的 tar 檔案中解壓縮安裝程式 jar 檔案：

`tar xvf ./<installer file name> --no-same-owner --no-same-permissions`

*範例*：

`tar xvf ./Domino_REST_API_V1.0.9_R14_Installer.tar.gz --no-same-owner --no-same-permissions`

解壓縮 tar 檔案時，您可以忽略任何以 `Ignoring unknown extended header keyword` 開頭的警告。

--8<-- "jarfilename.md"

## 安裝 Domino REST API

要進行安裝，請執行以下命令：

```bash
java -jar <installer jar filename> \
 -d="/Users/[your user name]/Library/Application Support/HCL Notes Data" \
 -i="/Users/[your user name]/Library/Preferences/Notes Preferences" \
 -r="/Users/[your user name]/Applications/restapi" \
 -p="/Applications/HCL Notes.app" \
 -a
```

範例：

```bash
java -jar restapiInstall-r14.jar \
 -d="/Users/johndoe/Library/Application Support/HCL Notes Data" \
 -i="/Users/johndoe/Library/Preferences/Notes Preferences" \
 -r="/Users/johndoe/Applications/restapi" \
 -p="/Applications/HCL Notes.app" \
 -a
```

??? tip "展開以查看安裝命令參數的說明"

    --8<-- "installparameters.md"

安裝程式會在 Domino REST API 安裝目錄中建立一個 `runrestapi.sh` 腳本。執行它以啟動 Domino REST API。您可以將腳本複製或移動到 `~/bin` 以將其添加到 macOS 路徑中。

!!! tip

    如果您的 Notes 客戶端在執行 `runrestapi.sh` 時遇到問題，請下載並安裝 `openJ9` SDK，並修改 `runrestapi.sh` 中的 `JAVA_HOME` 變數以指向您的 `openJ9` 目錄。

<!--
## Verify the installation
 
 On a new Domino REST API installation, the following actions are performed:
 
 - Create the Domino REST API directory.
 - Copy all binary files needed by Domino REST API to that directory.
 - Create `runrestapi.sh` in the Domino REST API directory.
 
 If an exiting installation is found at the location you specified as the restapi directory, the following additional actions are performed:
 
 - The installer checks for a file in your Domino REST API directory named `installerFiles.txt`.
 
   - If this file exists, the installer will use this list as the of files to remove before proceeding.
 
     - If you specified `-u` on the command line, removal of the old files and installation of the new are performed.
     - If you didn't specify `-u`, you will be asked if you want to upgrade. Answering `A <enter>` continues removal of the old files and installation of the new is performed.
 
   - If this file doesn't exist (which it didn't with `Domino REST API V1`), the installer checks to see if this is V1 by checking for the existence of the `keep-core-1.9.5.jar` file in the Domino REST API directory.
 
     - If this is V1, the installer uses the list of known V1 files before proceeding.
 
         - If you specified `-u` on the command line, removal of the old files and installation of the new are performed.
         - If you didn't specify `-u`, you will be asked if you want to upgrade. Answering `A <enter>` continues removal of the old files and installation of the new is performed. Pressing any other key aborts.
 
     - If this isn't V1, you will be notified that an unknown version has been found and if you want to proceed you will need to force an upgrade to continue. Forcing an upgrade removes ALL files from the Domino REST API directory and it's subdirectories, so take care that any files you may have put there will be removed. Domino REST API doesn't store any configuration or user files in the Domino REST API directory, only it's runtime and libraries.
 
         - If you specified `-f` on the command line, all files in the Domino REST API directory structure are removed and installation of the new version is performed.
         - If you didn't specify `-f`, you will be asked if you want to force an upgrade, answering `A <enter>` continues, all files in the REST API directory structure are remove and installation of the new is performed. Pressing any other key aborts.
 
 !!! tip
 
     If your Notes client has an issue when running `runrestapi.sh`, download and install `openJ9` SDK and modify the `JAVA_HOME` variable in the `runrestapi.sh` to point to your `openJ9` directory.
 -->
## 客戶端使用的限制

--8<-- "limitclientuse.md"

有關更多資訊，請參閱[將 HCL Domino REST API 部署到 HCL Notes Client](../../../howto/install/notesclient.md) 以了解使用 Notes 客戶端所需的額外步驟。

## 額外資訊

### 安裝說明

以下詳細資訊解釋了安裝 Domino REST API 時會發生什麼。

新的 Domino REST API 安裝會：

- 建立 Domino REST API 目錄。
- 將 Domino REST API 所需的所有二進位檔案複製到該目錄。
- 在 Domino REST API 目錄中建立 `runrestapi.sh`。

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