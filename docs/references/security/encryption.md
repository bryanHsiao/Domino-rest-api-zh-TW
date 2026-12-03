# 加密金鑰

Domino REST API 中有三個需要加密金鑰的領域:

- Domino REST API 連接埠的 HTTPS 憑證
- JSON Web Token (JWT) 簽署
- ID vault 簽署請求

本頁記錄了這些金鑰的建立。有關設定詳細資訊,請查看[安全性](./index.md)頁面。

## Domino REST API 連接埠的 HTTPS 憑證 {: #https-certificates-for-domino-rest-api-ports}

當您的伺服器面向網際網路或您無法將自訂(根)CA(憑證授權單位)分發給您的使用者時,您應該考慮使用來自官方來源的憑證,例如 [Let's Encrypt](https://letsencrypt.org/)。本文件不描述如何執行此操作。您可以在沒有加密的情況下執行 Domino REST API;但是,在生產環境中不建議這樣做,除非您在容器服務(如 Kubernetes 或 OpenShift)上執行,其中容器處理加密。

如果您建立自己的 CA,您必須:

- 建立私鑰和根憑證。
- 建立中間金鑰和憑證。
- 為您的伺服器建立憑證。
- 如有必要,轉換它們,例如用於匯入 Java KeyStore。
- 提供根憑證和中間憑證的公鑰。
- 將這些憑證匯入用於測試的所有瀏覽器和執行時。

遵循[詳細說明](https://www.wissel.net/blog/2019/10/create-your-own-ca.html)和[後續](https://www.wissel.net/blog/2019/10/a-certificate-wants-a-san.html)。

再次強調,**通常最好使用 [LetsEncrypt](https://letsencrypt.org/)**。

## JWT 簽署的加密金鑰 {: #encryption-key-for-jwt-signing}

Domino REST API 使用 JWT 進行身分驗證。當您開始使用 Domino REST API 時,您可能會使用 Domino 使用者名稱和密碼登入。Domino REST API 開箱即用,使用臨時對稱加密金鑰來簽署請求。由於您看不到金鑰或共享它,因此此設定相當安全。當您重新啟動 Domino REST API 時,會使用新金鑰。

要使用可以部署到外部身分提供者 (IdP) 或用於向 Domino ID vault 服務發送請求的金鑰,您必須產生公鑰/私鑰對並設定[安全性](index.md)設定。**永遠不要共享私鑰**。

使用 [OpenSSL](https://www.openssl.org/) 工具產生金鑰。金鑰是 [RSA](<https://en.wikipedia.org/wiki/RSA_(cryptosystem)>) 金鑰:

```bash
ssh-keygen -t rsa -b 4096 -m PEM -f private.key
openssl rsa -in private.key -pubout -outform PEM -out public.pem
```

如果您偏好[橢圓曲線](https://en.wikipedia.org/wiki/Elliptic-curve_cryptography)金鑰(更小、更現代),請使用:

```bash
openssl ecparam -genkey -name secp521r1 -noout -out privatekey.pem
openssl ec -in privatekey.pem -pubout -out publickey.pem
```

參數 `-name secp521r1` 定義 **ES512** 加密演算法。不要變更參數。

## 簽署 ID vault 請求的加密金鑰 {: #encryption-key-to-sign-id-vault-requests}

所需的金鑰是如上所述的 ES512 橢圓曲線。保持私鑰安全並在[安全性](./index.md)中設定它。公鑰必須匯入 ID vault。請查看那裡的文件。

```bash
openssl ecparam -genkey -name secp521r1 -noout -out privatekey_ec.pem
openssl pkcs8 -topk8 -nocrypt -in privatekey_ec.pem -out privatekey.pem
openssl ec -in privatekey.pem -pubout -out publickey.pem
```

## 其他資訊 {: #additional-information}

請查看如何使用[管理控制台進行加密操作](../../howto/management/encryptionops.md)以了解更多資訊。

您也可以查看 [JWT 多伺服器](../../howto/management/jwtmultiserver.md)指南,了解如何在多個 Domino 伺服器上設定 Domino REST API 以使用相同的 JWT 金鑰。
<!--
## 使用管理控制台進行加密操作

管理控制台(UI)為加密和憑證相關任務提供便利功能。

![Domino REST API Management Console](../../assets/images/mngmntconsole.png)

### 雜湊加鹽密碼

關閉金鑰和指標憑證密碼以加鹽和雜湊的方式儲存在 Domino REST API 配置 `.ini` 檔案中。要變更其中一個,請在 **Salt this** 文字欄位中輸入密碼,然後點擊 **Salt**。輸入密碼的加鹽和雜湊版本將會顯示,您可以將其複製並用於配置 JSON 檔案中。

關閉金鑰以及指標憑證密碼在 Domino REST API 配置 ini 檔案中以加鹽和雜湊方式儲存。要變更其中一個,可以使用 `salt` 按鈕來計算替換值。輸入密碼,這裡不會隱藏,點擊 `Salt`,加鹽和雜湊版本將顯示在 UI 中,您可以在其中複製並貼上以在配置 json 檔案中使用。

### 為 SAML 和 JWT 產生金鑰和憑證

Domino REST API 使用 X509 憑證和公鑰/私鑰對與 Domino R12 IDVault [IDVault](TODO: link to vault) 進行 [SAML](../../howto/IdP/keepsaml.md) 互動。管理控制台提供了一種方便的方式來產生這些以及所需的配置條目。

注意:您需要存取 Domino 伺服器的檔案系統來收集金鑰/憑證。
{: .alert .alert-danger}

輸入憑證名稱,不要使用空格或特殊字元,堅持使用:`0-9,a-z,A-z,-,_`。
然後輸入 `Shutdown key`(遮罩輸入)並點擊 `Create IdP Certificate`。將發生 4 件事:

- 建立 `X509` 憑證
- 建立公鑰/私鑰對
- 建立配置 json 檔案
- 更新管理頁面上的 IdP Cert 按鈕

這 4 個檔案在您的 `keepconfig.d` 目錄中建立。將它們分發到所有 Domino REST API 伺服器以實現單一登入和解密功能。例如,當您將 **AcmeKeepTest** 指定為您的 `Certificate Name` 時,您會得到此配置檔案:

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
## 如何在多個 Domino 伺服器上建立和設定 Domino REST API 以使用相同 JWT 金鑰的範例

- 登入管理控制台(端口 8889)。
- 在 **Certificate Name** 中輸入您要稱呼此憑證的名稱。不應有空格或特殊字元。

    - 例如:MultiDomain

- 點擊 **Create IdP Certificate**。
- Domino REST API 在此伺服器的 `keepconfig.d` 目錄中產生 4 個檔案:

    - MultiDomain.cert.pem
    - MultiDomain.json
    - MultiDomain.private.key.pem
    - MultiDomain.public.key.pem

- 將這 4 個檔案複製到您的其他 Domino 伺服器的 `keepconfig.d` 目錄中。
- 使用此新配置在所有伺服器上重新啟動 Domino REST API,它們現在將共享相同的 JWT 金鑰。
-->