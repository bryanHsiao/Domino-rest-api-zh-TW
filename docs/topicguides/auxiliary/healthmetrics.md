# 健康檢查與指標

## 概覽 {: #overview}

雲端和 Kubernetes 相容的健康監控和系統指標,採用 [Prometheus](https://prometheus.io/) 格式。

## 運作方式 {: #how-it-works}

### 健康檢查 {: #health}

Domino REST API 的運作透過健康檢查連接埠 8886 進行檢查。這使得管理容器的任何自動化工具能夠定期檢查,並在 Domino REST API 不再運作時自動採取行動。這是 Docker 和 Kubernetes 環境的標準方法。

### 指標 {: #metrics}

指標在其專用連接埠上公開,即配置中的 **METRICSPORT**。如果未設定,預設為連接埠 8890。Domino REST API 支援由 MicroMeter 產生的指標,採用 Prometheus 相容格式,可從指標連接埠輪詢。

## 教學課程 {: #tutorials}

- [設定功能帳戶以存取健康檢查和指標連接埠](../../tutorial/installconfig/configuration/setupfunctionalaccount.md)

## 操作指南 {: #how-to-guide}

- [在生產環境中配置連接埠](../../howto/production/prodports.md)

## 參考資料 {: #references}

- [指標](../../howto/production/metrics.md)
- [健康檢查連接埠 (8886)](../configuringPorts.md#healthcheck-port-8886)
- [Prometheus 指標連接埠 (8890)](../configuringPorts.md#port-for-prometheus-metrics-8890)
