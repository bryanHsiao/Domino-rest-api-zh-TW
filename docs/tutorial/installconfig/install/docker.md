<!--# Docker-->

# 使用 Docker 映像檔運行 Domino REST API

Domino REST API Docker 映像檔是建立在 **HCL Domino Docker 映像檔之上**，靈感來自[開源模板](https://github.com/HCL-TECH-SOFTWARE/domino-container)。
在那裡找到的所有配置選項都可以應用於 Domino REST API Docker 映像檔。您需要決定是要運行獨立伺服器還是現有 Domino 網域中的額外伺服器。

<!-- prettier-ignore -->
!!! tip

    Domino REST API Docker 映像檔**包含**一個 Domino 伺服器。您不需要單獨安裝 Domino。該映像檔是完全獨立的。Domino REST API 是一個 Domino 服務，使用無網路 C API。因此，沒有「僅 Domino REST API」容器可以工作的情況。

## 開始之前 <!--Prerequisites--> {: #before-you-begin}

使用 Docker 映像檔運行 Domino REST API 需要以下內容：

- **[Docker Desktop](https://docs.docker.com/get-docker/)**

    Docker 安裝，**Docker**（用於伺服器）或 **Docker Desktop** 都適用。為您的環境（Linux、Windows 或 macOS）下載並安裝 **Docker Desktop**。

    <!-- prettier-ignore -->
    !!!tip "Docker Desktop 授權"

        Docker desktop [最近](https://www.theregister.com/2021/08/31/docker_desktop_no_longer_free/)開始受 [Docker 訂閱](https://www.docker.com/pricing)約束，請確保您符合規定或使用命令列。

- **[Docker Compose](https://docs.docker.com/compose/install/)**

    當您安裝 Docker Desktop 版本（Windows、macOS）時，Docker compose 已包含在內。對於伺服器，這是一個[額外安裝](https://docs.docker.com/compose/install/)。

- **Domino REST API Docker 映像檔**。

    從 [My HCLSoftware](https://my.hcltechsw.com/ "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../../assets/images/external-link.svg){: style="height:15px;width:15px"} 入口網站下載映像檔作為封存檔案。有關更多資訊，請參閱 [下載 Domino REST API](downloaddrapi.md)。

    !!! warning "重要"

        - 如果使用來自 [HCL Container Repository (Harbor)](https://hclcr.io/ "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../../assets/images/external-link.svg){: style="height:15px;width:15px"} 的 Docker 映像檔，請注意發行版的 [What's New](../../../whatsnew/index.md) 中指出的 Harbor 最新 Docker 映像檔版本的映像檔名稱，更新 [.env 檔案](#update-env-file) 中的 CONTAINER_IMAGE 變數，然後[執行 docker-compose](#run-domino-rest-api)。

        - 如果提示輸入 HCL Container Repository (Harbor) 的存取權限，請[獲取您的 HCL Container Repository 使用者名稱和密碼](../../../howto/install/obtainauthenticationtoken.md)，然後使用 `docker login hclcr.io` 命令和獲取的憑證登入。

- **Docker compose 檔案**

    從[可下載資源](../../../references/downloads.md)下載檔案。選擇適合獨立主伺服器或額外伺服器的檔案。

- **`.env` 檔案**。

    從[可下載資源](../../../references/downloads.md)下載 `sample.env`。**將檔案重新命名為 `.env`**<!--, and **update** the `.env` file with your values-->。

- 一個有效的 **Domino server id**，當您想在現有網域中運行額外伺服器時。

## 將檔案儲存在資料夾中 {: #store-files-in-a-folder}

將以下檔案儲存在資料夾中：

- **server id**

    確保您的伺服器 id 檔案名為 `server.id`。

- **docker-compose.yml**

    將您從[資源](../../../references/downloads.md)下載的 compose 檔案重新命名為 `docker-compose.yml`。

    !!! note

        您可以在單個 compose 檔案中配置多個 Domino 伺服器。有關詳細資訊，請查看 [Docker compose](https://docs.docker.com/compose/) 文件。考慮到 Domino REST API，每個伺服器都需要自己的磁碟區。

- **.env**

    編輯來自[資源](../../../references/downloads.md)的 `.env` 檔案以更新您的值。有關更多資訊，請參閱[更新 .env 檔案](#update-env-file)。

## 載入 Docker 映像檔 {: #load-docker-image}

=== "對於來自 My HCLSoftware 入口網站的 docker 映像檔"

    載入您從[開始之前](#before-you-begin)下載的 docker 映像檔。確保您先[解壓縮 tar.gz 檔案](https://linuxize.com/post/how-to-extract-unzip-tar-gz-file/ "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../../assets/images/external-link.svg){: style="height:15px;width:15px"}。

    ```bash
    docker load -i [name_of_tar_file].tar
    ```

    載入映像檔後，記下輸出的映像檔名稱。您需要映像檔名稱來更新 `.env` 檔案中的 `CONTAINER_IMAGE` 變數。

    載入的映像檔名稱範例：

    - 來自早期版本：`docker.qs.hcllabs.net/hclcom/projectkeep-r12:1.10.0`
    - 從 v1.0.7 版本開始：`domino-rest-api:1.0.7`

=== "對於來自 HCL Container Repository (Harbor) 的 docker 映像檔"

    記下發行版本的 [What's New](../../../whatsnew/index.md) 中指出的 Harbor 最新 docker 映像檔版本的映像檔名稱，用於 docker compose .env 檔案。您需要映像檔名稱來更新 `.env` 檔案中的 `CONTAINER_IMAGE` 變數。

    映像檔名稱範例：`hclcr.io/domino/restapi:1.0.6`

## 更新 .env 檔案 {: #update-env-file}

根據您選擇的 compose 檔案，需要替換一組不同的變數。如果變數不在 compose 檔案中，您就不需要它。我們保持變數名稱與 [One-touch Domino setup](https://help.hcl-software.com/domino/14.0.0/admin/inst_onetouch.html) 同步，因此在 compose 檔案中您會發現像 `SERVERSETUP_SERVER_NAME: "${SERVERSETUP_SERVER_NAME}"` 這樣的東西。這使得變數命名保持一致。

!!! tip

    請參閱官方的 [One-touch 環境變數清單](https://help.hcltechsw.com/domino/14.0.0/admin/inst_onetouch_preparing_sysenv.html)以供參考。

**要更新 compose 檔案中的變數，請使用您的值更新 `.env` 檔案中的變數**。替換等號 `=` 之後的所有值。請參閱變數表以獲取有關變數、其範例值和額外資訊的指導。

??? tip "展開以查看變數表"

    | 變數 | 範例 | 
    | :---- | :---- | 
    | CONTAINER_HOSTNAME | domino.acme.com <br/><br/>提示：使用 something.local 進行本地測試| 
    | CONTAINER_IMAGE | docker.qs.hcllabs.net/hclcom/projectkeep-r12:1.10.0 (來自早期版本的 My HCLSoftware Portal 的 docker 映像檔範例名稱)</br></br>domino-rest-api:1.0.7 (從 v1.0.7 版本開始來自 My HCLSoftware Portal 的 docker 映像檔範例名稱)</br></br>hclcr.io/domino/restapi:1.0.6 (來自 Harbor 的 docker 映像檔範例名稱)</br></br>**備註**：</br>對於從 My HCLSoftware Portal 下載的 docker 映像檔，請根據載入的映像檔名稱進行更新，如上所示的範例，或使用 `docker images ls` 查看確切的映像檔名稱。<br><br>對於從 Harbor 下載的 docker 映像檔，請根據發行版本的 [What's New](../../../whatsnew/index.md) 中指出的 Harbor 最新 docker 映像檔版本的映像檔名稱進行更新。|
    | CONTAINER_NAME | domino-keep-test02 |
    | CONTAINER_VOLUMES | domino_keep_notesdata<br/><br>**備註**：</br>無空格或特殊字元 |
    | SERVERSETUP_ADMIN_CN | Peter Parker | |
    | SERVERSETUP_ADMIN_FIRSTNAME | Paul | |
    | SERVERSETUP_ADMIN_LASTNAME | Herbert| |
    | SERVERSETUP_ADMIN_PASSWORD | domin4ever| |
    | SERVERSETUP_EXISTINGSERVER_CN | domino01<br/><br>**備註**：</br>您的現有伺服器
    | SERVERSETUP_EXISTINGSERVER_<br/>HOSTNAMEORIP | 10.45.10.3<br/><br>**備註**：</br>必須可達，也可以使用 DNS |  
    | SERVERSETUP_NETWORK_HOSTNAME  | keep01.domino.acme.com<br/><br>**備註**：</br>必須解析 |
    | SERVERSETUP_ORG_<br/>CERTIFIERPASSWORD | supersecret | 
    | SERVERSETUP_ORG_ORGNAME | Stark Industries<br/><br>**備註**：</br>您的現有組織 |  
    | SERVERSETUP_SERVER_DOMAINNAME | MarvelPhase4<br/><br>**備註**：</br>您的現有 Notes 網域 |  
    | SERVERSETUP_SERVER_NAME | keep-server-01 |
    | SERVERSETUP_SERVER_SERVERTASKS | replica, router, update, amgr, adminp, http, keep<br/><br>**備註**：</br>請參閱 [Domino REST API 任務](../../../references/usingdominorestapi/restapitask.md)頁面。 | 

## 運行 Domino REST API {: #run-domino-rest-api}

透過執行以下命令，在所有支援的平台上使用 `docker-compose` 啟動 Domino REST API：

```bash
docker-compose up
```

<!-- prettier-ignore -->
!!! note

    - 在 `server.id` 和 `docker-compose.yml` 檔案所在的目錄中啟動。
    - 設定可能需要幾分鐘，具體取決於您的硬體和到主伺服器的網路速度。
    
    - 如果提示輸入 HCL Container Repository (Harbor) 的存取憑證，請參閱[從 HCL Container Repository 獲取身分驗證 token](../../../howto/install/obtainauthenticationtoken.md)。

<!-- prettier-ignore -->
!!! tip

    **當您沒有設定 DNS 時**，請修改您的 `hosts` 檔案以進行名稱解析：

    - Linux 或 macOS 上的 `/etc/hosts`
    - Windows 上的 `C:\Windows\System32\drivers\etc\hosts`

- 然後您可以使用 Docker desktop 啟動/停止容器。
- 使用 `docker-compose up -d` 在背景運行 docker。
- **不要同時運行兩個共享相同磁碟區的 Domino REST API 容器**，交替（例如偵錯/非偵錯）或使用 2 個不同的磁碟區是可以的。

## 驗證 {: #validation}

要驗證實例是否在容器上成功運行：

- 應該在您的 Docker 機器上建立並運行一個 Docker 容器。要檢查容器是否已啟動，請在終端機上執行以下命令：

    ```bash
    docker ps
    ```

- 容器應該可以透過以下方式存取

    ```bash
    docker exec -it $containername /bin/bash
    ```

- Domino 應該可以在 `http://$host:80` 上存取（可能需要配置）。
- Domino REST API 應該可以在 `http://$host:8880` 上存取。
- Domino REST API Management 應該可以在 `http://$host:8889` 上存取。
- Metrics 應該可以在 `http://$host:8890/metrics` 上存取。

## 額外資訊 {: #additional-information}

### 持久性磁碟區 {: #persistent-volume}

Domino 伺服器使用一個持久性磁碟區來儲存其資料。此磁碟區還儲存日誌檔案和伺服器的 ID 檔案。當您移除容器時，該磁碟區將保留，並在您啟動新的容器實例時重複使用。

![Docker Consumption](../../../assets/images/DominoKeepContainers.png)

<!-- prettier-ignore -->
!!! note

    當您想運行多個伺服器時，請為每個伺服器建立單獨的磁碟區。**不要**在運行實例之間共享磁碟區。

### 替代 Docker 配置 {: #alternate-docker-configuration}

當您在 Linux 上運行 Domino 伺服器時，您可能會使用 Domino 的 [Nashcom 啟動腳本](https://www.nashcom.de/nshweb/pages/startscript.htm)。
在此基礎上，GitHub.com 託管的 [Domino Docker](https://github.com/HCL-TECH-SOFTWARE/domino-container) 專案提供了管理腳本，允許使用命令 `domino_container` 輕鬆管理您的 Docker 容器。

安裝步驟如下：

1. 複製 [domino-docker](https://github.com/HCL-TECH-SOFTWARE/domino-container) 儲存庫：`git clone https://github.com/HCL-TECH-SOFTWARE/domino-container`

2. 切換到安裝目錄：`cd start_script`
3. 執行安裝程式：`./install_domino_container`

    !!! note

        您可能需要 `sudo` 來執行安裝程式。

現在您可以使用 `domino_container` 命令：

- 使用 `domino_container cfg` 設定您的配置。
- 使用 `domino_container env` 獲取環境值。
- 使用 `domino_container start` 啟動 Domino 和 Domino REST API。
- 使用 `domino_container help` 了解有關腳本的更多資訊。

## 下一步 {: #next-step}

執行[安裝後任務](../configuration/index.md)。