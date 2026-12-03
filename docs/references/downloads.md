# 下載

可下載的資源,幫助您開始使用 Domino REST API。

## Domino REST API

從 [My HCLSoftware](https://my.hcltechsw.com/ "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../assets/images/external-link.svg){: style="height:13px;width:13px"} 入口網站下載。

## 簡報 {: #presentations}

[Engage 2022 簡報](../assets/downloads/De22%20Project%20KEEP.pdf){: download="Engage 2022 Presentation"}

## Docker

- [主伺服器的 Docker compose 檔案](../assets/downloads/docker-compose-primary.yml){: download="docker-compose-primary.yml"}

- [其他伺服器的 Docker compose 檔案](../assets/downloads/docker-compose-secondary.yml){: download="docker-compose-secondary.yml"}

- [Docker compose `sample.env` 檔案](../assets/downloads/sample.env)

    <!-- prettier-ignore -->
    !!! note ".env"

        將此檔案重新命名為 `.env` 並在使用前更新您的值。

## Postman

- [Domino REST API Postman 集合](../assets/downloads/Domino%20REST%20API%20Postman%20Collection.json){: download="Domino REST API Postman collection"} 用於執行 Domino REST API 以配置和使用資料庫。

- [Domino REST API Postman 環境](../assets/downloads/Domino%20REST%20API%20Postman%20Environment.json){: download="Domino REST API Postman environment"} 適用於兩個集合。

## Demo.nsf

[Demo.nsf](../assets/downloads/Demo.nsf) 是 Postman 和教學範例的示範資料庫。

## Bruno

[Domino REST API Bruno 集合和環境](../assets/downloads/Domino%20REST%20Bruno%20Collection.zip){: download="Domino REST API bruno collection"}。

這是 Postman 集合和環境的轉換,在仍然適用的地方。它期望 [Demo.nsf](../assets/downloads/Demo.nsf) 安裝在 Domino 資料目錄的根目錄中。

## 腳本 {: #scripts}

**以下腳本僅供參考**。它們已被安裝程式提供的腳本取代,因此除了滿足好奇心之外,無需下載它們。

### Mac

[Shell 腳本](../assets/downloads/macClient.sh)用於在 MacOS 上啟動 Domino REST API。

修改腳本並在使用前替換 Shell 腳本中的所有實例,如下所示:

- programDir 替換為 Notes 所在的目錄
- dataDir 替換為 Notes Data 所在的目錄
- keepDir 替換為 Domino REST API 所在的目錄

### Windows

[命令檔案](../assets/downloads/winClient.cmd)用於在 Windows 客戶端上啟動 Domino REST API。

修改腳本並在使用前替換命令檔案中的所有實例,如下所示:

- programDir 替換為 Notes 所在的目錄
- dataDir 替換為 Notes Data 所在的目錄
- keepDir 替換為 Domino REST API 所在的目錄

## Microsoft Entra ID(以前稱為 Azure Active Directory) {: #microsoft-entra-id-formerly-azure-active-directory}

[AzureTester.zip](../assets/downloads/AzureTester.zip) 是一個簡單的測試應用程式,您可以在本地 HTTP 伺服器上執行,以檢查 Microsoft Entra ID(以前稱為 Azure Active Directory)中註冊的應用程式是否可以用作 Domino REST API 的 JWT 提供者。

!!! warning

    這僅用於測試。**請勿**在生產環境中使用此程式碼。