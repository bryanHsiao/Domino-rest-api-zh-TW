# 安裝 Domino REST API

引導您完成安裝 Domino REST API 的程序。

## 安裝步驟

1. [檢查系統需求](https://support.hcltechsw.com/csm?id=kb_article&sysparm_article=KB0101789)

    在開始安裝之前，請確保您檢查了[系統需求](https://support.hcltechsw.com/csm?id=kb_article&sysparm_article=KB0101789)。

2. [下載 Domino REST API](downloaddrapi.md)
<!--
    - For **Domino customers**, you can download the Domino REST API via [My HCLSoftware Portal](../install/downloaddrapi.md#download-via-my-hclsoftware-portal).
    - For **Volt MX Go and other customers**, you can download the Domino REST API via [HCL Software License and Download Portal](../install/downloaddrapi.md#download-via-hcl-software-license-and-download-portal) or via [My HCLSoftware Portal](../install/downloaddrapi.md#download-via-my-hclsoftware-portal).
-->
3. 安裝 Domino REST API 於：

    - [Linux](linux.md) 上的 Domino Server
    - [Windows](win.md) 上的 Domino Server 或 Notes Client
    - [macOS](mac.md) 上的 Notes Client
    - [Docker](docker.md) 上的 Domino Server

## 額外參考資料

以下參考資料提供了安裝 Domino REST API 所需的有用資訊。

### 安裝命令參數

下表顯示了在 Linux、Windows 或 macOS 上安裝 Domino REST API 時使用的命令參數。您可以找到參數的簡寫和完整版本、它們的描述以及它們是否為強制性的。

??? tip "展開以查看安裝命令參數的說明"

    --8<-- "installparameters.md"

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

### 安裝回傳代碼

下表顯示了安裝回傳代碼及其相應的說明。

??? tip "展開以查看安裝回傳代碼"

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
