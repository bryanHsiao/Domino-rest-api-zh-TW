# 使用案例

Domino REST API 使 Notes 資料庫中的資料能夠以任何使用 HTTP(S) 的應用程式、伺服器或中介軟體都可以使用的方式提供。讓我們看看幾個範例。

## Web 應用程式 {: #web-applications}

一家工程公司將其產品的安全資料表儲存在 Notes 資料庫中。這些資料表包含有關產品危害和必要安全預防措施的資訊。使用 Domino REST API,所有資訊都可以在 Web 應用程式上提供,允許沒有 Notes 客戶端存取權限的人在 Web 上查看安全資料表。

第三方正在為 Domino 客戶建立職缺網站。該網站需要從您的 Domino 資料庫存取職位詳細資訊,並將職位申請發布到 Domino 應用程式。但是,Domino 應用程式包含的資訊比第三方需要互動的資訊更多,並且應用程式隨後會進入工作流程。因此,申請必須僅在正確的狀態下提交,並且必須驗證資料,否則 Notes 客戶端部分將中斷。使用 Domino REST API,Domino 客戶可以管理所有這些,而無需 Java 或 JavaScript 技能。

## 行動應用程式 {: #mobile-applications}

一家軟體諮詢公司使用 Notes 應用程式進行差旅批准。工作流程要求顧問在系統中提出差旅請求,然後由經理批准。如果沒有 Domino REST API,批准經理需要一台安裝了 Notes 客戶端的電腦才能對請求採取行動。Domino REST API 允許您建立行動應用程式,允許經理在其行動裝置上處理請求。Domino REST API 授予經理批准、拒絕或評論請求的存取權限。

## 與其他應用程式整合 {: #integration-with-other-apps}

一個組織在 Notes 應用程式中維護其簡報文件。客戶銷售代表在與客戶會面時使用這些簡報。如果沒有 Domino REST API,代表在準備簡報時會在 Notes 應用程式和 Salesforce 之間切換。使用 Domino REST API,Notes 應用程式中的資料可以整合到 Salesforce 中。然後,銷售代表可以在 Salesforce 中單一查看銷售相關資料和 Domino 中的簡報文件,從而節省時間並提高生產力。

## 與第三方公司整合 {: #integration-with-third-party-companies}

一個組織為各種第三方公司處理申請人。他們可能具有不同程度的經驗,並提供不同品質的資料。使用 Domino REST API,組織可以允許第三方公司進行 REST API 存取,確信資料驗證或資料修復不會延遲申請人的處理。
