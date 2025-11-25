# 工廠和快取

## KeepFactory

KeepFactory 提供對以下各個快取的存取:

- KeepConfig
- DesignCache
- LoggedOutUserList
- JWTManager

它還為相關使用者會話提供持有者,即 KeepJnxSession 物件。這就是為什麼 `AsyncDominoJNXRequest` 的每個實例都會建立一個新的 KeepFactory 物件,以確保不會污染 KeepJnxSessions。

KeepFactory 通常需要針對 JUnit 測試以不同的方式工作。這就是為什麼 `AbstractKeepVerticle`(和 `AsyncDominoJNXRequest`)的實例建立自己的 KeepFactory 實例並具有設定器。

HttpListener 和 AbstractKeepDataVerticle 也使用 KeepFactory 根據 OpenAPI 規範載入處理器類別。

![Domino REST API Errors](../../assets/images/KeepFactory.png)

## **KeepConfig**

KeepConfig 包含兩個主要物件:

- KeepApiInfo 物件的映射,OpenAPI 規範中具有 operationId 的每個端點都有一個。映射中的鍵是 operationId。內容在 Domino REST API 載入時載入。KeepApiInfo 物件還檢查它是否可以作為 JSON 處理端點工作,如果它:

    - 以 JSON 回應
    - 僅接收 JSON 或不期望主體

- KeepDbInfo 物件的映射,為 Domino REST API 存取公開的每個資料庫都有一個。映射中的鍵是資料庫的 Domino REST API 名稱。結構為:
    - ApiName
    - FilePath
    - Icon
    - IconName
    - Description
    - 擁有者列表,僅供參考
    - FormulaEngine(目前僅為「domino」,未來計劃將包括 OpenFormula)
    - 是否活動
    - Domino REST API 配置資料庫中 Notes 文件的 UNID
    - ConfigInfo,指示:
        - 資料庫是否允許從瀏覽器存取 (openAccess)。
        - 資料庫是否允許透過「/run/code」和「/run/codejs」端點提交程式碼 (allowCode)。
        - 是否可以針對資料庫執行 Domino Query Language (DQL) (dqlAccess)。
        - 用於更嚴格地限制對 DQL 的存取的公式(根據 formulaEngine 應用)(dqlAccessFormula)。
        - 可以從 Domino REST API 使用的視圖列表 (availableViews)。
        - 可以從 Domino REST API 執行的代理程式列表 (agents)。
        - 儲存過程列表(Domino REST API 管理員已新增要執行的程式碼)- 尚未實作 (storedProcedures)。
        - 必須批准外部應用程式使用此資料庫的請求的人員列表 - 尚未實作 (applicationAccessApprovers)。
        - FormAccessModeInfo 物件的映射 (formConfigs),其中 modeName 是鍵。每個公開的表單必須至少有一個 modeName「default」的 FormAccessModeInfo。每個 FormAccessModeInfo 包含:
            - ModeName
            - 公開給讀取存取的欄位列表 (readAccessFields)
            - 公開給寫入存取的欄位列表 (writeAccessFields)
            - 用於讀取存取的公式(根據 formulaEngine 應用)(readAccessFormula)
            - 用於寫入存取的公式(根據 formulaEngine 應用)(writeAccessFormula)。這可以包括有效負載的驗證。
            - 要為表單模式的任何 GET 請求應用的公式 (onLoad)
            - 在為此表單模式儲存任何文件之前要應用的公式 (onSave)
        - 是否應該應用基礎 Notes 表單上的輸入轉換和輸入驗證公式 (computeWithForm)。
        <!-- Whether a POST request should be rejected if the content doesn't conform with the list of fields expected for write access (strictInput). If set to false, any fields not in the writeAccessFields are just ignored.-->

KeepConfig 還用於:

- 取得和檢索系統使用者名稱。
- 檢查是否允許本地使用者,透過 GodMode 環境變數管理。
- 掃描和檢索 Domino REST API 管理模組的實際資料庫名稱。
- 讀取 JSON OpenAPI 規範。

## DesignCache

這是資料庫設計的快取。它從 DesignFetchdxlRequest 填充。如果設計尚未快取,對單個設計元素的請求會自動透過 DesignFetchdxlRequest 路由。有兩個資料桶:

- **bucket**,包含提取為 JSON 物件的設計。
- **dxlbucket**,包含原始 DXL。

條目在 8 小時後從快取中移除。還有一個特定的端點來清除整個快取。

Domino REST API 管理模組使用設計快取來選擇:

- **視圖**以_啟用_ Domino REST API 存取。
- **表單**以_啟用_ Domino REST API 存取。
- **代理程式**以_公開_供 Domino REST API 存取。因此,使用 Domino REST API 管理模組的任何人都必須至少具有對他們為 Domino REST API 存取啟用的資料庫的 Designer 存取權限。

## JWTManager

這負責產生 JWT 權杖。

## LoggedOutUserList

這使用 ExpiringMap 自動使 JWT 權杖過期。「/logout」端點也會使 JWT 權杖過期。過期的權杖由「jwt」安全處理器 `ExpiringJwtHandler` 檢查。
