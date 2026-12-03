# 安全連接埠

Domino REST API 使用四個連接埠，這些連接埠具有不同的用途，因此需要不同的存取/安全性設定。透過將 Domino REST API 存取權限分配到多個連接埠，管理員可以利用作業系統和/或防火牆提供的存取安全性。

|連接埠|描述|
|:---|:---|
|Data port (8880)|Domino REST API 使用的主要連接埠。預設驗證使用個人文件的使用者名稱和網際網路密碼。|
|Healthcheck port (8886)|用於使用 `/health` 端點驗證 Domino REST API 是否已啟動。它有自己的功能帳戶，不提供對其他連接埠的存取權限。|
|Management port (8889)|提供對 Domino REST API 執行環境行為的存取，例如目前的設定、執行環境資訊或 Domino REST API 關閉和重新啟動。建議封鎖該連接埠並僅從 localhost 存取。它有自己的功能帳戶，不提供對其他連接埠的存取權限。|
|Prometheus metrics	port (8890)|提供 Prometheus 格式的指標。它有自己的功能帳戶，不提供對其他連接埠的存取權限。|

## 關於此任務 {: #about-this-task}

本程序引導您保護連接埠，以加密生產環境中任何用戶端與 Domino REST API 伺服器之間的通訊。您可以透過執行以下任何程序來完成此操作：

- [為 TLS 設定連接埠](#configure-the-ports-for-tls)
- [使用 Domino Certificate Manager 啟用 HTTPS](#enable-https-using-domino-certificate-manager)

## 為 TLS 設定連接埠 {: #configure-the-ports-for-tls}

1. 取得憑證。

    對於 HTTPS 流量，支援 JKS、PEM 和 PFX 憑證格式。

    透過以下方式取得有效憑證：

    - 使用 [Let's Encrypt](https://letsencrypt.org/) 搭配 [Domino cert manager](https://help.hcl-software.com/domino/14.0.0/admin/secu_le_using_certificate_manager.html) 或代理，例如 [nginx](../../../howto/web/index.md)。

    - 向您的基礎架構、安全性或網路團隊（如果您有的話）索取有效憑證。

2. 將憑證複製到安裝 Domino REST API 的 Domino 伺服器本地的首選位置。
3. 在安裝 Domino REST API 的 Domino 伺服器上，在 `keepconfig.d` 目錄中建立一個包含以下資訊的 JSON 檔案：

    - 使用以下內容為 JKS 或 PFX 設定 TLS。請務必將 `TLSType` 設定為正確的類型。

    ```json
    {
    "TLSFile": "path.to.file",
    "TLSPassword": "password-in-clear-protect-this",
    "TLSType": "pfx"
    }
    ```

    範例：

    ```json
    {
    "TLSFile": "c:/domino/data/go.pfx",
    "TLSPassword": "P@$$w0rd1352",
    "TLSType": "pfx"
    }
    ```

    - 使用以下內容為 PEM 設定 TLS。

    ```json
    {
    "TLSFile": "path.to.file",
    "PEMCert": "path.to.crt.file",
    "TLSType": "pem"
    }
    ```

    !!! note

        - `TLSfile` 必須指向私有金鑰，而 `PEMCert` 必須指向憑證鏈。
        - 如果您不定義密碼，則必須將 `TLSPassword` 的值設定為 `""`。

4. 使用文字編輯器開啟 `notes.ini`，並將 `KeepManagementURL` 的值更新為以 `https://` 開頭，後跟 TLS 憑證所簽發對象的伺服器主機名稱。

    範例：

    當 TLS 憑證所簽發對象的伺服器主機名稱為 `domino.demo.com` 時，`KeepManagementURL` 的新值為 `https://domino.demo.com:8889`。如果 notes.ini 中缺少 `KeepManagementURL`，請使用新值新增它。

5. 在 Domino 控制台上，發出 `tell restapi reload` 以使用新設定重新啟動 Domino REST API。

## 使用 Domino Certificate Manager 啟用 HTTPS {: #enable-https-using-domino-certificate-manager}

如果您使用的是 Domino 14 或更高版本，並且您的憑證儲存在 Domino Certificate Manager 中，您也許能夠自動啟用 HTTPS。有關更多資訊，請參閱[使用 Domino Certificate Manager 啟用 HTTPS](../../../howto/production/dominohttps.md)。

## 額外資訊 {: #additional-information}

要使所有連接埠都可以在 Port 443 上存取，您可以使用 HTTPS 代理伺服器（Kubernetes 上的 Ingress）。查看連結以取得更多資訊：

- [使用多個子網域的代理](../../../howto/web/httpsproxy.md)

- [使用 URL 路徑存取的代理](../../../howto/web/httpsproxy2.md)

## 下一步 {: #next-step}

前往[設定功能帳戶](setupfunctionalaccount.md)。
