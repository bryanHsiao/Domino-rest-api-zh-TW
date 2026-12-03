# 設定功能帳戶

您需要功能帳戶來啟用對以下未與一般使用者 ID 關聯的端點的存取：

- 管理控制台 (Port 8889)
- 指標端點 (Port 8890)
- 健康檢查 (Port 8886)

## 關於此任務 {: #about-this-task}

本程序引導您設定功能帳戶。

## 建立使用者和密碼以**初始**存取 Management console {: #create-user-and-password-to-initially-access-the-management-console}

您需要存取 **Management console** 才能使用其實用功能對密碼進行加鹽和加密。

1. 在您的 `keepconfig.d` 目錄中建立一個 `tempmanagement.json` 檔案，內容如下：

    ```json
    {
      "identity": {
        "managementAPI": {
          "Doctor Notes": {
            "active": true,
            "secret": "E4B321EBA91B7F92D9BF5EAFA5322824FEC2287B8A6C133D7C31EFB706A2BA30:1A57478185E7AF3A98F01ECA08F0BA881DBC88BEC60AE8C6F1B1CC5CC55C11A20F676E082BF2D28BB96DB5A8CFB091C767C035B380DB4CBC7D1001EA8BE01663"
          }
        }
      }
    }
    ```

    這會建立使用者 *Doctor Notes*，密碼設定為 *password*，以存取 **Management console**。

2. 重新啟動 Domino REST API。

!!! tip

    **不要在您的系統中保留預設密碼**。完成產生新的加鹽密碼後，請安全地備份 `tempmanagement.json` 以防止未經授權的存取，然後重新啟動 Domino REST API。

## 產生加鹽密碼 {: #generate-salted-password}

此程序使您能夠產生加鹽和加密的密碼，以用於您的功能帳戶。

1. 使用使用者名稱 `Doctor Notes` 和密碼 `password` 登入 **Management console** (Port 8889)。
2. 在 **Management console** 上，在 **Salt this** 文字欄位中輸入您想要設定的密碼。
3. 點擊 **Salt**。將顯示加鹽密碼。
4. 儲存密碼和加鹽密碼。

您在登入端點時使用密碼，而在設定功能帳戶以存取端點時使用加鹽密碼。

## 建立功能帳戶 {: #create-functional-accounts}

1. 在 `keepconfig.d` 目錄中建立一個具有以下 JSON 結構的 JSON 檔案：

    ![Functional Users](../../../assets/images/FunctionalUsers.png)

    ```json
    {
      "identity": {
        "healthcheckAPI": {},
        "managementAPI": {},
        "metricsAPI": {},
        "singleDbModeUsers": {}
      }
    }
    ```

2. 在每個區段中，以相同的方式指定使用者物件：

    ![Functional User](../../../assets/images/FunctionalUser.png)

    **範例 1**

    ```json
    {
      "metrics": {
        "active": true,
        "secret": "13549ED65AD8760294B9DC898C44F8ABEED399ABB1CA7DC51E8CCFF461D56D13:32BDC8A5DF60FCE424299543DFFF408F500DB1B1EEC4FAB848AA0ED794F5D89AA65A5449EC36BF9CBF53980E4B7DF2B3A3581186E409F5B69BC0C16E51237CC8"
      }
    }
    ```

    **範例 2**

    ```json
    {
      "John Doe": {
        "active": true,
        "CN": "CN=John Doe/O=Mauraders",
        "secret": "E4B321EBA91B7F92D9BF5EAFA5322824FEC2287B8A6C133D7C31EFB706A2BA30:1A57478185E7AF3A98F01ECA08F0BA881DBC88BEC60AE8C6F1B1CC5CC55C11A20F676E082BF2D28BB96DB5A8CFB091C767C035B380DB4CBC7D1001EA8BE01663"
      }
    }
    ```

    | 鍵 | 用途 |
    | :--- | :--- |
    | JSON key | 用於驗證的 UserId，區分大小寫，無變體。在範例中，`metrics` 和 `John Doe` 是 JSON key。您可以使用其他值作為 JSON key。 |
    | active | 值可以設定為 `true` 或 `false`。設定為 `false` 可暫時停用帳戶。 |
    | CN | **可選** - X500 格式的通用名稱。定義後，該名稱僅用於顯示。您仍然需要使用 JSON key 作為使用者名稱登入。 |
    | secret | 您[產生](setupfunctionalaccount.md#generate-salted-password)的加鹽和加密密碼。|

3. 使用此新設定在所有伺服器上重新啟動 Domino REST API。

## 預期輸出 {: #expected-output}

使用提供的範例，您的 `tempmanagement.json` 檔案可能類似於以下範例 JSON 結構：

  ```json
    {
      "identity": {
        "healthcheckAPI": {
          "John Doe": {
            "active": true,
            "CN": "CN=John Doe/O=Mauraders",
            "secret": "E4B321EBA91B7F92D9BF5EAFA5322824FEC2287B8A6C133D7C31EFB706A2BA30:1A57478185E7AF3A98F01ECA08F0BA881DBC88BEC60AE8C6F1B1CC5CC55C11A20F676E082BF2D28BB96DB5A8CFB091C767C035B380DB4CBC7D1001EA8BE01663"
      }
        },
        "managementAPI": {
          "Doctor Notes": {
            "active": true,
            "secret": "E4B321EBA91B7F92D9BF5EAFA5322824FEC2287B8A6C133D7C31EFB706A2BA30:1A57478185E7AF3A98F01ECA08F0BA881DBC88BEC60AE8C6F1B1CC5CC55C11A20F676E082BF2D28BB96DB5A8CFB091C767C035B380DB4CBC7D1001EA8BE01663"
      }
        },
        "metricsAPI": {
          "metrics": {
            "active": true,
            "secret": "13549ED65AD8760294B9DC898C44F8ABEED399ABB1CA7DC51E8CCFF461D56D13:32BDC8A5DF60FCE424299543DFFF408F500DB1B1EEC4FAB848AA0ED794F5D89AA65A5449EC36BF9CBF53980E4B7DF2B3A3581186E409F5B69BC0C16E51237CC8"
      }
        }
      }
    }
  ```

根據範例，您可以使用使用者名稱 *Doctor Notes* 登入 **Management console** (Port 8889)，使用使用者名稱 *metrics* 登入指標端點 (Port 8890)，並使用使用者名稱 *John Doe* 登入健康檢查 (Port 8886)。您必須使用與您為每個使用者名稱設定的加鹽密碼相對應的密碼。

有關更多資訊，請參閱[功能帳戶](../../../references/functionalUsers.md)。

## 下一步 {: #next-step}

前往[設定 JWT](jwtconfig.md)。
