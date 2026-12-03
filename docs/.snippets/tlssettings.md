<!--To configure a certificate for HTTPS-->

使用下列項目設定 JKS 或 PFX 的 TLS（請將 TLSType 設為正確的類型）：

```json
{
  "TLSFile": "path.to.file",
  "TLSPassword": "password-in-clear-protect-this",
  "TLSType": "pfx"
}
```

使用下列項目設定 PEM 的 TLS：

```json
{
  "TLSFile": "path.to.file",
  "PEMCert": "path.to.crt.file",
  "TLSType": "pem"
}
```
<!-- prettier-ignore -->
!!!note
    - `TLSfile` 必須指向私密金鑰，而 `PEMCert` 必須指向憑證鏈。
    - 如果不設定密碼，必須將 `TLSPassword` 的值設為 `""`。

- **JKS**：[Java KeyStore](https://en.wikipedia.org/wiki/Java_KeyStore)。僅供 Java 使用。詳細資訊請參閱 [JKS 文件](https://docs.oracle.com/cd/E19509-01/820-3503/ggfen/index.html)。

- **PEM**：定義於 [RFC 1422](https://www.rfc-editor.org/rfc/rfc1422)，常用於 HTTP 伺服器

- **PFX**：定義於 [RFC 7292](https://www.rfc-editor.org/rfc/rfc7292)，屬於 RSA 提出的公開金鑰密碼學標準（Public-Key Cryptography Standards）

<!-- prettier-ignore -->
!!! tip

    要使用哪種金鑰由您決定。主要考量是資安團隊的評估，以及在貴組織中取得特定金鑰格式的難易度。

<!--
## Example of private key and a self-signed certificate using openSSL:

### Bash code: 

#### Generate a private key
``` openssl genpkey -algorithm RSA -out server-key.pem ```

#### Generate a certificate signing request (CSR)
``` openssl req -new -key server-key.pem -out server.csr ```

#### Self-sign the certificate
``` openssl x509 -req -days 365 -in server.csr -signkey server-key.pem -out server-cert.pem ```

#### Generate CA certificate
``` openssl req -new -x509 -days 365 -key server-key.pem -out ca-cert.pem ```

The configuration for TLS for pem would look like:

```json
{
  "TLSFile": “server-key.pem”,
  "PEMCert": “server-cert.pem”,
  "TLSType": "pem"
}
```
-->