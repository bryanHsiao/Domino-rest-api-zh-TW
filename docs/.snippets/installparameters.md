| 簡寫 | 完整參數&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | 說明 |
| --- | ---- | ---- |
| `-d` | `--dataDir=<dataDir>` | 您的 HCL Notes 或 Domino 資料目錄。</br>**必要** |
| `-i` | `--ini=<notesIni>` | HCL Notes/Domino 的 notes.ini 檔案。</br>**必要** |
| `-r` | `--restapiDir=<restapiDir>` | Domino REST API 檔案的安裝目錄。</br>**必要** |
| `-p` | `--programDir=<programDir>` | HCL Notes 或 Domino 的安裝目錄。</br>**必要** |
| `-u` | `--upgrade` | 從先前的版本升級。升級時會從 Domino REST API 目錄移除已知的程式檔案和程式庫，並將新版本安裝到同一個目錄。 |
| `-f` | `--forceUpgrade` | 不考慮先前的版本，直接執行升級。如果在 Domino REST API 目錄中發現未知的版本或非預期的檔案，此選項會先刪除 Domino REST API 目錄及其子目錄的所有內容，再安裝新版本。 |
| `-a` | `--accept` | 自動接受條款與條件。 |
| `-h` | `--help` | 顯示說明訊息並結束。 |
| `-n` | `--noIniUpdates` | 安裝檔案並顯示更新後的 `ini` 項目，但不實際寫入。 |
| `-o` | `--oneTouchInstall` | 在 Domino One Touch Install 中一併安裝 Domino REST API 時，使用此選項可略過對 Notes／Domino 目錄和 notes.ini 的檢查。 |
| `-y` | `--dryRun` | 不實際複製或變更任何檔案與設定。 |
| `-s` | `--skipDirectoryCheck` | 略過檢查程式目錄和資料目錄是否包含 Notes 或 Domino。 |
| `-V` | `--version` | 顯示版本資訊並結束。 |
