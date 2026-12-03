# 使用 Domino Certificate Manager 啟用 HTTPS

!!! note

    此功能僅從 Domino REST API v1.1.0 版本開始提供。

Domino REST API 現在可以使用 Domino 的憑證配置在 Domino 中啟用 HTTPS 設定。

## 關於此任務 {: #about-this-task}

本程序將引導您了解 Domino REST API 如何使用 Domino 的憑證配置在 Domino 中啟用 HTTPS 設定。

## 開始之前 {: #before-you-begin}

要讓 Domino REST API 使用 Domino 的憑證配置在 Domino 中啟用 HTTPS 設定,必須滿足以下條件:

- 憑證使用 Domino Certificate Manager 儲存。

    !!! note

        不支援 `certsrv` 方法。
            
- 存在與 Domino FQDN 相符的條目。

要了解更多關於 Domino Certificate Manager 的資訊,請參閱[使用 Certificate Manager 管理 TLS 憑證](https://help.hcl-software.com/domino/14.0.0/admin/secu_le_using_certificate_manager.html?hl=certificate%2Cmanager)。

## 程序 {: #procedure}

1. 在 `keepconfig.d` 目錄中建立或更新 JSON 檔案,包含以下配置:

    ```json
    {
        "TLSCertStore" : true
    }
    ```

2. 在所有伺服器上使用此新配置重新啟動 Domino REST API。

此配置將嘗試從伺服器文件的「完全限定的網際網路主機名稱」載入相符的憑證,可以是直接相符或使用相符的萬用字元憑證。要指定一個或多個要載入的憑證主機名稱,請使用此配置:

範例 1:

```json
{
    "TLSCertStore" : true,
    "TLSCertStoreName" : ["foo.bar.com", "api.bar.com"]
}
```

範例 2(示範萬用字元用法):

```json
{
    "TLSCertStore" : true,
    "TLSCertStoreName" : ["*.bar.com"]
}
```

`TLSCertStoreName` 可以是字串或陣列。當指定多個時,它們將透過 SNI 與請求相符。

有關建立或更新 JSON 檔案的更多資訊,請參閱[修改 Domino REST API 的配置](../install/configparam.md)。
