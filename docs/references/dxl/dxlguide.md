# DXL Extension API 指南

!!! warning "重要"

    **DXL Extension API 為實驗性功能，僅供使用者試用與評估，尚未支援在生產環境中使用。**

    DXL Extension API 預設為停用。若要啟用，請參閱[啟用 CalDav、CardDav 和 DXL 擴充 API](../../howto/production/davdxl.md)。

    如有任何意見回饋、問題或疑難，歡迎在 [OpenNTF Discord 頻道](https://discord.com/invite/jmRHpDRnH4 "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../assets/images/external-link.svg){: style="height:15px;width:15px"}提出。

DXL Extension API（`/api/dxl`）讓開發人員能以程式方式存取 Domino 資料庫的設計元素。它支援讀取、修改、刪除及匯入個別設計元素，也支援資料庫層級的操作，例如 ACL 管理、屬性更新，以及大量 DXL 匯出與匯入。

## 常見概念 {: #common-concepts}

### 基底 URL {: #base-url}

`/api/dxl`

### 驗證 {: #authentication}

除了 schema 檔案本身之外，所有端點都需要 JWT bearer 權杖。

```http
Authorization: Bearer <token>
```

請使用您的 Domino 認證，透過 `POST /api/v1/auth` 端點取得權杖。

### nsfPath 參數 {: #nsfpath-parameter}

每個端點都接受 `nsfPath` 作為必要的查詢參數，其值為 NSF 檔案在 Domino 伺服器上的相對路徑。

例如：

```text
?nsfPath=mail/user.nsf
?nsfPath=apps/myapp.nsf
```

### 所需的存取層級 {: #required-access-levels}

| 操作 | 最低 ACL 層級 |
| --- | --- |
| 讀取／列出／匯出／驗證 | READER |
| 匯入／建立／更新／刪除設計元素 | DESIGNER |
| 建立／更新／刪除說明文件（About、Using） | DESIGNER |
| ACL 操作／寫入資料庫屬性 | MANAGER |

## 設計元素類型 {: #design-element-types}

整個 API 的路徑參數與查詢參數都使用下列類型名稱。

| 類型名稱 | Domino 元素 |
| :--- | :--- |
| `form` | 表單（Form） |
| `subform` | 子表單（Subform） |
| `view` | 視圖（View） |
| `folder` | 資料夾（Folder） |
| `frameset` | 框架集（Frameset） |
| `page` | 頁面（Page） |
| `agent` | 代理程式（Agent） |
| `scriptlibrary` | 腳本程式庫（Script Library） |
| `sharedfield` | 共用欄位（Shared Field） |
| `sharedcolumn` | 共用欄（Shared Column） |
| `navigator` | 導覽器（Navigator） |
| `outline` | 大綱（Outline） |
| `imageresource` | 圖像資源（Image Resource） |
| `fileresource` | 檔案資源（File Resource） |

## 典型工作流程 {: #typical-workflows}

### 在資料庫之間移轉設計元素 {: #migrate-a-design-element-between-databases}

```bash
# 1. Export the element from the source database
curl -H "Authorization: Bearer $TOKEN" \
  "http://server:8880/api/dxl/form/OrderForm?nsfPath=source.nsf" \
  | jq -r .dxl > OrderForm.dxl

# 2. Import the element into the target database
curl -X PUT -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: text/xml" \
  --data-binary @OrderForm.dxl \
  "http://server:8880/api/dxl/form/OrderForm?nsfPath=target.nsf"
```

### 匯入前先驗證 {: #validate-before-importing}

```bash
# Validate first
curl -X POST -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"dxl\": $(jq -Rs . < export.dxl)}" \
  "http://server:8880/api/dxl/validate?nsfPath=target.nsf"

# If valid, kick off async import
curl -X POST -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"dxl\": $(jq -Rs . < export.dxl)}" \
  "http://server:8880/api/dxl/import?nsfPath=target.nsf"
```

### 以混合模式複製後更新大綱的視圖目標 {: #update-outline-view-targets-after-a-hybrid-mode-copy}

從參考資料庫複製大綱時，目標資料庫中的視圖名稱可能不同。請使用 entries API 讀取並改寫這些項目，不必動到 DXL。

```bash
# 1. Read the current entries
curl -H "Authorization: Bearer $TOKEN" \
  "http://server:8880/api/dxl/outline/MainOutline/entries?nsfPath=apps/myapp.nsf" \
  > entries.json

# 2. Edit entries.json (update target names, reorder, add children, etc.)

# 3. Write the modified entries back
curl -X PUT -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  --data-binary @entries.json \
  "http://server:8880/api/dxl/outline/MainOutline/entries?nsfPath=apps/myapp.nsf"
```

### 在資料庫之間移轉 About 文件 {: #migrate-the-about-document-between-databases}

```bash
# 1. Export the About document from the source database
curl -H "Authorization: Bearer $TOKEN" \
  "http://server:8880/api/dxl/helpdoc/about?nsfPath=source.nsf" \
  | jq -r .dxl > about.dxl

# 2. Import the About document into the target database
curl -X PUT -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: text/xml" \
  --data-binary @about.dxl \
  "http://server:8880/api/dxl/helpdoc/about?nsfPath=target.nsf"
```

### 在資料庫之間複製資料庫圖示 note {: #copy-the-database-icon-note-between-databases}

如果資料庫的工作區圖示不見了（例如圖示在 Domino Designer 中看得到，但在 Notes 工作區中卻沒有），可能是該資料庫的圖示 note 遺失或無效。請從工作區圖示正常的資料庫複製圖示 note 來還原。

```bash
# 1. Export the icon note from the source database
curl -H "Authorization: Bearer $TOKEN" \
  "http://server:8880/api/dxl/dbicon?nsfPath=nifty50/n50-base.nsf" \
  | jq -r .dxl > dbicon.dxl

# 2. Import the icon note into the target database
curl -X PUT -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: text/xml" \
  --data-binary @dbicon.dxl \
  "http://server:8880/api/dxl/dbicon?nsfPath=nifty50/n50-risk.nsf"
```

### 設定資料庫在開啟時載入框架集 {: #set-a-database-to-open-a-frameset-on-launch}

```bash
curl -X PUT -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"notes": {"whenOpened": "openframeset", "framesetName": "MainFrameset"}}' \
  "http://server:8880/api/dxl/database?nsfPath=apps/myapp.nsf"
```

## 錯誤參考 {: #error-reference}

| HTTP 狀態 | 意義 |
| --- | --- |
| 400 | 錯誤的請求&mdash;缺少必要參數、值無效，或 DXL 格式錯誤 |
| 401 | 缺少 JWT 權杖或權杖無效 |
| 403 | 此操作的 ACL 存取權限不足 |
| 404 | 找不到資源&mdash;所請求的設計元素、框架集或匯入工作不存在 |
| 500 | 內部伺服器錯誤&mdash;請檢查 Domino KEEP 記錄 |

所有錯誤回應都會包含 JSON 本文，其中的 `message` 欄位會說明問題所在。

## 代理程式 DXL 參考 {: #agent-dxl-reference}

本節列出代理程式 DXL 元素與屬性的所有有效值，資料直接取自 Domino 14.5 DXL schema（`domino_14_5.dtd`）。

### `<agent>` 屬性 {: #agent-attributes}

| 屬性 | 類型 | 預設值 | 說明 |
| --- | --- | --- | --- |
| `name` | string | — | 代理程式名稱（必要） |
| `alias` | string | — | 別名 |
| `comment` | string | — | 在 Designer 中顯示的描述 |
| `enabled` | boolean | `true` | 代理程式是否已啟用 |
| `restrictions` | 請參閱[詳細資訊](#restrictions-values) | `restricted` | 安全限制層級 |
| `runaswebuser` | boolean | `false` | 以有效的 Web 使用者身分執行 |
| `runonbehalfof` | string | — | 代表此使用者名稱執行 |
| `activatable` | boolean | — | 用於排程代理程式：可切換啟用／停用 |
| `showinsearch` | boolean | `false` | 在搜尋列中顯示代理程式的搜尋 |
| `clientbackgroundthread` | boolean | `false` | 在用戶端的背景執行緒中執行 |
| `allowremotedebugging` | boolean | `false` | 允許遠端除錯器附加 |
| `storehighlights` | boolean | `false` | 儲存搜尋醒目提示 |
| `formulatype` | 請參閱[詳細資訊](#formulatype-values) | `modifydocs` | 用於公式代理程式：公式的運作方式 |
| `profile` | boolean | `false` | 每次執行時剖析代理程式的執行情形 |

#### `restrictions` 值 {: #restrictions-values}

| 值 | 說明 |
| :--- | :--- |
| `restricted` | 僅限受限制的操作 |
| `unrestricted` | 允許不受限制的操作 |
| `fulladminunrestricted` | 完整管理員不受限制（需要伺服器信任） |

#### `formulatype` 值 {: #formulatype-values}

僅適用於公式代理程式。

| 值 | 說明 |
| :--- | :--- |
| `modifydocs` | 公式會修改文件 |
| `createdocs` | 公式會建立新文件 |
| `selectdocs` | 公式會選取文件 |

### `<trigger>` 元素 {: #trigger-element}

這是**必要**元素，用來指定觸發代理程式的事件或機制。

```xml
<trigger type='actionsmenu'/>
```

對於排程代理程式，`<trigger>` 元素會包含一個 `<schedule>` 子元素。

**`type` 值**

| 值 | 說明 |
| :--- | :--- |
| `actionsmenu` | 從 Actions 選單手動執行 |
| `agentlist` | 從代理程式清單手動執行 |
| `beforenewmail` | 新郵件送達之前 |
| `afternewmail` | 新郵件送達之後 |
| `docupdate` | 文件建立或修改時 |
| `docpaste` | 文件貼上時 |
| `scheduled` | 依指定的排程（需要 `<schedule>` 子元素） |
| `serverstart` | Domino 伺服器啟動時 |

### `<schedule>` 元素 {: #schedule-element}

當 `trigger type='scheduled'` 時，這是必要元素。此元素是 `<trigger>` 的子元素。

```xml
<trigger type='scheduled'>
  <schedule type='daily' runlocation='any' onweekends='false'>
    <starttime><datetime>T090000,00</datetime></starttime>
    <endtime><datetime>T170000,00</datetime></endtime>
  </schedule>
</trigger>
```

**`<schedule>` 的選用子元素：**

- `<starttime>`
- `<endtime>`
- `<startdate>`
- `<enddate>`

每個選用子元素都包含一個 `<datetime>` 元素。

#### `<schedule>` 屬性 {: #schedule-attributes}

| 屬性 | 類型 | 預設值 | 說明 |
| :--- | :--- | :--- | :--- |
| `type` | 請參閱[詳細資訊](#type-values) | — | 排程頻率（必要） |
| `runlocation` | 請參閱[詳細資訊](#runlocation-values) | — | 代理程式的執行位置 |
| `runserver` | string | — | `runlocation='specific'` 時的伺服器名稱 |
| `hours` | integer | — | 每次執行之間間隔的小時數（搭配 `type='byminutes'` 使用） |
| `minutes` | integer | — | 每次執行之間間隔的分鐘數（搭配 `type='byminutes'` 使用） |
| `onweekends` | boolean | `true` | 允許在週末執行 |
| `dayofweek` | 請參閱[詳細資訊](#runlocation-values) | — | `type='weekly'` 時為必要 |
| `dateinmonth` | integer | — | 每月的第幾天（1–31）；`type='monthly'` 時為必要 |

#### `type` 值 {: #type-values}

| 值 | 說明 |
| :--- | :--- |
| `automatic` | 由觸發條件隱含的排程，例如 `docupdate` |
| `byminutes` | 一天執行多次；使用 `hours` 和／或 `minutes` 屬性 |
| `daily` | 每天一次 |
| `weekly` | 每週一次；需要 `dayofweek` 屬性 |
| `monthly` | 每月一次；需要 `dateinmonth` 屬性 |
| `never` | 停用排程 |

#### `runlocation` 值 {: #runlocation-values}

| 值 | 說明 |
| :--- | :--- |
| `any` | 任何伺服器 |
| `choose` | 由使用者在啟用代理程式時選擇 |
| `specific` | `runserver` 屬性中指名的特定伺服器 |
| `local` | *（自 ND 8.52 起已淘汰）*本機工作站 |
| `server` | *（自 ND 8.52 起已淘汰）*某一台伺服器 |

#### `dayofweek` 值 {: #dayofweek-values}

- `sunday`
- `monday`
- `tuesday`
- `wednesday`
- `thursday`
- `friday`
- `saturday`

### `<documentset>` 元素 {: #documentset-element}

這是**選用**元素，用來指定代理程式要處理哪些文件。若代理程式的文件集已由 `<trigger>` 元素的 `type` 屬性（`beforenewmail`、`afternewmail` 和 `serverstart`）隱含決定，請省略此元素。

```xml
<documentset type='all'/>
```

**`type` 值**

| 值 | 說明 |
| :--- | :--- |
| `modified` | 所有新增及修改過的文件 |
| `unreadinview` | 視圖中所有未讀的文件 |
| `allinview` | 視圖中的所有文件 |
| `selected` | 選取的文件 |
| `runonce` | 執行一次（目前文件） |
| `all` | 資料庫中的所有文件 |
| `implicit` | 由觸發條件隱含的文件集（`docpaste` 必須使用；不適用於手動觸發） |

### `<code>` 元素 {: #code-elements}

代理程式的原始碼放在一個或多個 `<code>` 元素中。每個 `<code>` 元素都有 `event` 屬性，用來指定它代表哪個區段。

=== "LotusScript 事件"

    | 事件 | 說明 |
    |:---|:---|
    | `options` | `Option Public`／`Option Declare` 區段 |
    | `declarations` | 模組層級的變數宣告 |
    | `initialize` | `Sub Initialize`：主要進入點 |
    | `terminate` | `Sub Terminate`：結束時的清理作業 |

=== "Java 事件"

    `action`

LotusScript 內容放在 `<lotusscript>` 子元素中，Java 內容則放在 `<javaproject>` 子元素中。

```xml
<code event='options'><lotusscript>Option Public
Option Declare
</lotusscript></code>
<code event='initialize'><lotusscript>Sub Initialize
    MsgBox "Hello World"
End Sub</lotusscript></code>
```

### 建立用的最小 payload {: #minimal-create-payloads}

下列範例顯示建立代理程式所需的最小 payload，只包含必要元素，省略了選用的中繼資料。

=== "LotusScript 代理程式"

    手動執行：

    ```xml
    <agent xmlns='http://www.lotus.com/dxl' name='MyAgent'>
      <trigger type='actionsmenu'/>
      <documentset type='runonce'/>
      <code event='initialize'><lotusscript>Sub Initialize
        MsgBox "Hello World"
    End Sub</lotusscript></code>
    </agent>
    ```
=== "Java 代理程式"

    手動執行：

    ```xml
    <agent xmlns='http://www.lotus.com/dxl' name='MyJavaAgent'>
      <trigger type='actionsmenu'/>
      <documentset type='runonce'/>
      <code event='action'><javaproject class='JavaAgent.class'>
        <java name='JavaAgent.java'>import lotus.domino.*;

    public class JavaAgent extends AgentBase {
        public void NotesMain() {
            try {
                System.out.println("Hello World");
            } catch(Exception e) {
                e.printStackTrace();
            }
        }
    }</java>
      </javaproject></code>
    </agent>
    ```
=== "公式代理程式"

    手動執行：

    ```xml
    <agent xmlns='http://www.lotus.com/dxl' name='MyFormulaAgent'>
      <trigger type='actionsmenu'/>
      <documentset type='runonce'/>
      <code event='action'>
        <simpleaction action='runformula'><formula>@Prompt([Ok]; "Hello World Prompt"; "Hello World!")</formula></simpleaction>
      </code>
    </agent>
    ```
=== "排程代理程式"

    每天在任何伺服器上執行：

    ```xml
    <agent xmlns='http://www.lotus.com/dxl' name='MyScheduledAgent' enabled='true'>
      <trigger type='scheduled'>
        <schedule type='daily' runlocation='any' onweekends='false'>
          <starttime><datetime>T020000,00</datetime></starttime>
          <endtime><datetime>T030000,00</datetime></endtime>
        </schedule>
      </trigger>
      <documentset type='all'/>
      <code event='initialize'><lotusscript>Sub Initialize
        ' Agent logic here
    End Sub</lotusscript></code>
    </agent>
    ```

## 其他資訊 {: #additional-information}

### Java 代理程式 {: #java-agents}

- `code event` 必須是 `action`。請勿使用 `initialize`，那是 LotusScript 代理程式使用的值。
- `javaproject class` 指向編譯後的進入點；對標準代理程式而言，一律是 `JavaAgent.class`。
- 匯出的 DXL 中出現的 `codepath` 屬性是 Domino Designer 的中繼資料，匯入時應省略。
- 匯出的 DXL 中的 `$JavaCompilerSource` 和 `$JavaCompilerTarget` 項目是 Domino Designer 產生的，應予以省略。Domino 會在編譯時設定這些項目。
- 原始碼以 `<java name='JavaAgent.java'>` 子元素的形式內嵌。請確認類別名稱與檔案名稱一致。

### 公式代理程式 {: #formula-agents}

- `code event` 必須是 `action`，與 Java 代理程式相同。
- 公式放在 `<simpleaction action='runformula'><formula>...</formula></simpleaction>` 內，不應再用 `<lotusscript>` 或 `<javaproject>` 包裝。
- 沒有編譯步驟。公式代理程式在匯入後即可立即運作，不會有伺服器端的問題。
- 從 Domino Designer 匯出的 DXL 中看到的 `SELECT @All` 子句是文件選取公式。使用 `<documentset type='runonce'/>` 時可以省略。

### DXL 格式 {: #dxl-format}

- **請勿包含 XML 宣告。** Domino DXL 匯入器的 XML 剖析器對 `<?xml version='1.0' ...?>` 可以出現的位置要求很嚴格。程式在匯入前會把您的元素片段包進 `<database>` 元素中，此時 payload 中的 XML 宣告就會落在根元素*內部*。這是不合法的 XML，會立即導致致命的剖析錯誤：

  ```text
  Fatal Error: No processing instruction starts with 'xml'
  ```

  這適用於**所有接受 DXL 的端點**，例如 `PUT /{type}/{name}`、`POST /import` 和 `POST /validate`。直接完全省略宣告即可，這裡從來都不需要它。
- **請勿包含 DOCTYPE 宣告。** 原因與 XML 宣告相同，匯入器會拒絕它。
- 從 `GET /{type}/{name}` 和 `GET /export` 匯出的 DXL 不包含這兩種宣告，因此可以安全地將匯出的 DXL 往返使用。
- 根元素上必須有 Lotus DXL 命名空間宣告：`xmlns='http://www.lotus.com/dxl'`。
- 使用 `PUT /{type}/{name}` 時，只需提供元素片段（例如 `<form ...>`），不要提供完整的 `<database>` 包裝。
- 使用 `POST /import` 和 `POST /validate` 時，DXL **必須**包在 `<database>...</database>` 中。
- 匯入器與驗證器接受開頭的 UTF-8 BOM，並會將其移除。這是為了處理由 Windows PowerShell `Out-File` 等工具產生的檔案。

## 已知限制 {: #known-limitations}

### 匯入時的 Java 編譯 {: #java-compilation-on-import}

使用 `PUT /{type}/{name}` 建立 Java 代理程式時，Domino 會嘗試立即編譯 Java 原始碼。在某些伺服器設定下，編譯可能會因萬用字元 `classpath` 問題而無聲無息地失敗：`libs/*` 會被原封不動地傳給 `javac`，而沒有經過 shell 展開。

如果編譯失敗，代理程式 note 仍會被建立並正確簽署，但只包含原始碼，沒有編譯後的位元組碼，因此無法執行。匯入回應會包含類似下列的警告：

```text
Java compile errors: error: illegal argument for --class-path: Illegal char <*>
```

因應方式是在匯入後於 Domino Designer 中開啟該代理程式，這會在 Domino Designer 環境中觸發重新編譯，而該環境能正確處理 `classpath`。

!!! note

    LotusScript 代理程式不受此問題影響。

### 動作按鈕標題中的 & 符號 {: #ampersand-in-action-button-titles}

Domino C API 的 DxlImporter 會無聲無息地捨棄 `title` 屬性中含有 `&amp;`（`&` 的 XML 實體）的 `<action>` 元素。例如，標題為 `Save & Close` 的按鈕在合法 XML 中編碼為 `<action title='Save &amp; Close'>`，但 DxlImporter 會在匯入時捨棄整個元素，不會引發任何錯誤，也不會寫入任何記錄項目。

此問題源自 Notes C API，而不是 DXL 規格或此擴充功能。為了避免匯入失敗，DXL-EXT 會在將 DXL 傳給匯入器之前，自動清理受影響的動作按鈕標題。例如，含有 `&amp;` 的標題會改寫為使用 `and`（`Save & Close` 會變成 `Save and Close`）。

當 DXL-EXT 做了這項變更時，匯入回應會包含一個 `"sanitized"` 陣列，列出每個被修改的值：

```json
"sanitized": [
  { "type": "actionTitleSanitized", "original": "Save & Close", "replaced": "Save and Close" }
]
```

這適用於 `PUT /{type}/{name}`（同步：位於回應本文中）和 `POST /import`（非同步：位於輪詢時的工作狀態中）。如果您的動作標題必須避免出現 `and` 這個字，請在提交 DXL 之前先將其重新命名。
