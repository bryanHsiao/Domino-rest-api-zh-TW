# 尋找配置來源

## 關於此任務 {: #about-this-task}

您可以透過 **Management console** 中的 **Config** 標籤[檢查 Domino REST API 設定](../management/checksettings.md)。**Config** 標籤向您顯示 Domino REST API 的所有預設配置以及使用儲存在 `keepconfig.d` 目錄中的 JSON 檔案進行的所有其他配置。此程序將指導您如何透過使用 **Config src** 標籤來識別您在 **Config** 標籤中看到的所有配置參數的來源檔案。

## 開始之前 {: #before-you-begin}

您必須有權存取 **Management console**。

!!! note

     - 確保 **Management console** 是安全的。有關更多資訊,請參閱[功能帳戶](../../references/functionalUsers.md)。
     - **Management console** 的憑證不是由配置的 IdP 管理,而是從[功能帳戶的配置](../../references/functionalUsers.md)衍生的。

## 程序 {: #procedure}

1. 登入 **Management console**(連接埠 8889)。

    ![Management console](../../assets/images/mngmntconsole.png)

2. 點擊 **Config src**。**Configuration** 頁面開啟。

    **Configuration** 頁面包含 **Key** 欄位,顯示配置參數或鍵;**Value** 欄位,顯示各個配置參數或鍵的值;以及 **Source** 欄位,顯示您可以在哪些配置檔案中找到配置參數/鍵及其值。

    ![Configuration page](../../assets/images/configsrc.png)

## 其他資訊 {: #additional-information}

使用以下範例圖片,您可以在位於 `/opt/hcl/keep/resources/config` 目錄中的 `config.json` 檔案中找到配置參數 `AllowJwtMail`。

使用相同的範例圖片,您可以看到配置參數 `AllowLocalMailFile` 在 **Source** 欄位下沒有對應的項目。當您看到這樣的實例時,這意味著您可以在 **Source** 欄位中的前一個檔案項目中找到配置參數。基於此範例,您也可以在位於 `/opt/hcl/keep/resources/config` 目錄中的 `config.json` 檔案中找到配置參數 `AllowLocalMailFile`。

![Configuration page](../../assets/images/configsrc.png)
 
使用以下範例圖片,您可以在新增到 `keepconfig.d` 目錄的 `Login.json` 檔案中找到 `identity.managementAPI.Doctor Notes.active` 和 `identity.managementAPI.Doctor Notes.secret`。您還可以看到 `identity.managementAPI.Doctor Notes.secret` 的值具有不提供可理解含義的隨機字元。這意味著 `identity.managementAPI.Doctor Notes.secret` 的值無法公開。 

![Configuration page](../../assets/images/configsrc1.png)
