## 使用 openSSL 產生私密金鑰和自我簽署憑證的範例 {: #example-of-private-key-and-a-self-signed-certificate-using-openssl}

以下 Bash 指令分別用於：

- 產生私密金鑰

    ```bash
    openssl genpkey -algorithm RSA -out server-key.pem
    ```

- 產生憑證簽署要求（CSR）

    ```bash
    openssl req -new -key server-key.pem -out server.csr
    ```

- 自我簽署憑證

    ```bash
    openssl x509 -req -days 365 -in server.csr -signkey server-key.pem -out server-cert.pem
    ```

- 產生 CA 憑證

    ```bash
    openssl req -new -x509 -days 365 -key server-key.pem -out ca-cert.pem
    ```

PEM 的 TLS 設定如下所示：

```json
{
  "TLSFile": “server-key.pem”,
  "PEMCert": “server-cert.pem”,
  "TLSType": "pem"
}
```
