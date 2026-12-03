# 在開發期間使用加密、解密和簽署

!!! note

    - 此功能僅從 Domino REST API v1.1.0 版本開始提供。
    - 您必須設定 Domino 伺服器以啟用此功能。有關更多資訊,請參閱[設定 Domino REST API 以進行加密、解密和簽署](../../howto/production/signencrypt.md)。

## 加密 {: #encryption}

當表單模式 schema 中的欄位項目啟用了 **Encrypt** 選項時,端點 payload 必須包含 `@encryption` JSON 物件來設定加密行為:

- `keys` 可以設定為預期在使用者 ID 中的命名金鑰陣列。這些是在 Notes 用戶端的 **File**&nbsp;&rarr;**Security**&nbsp;&rarr;**User Security**&nbsp;&rarr;**Notes Data**&nbsp;&rarr;**Documents** 中列出的金鑰。開發人員必須知道這些金鑰名稱才能進行加密。
- `users` 可以設定為要為其加密文件的使用者名稱陣列。設定後,Domino 將查找這些使用者的公鑰,並以他們可以讀取的方式加密項目。使用名稱的規範格式,例如 `CN=test user/O=myorg`。

    !!!note
        如果既未指定 `keys` 也未指定 `users`,則項目僅為呼叫使用者加密,這意味著只有該使用者可以解密這些欄位。

- `options` - (可選)通常不需要包含以下選項。有關更多資訊,請在 [Domino C API](https://opensource.hcltechsw.com/domino-c-api-docs/) 中搜尋這些選項。

    - `ENCRYPT_WITH_USER_PUBLIC_KEY` (預設)
    - `ENCRYPT_SMIME_IF_MIME_PRESENT`
    - `ENCRYPT_SMIME_NO_SENDER`
    - `ENCRYPT_SMIME_TRUST_ALL_CERTS`

如果為任何項目設定了加密,並且 payload 中不存在 `@encryption` 物件(即使是空物件),它將失敗並顯示錯誤訊息 **E1130, This form mode requires encryption but no @encryption payload was provided**。

## 解密 {: #decryption}

解密被動發生,不需要 schema 設定或特殊端點請求。當文件包含加密項目時,Domino REST API 會嘗試從 Vault 載入使用者的 ID,如果可以,則嘗試解密文件。如果使用者 ID 無法存取或使用者沒有解密文件的金鑰,則警告將包含在 payload 的 `@warnings` 物件中。

## 簽署 {: #signing}

當表單模式的 schema 啟用了 **Sign Document** 選項時,建立或更新文件將導致嘗試從 Vault 載入使用者的 ID 並使用使用者的 ID 簽署文件。如果無法做到這一點,操作將失敗並顯示錯誤訊息 **E1131, Unable to retrieve user ID from Vault for cryptography operations**。
