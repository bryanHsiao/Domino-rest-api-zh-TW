# 設定 CORS

## 關於此任務 {: #about-this-task}

本程序引導您設定[跨來源資源共用（CORS）](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../../assets/images/external-link.svg){: style="height:15px;width:15px"}，讓經核准的 Web 應用程式、**Admin UI** 和 OAuth 用戶端，能從不同的網域、主機或連接埠安全地存取 Domino REST API。

## 開始之前 {: #before-you-begin}

- 已安裝 Domino REST API。
- 您擁有 Domino 伺服器的管理員存取權限。
- 您知道會存取 API 的網域和連接埠。

    ??? tip "預設連接埠"

        |連接埠|說明|
        |:---|:---|
        |資料連接埠（8880）|Domino REST API 使用的主要連接埠。預設驗證使用個人文件中的使用者名稱和網際網路密碼。|
        |健康檢查連接埠（8886）|透過 `/health` 端點確認 Domino REST API 是否正常運作。它有自己的功能帳戶，無法存取其他連接埠。|
        |管理連接埠（8889）|提供 Domino REST API 執行期行為的存取，例如目前的設定、執行期資訊，或關閉與重新啟動 Domino REST API。建議封鎖此連接埠，只允許從 localhost 存取。它有自己的功能帳戶，無法存取其他連接埠。|
        |Prometheus 指標連接埠（8890）|以 Prometheus 格式提供指標。它有自己的功能帳戶，無法存取其他連接埠。|

- 您知道 Domino REST API 設定目錄 `keepconfig.d` 的位置。

## 程序 {: #procedure}

1. 找出並記錄所有必須存取 Domino REST API 的來源（origin）。

    範例：

    |來源|說明|
    |:---|:---|
    |https://sales.company.com</br>https://***.otherdomain.com|託管靜態應用程式的伺服器|
    |http://localhost:5438|用於開發的本機|
    |https://drapi.company.com:8880|Domino REST API 主機|

2. 在 [`keepconfig.d`](../../../references/standards.md#keepconfigd) 目錄中建立 JSON 格式的 CORS 設定檔。

    範例：`cors.json`

    !!! tip

        JSON 檔案請使用能看出用途的檔名。若要進一步了解 `keepconfig.d` 中的 JSON 檔案如何處理，請參閱[設定管理與覆蓋階層](../../../references/configuration/understandingconfig.md)。

3. 在 CORS 設定檔中定義 CORS 規則。

    !!! note

        CORS 實作刻意設計得很嚴格。任何包含 `Origin` 標頭的 HTTP 請求都會與設定的 CORS 規則比對，找不到相符項目就會被拒絕。因此，**您必須在 CORS 設定中加入您的 Domino REST API 主機**，才能允許來自該主機的請求。

    === "Domino REST API v1.1.3 及更新版本"

        以下範例使用[正規表示式（Regex）](https://en.wikipedia.org/wiki/Regular_expression 'Opens a new tab'){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../../assets/images/external-link.svg){: style="height:15px;width:15px"}，為範例來源定義 CORS 規則。

        ```json
        {
            "CORS": {
              "^https?:\\/\\/localhost(?:\\:\\d+)?$": true,
              "^https?:\\/\\/.*\\.otherdomain\\.com(?:\\:\\d+)?$": true,
              "^https?:\\/\\/drapi\\.company\\.com\\:8880?$": true,
              "^https?:\\/\\/sales\\.company\\.com(?:\\:\\d+)?$": true
            }
        }
        ```
        
        - `"^https?:\\/\\/localhost(?:\\:\\d+)?$"` 項目允許來自 `localhost` 任何連接埠的請求，因此不需要另外指定連接埠 5438。
        - 將值設為 `false` 可停用該來源的存取。
        - 開頭的點（.）表示網域萬用字元。例如，`"^https?:\\/\\/.*\\.otherdomain\\.com(?:\\:\\d+)?$"` 允許來自 `otherdomain.com` 及其子網域的請求。
        
        若要進一步了解 Regex，請參閱[其他資訊](#additional-information)。

    === "Domino REST API v1.1.2 及更早版本"

        以下範例為範例來源定義 CORS 規則。

        ```json
        {
            "CORS": {
              "localhost": true,
              ".otherdomain.com": true,
              "drapi.company.com": true,
              "sales.company.com": true
            }
        } 
        ```

        - `"localhost"` 項目允許來自 `localhost` 任何連接埠的請求，因此不需要另外指定連接埠 5438。
        - `"drapi.company.com"` 項目已經允許來自 `https://drapi.company.com:8880` 的請求，也就是範例中 Domino REST API 主機的來源。
        - 將值設為 `false` 可停用該來源的存取。
        - 開頭的點（.）表示網域萬用字元。例如，`".otherdomain.com"` 允許來自 `otherdomain.com` 及其子網域的請求。

4. 儲存 JSON 檔案。
5. 在所有伺服器上重新啟動 Domino REST API。

## 疑難排解 {: #troubleshooting}

如果遇到任何錯誤：

- 確認該網域已列在 CORS 設定中。
- 確認設定檔是有效的 JSON。
- 檢查瀏覽器主控台中與 CORS 相關的錯誤訊息。
- 確認 Regex 撰寫正確。

## 其他資訊 {: #additional-information}

### 使用 Regex 工具 {: #use-a-regex-tool}

正規表示式的語法彈性大，往往不易閱讀和驗證。請使用互動式工具測試，例如 [Regex101](https://regex101.com/ 'Opens a new tab'){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../../assets/images/external-link.svg){: style="height:15px;width:15px"}，確認您的正規表示式符合預期的模式。請選擇 Java 風格（flavor），確保結果反映實際實作的行為。

### Regex 要點 {: #regex-pointers}

- `^` &rarr; 字串的開頭
- `http` &rarr; 字面字串 `http`
- `s?` &rarr; 可選的字串 `s`
- `\\/` &rarr; 雙重跳脫的字串 `/`
- `.*` &rarr; 零個或多個任何類型的字元
- `\\.` &rarr; 雙重跳脫的字串 `.`
- `(?:\\:\\d+)?` &rarr; 雙重跳脫的可選冒號和連接埠號碼
- `$` &rarr; 字串的結尾

!!! note

    在 JSON 中指定正規表示式時，每個反斜線（`\`）都必須跳脫為 `\\`。

## 下一步 {: #next-step}

前往[檢查連線](connectivity.md)。
