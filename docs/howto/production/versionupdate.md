# 更新 Domino REST API 到最新發行版本

## 關於此任務 {: #about-this-task}

本程序將引導您如何將已安裝的 Domino REST API 更新到最新發行版本。建議始終更新到最新發行版本,以利用 Domino REST API 的新功能和改進。

## 開始之前 {: #before-you-begin}

- 在 Linux、Mac 或 Windows 上更新已安裝的 Domino REST API 時,[下載最新發行版本的 Domino REST API 多平台安裝程式](../../tutorial/installconfig/install/downloaddrapi.md)。

- 在更新使用 Docker 映像執行的 Domino REST API 時:

    - [下載最新發行版本的 Domino REST API 的 docker 映像](../../tutorial/installconfig/install/downloaddrapi.md)。

    - 您也可以在 [What's New](../../whatsnew/index.md) 中記下來自 Harbor、用於 docker compose `.env` 檔案的最新 Docker 映像版本。

## 程序 {: #procedure}

根據您安裝現有版本 Domino REST API 時使用的安裝選項遵循程序。

!!! note

    有關在 Linux、Mac 和 Windows 中更新 Domino REST API 所使用的參數的更多資訊,請參閱[安裝命令參數](../../tutorial/installconfig/install/index.md#installation-command-parameters)。

### Docker

1. 移除現有的 docker 容器。
2. 如果使用來自 **My HCLSoftware** portal 的 docker 映像,請使用以下命令載入 docker 映像:

    ```bash
    docker load -i [name_of_tar_file].tar
    ```

    !!! note

        - 確保您先[提取 tar.gz 檔案](https://linuxize.com/post/how-to-extract-unzip-tar-gz-file/)。

        - 如果使用來自 Harbor 的 docker 映像,則此步驟不適用。

3. 記下映像名稱。

    - 使用來自 **My HCLSoftware** portal 的 docker 映像時,記下載入後輸出的映像名稱。映像名稱也在每個版本的 Domino REST API 的 [What's New](../../whatsnew/index.md) 中指示,並標記為 *Docker image version for docker compose .env file (CONTAINER_IMAGE)*。

        !!! example "範例載入的映像名稱"

            - 來自早期版本: `docker.qs.hcllabs.net/hclcom/projectkeep-r12:1.10.0`
            - 從 v1.0.7 版本開始: `domino-rest-api:1.0.7`

    - 使用來自 *HCL Container Repository (Harbor)* 的 docker 映像時,記下 [What's New](../../whatsnew/index.md) 中指示的最新 *Docker image version for docker compose .env file from Harbor*。

        !!! example "範例映像版本名稱"

            hclcr.io/domino/restapi:1.0.6 

4. 使用記下的 Docker 映像名稱更新現有 .env 檔案中 `CONTAINER_IMAGE` 變數的值。

    !!! note

        建議使用您現有的 .env 檔案,但您也可以使用新的 .env 檔案。如果您使用新的 .env 檔案,請確保根據需要更新變數值。

5. 在您儲存 `server.id` 和 `docker-compose.yml` 檔案的目錄中執行以下命令,這些檔案是您在初始安裝中使用的。

    ```bash
    docker-compose up
    ```

    !!! note

        如果提示存取 HCL Container Repository (Harbor),[取得您的 HCL Container Repository 使用者名稱和密碼](../../howto/install/obtainauthenticationtoken.md),然後使用 `docker login hclcr.io` 命令和取得的憑證登入。

6. [驗證實例是否在容器上成功執行](../../tutorial/installconfig/install/docker.md#validation)。

<!--### Helm

1. Run the following to recreate the temporary directory to download the helm charts and make it the current directory:

    **Command**:
    ```
    mkdir ~/<new directory name>
    cd ~/<new directory name>
    ```

    **Example**:

    ```
    mkdir ~/drapi108
    cd ~/drapi108
    ```
    In the example above, you create a new directory *drapi108* that will contain the new helm charts. Creating the new directory allows you to differentiate and compare the helm charts from different Domino REST API release versions.

2. Configure Helm to pull from HCL Container Repository.

    You will need your email and authentication token used with the HCL Container Repository.

    1. Run the following command to check if *hclcr* is already defined:

        ```
        helm repo list
        ```

    2. If *hclcr* is already defined, proceed to **Download Domino REST Helm chart** step. Otherwise, run the following command to set up Helm.

        ```
        helm repo add hclcr https://hclcr.io/chartrepo/domino --username <your hclcr username> --password <your hclcr password>
        ```

        Example
        ```
        helm repo add hclcr https://hclcr.io/chartrepo/domino --username user.name@example.com --password xx3ds2w
        ```

3. Download Domino REST API Helm chart.

    1. Run the following command to make sure that the chart information for the repositories is up-to-date.

        ```
        helm repo update
        ```

    2. Run the following command to download the chart:

        ```
        helm pull hclcr/restapi
        ```

        The file drapi-1.n.n.tgz is downloaded, wherein 1.n.n represents the version number such as 1.0.7.

    3. Run the following commands to unpack the chart and make the DRAPI directory your current directory:

        ```
        tar -xzvf drapi-1.n.n.tgz
        cd drapi
        ```

        !!!note
            The Domino REST API chart name has a version string in the filename. The helm pull command will pull down the latest version of the charts. Ensure your tar command uses the correct matching file names.

4. Update the `values.yaml` file of the target upgrade version with custom settings you want to apply from the `values.yaml` file of your current installation.

5. Within the directory containing the new Domino REST API charts, run the following command:

    ```
    helm upgrade domino . -f values.yaml
    ```

    This upgrades the program executables and reuses the existing databases and all the configuration stored on /local/notesdata within the Domino container.

6. Run the following command to wait for the Domino pod to be running and in the ready state:

    ```
    kubectl get pods -o wide -w
    ```
-->
### Linux

!!! note

    - 不要使用 `/opt/hcl/domino/bin/` 中的 Java 可執行檔進行安裝。
    - 如果您的系統未安裝 Java,您可以使用 `/opt/hcl/domino/notes/latest/linux/jvm/bin/` 目錄中的 Java 可執行檔。

要更新到最新發行版本,請執行以下命令:

--8<-- "jarfilename.md"

```bash
sudo java -jar restapiInstall.jar \ 
 -d="/local/notesdata" \ 
 -i="/local/notesdata/notes.ini" \ 
 -r="/opt/hcl/restapi" \ 
 -p="/opt/hcl/domino/notes/latest/linux" \ 
 -u \
 -a
```

### Mac

要更新到最新發行版本,請執行以下命令:

--8<-- "jarfilename.md"

```bash
java -jar restapiInstall.jar \ 
 -d="/Users/[your user name]/Library/Application Support/HCL Notes Data" \ 
 -i="/Users/[your user name]/Library/Preferences/Notes Preferences" \ 
 -r="/Users/[your user name]/Applications/restapi" \ 
 -p="/Applications/HCL Notes.app" \ 
 -u \
 -a
```

!!! note

    有關與用戶端使用相關的安裝支援和限制的更多資訊,請參閱[在 Mac 上安裝](../../tutorial/installconfig/install/mac.md)。

### Windows

要更新到最新發行版本,請執行以下命令:

!!! note

    Domino REST API 安裝程式需要以管理員身分執行。

--8<-- "jarfilename.md"

=== "對於 Windows Domino Server"

    ```bash
    java -jar restapiInstall.jar ^ 
     -d="C:\Program Files\HCL\Domino\Data" ^ 
     -i="C:\Program Files\HCL\Domino\notes.ini" ^ 
     -p="C:\Program Files\HCL\Domino" ^ 
     -r="C:\Program Files\HCL\Domino\restapi" ^ 
     -u ^
     -a
    ```

=== "對於 Windows Notes Client"

    ```bash
    java -jar restapiInstall.jar ^
     -d="C:\Program Files\HCL\Notes\Data" ^
     -i="C:\Program Files\HCL\Notes\notes.ini" ^
     -r="C:\Program Files\HCL\Notes\restapi" ^
     -p="C:\Program Files\HCL\Notes" ^
     -u ^
     -a
    ```

在為 Windows Notes Client 執行命令時,安裝程式會在 Domino REST API 安裝目錄中建立 `runrestapi.cmd` 腳本。執行它以啟動 Domino REST API。

!!! note

    有關與用戶端使用相關的安裝支援和限制的更多資訊,請參閱[在 Windows 上安裝](../../tutorial/installconfig/install/win.md)。
