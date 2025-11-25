# 開發容器 (Development Container)

[開發容器](https://containers.dev/) 是微軟發起的一項開放標準，將容器（俗稱 Docker）的使用案例擴展到開發環境。目前，[VSCode](https://code.visualstudio.com/) 和 [IntelliJ](https://www.jetbrains.com/idea/) 都支援此標準。

!!! info "簡而言之"

    devcontainer 設定允許標準化的開發環境，因此所有工具和執行環境都一致地提供給開發人員。

您可以逐步執行所需的步驟，以獲得一致的 DRAPI 開發體驗。這包括用於測試的本機 Domino 實例。

## 先決條件

- 容器執行環境：

    - [Docker desktop](https://www.docker.com/products/docker-desktop/) (Win, Mac, Linux)
    - [Rancher desktop](https://rancherdesktop.io/) (Win, Mac, Linux)
    - [Podman desktop](https://podman-desktop.io/) (Win, Mac, Linux)
    - [MicroK8s](https://microk8s.io/) (Linux)
    - [Orbstack](https://orbstack.dev/) (Mac)

    根據您的選擇，您可能需要獲取授權。請務必檢查。

- 支援的 IDE
- HCL [Domino Container](https://opensource.hcltechsw.com/domino-container/) 儲存庫
- 用於獲取 Domino 安裝程式的 HCL 憑證
<!-- some patience and a few hours time-->

## 初始映像檔

我們從 Java 開發映像檔開始，並新增 Domino 和工具。

## .devcontainer 和腳本

## Side cars anyone?

--8<-- "future.md"

<!--## Let's connect

"feedback.md"-->
