# 將 nginx 配置為具有子網域的 HTTPS 代理

## 關於此任務 {: #about-this-task}

提供的資訊將指導您將 nginx 配置為具有子網域的 HTTPS 代理。

## 將 nginx 配置為具有子網域的 HTTPS 代理 {: #configuring-nginx-as-an-https-proxy-with-subdomains}

使用代理的典型部署如下所示:

![nginx Proxy](../../assets/images/NginxProxy.png)

Domino 自己的 HTTP 在連接埠 81 上執行,HTTPS 由 nginx 代理處理。代理還處理將子網域分配給正確的連接埠。使用以下網域:

- keep.someserver.keep - 存取 API
- domino.someserver.keep - 存取 Domino
- quatto.someserver.keep - 存取應用程式

或者,可以將代理配置為使用單一網域並[使用位置路由](./httpsproxy2.md)來實現相同的結果。

我們從連接埠 80 配置開始,然後讓 [CertBot](https://certbot.eff.org/) 處理 SSL 配置。

此範例使用 [nginx](https://www.nginx.com/) 和 [Let's Encrypt](https://letsencrypt.org/)。

```bash
server {
 server_name domino.projectkeep.rocks projectkeep.rocks;

 root /usr/share/nginx/html;

        error_page 500 502 503 504 /50x.html;
            location = /50x.html {
        }

 location / {
     proxy_cache_bypass $http_upgrade;
     proxy_set_header Upgrade $http_upgrade;
     proxy_set_header Connection "upgrade";
     proxy_set_header X-Real-IP $remote_addr;
     proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
     proxy_set_header X-Forwarded-Proto $scheme;
     proxy_set_header X-Forwarded-Host $host;
     proxy_set_header X-Forwarded-Port $server_port;
     proxy_pass http://127.0.0.1:81;
 }


    listen [::]:80;
    listen 80;

}

server {
 server_name keep.projectkeep.rocks;

 root /usr/share/nginx/html;

        error_page 500 502 503 504 /50x.html;
            location = /50x.html {
        }

 location / {
     proxy_cache_bypass $http_upgrade;
     proxy_set_header Upgrade $http_upgrade;
     proxy_set_header Connection "upgrade";
     proxy_set_header X-Real-IP $remote_addr;
     proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
     proxy_set_header X-Forwarded-Proto $scheme;
     proxy_set_header X-Forwarded-Host $host;
     proxy_set_header X-Forwarded-Port $server_port;
     proxy_pass http://127.0.0.1:8880;
 }


    listen [::]:80;
    listen 80;

}

server {
 server_name jmap.projectkeep.rocks;

 root /usr/share/nginx/html;

        error_page 500 502 503 504 /50x.html;
            location = /50x.html {
        }

 location / {
     proxy_cache_bypass $http_upgrade;
     proxy_set_header Upgrade $http_upgrade;
     proxy_set_header Connection "upgrade";
     proxy_set_header X-Real-IP $remote_addr;
     proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
     proxy_set_header X-Forwarded-Proto $scheme;
     proxy_set_header X-Forwarded-Host $host;
     proxy_set_header X-Forwarded-Port $server_port;
     proxy_pass http://127.0.0.1:3001;
 }


    listen [::]:80;
    listen 80;

}

server {
        server_name ews.projectkeep.rocks mail.projectkeep.rocks autodiscover.projectkeep.rocks;

        root /usr/share/nginx/html;

        error_page 500 502 503 504 /50x.html;
            location = /50x.html {
        }

 location / {
     proxy_cache_bypass $http_upgrade;
     proxy_set_header Upgrade $http_upgrade;
     proxy_set_header Connection "upgrade";
     proxy_set_header X-Real-IP $remote_addr;
     proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
     proxy_set_header X-Forwarded-Proto $scheme;
     proxy_set_header X-Forwarded-Host $host;
     proxy_set_header X-Forwarded-Port $server_port;
     proxy_pass http://127.0.0.1:3000;
 }

    listen [::]:80;
    listen 80;

}
```

部署後,使用 [Certbot](https://certbot.eff.org/) 啟用 SSL。記得調整您的主機名稱。

## 預期結果 {: #expected-result}

結果系統佈局如下所示。Domino REST API 也可以直接與 Domino 一起安裝在伺服器(或虛擬機器)上,但圖表是相同的。

![Proxy system diagram](../../assets/images/ProxySetup.png)

流程與[單一網域流程](./httpsproxy2.md)相同。關鍵是 nginx 配置。
