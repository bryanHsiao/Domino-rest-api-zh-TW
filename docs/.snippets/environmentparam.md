|參數|說明|
|:----|:----|
|PORT: 8880|Domino REST API 服務的 HTTP(S) 連接埠。|
|METRICSPORT: 8890|[Prometheus](https://prometheus.io/) 指標的端點。|
|JwtDuration|內部 JWT 提供者的有效期限（秒）。預設值為 2 小時。|
|maxJwtDuration|JWT 權杖可被接受的最長有效期限（秒）。預設值為 24 小時。|
|TLSFile|含有金鑰的 TLS 檔案，格式為 JKS、PEM 或 PFX。|
|TLSPassword|JKS 和 PFX 金鑰檔案的密碼。|
|HEALTHCHECK_USER|存取健康檢查（連接埠 8886）的使用者名稱|
|HEALTHCHECK_PASSWORD|存取健康檢查（連接埠 8886）的密碼|
