# 使用管理控制台進行加密操作

**Management console**（UI）提供方便的功能，可處理加密與憑證相關的工作。

![Domino REST API Management Console](../../assets/images/mngmntconsole.png)

## 關於此任務 {: #about-this-task}

本指南將引導您使用 **Management console** 執行以下加密操作：

- 雜湊加鹽密碼
- 產生用於 SAML 和 JWT 驗證的金鑰與憑證

## 開始之前 {: #before-you-begin}

您必須有權存取 **Management console**。

!!! note

    - 請確保 **Management console** 是安全的。有關更多資訊，請參閱[功能帳戶](../../references/functionalUsers.md)。
    - **Management console** 的登入憑證不是由設定的 IdP 管理，而是由[功能帳戶的設定](../../references/functionalUsers.md)衍生而來。

## 程序 {: #procedures}

### 雜湊加鹽密碼 {: #hash-a-salted-password}

<!--The shutdown key and the metrics credential password are stored in the Domino REST API configuration `.ini` files, salted and hashed. 

To change one of them:-->

1. 登入 **Management console**（連接埠 8889）。
2. 在 **Salt this** 文字欄位中輸入密碼，然後點擊 **Salt**。

畫面會顯示所輸入密碼經加鹽和雜湊後的版本，您可以複製後用在設定 JSON 檔案中。

### 產生 SAML 和 JWT 的金鑰與憑證 {: #generate-keys-and-certificates-for-saml-and-jwt}

Domino REST API 使用 X509 憑證和公鑰／私鑰對，與 Domino R12 ID Vault 進行 [SAML](../../howto/IdP/keepsaml.md) 互動。**Management Console** 提供了產生這些檔案以及所需設定項目的便捷方式。

!!! note

    您需要能存取 Domino 伺服器的檔案系統，才能取得這些金鑰／憑證。

1. 登入 **Management console**（連接埠 8889）。
2. 在 **Certificate Name** 文字欄位中輸入憑證名稱。

    !!! tip

        只能使用 **`0-9,a-z,A-z,-,_`**，不可包含空格或特殊字元。

3. 選擇 **Algorithm**：**RSA** 或 **Elliptic Curve**。
4. 點擊 **Create IdP Certificate**。

接著會發生以下事件：

- 在 `keepconfig.d` 目錄中建立 `X509` 憑證、公鑰／私鑰對以及設定檔。

    您可以將這些檔案分發到所有 Domino REST API 伺服器，以達成單一登入和解密功能。

- 更新 IdP 清單（在 **Management console** 頁面點擊 **IdPs** 按鈕即可查看）。

舉例來說，當您在 **Certificate Name** 欄位中輸入 **AcmeKeepTest** 時，會得到以下設定檔：

```json
{
  "JwtUsePubPrivKey": true,
  "JwtUsePemFile": true,
  "JwtIssuer": "CN=ServerName/O=OrgName/F=AcmeKeepTest",
  "JwtPrivateKeyFile": "keepconfig.d/AcmeKeepTest.private.key.pem",
  "JwtPublicKeyFile": "keepconfig.d/AcmeKeepTest.public.key.pem",
  "JwtCertFile": "keepconfig.d/AcmeKeepTest.cert.pem",
  "JwtAlgorithm": "RSA"
}
```

<!--
Enter a certificate name, don't use spaces or special characters, stick to: `0-9,a-z,A-z,-,_`.
Then enter the `Shutdown key` (masked input) and click on `Create IdP Certificate. 4 things will happen:

- Creation of an `X509` certificate
- Creation of a public/private key pair
- Creation of a configuration json file
- Update of the IdP Cert button on the management page

The 4 files get created in your `keepconfig.d` directory. Distribute them to all Domino REST API servers to achieve single login and decryption capabilities. For example, when you specified **AcmeKeepTest** as your `Certificate Name`, you get this configuration file:

```json
{
  "JwtUsePubPrivKey": true,
  "JwtUsePemFile": true,
  "JwtIssuer": "CN=ServerName/O=OrgName/F=AcmeKeepTest",
  "JwtPrivateKeyFile": "keepconfig.d/AcmeKeepTest.private.key.pem",
  "JwtPublicKeyFile": "keepconfig.d/AcmeKeepTest.public.key.pem",
  "JwtCertFile": "keepconfig.d/AcmeKeepTest.cert.pem",
  "JwtAlgorithm": "RSA"
}
```
-->