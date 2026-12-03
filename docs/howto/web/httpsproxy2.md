# 將 nginx 配置為 HTTPS 代理 - 單一網域

## 關於此任務 {: #about-this-task}

本節中的資訊將指導您將 nginx 配置為 HTTPS 代理 - 單一網域。

## 將 nginx 配置為 HTTPS 代理 - 單一網域 {: #configuring-nginx-as-an-https-proxy-single-domain}

當安裝需要限制為單一網域時,需要基於路徑配置路由。
同樣,Domino 將在連接埠 81 上執行,但此版本使用路徑設定而不是子網域。如果您更喜歡使用子網域,請改為查看[這些說明](./httpsproxy.md)。

路徑分配如下所示:

- /api: 連接埠 8880 上的 Domino REST API
- /admin/ui/: 連接埠 8880 上的 Domino REST API **Admin UI**
- /keep: 連接埠 8880 上的 Domino REST API 首頁
- /openapi: 連接埠 8880 上的 OpenAPI 規範檔案和 UI
- /EWS: 連接埠 3000 上的自訂應用程式
- /autodiscover: 連接埠 3000 上的自訂應用程式
- /oab: 連接埠 3000 上的自訂應用程式
- /.wellknown/jmap: 連接埠 3001 上的自訂應用程式
- /jmap 連接埠 3001 上的自訂應用程式
- /jmapupload 連接埠 3001 上的自訂應用程式
- /jmapdownload 連接埠 3001 上的自訂應用程式
- 所有其他: 連接埠 81 上的 Domino

此範例使用 [nginx](https://www.nginx.com/) 和 [Let's Encrypt](https://letsencrypt.org/)。我們從連接埠 80 配置開始,然後讓 [CertBot](https://certbot.eff.org/) 處理 SSL 配置。

## 初始配置 {: #initial-configuration}

根據您的平台,在 nginx 的配置目錄中放置以下 `keep.conf`,通常是 `conf.d` 或 `sites-enabled`:

```bash
server {
    server_name domino.projectkeep.rocks;

    listen [::]:80;
    listen 80;

    root /usr/share/nginx/html;

    error_page 500 502 503 504 /50x.html;
    location = /50x.html {
    }

     proxy_cache_bypass $http_upgrade;
     proxy_set_header Upgrade $http_upgrade;
     proxy_set_header Connection "upgrade";
     proxy_set_header X-Real-IP $remote_addr;
     proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
     proxy_set_header X-Forwarded-Proto $scheme;
     proxy_set_header X-Forwarded-Host $host;
     proxy_set_header X-Forwarded-Port $server_port;

    # /api: Domino REST API on port 8880
    location /api {
        proxy_pass http://127.0.0.1:8880/api;
    }

    # /admin: Domino REST API admin UI on port 8880
    location /admin/ui/ {
        proxy_pass http://127.0.0.1:8880/admin/ui/;
    }

    # /keep: Domino REST API Homepage on port 8880
    location /keep {
        proxy_pass http://127.0.0.1:8880/keep;
    }

    # /openapi: OpenAPI spec files and UI on port 8880
    location /openapi {
        proxy_pass http://127.0.0.1:8880/openapi;
    }

    # /EWS: ews app on port 3000
    location /EWS {
        proxy_pass http://127.0.0.1:3000/EWS;
    }

    # /autodiscover: ews app on port 3000
    location /autodiscover {
        proxy_pass http://127.0.0.1:3000/autodiscover;
    }

    # /oab: ews app on port 3000
    location /oab {
        proxy_pass http://127.0.0.1:3000/oab;
    }

    # /.wellknown/jmap: jmap app on port 3001
    location /.wellknown/jmap {
        proxy_pass http://127.0.0.1:3001/.wellknown/jmap;
    }

    # /jmap custom app on port 3001
    location /jmap {
        proxy_pass http://127.0.0.1:3001/jmap;
    }

    # /jmapupload jmap app on port 3001
    location /jmapupload {
        proxy_pass http://127.0.0.1:3001/jmapupload;
    }

    # /jmapdownload jmap app on port 3001
    location /jmapdownload {
        proxy_pass http://127.0.0.1:3001/jmapdownload;
    }

    # All the rest is Domino Port 81
    # Remember: index.html still gets served by nginx
    location / {
        proxy_pass http://127.0.0.1:81;
    }

    location /metrics {
        auth_basic "You shall not pass to metrics";
        auth_basic_user_file /etc/nginx/.htpasswd;
        proxy_pass http://127.0.0.1:8890/metrics;
    }

}
```

部署後,使用 [Certbot](https://certbot.eff.org/) 啟用 SSL。記得調整您的主機名稱。

## 預期結果 {: #expected-result}

結果系統佈局如下所示。Domino REST API 也可以直接與 Domino 一起安裝在伺服器(或虛擬機器)上,但圖表仍然適用。

![Proxy system diagram](../../assets/images/ProxySetup.png)

如您所見,流程與[多子網域流程](./httpsproxy.md)相同。關鍵是 nginx 配置。
