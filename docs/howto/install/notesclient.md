# 部署到 HCL Notes Client

<!-- prettier-ignore -->
!!! danger "**Notes Client 上的 Domino REST API**"

    HCL Domino REST API 專為與 HCL Domino 伺服器一起使用而設計。將其部署到 Windows 或 macOS 上的 Notes 用戶端的功能是為了您的方便而提供的,以便您可以評估和實驗。您可以在不設定 HCL Domino 伺服器的情況下探索 API。
    
    **此設定不支援任何生產用途**。HCL 支援不會受理相關的工單。

## 關於此任務 {: #about-this-task}

此程序將指導您使用現有的 HCL Notes Desktop Client 嘗試 Domino REST API 與範例示範 Notes 資料庫。

## 先決條件 {: #prerequisites}

- 已安裝 HCL Notes Desktop Client。
- 使用來自 **My HCLSoftware** 入口網站的 `restapiInstall.jar` 安裝 Domino REST API。

    --8<-- "jarfilename.md"

- 來自[下載](../../references/downloads.md)的 `Demo.nsf`。

## 程序 {: #procedure}

1. 找到您的 Notes 資料目錄:

    1. 開啟 HCL Notes Desktop Client。
    2. 前往選單 **Preferences**。
    3. 在 **Basic Notes Client Configuration** 下,尋找 Local application folder。

       對於 Mac,它位於 `/Users/[userid]/Library/Application Support/HCL Notes Data/`。

2. 將 `Demo.nsf` 放在 Notes 資料資料夾中。
3. 建立功能使用者檔案以指定本地 Domino REST API 使用者:

    1. 找到您的 Notes 資料目錄並找到名為 `keepconfig.d` 的子目錄。
    2. 在 `keepconfig.d` 目錄中建立一個新的 JSON 檔案。您可以使用任何檔案名稱,只要副檔名是 JSON。例如,您可以使用 `localusers.json`。
    3. 將以下資料複製到 `localusers.json` 檔案中:

    ```json
    {
      "identity": {
        "managementAPI": {
          "Rest Admin": {
            "active": true,
            "secret": "E4B321EBA91B7F92D9BF5EAFA5322824FEC2287B8A6C133D7C31EFB706A2BA30:1A57478185E7AF3A98F01ECA08F0BA881DBC88BEC60AE8C6F1B1CC5CC55C11A20F676E082BF2D28BB96DB5A8CFB091C767C035B380DB4CBC7D1001EA8BE01663"
          }
        },
        "singleDbModeUsers": {
          "Joshua Falken": {
            "active": true,
            "CN": "CN=Joshua Falken/O=LocalUser",
            "secret": "E4B321EBA91B7F92D9BF5EAFA5322824FEC2287B8A6C133D7C31EFB706A2BA30:1A57478185E7AF3A98F01ECA08F0BA881DBC88BEC60AE8C6F1B1CC5CC55C11A20F676E082BF2D28BB96DB5A8CFB091C767C035B380DB4CBC7D1001EA8BE01663"
          },
          "John Doe": {
            "active": true,
            "CN": "CN=John Doe/O=Mauraders",
            "secret": "E4B321EBA91B7F92D9BF5EAFA5322824FEC2287B8A6C133D7C31EFB706A2BA30:1A57478185E7AF3A98F01ECA08F0BA881DBC88BEC60AE8C6F1B1CC5CC55C11A20F676E082BF2D28BB96DB5A8CFB091C767C035B380DB4CBC7D1001EA8BE01663"
          }
        }
      }
    }
    ```

    !!! note

        JSON 檔案建立 Domino REST API 在 API 執行時識別的臨時使用者。使用者包括一個 Management API 使用者和 2 個本地使用者。要使用這些使用者,您可能需要將他們的 CN 新增到資料庫的 ACL 中。`John Doe/Mauraders` 應該已經在 `Demo.nsf` 的 ACL 中。每個使用者的密碼是 `password`。有關更多資訊,請參閱[功能帳戶](../../references/functionalUsers.md)。

4. 開啟提升權限的終端機並導航到 Domino REST API 的安裝位置。
5. 執行安裝程式安裝的 Windows 命令腳本 `runrestapi.cmd` 或 macOS Bash 腳本 `runrestapi.sh`。

    在 Mac 上,您可能需要變更檔案權限以執行腳本。要做到這一點,請發出命令:

    > `chmod 755 runrestapi.sh`

    <!-- prettier-ignore -->
    !!! warning

        對於不同版本的 Notes,腳本中的 Notes JRE 路徑可能會有所不同。您可能需要變更腳本中的路徑。

6. 當在 Java 視窗中提示輸入 `notes.id` 檔案的密碼時,在該 Java 視窗中輸入您的密碼。如果發生任何錯誤,請停止執行的程序並重新啟動腳本。在 Mac 上使用 `kill -9` 停止執行的程序。有關更多資訊,請參閱[疑難排解指南](../../references/troubleshooting.md)。

    <!-- prettier-ignore -->
    !!! tip

        要避免每次啟動 Domino REST API 時都被提示輸入密碼,請在 HCL Notes Client 中前往 **File > Security > User Security**,然後在 **Security Basics** 標籤中選擇 **Don't prompt for a password from other Notes-based programs** 核取方塊。

    ![OpenAPI](../../assets/images/NotesSecurityPasswordOption.png){: style="height:75%;width:75%"}

## 預期結果 {: #expected-result}

如果一切設定正確,您應該在終端機控制台輸出中獲得以下訊息:

```text
   *** HCL Domino REST API open for business ***
```

## 其他詳細資訊 {: #additional-details}

執行時,Domino REST API 會啟動並檢查是否有任何問題。在第一次執行時,Domino REST API 會建立對其運作至關重要的資料庫 `KeepConfig.nsf` 和 `KeepAgents.nsf`。

有關安裝的任何問題,請參閱[疑難排解指南](../../references/troubleshooting.md)。

要關閉 Domino REST API,請前往位於 `http://localhost:8889` 的 **Management console**,輸入上述 `localusers.json` 檔案中指定的 Management 憑證,然後點擊 **Shutdown**。
