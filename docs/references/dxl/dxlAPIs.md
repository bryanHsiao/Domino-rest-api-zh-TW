# DXL 擴充功能 API 端點

!!! warning "重要"

    **DXL 擴充功能 API 屬於實驗性功能，供使用者試用與評估，尚未支援用於生產環境。**

    DXL 擴充功能 API 預設為停用。若要啟用，請參閱[啟用 CalDAV、CardDAV 與 DXL 擴充功能 API](../../howto/production/davdxl.md)。

    如有任何意見回饋、疑問或問題，歡迎發表在 [OpenNTF Discord 頻道](https://discord.com/invite/jmRHpDRnH4 "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../assets/images/external-link.svg){: style="height:15px;width:15px"}。

下表列出 DXL 擴充功能 API 的各個端點，包括其 HTTP 方法、路徑、所需的 ACL 與用途。

!!! tip

    所有端點都採用標準的 HCL Domino REST API 驗證模型，需要 JWT bearer 權杖。互動式 Swagger UI 位於 `http://<host>:8880/openapi/swagger-ui/?url=/api/dxl/schema/openapi.dxlext.json`。

## 資料庫屬性 {: #database-properties}

### GET /database

=== "說明"

    以 JSON 格式傳回資料庫屬性，包括標題、複本 ID、檔案路徑、設計範本名稱，以及啟動設定（Notes 用戶端與網頁瀏覽器）。

=== "路徑"

    `/api/dxl/database`

=== "ACL"

    Reader

=== "請求"

    請求範例：

    ```http
    GET /api/dxl/database?nsfPath=apps/myapp.nsf
    Authorization: Bearer <token>
    ```

=== "回應"

    回應範例：

    ```json
    {
    "replicaId": "AABBCCDD00112233",
    "title": "My Application",
    "filePath": "apps/myapp.nsf",
    "designTemplate": "",
    "launchSettings": {
        "notes": {
           "whenOpened": "openframeset",
           "framesetName": "MainFrameset"
        }
      }
    }
    ```

    !!! note
    
        `launchSettings` 物件是將資料庫圖示 note 匯出為 DXL 後擷取而得。若資料庫沒有明確的啟動設定，`launchSettings` 會是空物件。若 DXL 解析失敗，回應會包含 `parseError` 欄位，但標題、replicaId 等基本欄位一律會傳回。

### PUT /database

=== "說明"

    更新資料庫標題與啟動設定。只會修改請求中包含的欄位，省略的欄位維持不變。

=== "路徑"

    `/api/dxl/database`

=== "ACL"

    Manager

=== "請求"

    請求範例：

    ```http
    PUT /api/dxl/database?nsfPath=apps/myapp.nsf
    Authorization: Bearer <token>
    Content-Type: application/json

    {
        "title": "My Application v2",
        "notes": {
            "whenOpened": "openframeset",
            "framesetName": "MainFrameset"
        }
    }
    ```    

    **Notes 用戶端的 `whenOpened` 值**

    | 值 | 效果 |
    |:---|:---|
    | `openaboutdocument` | 顯示 About 文件 |
    | `openframeset` | 開啟指定的框架集 |
    | `restorelastview` | 還原上次使用的視圖 |
    | `openfirstdocument` | 開啟第一份文件 |
    | `openpage` | 開啟指定名稱的頁面 |
    | `openxpage` | 開啟 XPage |
    | `opencompapp` | 開啟複合應用程式 |

    **Web 的 `whenOpened` 值：**

    - `page` 
    - `view`
    - `url`
    - `doclink`

=== "回應"

    回應範例：

    ```json
    {
    "status": "ok",
    "log": "<DXLImportLog/>"
    }
    ```

---

## 設計摘要 {: #design-summary}

### GET /designsummary

=== "說明"

    傳回資料庫中的所有設計元素，並依類型分組。每個元素都包含名稱、別名、UNID 與 note ID。回應不含 DXL，因此保持輕量。沒有任何項目的設計元素類型會省略。

=== "路徑"

    `/api/dxl/designsummary`

=== "ACL"

    Reader

=== "請求"

    請求範例：

    ```http
    GET /api/dxl/designsummary?nsfPath=apps/myapp.nsf
    Authorization: Bearer <token>
    ```

=== "回應"

    回應範例：

    ```json
    {
      "database": "My Application",
      "replicaId": "85257ABC00123DEF",
      "totalCount": 42,
      "types": {
        "form": {
          "count": 3,
          "elements": [
            { "name": "MainForm", "aliases": ["MF"], "unid": "AABBCCDD...", "noteId": 256 },
            { "name": "SubForm",  "unid": "11223344...", "noteId": 260 },
            { "name": "Feedback", "aliases": ["FB", "FeedbackForm"], "unid": "55667788...", "noteId": 264 }
          ]
        },
        "view": {
          "count": 2,
          "elements": [
            { "name": "AllDocuments", "aliases": ["All"], "unid": "DDEE0011...", "noteId": 512 },
            { "name": "ByAuthor", "unid": "FFAA2233...", "noteId": 516 }
          ]
        }
      }
    }
    ```

    !!! note

        沒有別名的元素會完全省略 `aliases` 欄位。`database` 與 `replicaId` 欄位讓回應能自我描述，在同時處理多個資料庫時很實用。

---

## 設計元素 {: #design-elements}

### GET /{type}

=== "說明"

    列出所請求類型的所有設計元素，包含名稱、UNID 與 note ID。

=== "路徑"

    `/api/dxl/{type}`

=== "ACL"

    Reader

=== "請求"

    請求範例：

    ```http
    GET /api/dxl/form?nsfPath=apps/myapp.nsf
    Authorization: Bearer <token>
    ```

=== "回應"

    回應範例：

    ```json
    {
      "type": "form",
      "count": 3,
      "elements": [
        { "name": "MainForm", "unid": "AABBCCDD...", "noteId": 256 },
        { "name": "SubForm",  "unid": "11223344...", "noteId": 260 }
      ]
    }
    ```

### GET /{type}/{name}

=== "說明"

    將單一設計元素匯出為 DXL，並包裝在 JSON 回應中傳回。

=== "路徑"

    `/api/dxl/{type}/{name}`

=== "ACL"

    Reader

=== "請求"

    請求範例：

    ```http
    GET /api/dxl/form/MainForm?nsfPath=apps/myapp.nsf
    Authorization: Bearer <token>
    ```

=== "回應"

    回應範例：

    ```json
    {
      "type": "form",
      "name": "MainForm",
      "unid": "AABBCCDD00112233AABBCCDD00112233",
      "noteId": 256,
      "dxl": "<form name='MainForm' ...>...</form>"
    }
    ```

    !!! note
    
        `dxl` 欄位包含元素的原始 DXL，不含 XML 宣告或 DOCTYPE。

### PUT /{type}/{name}

=== "說明"

    從原始 DXL 匯入單一設計元素。元素不存在時會建立，已存在時則會取代。DXL 主體必須是元素片段，而不是完整的 `<database>` 文件。匯入的元素會在匯入後自動簽署。
    
    當呼叫的使用者是透過與 ID Vault 相容的方式（例如 SAML 或 OAuth）通過驗證時，note 會以該使用者本身的身分簽署，以保留是誰部署此元素的稽核軌跡。若無法取得使用者的 ID，則改用伺服器 ID 簽署 note。無論哪種情況，代理程式與腳本程式庫都能立即執行。

=== "路徑"

    `/api/dxl/{type}/{name}`

=== "ACL"

    Designer

=== "請求"

    請求範例：

    ```http
    PUT /api/dxl/form/MainForm?nsfPath=apps/myapp.nsf
    Authorization: Bearer <token>
    Content-Type: text/xml

    <form name='MainForm' xmlns='http://www.lotus.com/dxl'>
    ...
    </form>
    ```

    !!! note

        請勿在主體開頭加上 `<?xml ...?>` 宣告或 DOCTYPE。匯入器在解析前會將您的片段包在 `<database>` 元素中，此時 XML 宣告會變成不合法，導致嚴重的解析錯誤。如需詳細資訊，請參閱 [DXL 格式](dxlguide.md#dxl-format)。

=== "回應"

    回應範例：

    ```json
    {
      "status": "ok",
      "importedCount": 1,
      "log": "<DXLImportLog>...</DXLImportLog>"
    }
    ```

### DELETE /{type}/{name}

=== "說明"

    從資料庫中永久移除指定名稱的元素。

=== "路徑"

    `/api/dxl/{type}/{name}`

=== "ACL"

    Designer

=== "請求"

    請求範例：

    ```http
    DELETE /api/dxl/form/MainForm?nsfPath=apps/myapp.nsf
    Authorization: Bearer <token>
    ```

=== "回應"

    回應範例：

    ```json
    {
      "deleted": true,
      "type": "form",
      "name": "MainForm",
      "unid": "AABBCCDD00112233AABBCCDD00112233"
    }
    ```

    !!! note

        若指定的設計元素不存在，會傳回 **404 Not Found** 回應。

### 支援的 `{type}` 值 {: #supported-type-values}

|類型|DbDesign 方法|DocumentClass|
|:---|:---|:---|
|`form`|`getForm()` / `getForms()`|FORM|
|`subform`|`getSubform()` / `getSubforms()`|FORM|
|`view`|`getView()` / `getViews()`|VIEW|
|`folder`|`getFolder()` / `getFolders()`|VIEW|
|`frameset`|`getFrameset()` / `getFramesets()`|FORM|
|`page`|`getPage()` / `getPages()`|FORM|
|`agent`|`getAgent()` / `getAgents()`|FILTER|
|`scriptlibrary`|`getScriptLibrary()` / `getScriptLibraries()`|FILTER|
|`sharedfield`|`getSharedField()` / `getSharedFields()`|FIELD|
|`sharedcolumn`|`getSharedColumn()` / `getSharedColumns()`|FORM|
|`outline`|`getOutline()` / `getOutlines()`|FORM|
|`navigator`|`getNavigator()` / `getNavigators()`|FORM|
|`imageresource`|`getImageResource()` / `getImageResources()`|FORM|
|`fileresource`|`getFileResource()` / `getFileResources()`|FORM|

---

## 框架集 {: #framesets}

框架集另外有兩個端點，使用框架集版面配置的結構化 JSON 表示法，而非原始 DXL，因此更容易以程式建立與解析。

### GET /frameset/{name}/layout

=== "說明"

    以結構化的 JSON 樹狀結構傳回框架集。

=== "路徑"

    `/api/dxl/frameset/{name}/layout`

=== "ACL"

    Reader

=== "請求"

    請求範例：

    ```http
    GET /api/dxl/frameset/MainFrameset/layout?nsfPath=apps/myapp.nsf
    Authorization: Bearer <token>
    ```

=== "回應"

    回應範例：

    ```json
    {
      "name": "MainFrameset",
      "orientation": "rows",
      "sizes": ["50px", "1", "30px"],
      "content": [
        {
          "type": "frame",
          "name": "Header",
          "target": { "kind": "page", "name": "HeaderPage" }
        },
        {
          "type": "frame",
          "name": "Content",
          "target": { "kind": "view", "name": "AllDocuments" },
          "scrolling": "auto"
        },
        {
          "type": "frame",
          "name": "Footer",
          "target": { "kind": "url", "url": "/footer.html" }
        }
      ]
    }
    ```

    !!! note

        - 框架垂直堆疊時，`orientation` 的值為 `rows`；框架左右並排時則為 `columns`。
        - `sizes` 中每個框架各有一個項目。像 `"1"` 這樣的純數字表示「佔用剩餘空間」。
        - 若框架集不存在，會傳回 **404 Not Found** 回應。

### PUT /frameset/{name}/layout

=== "說明"

    將 JSON 版面配置轉換為 DXL 並匯入；若框架集不存在，則依 JSON 規格建立框架集。

=== "路徑"

    `/api/dxl/frameset/{name}/layout`

=== "ACL"

    Designer

=== "請求"

    請求範例：

    ```http
    PUT /api/dxl/frameset/MainFrameset/layout?nsfPath=apps/myapp.nsf
    Authorization: Bearer <token>
    Content-Type: application/json

    {
      "orientation": "columns",
      "sizes": ["239px", "1"],
      "content": [
        {
          "type": "frame",
          "name": "Nav",
          "target": { "kind": "view", "name": "NavView" }
        },
        {
          "type": "frame",
          "name": "Main",
          "target": { "kind": "view", "name": "AllDocs" },
          "scrolling": "auto",
          "targetFrame": "Main"
        }
      ]
    }
    ```
    !!! note

        - **框架目標種類**有 `page`、`view`、`form`、`frameset` 與 `url`。
        - 若要建立巢狀框架集，請加入一個 `"type": "frameset"` 的 content 項目，並為其指定自己的 `orientation`、`sizes` 與 `content` 陣列。

=== "回應"

    回應範例：

    ```json
    {
      "status": "ok",
      "importedCount": 1,
      "log": "<DXLImportLog/>"
    }
    ```

---

## 大綱 {: #outlines}

大綱另外有兩個端點，使用項目階層的結構化 JSON 表示法，而非原始 DXL。如此一來，不必直接修改 DXL，就能輕鬆新增、重新排序或重新命名大綱項目。這在混合模式的工作流程中特別實用，例如從參考資料庫複製大綱後，需要更新其視圖目標的情況。

### GET /outline/{name}/entries

=== "說明"

    以 label/target/children 樹狀結構傳回大綱的項目階層。同時支援以層級區分的扁平 DXL 格式與巢狀 DXL 格式，包括 `imageref` 屬性。

=== "路徑"

    `/api/dxl/outline/{name}/entries`

=== "ACL"

    Reader

=== "請求"

    請求範例：

    ```http
    GET /api/dxl/outline/MainOutline/entries?nsfPath=apps/myapp.nsf
    Authorization: Bearer <token>
    ```

=== "回應"

    回應範例：

    ```json
    {
      "name": "MainOutline",
      "entries": [
        {
          "label": "All Documents",
          "frame": "NotesView",
          "target": { "kind": "view", "name": "All Documents" }
        },
        {
          "label": "Administration",
          "children": [
            {
              "label": "Pending",
              "frame": "NotesView",
              "target": { "kind": "view", "name": "Pending Approval" }
            }
          ]
        }
      ]
    }
    ```

    !!! note

        若大綱不存在，會傳回 **404 Not Found** 回應。

### PUT /outline/{name}/entries

=== "說明"

    將 JSON 項目樹轉換為以 level 屬性表示階層的扁平 DXL 並匯入。支援巢狀的 children 陣列，每個項目也可選擇性指定 `imageref`。大綱不存在時會建立，已存在時則會整個取代。

=== "路徑"

    `/api/dxl/outline/{name}/entries`

=== "ACL"

    Designer

=== "請求"

    請求範例：

    ```http
    PUT /api/dxl/outline/MainOutline/entries?nsfPath=apps/myapp.nsf
    Authorization: Bearer <token>
    Content-Type: application/json

    {
      "entries": [
        {
          "label": "All Documents",
          "frame": "NotesView",
          "target": { "kind": "view", "name": "All Documents" }
        },
        {
          "label": "Administration",
          "children": [
            {
              "label": "Pending",
              "frame": "NotesView",
              "target": { "kind": "view", "name": "Pending Approval" }
            }
          ]
        }
      ]
    }
    ```

    **項目欄位**

    | 欄位 | 類型 | 說明 |
    |---|---|---|
    | `label` | string（必要） | 項目的顯示文字 |
    | `frame` | string | 點選此項目的連結時所開啟的目標框架 |
    | `alias` | string | 別名 |
    | `expanded` | boolean | 項目是否預設展開 |
    | `target` | object | 項目要導覽到的位置（請參閱下方說明） |
    | `children` | array | 巢狀項目，支援任意深度 |

    **Target 物件**

    | 欄位 | 說明 |
    |---|---|
    | `kind` | `view`、`form`、`page`、`frameset`、`navigator`、`url` 其中之一 |
    | `name` | 設計元素名稱（`url` 以外的所有種類） |
    | `url` | URL 字串（僅限 `url` 種類） |

=== "回應"

    回應範例：

    ```json
    {
      "status": "ok",
      "importedCount": 1,
      "log": "<DXLImportLog/>"
    }
    ```
---

## DXL 匯出 {: #dxl-export}

### GET /export

=== "說明"

    將資料庫中的設計元素匯出為 DXL `<database>` 文件，可完整匯出，或依類型篩選。

=== "路徑"

    `/api/dxl/export`

=== "ACL"

    Reader

=== "請求"

    請求範例：

    **完整匯出**：包含資料庫屬性、ACL 與所有設計元素

    ```http
    GET /api/dxl/export?nsfPath=apps/myapp.nsf&full=true
    Authorization: Bearer <token>
    ```

    **依類型篩選匯出**：只匯出列出的元素類型

    ```http
    GET /api/dxl/export?nsfPath=apps/myapp.nsf&types=form,view
    Authorization: Bearer <token>
    ```

    **篩選匯出並包含資料庫屬性**：加上 `include=properties`

    ```http
    GET /api/dxl/export?nsfPath=apps/myapp.nsf&types=form&include=properties
    ```

=== "回應"

    回應範例：

    **完整匯出**，包含資料庫屬性、ACL 與所有設計元素

    ```json
    {
      "mode": "full",
      "dxl": "<database xmlns='http://www.lotus.com/dxl'>...</database>"
    }
    ```

    **依類型篩選匯出**，只匯出列出的元素類型

    ```json
    {
      "mode": "filtered",
      "types": ["form", "view"],
      "elementCount": 12,
      "dxl": "<database xmlns='http://www.lotus.com/dxl'>...</database>"
    }
    ```

    **篩選匯出並包含資料庫屬性**，加上 `include=properties`

    ```json
    {
      "mode": "filtered",
      "types": ["form"],
      "elementCount": 4,
      "dxl": "<database ...>...</database>",
      "propertiesDxl": "<database ...>...</database>"
    }
    ```

    !!! note
    
        `propertiesDxl` 欄位是另一份獨立的 DXL 文件，只包含資料庫層級的屬性（適合在不複製設計元素的情況下複製啟動設定）。

---

## DXL 驗證 {: #dxl-validate}

### POST /validate

=== "說明"

    執行兩階段驗證：先確認 XML 格式正確（well-formed），再以 dry-run 模式執行匯入器，不寫入任何變更。請在開始非同步匯入作業之前使用此端點。

=== "路徑"

    `/api/dxl/validate`

=== "ACL"

    Reader

=== "請求"

    請求範例：

    ```http
    POST /api/dxl/validate?nsfPath=apps/myapp.nsf
    Authorization: Bearer <token>
    Content-Type: application/json

    {
      "dxl": "<database xmlns='http://www.lotus.com/dxl'><form name='Test'>...</form></database>"
    }
    ```

    !!! note

        DXL 必須包在 `<database>` 元素中。開頭的 UTF-8 BOM 可以接受，並會自動移除。

=== "回應"

    回應範例：

    **有效的回應**

    ```json
    {
      "valid": true,
      "errors": [],
      "warnings": []
    }
    ```

    **無效的回應**

    ```json
    {
      "valid": false,
      "errors": ["Root element is not <database>"],
      "warnings": []
    }
    ```

---

## DXL 匯入（非同步） {: #dxl-import-async}

大型 DXL 匯入會以非同步方式執行。請先傳送 `POST /import` 請求開始匯入，再輪詢 `GET /import/{jobId}`，直到作業完成。

### POST /import

=== "說明"

    開始一個非同步 DXL 匯入作業。

    !!! note

        匯入開始前，DXL 會先自動進行前置處理。開頭的 UTF-8 位元組順序標記（BOM）以及第一個 `<` 字元之前的空白都會移除，因此即使是從 PowerShell 等工具匯出的檔案也能成功匯入。

=== "路徑"

    `/api/dxl/import`

=== "ACL"

    Designer

=== "請求"

    請求範例：

    ```http
    POST /api/dxl/import?nsfPath=apps/myapp.nsf
    Authorization: Bearer <token>
    Content-Type: application/json

    {
      "dxl": "<database xmlns='http://www.lotus.com/dxl'>...</database>",
      "options": {
        "designOption": "replaceElseCreate",
        "documentsOption": "ignore",
        "replaceDbProperties": false
      }
    }
    ```

    **選項**

    | 欄位 | 預設值 | 說明 |
    |---|---|---|
    | `designOption` | `replaceElseCreate` | 如何處理既有的設計元素 |
    | `documentsOption` | `ignore` | 如何處理 DXL 中的文件 |
    | `replaceDbProperties` | `false` | 是否更新資料庫層級的屬性 |

    **選項值：** 
    
    - `replaceElseCreate`
    - `replaceElseIgnore`
    - `ignoreElseCreate`
    - `create`
    - `ignore`

=== "回應"

    回應範例：

    ```json
    {
      "jobId": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
      "status": "running",
      "nsfPath": "apps/myapp.nsf"
    }
    ```

### GET /import/{jobId}

=== "說明"

    傳回非同步 DXL 匯入作業目前的狀態。

=== "路徑"

    `/api/dxl/import/{jobId}`

=== "ACL"

    Reader

=== "請求"

    請求範例：

    ```http
    GET /api/dxl/import/f47ac10b-58cc-4372-a567-0e02b2c3d479?nsfPath=apps/myapp.nsf
    Authorization: Bearer <token>
    ```

=== "回應"

    回應範例：

    **狀態：running**

    ```json
    {
      "jobId": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
      "status": "running"
    }
    ```

    **狀態：complete**

    ```json
    {
      "jobId": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
      "status": "complete",
      "importedCount": 14,
      "log": "<DXLImportLog>...</DXLImportLog>"
    }
    ```

    **狀態：error**

    ```json
    {
      "jobId": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
      "status": "error",
      "error": "DXL is blank"
    }
    ```

    !!! note

        若作業 ID 不明或已過期，會傳回 **404 Not Found** 回應。

---

## ACL 管理 {: #acl-management}

### GET /acl

=== "說明"

    傳回所有 ACL 項目，以及資料庫中定義的角色清單。

=== "路徑"

    `/api/dxl/acl`

=== "ACL"

    Manager

=== "請求"

    請求範例：

    ```http
    GET /api/dxl/acl?nsfPath=apps/myapp.nsf
    Authorization: Bearer <token>
    ```

=== "回應"

    回應範例：

    ```json
    {
      "entries": [
        {
          "name": "-Default-",
          "level": "NOACCESS",
          "type": "UNSPECIFIED",
          "roles": [],
          "flags": []
        },
        {
          "name": "CN=Alice Example/O=MyOrg",
          "level": "EDITOR",
          "type": "PERSON",
          "roles": ["[Approver]"],
          "flags": ["NODELETE_DOCUMENT"]
        }
      ],
      "roles": ["[Approver]", "[Admin]"]
    }
    ```

    !!! note
    
        `roles` 陣列會列出 ACL 中定義的每個角色，不論是否已指派。

### PUT /acl/entry/{aclEntryName}

=== "說明"

    若指定名稱的 ACL 項目不存在則建立；若已存在，則以提供的層級、角色、類型與旗標取代。

=== "路徑"

    `/api/dxl/acl/entry/{aclEntryName}`

=== "ACL"

    Manager

=== "請求"

    請求範例：

    ```http
    PUT /api/dxl/acl/entry/CN%3DAlice%20Example%2FO%3DMyOrg?nsfPath=apps/myapp.nsf
    Authorization: Bearer <token>
    Content-Type: application/json

    {
      "level": "EDITOR",
      "type": "PERSON",
      "roles": ["[Approver]"],
      "flags": ["NODELETE_DOCUMENT"]
    }
    ```

    !!! note 

        - 項目名稱需經過 URL 編碼（斜線、等號、空格）。
        - `level` 為必要欄位，其他欄位皆為選擇性，預設為空。
        - 角色必須已在 ACL 中定義。若角色不存在，請求會失敗並傳回 `400 Bad Request` 錯誤。

=== "回應"

    回應範例：

    回應為已儲存項目的 JSON。

### DELETE /acl/entry/{aclEntryName}

=== "說明"

    從 ACL 中移除指定名稱的項目。
    
    !!! note
    
        `-Default-` 與 `LocalDomainServers` 項目受到保護，無法移除。

=== "路徑"

    `/api/dxl/acl/entry/{aclEntryName}`

=== "ACL"

    Manager

=== "請求"

    請求範例：

    ```http
    DELETE /api/dxl/acl/entry/CN%3DAlice%20Example%2FO%3DMyOrg?nsfPath=apps/myapp.nsf
    Authorization: Bearer <token>
    ```

=== "回應"

    回應範例：

    ```json
    {
      "deleted": true,
      "name": "CN=Alice Example/O=MyOrg"
    }
    ```

---

## 說明文件 {: #help-documents}

每個 NSF 都包含兩個特殊的 note，用來提供給使用者閱讀的說明文件：

|文件|NoteID|用途|
|:---|:---|:---|
|**About**|`0xFFFF0002`|若已在啟動設定中設定為顯示，會在開啟資料庫時顯示|
|**Using**|`0xFFFF0100`|可在 Notes 用戶端中從 **Help**&nbsp;&rarr;&nbsp;**Using This Database** 開啟|

您可以使用下列端點，以程式方式讀取、取代或刪除這兩份文件。

!!! note

    `docType` 路徑參數接受 `about` 與 `using` 兩個值，不區分大小寫。

### GET /helpdoc/{docType}

=== "說明"

    以 DXL 傳回資料庫的 **About** 或 **Using** 說明文件。

=== "路徑"

    `/api/dxl/helpdoc/{docType}`

=== "ACL"

    Reader

=== "請求"

    請求範例：

    ```http
    GET /api/dxl/helpdoc/about?nsfPath=apps/myapp.nsf
    Authorization: Bearer <token>
    ```

=== "回應"

    回應範例：

    ```json
    {
      "type": "about",
      "unid": "86E3F50B2B8A4D...",
      "noteId": "0xFFFF0002",
      "dxl": "<document xmlns='http://www.lotus.com/dxl' ...>...</document>"
    }
    ```

    !!! note
    
        `dxl` 欄位包含說明文件完整的 DXL 表示法，包括其 Rich Text 本文。

### PUT /helpdoc/{docType}

=== "說明"

    建立或取代資料庫的 **About** 或 **Using** 說明文件。

=== "路徑"

    `/api/dxl/helpdoc/{docType}`

=== "ACL"

    Designer

=== "請求"

    請求範例：

    ```http
    PUT /api/dxl/helpdoc/about?nsfPath=apps/myapp.nsf
    Authorization: Bearer <token>
    Content-Type: text/xml

    <helpaboutdocument xmlns='http://www.lotus.com/dxl'>
      <body>
        <richtext>
          <pardef id='1'/>
          <par def='1'>Welcome to My Application.</par>
        </richtext>
      </body>
    </helpaboutdocument>
    ```

    !!! note

        DXL 元素名稱必須與文件類型相符：
        
        - **About** 使用 `<helpaboutdocument>`
        - **Using** 使用 `<helpusingdocument>`。
        
        最簡單的做法是先 `GET` 既有的文件，修改 Rich Text 內容後，再 `PUT` 回去。

=== "回應"

    回應範例：

    ```json
    {
      "type": "about",
      "status": "ok",
      "importedCount": 1,
      "log": "<DXLImportLog .../>"
    }
    ```

    !!! note
    
        若可透過 ID Vault 取得呼叫使用者的身分，匯入的 note 會自動以該身分簽署，否則以伺服器 ID 簽署。

### DELETE /helpdoc/{docType}

=== "說明"

    永久移除資料庫的 **About** 或 **Using** 說明文件。

=== "路徑"

    `/api/dxl/helpdoc/{docType}`

=== "ACL"

    Designer

=== "請求"

    請求範例：

    ```http
    DELETE /api/dxl/helpdoc/about?nsfPath=apps/myapp.nsf
    Authorization: Bearer <token>
    ```

=== "回應"

    回應範例：

    ```json
    {
      "deleted": true,
      "type": "about",
      "unid": "86E3F50B2B8A4D...",
      "noteId": "0xFFFF0002"
    }
    ```

    !!! note

        若資料庫中沒有該說明文件，會傳回 **404 Not Found** 回應。

---

## 資料庫圖示 note {: #database-icon-note}

每個 NSF 都包含一個特殊的圖示 note（`DocumentClass.ICON`，NoteID `0xFFFF0010`），用來控制資料庫在 Notes 用戶端工作區中的圖示。此圖示 note 與 `$DBIcon` 影像資源是分開的；後者儲存的是 Domino Designer 與支援的 Web 用戶端所使用、解析度較高的資料庫圖示。

為確保資料庫圖示在各支援的用戶端中顯示一致，圖示 note 與 `$DBIcon` 影像資源兩者都必須存在。

### GET /dbicon

=== "說明"

    以 DXL 傳回資料庫圖示 note。

=== "路徑"

    `/api/dxl/dbicon`

=== "ACL"

    Reader

=== "請求"

    請求範例：

    ```http
    GET /api/dxl/dbicon?nsfPath=apps/myapp.nsf
    Authorization: Bearer <token>
    ```

=== "回應"

    回應範例：

    ```json
    {
      "type": "dbicon",
      "unid": "3228AB6D79FC1C61...",
      "noteId": "0xFFFF0010",
      "dxl": "<iconnote xmlns='http://www.lotus.com/dxl' ...>...</iconnote>"
    }
    ```

    !!! note

        `dxl` 欄位包含完整的圖示 note DXL，其中包括圖示點陣圖與資料庫啟動設定。

### PUT /dbicon

=== "說明"

    建立或取代資料庫圖示 note。

=== "路徑"

    `/api/dxl/dbicon`

=== "ACL"

    Designer

=== "請求"

    請求範例：

    ```http
    PUT /api/dxl/dbicon?nsfPath=apps/myapp.nsf
    Authorization: Bearer <token>
    Content-Type: text/xml

    <iconnote xmlns='http://www.lotus.com/dxl'>
      <png>iVBORw0KGgoAAAANSUhEUg...</png>
    </iconnote>
    ```

    !!! tip

        建議的做法是從運作正常的資料庫 `GET` 圖示 note，再 `PUT` 到目標資料庫。
        
    !!! note "保留啟動設定"

        圖示 note 也儲存了資料庫的啟動設定（`<launchsettings>`），例如資料庫開啟時要顯示框架集還是頁面。取代圖示時，伺服器會在匯入前自動擷取目前啟動設定的快照，並在匯入後還原，確保取代圖示時不會意外重設資料庫的啟動設定。

=== "回應"

    回應範例：

    ```json
    {
      "type": "dbicon",
      "status": "ok",
      "importedCount": 1,
      "propsRestored": true,
      "log": "<DXLImportLog .../>"
    }
    ```

    !!! note

        - `propsRestored` 欄位表示在取代圖示的過程中，資料庫啟動設定是否已保留並還原。值為 true 表示原本有啟動設定，且已成功還原。值為 false 表示沒有可還原的啟動設定，或因快照失敗而無法還原。
        - 若可透過 ID Vault 取得呼叫使用者的身分，匯入的 note 會自動以該身分簽署，否則以伺服器 ID 簽署。

### DELETE /dbicon

=== "說明"

    永久移除資料庫圖示 note。

=== "路徑"

    `/api/dxl/dbicon`

=== "ACL"

    Designer

=== "請求"

    請求範例：

    ```http
    DELETE /api/dxl/dbicon?nsfPath=apps/myapp.nsf
    Authorization: Bearer <token>
    ```

=== "回應"

    回應範例：

    ```json
    {
      "deleted": true,
      "type": "dbicon",
      "unid": "3228AB6D79FC1C61...",
      "noteId": "0xFFFF0010"
    }
    ```

    !!! note

        若資料庫中沒有圖示 note，會傳回 **404 Not Found** 回應。刪除後，資料庫在 Notes 工作區上會恢復為預設的 Domino 圖示。
