# Web 配置

--8<-- "future.md"

本節提供設定 Domino REST API Web 存取的操作指南,包括反向代理設定及相關的 Web 安全性配置。

## 反向代理配置 {: #reverse-proxy-configuration}

Domino REST API 在獨立的連接埠上運作,使您能夠透過代理、防火牆或兩者來管理對敏感資訊的存取。您可以在同一台機器上、不同的機器上配置代理,或利用您的防火牆作為代理。

![Ports in use](../../assets/images/PortUse.png){: style="height:60%;width:60%"}

以下提供的範例程序將指導您使用 **nginx** 作為代理,但請注意 Domino REST API 與任何類型的代理相容。

<!--Topics to guide you in completing web configuration goals and tasks related to Domino REST API:-->

- [將 nginx 配置為具有子網域的 HTTPS 代理](httpsproxy.md)

- [將 nginx 配置為 HTTPS 代理 - 單一網域](httpsproxy2.md)

## 安全性配置 {: #security-configuration}

- [為託管於 `keepweb.d` 目錄的前端應用程式配置 CSP](csp.md)
