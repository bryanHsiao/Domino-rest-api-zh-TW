# 為託管於 `keepweb.d` 目錄的前端應用程式設定 CSP

## 關於此任務 {: #about-this-task}

本任務引導您為託管於 `keepweb.d` 目錄、並由 Domino REST API 直接提供的前端應用程式，設定[內容安全政策](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../assets/images/external-link.svg){: style="height:15px;width:15px"}（CSP）。設定 CSP 可控制哪些來源可以載入指令碼、樣式表、字型、API 和其他資源，藉此防範或降低安全威脅。

## 開始之前 {: #before-you-begin}

- 確認您的前端應用程式已部署，且可從 `keepweb.d` 目錄存取。
- 確認您具備存取相關檔案的權限，以及在必要時重新啟動 Domino REST API 服務的權限。
- 檢視您的應用程式使用了哪些外部資源，例如 API、字型、指令碼和託管的素材。

## 規劃 {: #planning}

嚴格的 CSP 是抵禦內容注入攻擊的第一道防線。花時間收緊 CSP 規則，能大幅提升應用程式的安全性。[進一步了解 CSP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../assets/images/external-link.svg){: style="height:15px;width:15px"}，並使用 [CSP 產生工具](https://report-uri.com/home/generate "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../assets/images/external-link.svg){: style="height:15px;width:15px"}。

建議先實作嚴格的 CSP 設定，並先啟用僅回報（report-only）模式。在此模式下，瀏覽器只會記錄違反 CSP 的情況而不會封鎖內容，讓您在正式強制執行之前，找出所需的資源來源並調整政策。

以下是會回報 CSP 違規的嚴格 CSP 設定範例，可加入 `manifest.json`。

```json
{
    "csp": "default-src 'self'; object-src 'none'; base-uri 'none'; frame-ancestors 'none'; script-src 'nonce-YOUR_SERVER_NONCE' 'strict-dynamic'; img-src 'self' data:; font-src 'self'; connect-src 'self'; report-uri /api/csp-violation-report;"
}
```

## 程序 {: #procedure}

1. 前往 `keepweb.d` 目錄中您的應用程式資料夾，開啟 `manifest.json` 檔案。

    !!! note

        如果您的應用程式資料夾中沒有 `manifest.json` 檔案，必須先建立一個才能繼續。若要了解如何建立 `manifest.json` 檔案，請參閱[其他資訊](#additional-information)。

2. 在 `manifest.json` 檔案中新增 `csp` 區段。
3. 依據應用程式使用的資源，定義所需的 CSP 指令（directive）。

    例如：

    ```json
    {
        "short_name": "Doc Editor",
        "name": "Edit your MS Office documents",
        "start_url": ".",
        "display": "standalone",
        "theme_color": "#000000",
        "background_color": "#aacccc",
        "icon": "office-center.png",
        "csp": "default-src 'self'; img-src 'self' data:; report-uri /api/csp-violation-report; connect-src 'self' https://office.projectkeep.io; font-src 'self';"
    }
    ```

    範例中加入 `manifest.json` 檔案的 CSP 指令說明如下表：

    |CSP 指令|說明|
    |:---|:---|
    |default-src|所有 fetch 指令的後備指令。</br></br>`'self'` 值將資源（例如指令碼、圖片或樣式表）的載入限制在與目前檢視的文件完全相同的來源。也就是說，只有通訊協定、主機和連接埠都相同的內容才允許載入。|
    |img-src|定義允許載入圖片的來源。</br></br>`'self' data` 值允許載入本機圖片和 Base64 編碼的內嵌圖片，但會嚴格封鎖從任何未列出的外部網站載入的圖片。|
    |report-uri|將違反 CSP 的嘗試回報到指定的 URL。</br></br>在範例中，違反 CSP 的嘗試會回報到 `/api/csp-violation-report`|
    |connect-src|限制可透過 `fetch()` 等介面發出 API 請求的 URL。</br></br> 在範例中，`'self'` 值允許向與文件相同來源的 API 發出請求；`https://office.projectkeep.io` 值允許前端應用程式向該網域發出 API 或網路請求。</br></br>**如果前端應用程式會連線到外部 API 或非 Domino REST 的服務，就必須設定此指令。請將所需的端點加入此指令。**|
    |font-src|設定可下載字型的來源。</br></br>`'self'` 值將字型的載入限制在與文件相同的來源。|

    !!! tip

        如需其他可用指令的詳細資訊，請參閱 [CSP Directives](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy#directives "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../assets/images/external-link.svg){: style="height:15px;width:15px"}。

4. 儲存 `manifest.json` 檔案。
5. 重新啟動 Domino REST API 服務或重新部署應用程式，以套用更新後的 CSP 設定。
6. 開啟託管於 `keepweb.d` 的前端應用程式，確認所有資源都能正確載入。
7. 檢查瀏覽器開發人員主控台是否有 CSP 相關錯誤；如果需要允許其他資源來源，請更新設定。

!!! warning "重要"

    `keepweb.d` 目錄中每個需要設定 CSP 的前端應用程式，都要各別執行此程序。

## 其他資訊 {: #additional-information}

如果您的前端應用程式沒有 `manifest.json` 檔案，請依照下列步驟建立。

1. 建立一個純文字檔，並以 `manifest.json` 為檔名，儲存在 `keepwed.d` 目錄中您的前端應用程式資料夾內。
2. 在 `manifest.json` 檔案中填入鍵值組。常見的 manifest 成員詳見下表：

    | Manifest 成員 | 說明 |
    | :--- | :--- |
    | name | 指定 Web 應用程式的完整名稱，通常就是顯示給使用者看的名稱。 |
    | short_name | 指定 Web 應用程式的簡短名稱，可在完整名稱太長、空間不足時使用。 |
    | start_url | 指定啟動應用程式時要開啟的 URL。</br></br>當此 manifest 成員的值為 `"."` 時，表示瀏覽器會在 `manifest.json` 所在的目前目錄或資料夾啟動應用程式。這通常會將使用者導向您網域的根目錄，例如 `https://example.com/` |
    | display | 指定應用程式偏好的顯示模式。</br></br>`"standalone"` 值會隱藏瀏覽器 UI，例如網址列。其他可用的值包括 `"fullscreen"` 或 `"minimal-ui"`。 |
    | background_color | 指定應用程式的初始背景顏色。在應用程式的樣式表載入之前，應用程式視窗會先顯示此顏色。 |
    | theme_color | 指定 Web 應用程式使用者介面的預設顏色。 |
    | icons | 指定一或多個圖片檔，作為代表 Web 應用程式的圖示。 |

    !!! tip

        如需其他 manifest 成員的詳細資訊，請參閱 [Manifest members reference](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Manifest/Reference "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../assets/images/external-link.svg){: style="height:15px;width:15px"}。

3. 儲存 `manifest.json`。
