# 在生產環境中停用和啟用模組

## 關於此任務

指導您在 Domino REST API 配置中啟用或停用模組。

<!--If your specific configuration entry or references suggest that there are variables or function in the `config.json` file, you may be able to change them.-->

## 開始之前

- 您必須有權存取 **Management console**。

!!! note

    - 確保 **Management console** 是安全的。有關更多資訊,請參閱[功能帳戶](../../references/functionalUsers.md)。
    - **Management console** 的憑證不是由配置的 IdP 管理,而是從[功能帳戶的配置](../../references/functionalUsers.md)衍生的。

- 查看[配置參數](../../references/configuration/parameters.md)以了解更多關於可配置參數以修改設定的資訊。

## 程序

1. 登入 **Management console**(連接埠 8889)。
2. 點擊 **Config**。實際配置設定開啟。
3. 識別並複製配置中您需要啟用或停用的模組的配置參數或 JSON 物件。
4. 使用文字編輯器建立 JSON 檔案,並將複製的配置參數或 JSON 物件貼到 JSON 檔案中。

    **範例**:

    以下是配置中與目前未啟用的 Design verticles 相關的 JSON 物件。

    ```json
    {
      "verticles": {
        "Design": {
          "active": false
        }
      }
    }
    ```

5. 根據您是否想要在配置中啟用或停用模組,將 `active` 參數的值變更為 `true` 或 `false`。

    **範例**:

    以下是配置中與 Design verticles 相關的 JSON 物件,已透過將 `active` 參數的值設定為 `true` 來修改為啟用。

    ```json
    {
      "verticles": {
        "Design": {
          "active": true
        }
      }
    }
    ```

6. 將 JSON 檔案儲存在 `keepconfig.d` 目錄中。

    !!! note "命名您的 JSON 檔案"

        配置載入器按字母順序處理 json 檔案,因此當您有衝突的項目時,最後一個獲勝。使用能夠顯示其用途的名稱,例如 `inactive-design.json`。

7. 在所有伺服器上重新啟動 Domino REST API。
