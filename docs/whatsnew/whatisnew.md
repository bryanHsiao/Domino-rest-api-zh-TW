# Domino REST API v1.0.14 及更早 EOS 版本最新消息

--8<-- "eos.md"

<!-- prettier-ignore -->
!!! note "重要"

    - 以<span style="color: red; font-weight: bold;">紅色</span>標示的項目
    是可能影響您應用程式的 API 變更，升級前應先檢視。
    - 請隨時查看[已淘汰的功能](../references/deprecated.md)，留意目前及先前版本中已淘汰的功能。

??? info "Domino REST API v1.0.14 EOS 最新消息"
    ## Domino REST API v1.0.14 EOS 最新消息 {: #whats-new-in-domino-rest-api-v1014-eos}

    *發布日期: 2024 年 6 月 13 日*

    **新功能**

    - 預覽：**Virtual Spreadsheet**  

        **Virtual Spreadsheet** 功能可讓您使用 Microsoft Excel [^1] 開啟並編輯視圖項目。此功能使用 Domino REST API 針對 Microsoft Office 應用程式的往返編輯功能。如需詳細資訊，請參閱[設定 Virtual Spreadsheet](../howto/production/virtualsheet.md)。

        [^1]: Microsoft 與 Microsoft Excel 是 Microsoft Corporation 在美國和／或其他國家／地區的註冊商標或商標。

    - 新增讓第三方 Rich Text 處理器處理傳入 Rich Text 的功能。如需詳細資訊，請參閱[傳入 Rich Text 處理器](../references/richtextension.md#incoming-rich-text-processor)。 

    **改進**
    
    - OData 函式新增支援 `contains`、`startswith` 和 `endswith`。
    - `GET v1/attachmentnames` 端點新增 `includeAttachmentMetadata` 參數，可輸出附件的檔案大小、建立日期與修改日期。
    - `GET v1/document/{unid}` 和 `GET v1/docmeta/{unid}` 端點回應中的 `@meta` 物件新增一個陣列，包含最上層子文件的 UNID。
    - 使用 `POST pim-v1/calendar` 端點建立第二個行事曆時，會依 Domino 版本使用正確的郵件範本。
    
    - 改善 **Admin UI** 中[應用程式管理](../references/usingwebui/appui.md)頁面的 UI／UX。

    **已解決的問題**

    - `POST v1/run/formula` 端點在使用者不在伺服器設定 *allow run formula agents* 中時，不允許執行公式。

    **其他**
    
    - 更新文件內容。
    - 安裝程式 jar 檔：
        - Domino 14：*restapiInstall-r14.jar*
        - Domino 12：*restapiInstall-r12.jar*

    - docker compose .env 檔案使用的 Docker 映像檔版本（CONTAINER_IMAGE）：
        - Domino 14：*domino-rest-api:1.0.14-r14*
        - Domino 12：*domino-rest-api:1.0.14-r12*  
        
    - 從 Harbor 取得時，docker compose .env 檔案使用的 Docker 映像檔版本：
        - Domino 14：*hclcr.io/domino/restapi:1.0.14-r14*
        - Domino 12：*hclcr.io/domino/restapi:1.0.14-r12*

??? info "Domino REST API v1.0.12 EOS 最新消息"
    ## Domino REST API v1.0.12 EOS 最新消息 {: #whats-new-in-domino-rest-api-v1012-eos}

    *發布日期: 2024 年 4 月 25 日*

    **新功能**

    - 新增 `GET v1/richtextprocessors` 端點，回傳可用的 Rich Text 回傳方式清單。
    - 新增 `POST v1/run/agentWithContext` 端點，可指定要讓代理程式處理的 UNID 陣列。 

        !!!note
            代理程式必須使用 `NotesSession.DocumentContext` 存取文件。

    **改進**

    - 擴充 Rich Text 的處理方式。如需詳細資訊，請參閱 [Rich Text 擴充功能](../references/richtextension.md)。
    
    - 新增支援 `in`、`contains`、`startswith` 和 `endswith` 子句，改善 OData 篩選處理。
    - 改善使用者體驗：在 **Admin UI** 的 **Database Form** 標籤中，點選未啟用表單對應的鉛筆圖示並確認啟用後，即可啟用該表單並直接進入表單編輯模式。
    
    - 改善 **Admin UI** 中 [OAuth Consents](../references/usingwebui/oauthconsentui.md) 頁面的 UI／UX。
    - 加強 PIM 的 Swagger 文件。 

    **已解決的問題**

    - 偶爾發生刪除某個 schema 後，同一資料庫的其他 schema 無法載入或建立的問題。
    - 執行 `tell restapi quit` 可能導致 Domino 伺服器當機。
    - `pim-v1/attachments/{unid}/{attachmentName}` 刪除附件後，附件圖示沒有移除。
    - 在 **Admin UI** 中編輯視圖時，若欄標題含有 DBCS 字元，**External Name** 欄位會是空白。

    **其他**

    - 更新文件內容。
    - 安裝程式 jar 檔：
        - Domino 14：*restapiInstall-r14.jar*
        - Domino 12：*restapiInstall-r12.jar*

    - docker compose .env 檔案使用的 Docker 映像檔版本（CONTAINER_IMAGE）：
        - Domino 14：*domino-rest-api:1.0.12-r14*
        - Domino 12：*domino-rest-api:1.0.12-r12*  
        
    - 從 Harbor 取得時，docker compose .env 檔案使用的 Docker 映像檔版本：
        - Domino 14：*hclcr.io/domino/restapi:1.0.12-r14*
        - Domino 12：*hclcr.io/domino/restapi:1.0.12-r12* 

??? info "Domino REST API v1.0.11 EOS 最新消息"
    ## Domino REST API v1.0.11 EOS 最新消息 {: #whats-new-in-domino-rest-api-v1011-eos}

    *發布日期: 2024 年 3 月 27 日*

    **新功能**
    
    - 在 **Admin UI** 的 **Database Forms** 頁面新增 **Add New Form Schema** 按鈕，可為資料庫設計中不存在的表單建立 Form schema。這對 v1.0.10 推出的設定檔文件（profile document）更新很有用，也可在設計中沒有表單時用來新增或擷取文件。如需詳細資訊，請參閱[新增表單 schema](../references/usingwebui/schemaui.md#add-new-form-schema)。
    
    - 新增 OData 對使用 `$select` 查詢的支援。
    - 新增 OData 在篩選條件中對 **ne**（不等於）運算子的支援。

    **改進**

    - 使用 `v1/lists` 端點並將 **columns** 參數設為 *true* 時，會提供欄位是否隱藏的中繼資料。
    - 從 `setup-v1/design/forms/{formName}` 端點擷取欄位清單時，會額外提供欄位中繼資料，說明 **datetime** 表單欄位顯示的是日期、時間或兩者。
    - 在 **Admin UI** 中將 **datetime** 欄位加入 Form schema 時，會依該欄位在表單上的定義正確設定欄位類型。欄位類型設定如下：
    
        - 選取含日期與時間的 **datetime** 欄位時為 *date-time*。
        - 選取只含日期的 **datetime** 欄位時為 *date*。
        - 選取只含時間的 **datetime** 欄位時為 *string*。

        如需詳細資訊，請參閱[為 form schema 中的 datetime 欄位設定正確的欄位類型](../howto/production/datetime.md)。  

    - **Admin UI** 的 **Database Forms** 頁面上用來啟用表單的 **Inactive-Active** 切換鈕，改為三點圖示選單，點選後會顯示可用選項。
    - **Admin UI** 新增 **Activate Form** 對話框，使用者點選未啟用表單對應的編輯圖示時，會請使用者確認是否啟用該表單。
    - 在 **Admin UI** 中，schema 數量很多時擷取 schema 清單的處理速度更快。

    **已解決的問題**

    - 透過 **Management** 頁面建立憑證時，出現錯誤「badly formatted directory string」。
    - 追蹤記錄（trace logging）在 Windows 上無法運作。 
    - 啟用經過搜尋的表單時，顯示被啟用的卻是另一個表單。  

    **其他**

    - 更新文件內容。
    - **Admin UI** 中與資料庫表單相關的用語 *Configure* 和 *Unconfigure*，分別改為 *Activate* 和 *Deactivate*。
    - 安裝程式 jar 檔：
        - Domino 14：*restapiInstall-r14.jar*
        - Domino 12：*restapiInstall-r12.jar*

    - docker compose .env 檔案使用的 Docker 映像檔版本（CONTAINER_IMAGE）：
        - Domino 14：*domino-rest-api:1.0.11-r14*
        - Domino 12：*domino-rest-api:1.0.11-r12*  
        
    - 從 Harbor 取得時，docker compose .env 檔案使用的 Docker 映像檔版本：
        - Domino 14：*hclcr.io/domino/restapi:1.0.11-r14*
        - Domino 12：*hclcr.io/domino/restapi:1.0.11-r12* 

??? info "Domino REST API v1.0.10 EOS 最新消息"
    ## Domino REST API v1.0.10 EOS 最新消息 {: #whats-new-in-domino-rest-api-v1010-eos}

    *發布日期: 2024 年 2 月 22 日*

    **新功能**

    - 新增 `POST v1/profiledocument` 端點，可建立設定檔文件及更新既有的設定檔文件。 
        
    !!! warning "重要" 
    
        POST 請求會取代 schema 中列出的所有欄位。請務必在 POST 請求本文中包含所有欄位，以及您要保留和覆寫的對應值。

    - 新增 `DELETE v1/profiledocument` 端點，可在 schema 允許的情況下刪除設定檔文件。
    - 新增 `GET setup-v1/admin/purge` 端點，可找出已沒有有效 schema 的 scope；原因可能是 schema 已不存在、schema 的 JSON 無效、NSF 損毀，或 NSF 已不存在。
    - 新增  `POST setup-v1/admin/purge` 端點，可依據 GET setup-v1/admin/purge 端點的回應，指定要移除的 schema 與 scope 資訊。
    
    - 新增 Microsoft Office 往返編輯功能，可直接在原生應用程式中開啟 Office 文件並將變更存回伺服器，簡化文件編輯體驗。如需詳細資訊，請參閱[設定 Office 往返體驗](../howto/production/roundtrip.md)。

    **改進**

    - <span style="color:red">**`GET v1/profiledocument` 端點已更新**。這個端點以前預設會回傳完整的設定檔文件，但從此版本開始，您必須定義 schema 才能取得設定檔文件。新的 `POST v1/profiledocument` 和 `DELETE v1/profiledocument` 端點同樣需要 schema。</span> 
 
        <span style="color:red">設定檔文件不一定有關聯的表單。這種情況下，您必須為名為「Profile」（區分大小寫）的表單建立 schema。沒有表單的設定檔文件會尋找「Profile」schema，若該 schema 不存在，會回傳錯誤「No form and mode configuration found for Profile/default」。</span>
 
        <span style="color:red">建立「Profile」schema 最簡單的方式，是在資料庫中建立一個名為「Profile」的表單，包含您需要擷取或更新的所有欄位，然後加入 Form Schema。您也可以依照下列步驟以程式方式建立 schema：</span>

        1. 呼叫 `GET setup-v1/schema` 端點，取得要加入「Profile」表單的 schema。
        2. 將回應複製到文字編輯器，參考其他 Form schema 加入「Profile」表單與所需欄位。
        3. 使用 `POST setup-v1/schema` 端點更新整個 schema。 
 
        <span style="color:red">請務必儲存一份 `GET setup-v1/schema` 回應的副本，以便需要時還原到先前版本。在未來的版本中，您將可以為資料庫中不存在的表單新增 Form schema，並可用這個方式加入 Profile。</span> 
 
        !!!note
            `GET v1/profiledocument` 端點不再建立設定檔文件。請改用 `POST v1/profiledocument` 端點建立。

    - 減少 Domino REST API 使用的 heap 記憶體。
    - 使用 `v1/profiledocument` 端點時，新增可使用具名金鑰（named key）的選項。
    - 執行 `setup-v1/design/forms/{designName}` 端點時，新增 **datetime** 欄位的日期時間屬性。

    **已解決的問題**

    - **Admin UI** 的 Passkey 在較新版本的 Safari 上無法運作。
    - `setup-v1/design/{designType}/{designName}` 端點會回傳共用程式庫。

    **其他**

    - 更新文件內容。
    - 安裝程式 jar 檔：
        - Domino 14：*restapiInstall-r14.jar*
        - Domino 12：*restapiInstall-r12.jar*

    - docker compose .env 檔案使用的 Docker 映像檔版本（CONTAINER_IMAGE）：
        - Domino 14：*domino-rest-api:1.0.10-r14*
        - Domino 12：*domino-rest-api:1.0.10-r12*  
        
    - 從 Harbor 取得時，docker compose .env 檔案使用的 Docker 映像檔版本：
        - Domino 14：*hclcr.io/domino/restapi:1.0.10-r14*
        - Domino 12：*hclcr.io/domino/restapi:1.0.10-r12* 
    

??? info "Domino REST API v1.0.9 EOS 最新消息"
    ## Domino REST API v1.0.9 EOS 最新消息 {: #whats-new-in-domino-rest-api-v109-eos}

    *發布日期: 2023 年 12 月 14 日*

    **新功能**

    - 新增對 Domino 14 的完整支援。
    
        為了運用 Domino 14 提供的較新 JVM 功能，現在同時提供 Domino 12 與 Domino 14 的安裝程式，以及兩個平台的 Docker 映像檔。
 
        舊版 Domino REST API 可在 Domino 14 上執行，但某些端點可能會有問題。建議依照下列步驟，將裝有 Domino REST API 的 Domino 12 伺服器升級到 Domino 14：
 
        1. 停止 Domino 12 伺服器。
        2. 從 `notes.ini` 的 `ServerTasks` 行中移除 `restapi`。
        3. 將 Domino 12 伺服器升級到 Domino 14。
        4. 啟動 Domino 14 伺服器。
        5. 停止 Domino 14 伺服器。
        6. 安裝 Domino 14 版的 Domino REST API。
        7. 啟動 Domino。

    - 新增 `POST v1/query/qrp/json` 端點，可執行 DQL 查詢並取得 QueryResultsProcessor JSON 結果。使用範例請參閱 *Swagger UI*。 

    **改進**

    - `GET v1/lists` 端點新增篩選參數選項，可回傳包含篩選文字（不分大小寫）的可用視圖清單。
    - 若 schema 中指定的設計元素在資料庫中找不到，`POST setup-v1/schema` 端點會回傳警告。
    - `POST setup-v1/schema` 端點新增選項：設定 `dryRun=true` 可取得回應並確認沒有警告，而不會實際建立 schema。
    - 透過 `GET v1/lists/{name}` 端點擷取視圖內容時，設定 `metaAdditional=true` 即可在回應中取得文件的父文件 UNID（@parentDocument）。
    - 以正確的允許方法集合更新 access-control-allow-methods。

    **已解決的問題**

    - 從 `GET setup-v1/design/{designType}/{designName}` 端點擷取 Shared Fields、Shared Actions 和 Item Definitions 時，不會回傳這些項目。
    - CORS 回應中沒有設定 Access-control-allow-headers。
    - 在表單與 Schema 中指定為 Rich Text 的回傳欄位，在文件上其實不是 Rich Text。 
    - 即使欄定義為 *Show Responses only*，仍會擷取視圖或資料夾。

    **其他**

    - 大多數 `admin-v1` 端點不再使用 `dataSource`，也不再接受在 `dataSource` 參數中使用 NSF 路徑。詳細資訊與建議請參閱[已淘汰的功能](../references/deprecated.md)。
    
    - 進行多項文件更新。
    - 從此版本開始，會有兩個安裝程式 jar 檔：
        - Domino 14：*restapiInstall-r14.jar*
        - Domino 12：*restapiInstall-r12.jar*
     
    - docker compose .env 檔案使用的 Docker 映像檔版本（CONTAINER_IMAGE）：
        - Domino 14：*domino-rest-api:1.0.9-r14*
        - Domino 12：*domino-rest-api:1.0.9-r12*  
        
    - 從 Harbor 取得時，docker compose .env 檔案使用的 Docker 映像檔版本：
        - Domino 14：*hclcr.io/domino/restapi:1.0.9-r14*
        - Domino 12：*hclcr.io/domino/restapi:1.0.9-r12* 
        

??? info "Domino REST API v1.0.8 EOS 最新消息"
    ## Domino REST API v1.0.8 EOS 最新消息 {: #whats-new-in-domino-rest-api-v108-eos}

    *發布日期: 2023 年 11 月 14 日*

    **新功能**

    - 若使用者與 scope、應用程式的組合已有有效的重新整理權杖（refresh token），OAuth 會自動同意。
    - 新增下列 OAuth 同意（consent）端點：
        
        - `GET v1/consents` 回傳目前使用者所有有效的同意。
        - `GET v1/consent/{client_id}` 回傳目前使用者與應用程式 `id (client_id)` 相關的所有有效 OAuth 同意。
        - `DELETE v1/consents` 撤銷目前使用者有權存取的所有 OAuth 同意。
        - `DELETE v1/consent/revoke/{unid}` 撤銷特定的 OAuth 同意。`unid` 可從同意相關 `GET` 端點的回應中取得。

        !!!warning "重要"
            - 屬於 LocalKeepAdmins 群組，或對 OAuth 資料庫（`oauth.nsf`）具有 Manager 存取權的使用者，可存取所有有效的同意。 
            - 作用於「使用者有權存取的所有同意」的同意端點，會作用於所有有效的同意。

    - 新增端點 `GET v1/attachmentnames/{unid}`，回傳附加在此文件上的附件清單。
    - 新增端點 `GET v1/preview`，列出標示為預覽的端點，這些端點可視為 beta 端點。
    
    - 新增在 **Admin UI** 中透過 [OAuth Consents](../references/usingwebui/oauthconsentui.md#oauth-consents) 窗格檢視及撤銷 OAuth 同意的功能。
    
    **改進**

    - 新增在 **Admin UI** 中[複製表單模式](../references/usingwebui/schemaui.md#clone-a-mode)與[比較表單模式](../references/usingwebui/schemaui.md#compare-modes)的功能。
    
    - 新增在 **Admin UI** 中[匯出 schema](../howto/database/exportsourcejson.md) 與[匯入 schema](../references/usingwebui/schemaui.md#add-a-schema) 的功能。
    
    - **Schema Management** 新增搜尋功能，方便尋找表單、視圖和代理程式。  
    - 新增可一次設定或取消設定所有資料庫表單的功能。
    
    **已解決的問題**

    - 使用代理程式的別名時，`POST v1/run/agent` 無法執行。
    - 代理程式設為 *Run as Web User* 時，`POST v1/run/agent` 沒有以使用者的身分執行。
    - 多次呼叫 `POST /attachments/{unid}` 時，附件在 Notes 中無法正確呈現。
    - 設定 `richTextAs=plain` 時，`POST v1/query` 沒有以純文字回傳 `richtext` 欄位。

    **其他**
    
    - 進行多項文件更新。
    - docker compose .env 檔案使用的 Docker 映像檔版本（CONTAINER_IMAGE）為 *domino-rest-api:1.0.8*。
    - 從 Harbor 取得時，docker compose .env 檔案使用的 Docker 映像檔版本為 *hclcr.io/domino/restapi:1.0.8*。

??? info "Domino REST API v1.0.7 EOS 最新消息"
    ## Domino REST API v1.0.7 EOS 最新消息 {: #whats-new-in-domino-rest-api-v107-eos}

    **新功能**

    - 新增端點 `GET v1/richtext/plain/{unid}`，只擷取 `richtext` 欄位中的純文字。
    - 新增端點 `POST v1/bulk/etag`，為指定的文件提供實體標籤（ETag）。此端點也可用來判斷文件是否已更新或刪除。
    - 新增端點 `POST v1/bulk/folder`，可將文件加入資料夾或從資料夾移除。
    - 新增端點 `GET v1/logout` 以符合 OIDC 規範。仍建議使用 `POST v1/logout`，因為瀏覽器的 PREFETCH 可能造成問題。
    
    - 新增支援[以 Azure Active Directory 作為 IdP](../howto/IdP/configuringAD.md)。
    
    - 新增在 **Admin UI** 中直接[編輯 schema JSON](../howto/database/editsourcejson.md) 的功能。
    - `GET v1/lists/{name}` 新增可指定多個篩選鍵值的功能。
    - `GET v1/lists/{name}` 新增可依最上層分類篩選的功能。
    
    **改進**

    - 大幅加快 `setup-v1/admin/quickconfig` 端點的速度，連帶加快 **Admin UI Quick Config**。
    - 在 Swagger UI 中為 `POST v1/attachments/{unid}` 新增檔案選擇按鈕，可為文件選擇附件。
    - 改善 **Admin UI** 中 Schema Management 的 UI，提供更好的使用者體驗。 

    **已解決的問題**

    - 在特定情況下，`GET v1/lists/{name}` 中有效的排序可能會失敗。
    - 已刪除但處於異常狀態、仍顯示在視圖中的文件，透過 `v1/lists/{name}` 擷取時會產生錯誤。
    - 透過 `POST setup-v1/design` 建立視圖時，若省略選擇公式，會造成 NPE。

    **其他**

    - 進行多項文件更新。
    - 從此版本開始，安裝程式 jar 檔名會包含 Domino 版本，例如 `restapiInstall-r12.jar`。 
    - docker compose .env 檔案使用的 Docker 映像檔版本（CONTAINER_IMAGE）為 *domino-rest-api:1.0.7*。 
    - 從 Harbor 取得時，docker compose .env 檔案使用的 Docker 映像檔版本為 *hclcr.io/domino/restapi:1.0.7*。
    

???info "Domino REST API v1.0.6 EOS 最新消息"
    ## Domino REST API v1.0.6 EOS 最新消息 {: #whats-new-in-domino-rest-api-v106-eos}

    **新功能**

    - HCL Domino REST API 現在支援 WebAuthn，使用者可[使用 passkey 登入 **Admin UI**](../howto/install/passkey.md)。
    
    - 為 scope 匯入以最高存取層級控制存取的機制，可控制任何使用該 scope 的人所能擁有的最高存取權。例如，若 scope 的最高存取層級是 Editor 而您是 Manager，API 會以 Editor 身分執行。此功能不會提高使用者的存取層級。既有 scope 的預設值為 Editor。
    
    - 匯入 `$SETUP` scope，可加入需要存取 `$SETUP` 端點的應用程式。如需詳細資訊，請參閱 [Scope](../references/schemacomponents/scopes.md)。
    
    - `GET v1/lists/{name}` 端點新增 `ftSearchQuery`，可依全文檢索查詢篩選視圖。
    - 使用 `GET v1/lists?columns=true` 端點擷取視圖資訊時，新增欄的多值分隔符號與欄位置。 
    - `GET v1/attachments/{unid}/{attachmentName}` 端點可擷取 Rich Text 內嵌圖片。擷取 `richtext` 欄位的 html 時，內嵌圖片會以 <img> 標籤回傳，例如 `<img src="/test.nsf/0/a0286fbd3bdc1d5bc12222d5006ac837/Photo/0.84?OpenElement&FieldElemFormat=gif">`。請以 base64 編碼圖片的 src URL，並將其傳入作為 `attachmentName`。 

    **改進**

    - 現在可在 **Admin UI** 中編輯資料庫視圖，選擇要包含的欄。也可以設定或編輯欄的外部名稱。
    - 使用 `GET v1/lists/{name}` 端點取得包含文件的視圖時，新增將文件標示為已讀（`markRead=true`）或未讀（`markUnread=true`）的功能。
    - 透過 `GET v1/lists/{name}` 端點擷取視圖內容時，新增只選取不重複文件（`distinctDocuments=true`）的功能。
    - 使用 `GET v1/document/{unid}` 端點擷取文件時，新增將文件標示為已讀（`markRead=true`）或未讀（`markUnread=true`）的功能。
    - 使用 `PUT/PATCH v1/document/{unid}` 端點更新文件時，新增將文件標示為未讀（`markUnread=true`）的功能。
    - 新增使用 `GET setup-v1/dxl` 端點擷取資料庫 DXL 的功能。
    - 更新 Domino REST API 的序列化器／反序列化器，建立或更新 schema 時，只會將欄位及其類型相關的項目加入 schema。既有的 schema 應不會有問題，下次該 schema 有任何變更時就會更新。 

    **已解決的問題**

    - `designName` 含有通常需要編碼的字元時，`GET setup-v1/design/{designType}/{designName}` 會發生問題。

    **其他**

    - docker compose .env 檔案使用的 Docker 映像檔版本（CONTAINER_IMAGE）為 *docker.qs.hcllabs.net/hclcom/projectkeep-r12:DRAPI-1.0.6*。 
    - 從 Harbor 取得時，docker compose .env 檔案使用的 Docker 映像檔版本為 *hclcr.io/domino/restapi:1.0.6*。

???info "Domino REST API v1.0.5 EOS 最新消息"
    ## Domino REST API v1.0.5 EOS 最新消息 {: #whats-new-in-domino-rest-api-v105-eos}

    **新功能**

    - 新增 `v1/docmeta/{unid}` 端點，包含指定文件的中繼資料資訊。
    - 使用 `documents=true` 時，`v1/bulk/create`、`v1/bulk/unid`、`v1/bulk/update` 和 `v1/lists/{name}` 端點新增 `richTextAs` 參數。
    - 在 Management 頁面的 Domino 伺服器控制台新增伺服器指令清單。

    **改進**

    - 改良 Rich Text 的 MIME 表示法與 Markdown 表示法。
    - 使用 `admin-v1/acl/roles/{rolename}` 刪除 ACL 角色時，若 ACL 中仍有成員擁有該角色，現在會顯示錯誤訊息。
    - 擷取 Rich Text 表示法為 HTML 且 `richtext` 欄位含有 Markdown 的文件時，會將 Markdown 轉譯成 HTML 回傳。 
    - 擷取 Rich Text 表示法為 Markdown 但以 MIME 儲存的文件時，會搜尋文件的 text/markdown MIME 部分，若存在就回傳。
    - 更新 **Schema Management** 中的 **Database Views** 啟用頁面，提供更好的使用者體驗。   
 
    **已解決的問題**

    - `admin-v1/access/groups` 參數無法如預期運作。
    - 使用表單的別名時，`v1/scope/form/{form}` 沒有回傳表單資訊。
    - 使用 **Admin UI Quick Config** 或 `setup-v1/admin/quickconfig` 端點時，部分屬性沒有設定預設設定。
    - `v1/bulk/delete` 回傳錯誤，而沒有刪除文件。

    **其他**

    - 文件中的預設 Rich Text 表示法改為 MIME。
    - docker compose .env 檔案使用的 Docker 映像檔版本（CONTAINER_IMAGE）為 *docker.qs.hcllabs.net/hclcom/projectkeep-r12:1.18.3*。 

???info "Domino REST API v1.0.4 EOS 最新消息"
    ## Domino REST API v1.0.4 EOS 最新消息 {: #whats-new-in-domino-rest-api-v104-eos}

    **新功能** 

    - 在 `api/v1` 的 `/lists/{name}` 端點新增參數 `metaAdditional=`，可為每一列回傳額外的中繼資料。目前只會回傳底層文件的表單名稱。
    - 在 `api/v1` 新增 OpenID `/userinfo` 端點以符合 OIDC 規範。

    **改進**

    - 提升大多數端點的處理量效能。
    - 修改 `api/setup-v1` 中的 `/admin/quickconfig` 端點，若未指定，會為部分 Schema 項目加入預設值。
    
    **已解決的問題**

    -  資料庫很多時，**Admin UI** 中的頁面在顯示資料庫清單時可能會逾時。
    - `api/v1` 中的 `/attachments/{unid}` 端點沒有遵循 `fieldName=` 參數。此參數用來指定要附加到哪個 `richtext` 欄位，但附件卻附加到文件上。
    
    **其他**

    - docker compose .env 檔案使用的 Docker 映像檔版本（CONTAINER_IMAGE）為 *docker.qs.hcllabs.net/hclcom/projectkeep-r12:1.17.0*。

???info "Domino REST API v1.0.3 EOS 最新消息"
    ## Domino REST API v1.0.3 EOS 最新消息 {: #whats-new-in-domino-rest-api-v103-eos}

    **新功能** 

    - `/lists/{listname}` API 新增參數 `keyAllowPartial=true`，允許部分鍵值相符。
    - setup API 新增端點：呼叫 `DELETE /admin/cache` 可重設 Domino REST API 的 Scope 與 Schema 快取；若您是直接在 Notes 中修改 Scope 或 Schema，而不是透過 API 或 **Admin UI**，請呼叫此端點。
    
    **改進**

    - 從 Swagger UI 的 API／Scope 下拉清單中移除無效的 Scope（`openid` 和 `email`）。

    **已解決的問題**

    - 伺服器上資料庫很多時，在定義新 Schema 的過程中填入資料庫清單會讓 **Admin UI** 沒有回應。
    - JWT 權杖的 claims 含有延伸字元時，無法解碼。
    - 在 Windows Domino 伺服器上，`.wellknown` issuer 可能有誤。
    - 在多個端點中，若 Rich Text CD 記錄傳回無效或未知的資料，可能會擲回錯誤。此問題也可能使資料庫無法顯示在 **Admin UI** 中。
    - 呼叫 `/design/{designType}/{designName}` 時，若使用 `nsfPath` 參數而非 `dataSource` 參數，API 會嘗試從 KeepConfig.nsf 而不是指定的資料庫回傳該設計資訊。

    **其他**

    - docker compose .env 檔案使用的 Docker 映像檔版本（CONTAINER_IMAGE）為 *docker.qs.hcllabs.net/hclcom/projectkeep-r12:1.15.0*。 

???info "Domino REST API v1.0.2 EOS 最新消息"
    ## Domino REST API v1.0.2 EOS 最新消息 {: #whats-new-in-domino-rest-api-v102-eos}

    **新功能**

    - 若使用管理員憑證，新增可從 Domino REST API 管理頁面即時檢視 Domino 伺服器控制台並傳送指令的功能。詳細資訊請參閱 [Domino 控制台設定](../howto/management/console.md)。
    
    - 若使用管理員憑證，新增可透過 API 傳送 Domino 伺服器控制台指令的功能。
    - 新增在 **Admin UI** 中檢視 schema json 的功能。
    - 新增讓客戶在 schema 中為欄位使用不同名稱（類似別名）的功能，適合用來隱藏欄位名稱或使用更具描述性的名稱。
    
    **改進**

    - 加快 **Admin UI** 中設計元素的填入速度。
    - 提高 **Admin UI** 擷取複雜資料庫時的穩定性。
    - <span style="color:red">`setup-v1/design` 的 json 輸出已修改，設計元素的鍵值改為 UNID，以前的鍵值是設計元素名稱。做此變更是因為設計元素名稱不一定唯一，也是上述設計元素填入問題修正的一部分。</span>

    ```json
    previous versions :
    "forms": {
              "ReportNotes": {
                  "@unid": "87A0390EA55C0D4C852567710005FF52",
                  "@name": "ReportNotes",
                  ...

    current version :
    "forms": {
            "87A0390EA55C0D4C852567710005FF52": {
                "@unid": "87A0390EA55C0D4C852567710005FF52",
                "@name": "ReportNotes",
                ...
    ```

    **其他**

    - docker compose .env 檔案使用的 Docker 映像檔版本（CONTAINER_IMAGE）為 *docker.qs.hcllabs.net/hclcom/projectkeep-r12:1.12.0*。

???info "Domino REST API v1.0.1 EOS 最新消息"
    ## Domino REST API v1.0.1 EOS 最新消息 {: #whats-new-in-domino-rest-api-v101-eos}

    **新功能**

    - 安裝程式現在有升級選項。詳細資訊請參閱[安裝說明](../tutorial/installconfig/index.md)。
    
    - **Admin UI** 現在提供 Quick Config 選項（左側的閃電圖示）。此功能會依據您選擇的資料庫，建立已填入內容的 Schema 與 Scope。
        - Schema 會設定所有可見的表單與視圖。
        - 所有非系統欄位都會加入表單。
    
    **改進**

    - 為 API `/api/v1/document/{unid}` 和 `/api/v1/bulk/update` 新增 `PATCH` 動詞，更新文件時不必提供 schema 中的所有欄位。

    - <span style="color:red">欄位 schema 已修改。移除布林欄位 `readOnly` 和 `writeOnly`，改以字串欄位 `fieldAccess` 取代，用來指定此欄位的存取方式，值為 `RW`、`RO` 或 `WO`。若既有 schema 仍有舊欄位，仍會正確處理。</span>
    - 更新文件時，`null` 已成為有效的 json；將欄位值設為 `null` 會從文件中移除該欄位。
    - 未啟用的 scope 因為無法使用，不會再顯示在 Swagger UI 的下拉清單中。
    - 效能改進。
    
    **已解決的問題**

    - Domino restapi 工作在 Linux Domino 上可能無法順利啟動。
    - 若文件的某個多值欄位有空值，該文件會無法建立或更新。
    - 修正多個與 odata 相關的問題。

    **其他**

    - docker compose .env 檔案使用的 Docker 映像檔版本（CONTAINER_IMAGE）為 *docker.qs.hcllabs.net/hclcom/projectkeep-r12:1.10.0*。

???info "Domino REST API v1.0 EOS 最新消息"
    ## Domino REST API v1.0 EOS 最新消息 {: #whats-new-in-domino-rest-api-v10-eos}

    **改進**

    - `core` api（`/api/v1`）已更名為 `basis`，但路徑不變（`/api/v1`）。
    - 原本在 `core` api 中的 `design`、`schema`、`scope` 和部分 `administrative` API 已移到 `setup` api（`/api/setup-v1`），如此便可在面向使用者的伺服器上停用這些 api。
    - Domino REST API 登陸頁面現在只有一個 Swagger UI 按鈕；進入 Swagger UI 後，可使用右上角的下拉清單切換 API 規格。

???info "HCL Domino REST API 前身為 HCL Project KEEP"
    ## HCL Domino REST API 前身為 HCL Project KEEP {: #hcl-domino-rest-api-formerly-known-as-hcl-project-keep}

    *HCL Project KEEP* 最初以早期採用者（Early Adopter）計畫推出。為配合 *HCL Volt MX Go* 策略，我們將 *HCL Project KEEP* 更名為 *HCL Domino REST API*。您會發現產品和文件中仍有提及 KEEP 品牌的地方。請參閱 *KEEP 品牌範例*表格，了解仍普遍使用 KEEP 品牌的區域與文件頁面。

    | KEEP 品牌範例|
    | ---- |
    | [啟用資料庫](../howto/database/enablingadb.md) |
    | [Domino REST API CLI](../references/usingdominorestapi/keepcli.md) |
    | [執行代理程式：keepAgents.nsf](../topicguides/agents.md#running-agents) |
    | [參數 - AsyncAgentScheduler verticle：keepAgents.nsf](../references/configuration/parameters.md#asyncagentscheduler-verticle) |
    | [Domino REST API 角色](../references/usingdominorestapi/roles.md) |
    | [Factory 與快取：KeepFactory & KeepConfig](../references/extensibility/KeepFactory-and-caches.md) |
    | [HCL 教學課程，可能提及 KEEP](https://opensource.hcltechsw.com/domino-keep-tutorials) |
    | HCL 文件、圖片與圖片檔名可能提及 KEEP |
