# 連接埠

![Ports in use](../assets/images/PortUse.png)

Domino REST API 使用四個連接埠,它們具有不同的用途,並需要不同的存取/安全設定。透過將 Domino REST API 存取劃分到多個連接埠,管理員可以利用作業系統和/或防火牆提供的存取安全性。

連接埠在 `config.json` 中指定,但可以使用環境變數覆蓋。有關詳細資訊,請參閱[配置參數](../references/configuration/parameters.md)頁面。

## 資料連接埠 (8880) {: #data-port-8880}

這是 Domino REST API 用於與 API 使用者互動的主要連接埠。此連接埠應向所有使用者公開,並透過 HTTPS 進行保護,無論是在 Domino REST API 上還是使用代理。所有對資料的存取都需要驗證。

## 健康檢查連接埠 (8886) {: #healthcheck-port-8886}

健康檢查用於檢查 Domino REST API 是否正常運行。這是 Docker 和 Kubernetes 環境的標準方法,因此管理容器的任何自動化工具都可以定期檢查,並在 Domino REST API 不再工作時自動採取行動。它有一個端點 `/health`,該端點會回應有關 Domino REST API 所有部分是否回應的資訊 - eventbus、主 Domino REST API 伺服器、Domino REST API 管理伺服器、Domino REST API 指標伺服器以及對 Domino 資料庫的存取。它具有單獨的安全性,自己的使用者名稱和密碼。這遵循與管理伺服器相同的方法,但它是一個完全獨立的使用者。有權存取 Domino REST API 其餘部分的使用者都無法存取健康檢查連接埠,而健康檢查使用者也無法存取 Domino REST API 的其他區域。

## 管理連接埠 (8889) {: #management-port-8889}

管理連接埠允許存取 Domino REST API 執行時行為,例如透過 `/config` 存取當前配置、透過 `/info` 存取執行時資訊,或 Domino REST API 關閉/重新啟動。它**不得**向普通使用者公開,僅向管理員網路公開。

典型配置是阻止從 `localhost` 以外的任何位置存取連接埠 8889。想要與管理連接埠互動的管理員將使用 `ssh` 會話存取伺服器,並使用 `curl` 存取管理端點。

## Prometheus 指標連接埠 (8890) {: #port-for-prometheus-metrics-8890}

Domino REST API 在連接埠 8890 上以 Prometheus 格式提供指標。當您不收集指標時,請阻止對此連接埠的存取。當您確實收集它們時,僅向收集伺服器開放對此連接埠的存取。

## 其他資訊 {: #additional-information}

要了解更多關於如何保護連接埠以加密任何客戶端與生產環境中 Domino REST API 伺服器之間的通訊,請參閱[保護連接埠](../tutorial/installconfig/configuration/secureport.md)。
