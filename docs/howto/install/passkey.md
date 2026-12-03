# 使用 WebAuthn (Passkey) 登入 Admin UI

!!!caution "重要"
    此功能僅在您的主機使用 HTTPS 時適用。

## 關於此任務 {: #about-this-task}

這些程序將指導您使用 passkey 登入 **Admin UI**。程序包括:

- 使用 passkey 註冊
- 使用 passkey 登入 **Admin UI**
- 清除 passkey

Passkey 是比密碼更好的選擇,因為它們使用公開金鑰加密來建立安全體驗。Passkey 允許使用生物識別感測器、PIN 或圖案登入網站,而無需記住和管理密碼。有關更多資訊,請參閱 [passkey.org](https://passkey.org/)。

## 先決條件 {: #prerequisites}

### 對於使用 Keychain 的 Mac {: #for-mac-using-keychain}

- 您已[設定 iCloud Keychain](https://support.apple.com/en-ph/guide/mac-help/mh43699/13.0/mac/13.0) 以建立 passkey。

- 您有 Apple ID 來設定 iCloud Keychain。
- 您的 Mac 有 Touch ID 感測器、您有連接的 iPhone 或 iPad,或者您有外部安全金鑰。

!!! note

    Chrome 從 Chrome 118 開始在 macOS 13.5 或更高版本上支援 iCloud Keychain 上的 passkey。有關更多資訊,請參閱 [Chrome for Developers 部落格文章](https://developer.chrome.com/blog/passkeys-on-icloud-keychain)。

### 對於 Windows {: #for-windows}

- 您已設定 [Windows Hello](https://support.microsoft.com/en-us/windows/learn-about-windows-hello-and-set-it-up-dae28983-8242-bb2a-d3d1-87c9d265a5f0),因為 Windows 上的 Chrome 將 passkey 儲存在 Windows Hello 中。
- 您的 Windows 機器支援 Windows Hello 選項。  

### 其他 Passkey 管理器 {: #other-passkey-managers}

某些第三方密碼管理器,例如 [1Password](https://1password.com/product/passkeys) 也支援 Passkey。請參閱其文件以了解設定和要求的詳細資訊。

## 程序 {: #procedures}

### 使用 passkey 註冊 {: #to-sign-up-with-passkey}

1. 在瀏覽器中開啟 **Domino REST API Admin UI** 登入頁面。
2. 輸入您的 **Username** 和 **Password**,然後點擊 **Sign up with Passkey**。

    ![Sign up with passkey](../../assets/images/signuppasskey.png)

    !!! tip

        如果 **Username** 和 **Password** 欄位預設不可見,請點擊 **LOG IN WITH PASSWORD** 以顯示欄位。 

    對話框開啟。以下圖片顯示了在 macOS 上的 Chrome 中開啟的對話框範例。

    ![Create a passkey dialog](../../assets/images/passkeydialog.png){: style="height:70%;width:70%"}

3. 使用提供的範例,您可以點擊 **Continue** 或點擊 **Save another way** 從可用選項中選擇儲存 passkey 的位置。按照後續說明完成程序。

您現在已登入 **Domino REST API Admin UI**。

### 使用 passkey 登入 {: #to-log-in-with-passkey}

!!! note

    請參閱[使用 Domino REST API 和 Domino 14 設定 WebAuthn](../../howto/install/webauthn.md) 以使用相同的 passkey。

1. 在瀏覽器中開啟 **Domino REST API Admin UI** 登入頁面。
2. 點擊 **LOG IN WITH PASSKEY**。**Username** 欄位已填入您使用 passkey 註冊時使用的使用者名稱。  

    ![Log in with passkey](../../assets/images/loginpasskey.png)

3. 點擊 **LOG IN**。
4. 按照說明使用您的 passkey。說明會根據您選擇建立 passkey 的方式而有所不同。

您現在已登入 **Domino REST API Admin UI**。

### 清除您的 passkey {: #to-clear-your-passkey}

根據您建立 passkey 的方式,在網際網路上查看並遵循清除 passkey 的說明。以下是其中一些說明的連結:

- [從 Mac 和 iCloud Keychain 移除 passkey 或密碼](https://support.apple.com/en-ph/guide/mac-help/mchl77e2cb66/14.0/mac/14.0)
- [在 Windows 中管理您的 passkey](https://support.microsoft.com/en-us/windows/manage-your-passkeys-in-windows-6a70599a-25e1-4461-86be-d67d1023c69f)
- [在 Chrome 中管理 passkey](https://support.google.com/chrome/answer/13168025?hl=en&co=GENIE.Platform%3DDesktop#zippy=%2Cmanage-passkeys-in-macos%2Cmanage-passkeys-in-windows)
