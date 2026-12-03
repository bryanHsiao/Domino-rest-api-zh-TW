# 生產環境的 HTTPS

任何 REST API 存取的最佳實踐是使用 TLS(俗稱 SSL)來保護連線。這也適用於 Domino REST API。一般來說,您有以下選項:

## 使用反向代理 {: #use-a-reverse-proxy}

在代理處終止您的 TLS 連線。當代理在同一台機器上執行時,這是一種常見且被接受的做法。此處提供[使用 nginx 的步驟](../../howto/web/httpsproxy.md)作為參考。

## 使用 Domino Certificate Manager 啟用 HTTPS {: #enable-https-using-the-domino-certificate-manager}

如果您使用的是 Domino 14 或更高版本,並且您的憑證儲存在 Domino Certificate Manager 中,您可能能夠自動啟用 HTTPS。有關更多資訊,請參閱[使用 Domino Certificate Manager 啟用 HTTPS](../production/dominohttps.md)。

要了解更多關於 Domino Certificate Manager 的資訊,請參閱[使用 Certificate Manager 管理 TLS 憑證](https://help.hcl-software.com/domino/14.0.0/admin/secu_le_using_certificate_manager.html?hl=certificate%2Cmanager)。

## 使用 TLS 憑證 {: #use-a-tls-certificate}

REST API 可以直接使用 TLS,並且符合 HTTP 1.1 和 HTTP/2 標準。您可以從 IT 安全團隊或您喜歡的供應商(例如 [Let's Encrypt](https://letsencrypt.org))獲取 TLS 憑證,並在 JSON 檔案中設定配置參數。

--8<-- "tlssettings.md"

--8<-- "tlssettings1.md"

在此處閱讀詳細資訊:[配置憑證](../../howto/IdP/configuringCertificates.md)。
