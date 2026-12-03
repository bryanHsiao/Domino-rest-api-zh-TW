# 快速入門

本指南旨在幫助具有 HCL Notes 和 HCL Domino 使用經驗的新使用者快速安裝、配置並開始使用 Domino REST API。按照本指南操作，您將能順利運行 Domino REST API，理解核心概念，並使用 Swagger UI、Postman 或 curl 等工具成功執行您的第一個 API 請求。

## 步驟 1：下載 Domino REST API {: #step-1-download-the-domino-rest-api}

登入 [My HCLSoftware Portal](https://my.hcltechsw.com/) 並下載最新的 Domino REST API 安裝程式或容器 (Docker) 映像檔。更多資訊請參閱 [下載 Domino REST API](installconfig/install/downloaddrapi.md)。

## 步驟 2：安裝並運行 Domino REST API {: #step-2-install-and-run-the-domino-rest-api}

請按照 [安裝與配置指南](https://opensource.hcltechsw.com/Domino-rest-api/tutorial/installconfig/index.html) 在 Domino 伺服器或 Notes 客戶端上安裝並啟動 REST API。

安裝完成後，請完成 [安裝後步驟](https://opensource.hcltechsw.com/Domino-rest-api/tutorial/installconfig/configuration/index.html) 以確保運作正常。

## 步驟 3：學習使用 Domino REST API 工具 {: #step-3-learn-to-use-the-domino-rest-api-tools}

- 探索 [Admin UI 教學](https://opensource.hcltechsw.com/Domino-rest-api/tutorial/adminui.html) 以了解基於 Web 的 API 管理。

- 理解核心概念，例如 [架構 (schemas) 和範圍 (scopes)](https://opensource.hcltechsw.com/Domino-rest-api/topicguides/understanding.html)。

- 熟悉 API 測試工具，如 [Postman 和 curl](https://opensource.hcltechsw.com/Domino-rest-api/tutorial/postmancurl.html)，這些是使用 REST API 的重要工具。

## 步驟 4：開始使用您的第一個資料庫 {: #step-4-get-started-with-your-first-database}

- 選擇一個要使用的資料庫。您可以使用範例 [demo.nsf](https://opensource.hcltechsw.com/Domino-rest-api/references/downloads.html)。

- 建立一個 **架構 (schema)**，定義資料結構以及您希望透過 REST 公開哪些欄位/表單。這需要由具有適當開發者權限的人員使用 Domino Designer 完成。

- 選擇您希望透過 REST 公開的視圖 (views)。

- (可選) 配置代理 (agents) 以供 REST 存取。

- 由 Domino 管理員透過 Domino REST API 管理工具建立一個 **範圍 (scope)** (這是您的資料庫/API 公開的外部別名)。

    !!! note

        Scope 名稱應為小寫，並且是 API URL 的一部分 (`?dataSource=[scopename]`)。

## 步驟 5：試用看看 {: #step-5-try-it-out}

- 使用以下一種或多種方法測試您的 API：

  - 內建的 [Swagger UI](https://opensource.hcltechsw.com/Domino-rest-api/tutorial/swagger.html)，可互動式地探索可用的端點。

  - 透過 [Postman](https://opensource.hcltechsw.com/Domino-rest-api/tutorial/postmancurl.html) 發送 API 請求。

  - 使用 [curl](https://opensource.hcltechsw.com/Domino-rest-api/tutorial/postmancurl.html) 指令或提供的 [Domino REST API shell script](https://opensource.hcltechsw.com/Domino-rest-api/references/downloads.html) 進行命令列測試。

## 附加資訊 {: #additional-information}

### 理解關鍵角色 {: #understanding-key-roles}

- **Domino 開發人員 (Domino Developer):** 建立 API 架構 (schemas)，定義 NSF 資料庫中可存取的資料。

- **Domino 管理員 (Domino Administrator):** 建立並啟用範圍 (scopes)，配置具有 client ID 和 secret 的 OAuth 相容應用程式。

- **Volt MX 管理員 (Volt MX Administrator):** 配置與 Volt Foundry 的中介軟體整合。

- **應用程式開發人員 (Application Developer):** 透過 Volt Iris、VS Code 或其他框架等工具，建構使用 Domino REST API 端點的應用程式。

了解更多關於 [Domino REST API 角色](https://opensource.hcltechsw.com/Domino-rest-api/references/usingdominorestapi/roles.html) 的資訊。

### 重要端點 {: #essential-endpoints}

確保您的端點是安全的。打開瀏覽器並驗證您是否可以訪問這些端點：

| 端點 | 連接埠 | 詳細資訊 |
| ---- | ---- | ---- |
| [Domino REST API 首頁](http://localhost:8880/) | 8880 | 起始頁面 |
| [Live Domino REST API](http://localhost:8880/openapi/index.html?url=/api/v1/schema/openapi.core.json) | 8880 | 與 API 進行即時互動 |
| [Admin UI](http://localhost:8880/admin/ui/) | 8880 | 使用管理員使用者登入。`LocalDomainAdmin` 成員 |
| [管理 API](http://localhost:8889/) | 8889 | 存取日誌和運行時資訊 |
| [Prometheus 指標](http://localhost:8890/) | 8890 | Prometheus 格式的效能資訊。受基本驗證保護 (metrics/metrics) |
| [健康檢查端點](http://localhost:8886/) | 8886 | Kubernetes 或 OpenShift 使用的伺服器健康檢查端點 |
| [驗證 (Auth)](http://localhost:8880/api/v1/auth) | 8880  | 此端點 `[POST] http/s://${HOST}:8880/api/v1/auth` 是交換 Domino web 憑證以獲取 JWT 存取權杖的預設端點。例如，在 Postman 請求標頭中使用該權杖作為 Bearer 驗證標頭。您也可以使用 [您自己的 IdP](../howto/IdP/configuringIdentityProvider.md) 來獲取存取權杖 |

## 下一步？ {: #whats-next}

根據您的目標，探索以下更多資源：

- 深入了解 [安裝與配置](https://opensource.hcltechsw.com/Domino-rest-api/tutorial/installconfig/index.html)

- 了解更多關於 [使用 Domino REST API](https://opensource.hcltechsw.com/Domino-rest-api/references/usingdominorestapi/index.html) 的資訊

- 探索 [內部運作原理](https://opensource.hcltechsw.com/Domino-rest-api/references/extensibility/howkeepworks.html) 以及安全層 [Barbican](https://opensource.hcltechsw.com/Domino-rest-api/references/extensibility/barbican.html)

## 加入社群並提供回饋 {: #join-the-community-and-give-feedback}

您的回饋非常寶貴。加入對話並透過以下方式獲得幫助：

- [HCLSoftware Digital Solutions 社群論壇](https://developer.ds.hcl-software.com/)

- [OpenNTF Discord 頻道](https://discord.com/invite/jmRHpDRnH4)

- 客戶支援資訊：[聯繫支援](https://opensource.hcltechsw.com/Domino-rest-api/references/support.html)
