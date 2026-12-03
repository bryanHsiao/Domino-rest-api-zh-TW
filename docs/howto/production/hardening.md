# 加固的生產環境設定

Domino REST API 可以設定為在託管生產資料庫的伺服器上執行時,不開放設定和管理存取功能。以下概述如何實現。

![生產環境設定](../../assets/images/access/productionsample.jpg)

- 管理伺服器僅供管理員存取,無法從一般網路存取。
- Domino REST API 安裝在兩台伺服器上。
- `KeepConfig.nsf` 在管理伺服器和生產伺服器之間複製。
- 已有一個 TLS 憑證 `thecertificate.pem`。
- TLS 憑證的密碼作為環境參數 `TLSPassword` 提供。
- 生產伺服器使用 `hardening.json` 進行加固設定。
- Domino 的 nhttp 未執行或未使用連接埠 443。

## hardening.json

名稱只要以 `.json` 結尾即可自由選擇。它需要放置在 `keepconfig.d` 目錄中。

![加固 JSON](../../assets/images/hardening.json.png)

```json
{
  "CORS": {
    "localhost": false,
    ".local": false
  },
  "DEBUG": false,
  "DisableEventBusSocket": true,
  "enabledProtocols": {
    "TLSv1.3": true,
    "TLSv1.2": false
  },
  "PORT": 443,
  "showDeprecatedEndpoints": false,
  "showPreviewFeatures": false,
  "TLSFile": "thecertificate.pem",
  "TLSType": "pem",
  "versions": {
    "setup": {
      "active": false
    },
    "admin": {
      "active": false
    }
  },
  "verticles": {
    "Design": {
      "active": false
    },
    "KeepAdmin": {
      "active": false
    },
    "AdminAccess": {
      "active": false
    },
    "Firehose": {
      "active": false
    }
  }
}
```

## 需要考慮的事項 {: #things-to-consider}

- 所有 API 消費者是否都支援 TLS 1.3?
- 您是否需要為其他伺服器上的靜態應用程式提供 CORS 支援?
- Domino REST API 應該作為身分提供者 (IdP) 還是使用企業 IdP?

<!--YMMV-->

<!--## Let's connect

"feedback.md"-->
