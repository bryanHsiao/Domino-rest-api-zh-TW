# 為 Domino 14 和 Domino REST API 建立符號連結

在 Windows 上使用 Domino 14.0 與 Domino REST API 時,需要將 2 個檔案符號連結 (symlink) 到 `(DominoDir)\jvm\bin` 目錄。

## 關於此任務 {: #about-this-task}

此程序將指導您在 Domino 14 上為 2 個檔案建立符號連結,以防在安裝 Domino REST API 期間建立這些連結時出現錯誤。

## 開始之前 {: #before-you-begin}

必須安裝 Domino Rest API v1.0.9 或更高版本。

## 程序 {: #procedure}

1. 開啟提升權限的 Windows **命令提示字元**(以系統管理員身分執行)。
2. 執行以下命令,將 `c:\domino` 替換為您的 Domino 程式目錄的路徑。

     ```text
     mklink c:\domino\jvm\bin\nskn50en.dll c:\domino\nskn50en.dll
     mklink c:\domino\jvm\bin\nsen50en.dll c:\domino\nsen50en.dll 
     ```
