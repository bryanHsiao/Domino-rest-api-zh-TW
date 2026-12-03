# 疑難排解

本參考旨在指導您解決安裝和執行 Domino REST API 服務時的常見錯誤。以下描述了常見錯誤及其相應的解決方案:

## 位址已在使用中錯誤 {: #address-already-in-use-error}

當您使用範例 Notes 資料庫執行[範例腳本](../references/downloads.md)時,您會收到此錯誤:

> 2021-01-28 15:39:07 ERROR Launch:707 - Management server failed to launch on 0.0.0.0:8889
> 2021-01-28 15:39:07 ERROR Launch:258 - Fatal
> java.net.BindException: Address already in use

**解決方案**

停止正在使用 jar 檔案的程序。使用 Windows 工作管理員,或在 Mac/Linux 上執行此操作:

```bash
ps -eaf | grep launch.class
kill -9 [pid number]
```

## 身分驗證變慢 {: #authentication-has-gotten-slower}

Domino 臨時目錄中名為 `keyutil_<somename>_` 的臨時檔案在建立後未被移除,導致身分驗證處理緩慢並最終登入逾時。

**解決方案**

導航到 Domino 的臨時資料夾,尋找檔案名稱以 `keyutil_` 開頭的檔案,然後移除這些檔案。

## 資料庫未完全初始化錯誤 {: #database-is-not-fully-initialized-error}

當您前往 Notes 用戶端並執行以下操作時,您會收到此錯誤:

1. 選擇 **File** &rarr; **Open** &rarr; **HCL Notes Application**。
2. 選擇 `KeepConfig.nsf` 檔案以開啟。

顯示以下錯誤:

![KeepConfigDBError](../assets/images/KeepConfigError.png){: style="height:80%;width:80%"}

**解決方案**

從 Notes 資料目錄中刪除 `KeepConfig.nsf` 並重新啟動[範例腳本](../references/downloads.md)。

!!! tip

    在 Mac 上,資料目錄路徑是 `/Users/[userid]/Library/Application Support/HCL Notes Data/`。

## Domino 未執行(首次設定) {: #domino-not-running-first-time-setup}

如果 Domino 未啟動並執行,請參閱[疑難排解一鍵式 Domino 設定](https://help.hcltechsw.com/domino/14.0.0/admin/inst_onetouch_troubleshooting.html)。

## Domino REST API 無回應 {: #domino-rest-api-not-responding}

當您嘗試存取 `http://yourserver:8880` 時收到逾時錯誤,其中 `yourserver` 是您的 Domino 伺服器的 DNS 名稱。

**解決方案**

您需要檢查 REST API 是否已載入。

1. 在 Domino 伺服器控制台中,輸入 `show tasks`。
2. 如果清單中沒有 `restapi` 條目,請在 Domino 控制台中使用 `load restapi` 載入它。
3. 如果已列出,請在嘗試 `load restapi` 之前使用 `tell restapi quit` 關閉它。
4. 記下任何訊息,以防您需要更多支援。

## Domino REST API 啟動後停止工作 {: #domino-rest-api-starts-then-stops-working}

此問題可能是由衝突的函式庫引起的。

**解決方案**:

1. 識別衝突的函式庫。

    !!! tip

        常見衝突涉及 `Log4j` 函式庫。

    1. 檢查 `{Domino REST API-install-directory}\libs` 中的 Domino REST API 函式庫。
    2. 將這些函式庫與 `{DominoProgramDir}\jvm\lib\ext` 中的函式庫進行比較。
    3. 識別兩個位置之間的任何衝突函式庫。
    
        !!! note
        
            函式庫名稱可能不完全相符。

2. 將衝突的函式庫從 `{DominoProgramDir}\jvm\lib\ext` 移動到 `{DominoProgramDir}\ndext`。
3. 重新啟動 Domino REST API。

**預期結果**

Domino REST API 應該啟動並正常運作。

*如果 Domino REST API 未啟動*:

1. 檢查 `domino-keep.log` 中的 `Failed to load resource {pathToDominoData}\keepconfig.d\{somefile.json}` 錯誤,其中 `{somefile.json}` 是有錯誤的設定 JSON 檔案的檔案名稱。

    此錯誤的可能原因是:  

    - 設定 JSON 檔案是無效的 JSON。
    - 檔案包含未跳脫或不正確跳脫的字元。
    - 檔案不是 UTF-8 編碼。
    - 檔案不使用 US 字元集。

2. 使用本地 JSON 驗證器(例如 VS Code 或帶有 JSON 外掛程式的 Notepad++)更正設定 JSON 檔案。

    !!! tip

        避免使用線上驗證器,因為檔案可能包含客戶資料。

3. 重新啟動 Domino REST API。

*如果 Domino REST API 仍然無法啟動*:

1. 在 `notes.ini` 檔案中設定 `KeepAddinLogging=true`。
2. 重新啟動 Domino REST API。
3. 收集日誌,例如 `console.log`、`domino-keep.log` 等,並聯絡[支援](support.md)以獲得進一步協助。

## Domino REST API 停止工作或崩潰 {: #domino-rest-api-stops-working-or-crashes}

如果 Domino REST API 停止工作或崩潰,可能是由於 Java 堆積記憶體不足。

**解決方案**:

1. 檢查 Java 堆積記憶體問題。

    1. 檢查位於 `Notes/Domino` 資料目錄的 `IBM_TECHNICAL_SUPPORT` 子目錄中的 `domino-keep.log` 和 `domino-keep.*.log` 檔案。
    2. 尋找指示記憶體不足或堆積空間問題的錯誤訊息,例如 `java.lang.OutOfMemoryError: Java heap space`。
    3. 如果有錯誤,請增加 Java 堆積大小。

2. 增加 Java 堆積大小。

    1. 確定您要為 Domino REST API 分配的最大實體記憶體。
    2. 透過在 `notes.ini` 檔案中將 `KeepJavaHeapInMB` 設定的值設定為所需的記憶體量(以 MB 為單位)來增加分配給 Domino REST API 的堆積記憶體。

        例如,要分配 32 GB,請設定:

        `KeepJavaHeapInMB=32000`

3. 儲存變更並重新啟動 Domino REST API。

## 登入 Admin UI 或執行 API 時收到 CORS 錯誤 {: #getting-a-cors-error-logging-into-admin-ui-or-when-executing-apis}

登入 **Admin UI** 或執行 API 時收到 CORS 錯誤。

!!! note

    Domino REST API v1.1.2 到 v1.1.5 在登入 **Admin UI** 時不會顯示 CORS 錯誤。相反,點擊 **LOG IN** 按鈕後,登入失敗而沒有任何錯誤訊息。如果您遇到此問題,CORS 錯誤仍會出現在瀏覽器的 **Developer Tools** 中。

    要檢查您的錯誤是否與 CORS 相關: 
    
    1. 在瀏覽器中開啟 **Admin UI** 登入頁面。
    2. 透過在網頁的任何位置按右鍵並從上下文選單中選擇 **Inspect** 或 **Inspect Element** 來開啟 **Developer Tools**。或者,您可以使用鍵盤快捷鍵:在 Windows 或 Linux 上按 **F12** 或 **Ctrl+Shift+I**,或在 Mac 上按 **Cmd+Option+I**。
    3. 選擇 **Network** 分頁並確保 **Console** 在底部可見。
    
        如果 **Console** 不可見,請點擊 **Developer Tools** 視窗右上角由三個垂直點表示的操作選單,然後選擇 **Show console drawer**。

    4. 前往 **Admin UI** 登入頁面,然後登入 **Admin UI**。
    5. 前往 **Developer Tools** 並檢查 **Network** 分頁下的 **Console** 以查看 CORS 錯誤。您可能需要捲動才能看到所有錯誤訊息。

**解決方案**:

您需要設定 CORS。有關更多資訊,請參閱[為 Admin UI、OAuth 和您的應用程式設定 CORS](../howto/install/cors.md)。

## 伺服器升級後執行 API 請求方法時收到空回應 {: #getting-an-empty-response-when-executing-an-api-request-method-after-a-server-upgrade}

檢查 schema 和 scope 是否仍然存在。schema 儲存在 schema 所屬的資料庫中,而 scope 儲存在 `KeepConfig.nsf` 中。schema 可能遺失。一個可能的原因是伺服器升級替換了資料庫的設計,而不僅僅是重新整理設計。替換設計會移除資料庫中的所有設計元素(包括 schema),並使用範本中的最新設計進行更新。這可能發生在系統和非系統資料庫中。

**解決方案**:

- 您可以建立新的 schema 和 scope 並重複 API 請求方法。
- 然後您可以保護資料庫的個別設計元素,包括您建立的新 schema。有關更多資訊,請參閱 *Domino Designer* 文件中的[相關主題](https://help.hcl-software.com/dom_designer/14.0.0/basic/H_TO_COPY_AN_INDIVIDUAL_DESIGN_ELEMENT_STEPS_MIDTOPIC_182746832029234956.html)。

## 將設定更新為使用 https 後無法啟動 Domino REST API Domino 任務 {: #unable-to-start-the-domino-rest-api-domino-task-after-updating-configuration-to-use-https}

`notes.ini` 中的 `KeepManagementURL` 設定是 Domino REST API Domino 任務與 Domino REST API 的 Java 端通訊所需的 URL。預設情況下,這設定為 `http`。

**解決方案**

將 URL 更新為 `https` 後,執行 `load restapi`。有關更多資訊,請參閱 [Domino REST API 任務](../references/usingdominorestapi/restapitask.md)。

## 使用 Notes 進行 Domino REST API 測試時重複請求使用者 ID 和密碼 {: #user-id-and-password-being-requested-repeatedly-when-using-notes-for-domino-rest-api-testing}

有時在初始啟動 Domino REST API 或建立 `KeepConfig` 和 `KeepAgents` 資料庫,或執行諸如在郵件資料庫中建立資料夾等操作時,您會被重複提示輸入使用者 ID 和密碼。如果未選擇 **User Security** 下的 **Don't prompt for a password** 核取方塊,或者根據組織的政策重設了該核取方塊,則會發生這種情況。

**解決方案**:

1. 停止您的 Domino REST API 除錯會話。
2. 進入 Notes,然後選擇 **File** &rarr; **Security** &rarr; **User Security**。
3. 選擇 **Don't prompt for a password from other Notes-based programs (reduces security)** 核取方塊。
4. 退出 Notes 並重新啟動您的 Domino REST API 除錯會話。

根據您組織的政策,每次啟動 Notes 時都可能重設此設定,在這種情況下,您需要再次啟用它。
