# 檢查連線

一旦 Domino REST API 啟動並運行，請檢查通訊是否如預期運作。在此檢查中，將使用以下名稱作為範例：

- 完整網域名稱 ([FQDN](https://en.wikipedia.org/wiki/Fully_qualified_domain_name)): `domino.acme.com`
- Domino 伺服器完整名稱: `CN=tango/OU=servers/O=ACME Inc`
- Domino 伺服器通用名稱: `tango`

**請將這些名稱替換為與您的安裝相符的名稱**。

!!! note

    避免使用 `localhost` 或任何 `*.local` 網域名稱。它們無法路由。

## 基本檢查 - PING

在伺服器的命令列上執行以下命令：

```bash
ping domino.acme.com
ping tango
```

這兩個命令都需要成功連線到 `127.0.0.1` 和 `::1` 中的任何一個或兩個。如果其中任何一個不起作用，請修改您的 hosts 檔案：

```bash
127.0.0.1     domino.acme.com
127.0.0.1     tango
::1           domino.acme.com
::1           tango
```

在 Linux 或 macOS 上，編輯 `/etc/hosts`。在 Windows 上，編輯 `C:\Windows\System32\drivers\etc\hosts`。

## HTTP 連線

在以下範例中將使用 `http`。

!!! note

    如果您配置了 `https`（您應該這樣做），請使用它。此外，當您選擇[代理配置](../../../howto/web/httpsproxy.md)時，您可能不需要連接埠 `8880`。您可以[在此處了解有關連接埠的更多資訊](../../../topicguides/configuringPorts.md)。

### 客戶端存取

在任何想要使用 Domino REST API 的機器上，使用以下命令。它需要成功。

```bash
curl -v http://domino.acme.com:8880/api
```

嘗試以下命令，它們**必須失敗**，並顯示防火牆「連線被拒絕」。

```bash
curl -v http://domino.acme.com:8890/metrics
curl -v http://domino.acme.com:8889/
curl -v http://domino.acme.com:8886/
```

如果您收到 HTTP 4xx 狀態，則表示該連接埠可連線，這是一個安全漏洞。關閉它並與您的防火牆管理員聯繫。

### 特權存取

透過防火牆規則或 [ssh 通道](https://www.ssh.com/academy/ssh/tunneling-example)允許存取以下連接埠：

- Port 8889

    管理連接埠允許存取管理控制台，該控制台可用於建立 JWT 憑證、對密碼進行加鹽和編碼，以及查看實際配置。僅允許來自安全網路的受過培訓的管理員存取。

- Port 8886

    健康檢查連接埠通常用於 Kubernetes 環境。只有執行系統管理和監控的伺服器才應具有存取權限。

- Port 8890

    允許以 [Prometheus](https://prometheus.io/) 格式收集指標資料的連接埠。只有 Prometheus 伺服器才應具有存取權限。用於 [Grafana](https://grafana.com/) 等儀表板。

## 下一步

前往[安全連接埠](secureport.md)。

<!--
# Check connectivity

Once your REST API is up and running, check that communication works as expeceted. We will use the following name in this page:

- Fully qualified domain name ([FQDN](https://en.wikipedia.org/wiki/Fully_qualified_domain_name)): `domino.acme.com`

- Domino server fully qualified name: `CN=tango/OU=servers/O=ACME Inc`
- Domino server common name: `tango`

Replace these names with the ones matching your installation.

!!! note "localhost and .local"

    If you want to save yourself some trouble, avoid `localhost` or any `*.local`
    domain names. They don't route.

## Basic check - PING

Run this on a command line on your server:

```bash
ping domino.acme.com
ping tango
```

Both commands need to succeed in reaching out to `127.0.0.1` and/or `::1`. If any of these doesn't work, amend your hosts file:

```bash
127.0.0.1     domino.acme.com
127.0.0.1     tango
::1           domino.acme.com
::1           tango
```

On Linux or macOS, edit `/etc/hosts`, on Windows edit `C:\Windows\System32\drivers\etc\hosts`

## HTTP connectivity

We will use `http` in the following examples, when you have configured `https` (and you should), use that. Also you might not need port `8880` when you opted for [a proxy configuration](../../howto/web/httpsproxy.md). You can [learn more about ports here](../installconfig/configuringPorts.md).

### Client access

On any machine that wants to use the Domino REST API use this command, it needs to succeed:

```bash
curl -v http://domino.acme.com:8880/api
```

Try the following ones and they **MUST fail** with "connection denied" by your firewall

```bash
curl -v http://domino.acme.com:8890/metrics
curl -v http://domino.acme.com:8889/
curl -v http://domino.acme.com:8886/
```

If you get a HTTP 4xx status, it means the port is reachable, which is a security hole, close it. Speak to your firewall admins

### Privileged access

Allow access, by firewall rule or [ssh tunnel](https://www.ssh.com/academy/ssh/tunneling-example) for specific use:

- Port 8889 - Management console: create certs for JWT, salt & encode passwords, review the actual configuration - trained admins from a secure network only
- Port 8886 - Health check: Typically used in Kubernetes environments. Only the server running system mangment/monitoring should have access

- Port 8890 - Metrics data in [Prometheus](https://prometheus.io/) format. Thus only the Prometheus server should have access. Used for dashboards with e.g. [Grafana](https://grafana.com/)

## Let's connect

"feedback.md"

-->