# 配置憑證

## 關於此任務 {: #about-this-task}

這些程序將指導您取得和配置憑證。

Domino REST API 使用憑證用於:

- 當您使用 Domino REST API 的登入 API 時簽署 JWT 令牌 - 0..1 個憑證
- 驗證受信任的身分提供者 (IdP) 發行的 JWT 令牌 - 0..n 個憑證
- 保護 HTTPS 流量 - 0..1 個憑證

## 取得憑證 {: #obtain-certificates}

對於 HTTPS 流量,支援 JKS、PEM 和 PFX 憑證格式。對於公鑰和私鑰對,支援 RSA 和 EC。HTTPS 憑證必須被您的瀏覽器和 HTTP 工具接受,因此請取得有效的憑證。

要取得有效的憑證,請使用以下任何方法:

- 使用 [Let's Encrypt](https://letsencrypt.org/) 搭配 [Domino cert manager](https://help.hcl-software.com/domino/14.0.0/admin/secu_le_using_certificate_manager.html) 或代理(例如 [nginx](../web/index.md))。

- 向您的基礎設施、安全或網路團隊(如果有的話)索取有效的憑證。

- <!--Wanting the first two options,-->自行承擔風險:使用 OpenSSL [建立您自己的憑證](https://gist.github.com/fntlnz/cf14feb5a46b2eda428e000157447309)。

!!! note

    如果您決定建立自己的憑證,您需要將自訂根 CA 分發給您的使用者,這不是您想要做的事情,除非您有像 [Bigfix](https://www.hcltechsw.com/bigfix) 這樣的工具。最好堅持使用官方憑證

- 對於公鑰/私鑰生成(用於 JWT),使用 Domino REST API 管理 API/UI 並讓它生成公鑰/私鑰檔案對和憑證。

## 配置用於發行 JWT 的憑證 {: #configure-a-certificate-for-issuing-a-jwt}

<!--To configure a certificate for issuing a JWT:-->

- 將以下 JSON 新增到 `keepconfig.d` 中的檔案。副檔名必須是 `.json`。

```json
{
  "JwtUsePubPrivKey": true,
  "JwtUsePemFile": true,
  "JwtIssuer": "The issuer",
  "JwtPrivateKeyFile": "keepconfig.d/private.key.pem",
  "JwtPublicKeyFile": "keepconfig.d/public.key.pem",
  "JwtCertFile": "keepconfig.d/cert.pem",
  "JwtAlgorithm": "RSA"
}
```

<!-- prettier-ignore -->
!!! info

    當您[使用 Domino REST API 管理 API(連接埠 8889)](../../howto/management/encryptionops.md) 建立檔案時,會自動建立 JSON 檔案。

## 配置用於 JWT 驗證的憑證 {: #configure-certificates-for-jwt-validation}

<!-- prettier-ignore -->
!!! note

    支援 PEM 格式的金鑰(RSA/EC)。

<!--To configure certificates for JWT validation-->

1. 從您的 IdP 提供者取得公鑰。
2. 將公鑰新增到一般使用者無法寫入的位置。
3. 將具有以下內容的 JSON 檔案新增到 `keepconfig.d`。

```json
{
  "jwt": {
    "my-idp": {
      "active": true,
      "algorithm": "RS256",
      "keyFile": "10-jwt.pubkey"
    }
  }
}
```

## 配置用於 HTTPS 的憑證 {: #configure-a-certificate-for-https}

配置 TLS 時,您可以使用 JSON 值或[環境變數](../../references/configuration/parameters.md#environment)。您可以使用其中一種。當兩者都使用時,環境變數將優先。

--8<-- "tlssettings.md"

### 使用 Domino Certificate Manager 啟用 HTTPS {: #enabling-https-using-domino-certificate-manager}

如果您使用 Domino 14 或更高版本,並且您的憑證儲存在 Domino Certificate Manager 中,您可能能夠自動啟用 HTTPS。有關更多資訊,請參閱[使用 Domino Certificate Manager 啟用 HTTPS](../production/dominohttps.md)。

要了解更多關於 Domino Certificate Manager 的資訊,請參閱[使用 Certificate Manager 管理 TLS 憑證](https://help.hcl-software.com/domino/14.0.0/admin/secu_le_using_certificate_manager.html?hl=certificate%2Cmanager)。

--8<-- "tlssettings1.md"
