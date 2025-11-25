# The Barbican

> _[barbican](https://en.wikipedia.org/wiki/Barbican)(來自古法語:barbacane)是一個防禦工事的前哨或閘道,例如城市或城堡的外部防禦,或位於閘門或橋樑上用於防禦目的的任何塔樓。_

Domino REST API 中的 Barbican 決定給定使用者可以從文件讀取或寫入什麼。適用以下限制:

- 只有當文件具有在 `keepconfig` 中配置為允許存取的 `Form` 項目時,才能讀取文件。
- 只能建立、讀取或更新已配置的欄位。
- _例外_:如果在 `keepconfig` 中未配置任何欄位,則無法存取表單上的任何欄位。作為最佳實踐,定義欄位以構成此模式下文件的架構。如果未設定欄位,則會在控制台記錄警告。在寫入存取時,這確保不會提交意外欄位。
- 只有當文件中的項目與表單上的欄位或 `keepconfig` 中配置的欄位相符時,才能存取該項目。

![Field Access in Barbican](../../assets/images/Barbican-filter.png)

Barbican 充當 Domino REST API 的架構定義。

## 讀取文件

![Reading documents in Barbican](../../assets/images/Barbican-read.png){: .scale-img-eighty-percent }

## 更新文件

![Updating documents in Barbican](../../assets/images/Barbican-write.png){: .scale-img-eighty-percent }

## 建立文件

![Creating documents in Barbican](../../assets/images/Barbican-create.png){: .scale-img-eighty-percent }

## 表單模式

表單模式用於管理對文件的存取。Domino REST API 僅允許存取具有 `Form` 項目的文件。Form 項目的內容決定用於決定存取的表單定義。

當未配置表單時,具有該表單項目的文件無法透過 Domino REST API 存取。表單配置具有一個或多個**表單模式**來決定存取。

![Form configuration with modes](../../assets/images/Formconfiguration.png)

每個模式在 JSON 中指定為一系列標誌和公式,用於決定存取。目前我們使用 [`@Formula` 語言](https://help.hcltechsw.com/dom_designer/12.0.0/basic/H_NOTES_FORMULA_LANGUAGE.html),但我們可能會在未來擴展選項。

使用配置而不是單個應用程式中的程式碼,將保持完整性轉移到 Domino 伺服器,這是推出單頁 WebApp 或行動應用程式的重要步驟,而無需擴展應用程式伺服器基礎設施

![Form configuration with modes](../../assets/images/formmode.png)

| 項目                | 範例值                                                        | 說明                                                                                            |
| ------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| modeName            | default                                                             | 第一個模式始終稱為 `default`。在使用該表單建立新文件時使用       |
| computeWithForm     | false                                                               | 載入/儲存文件時是否應執行表單公式。主要用於現有表單邏輯 |
| strictInput         | true                                                                | 表單中指定的資料類型必須與提交的資料類型相符(載入時不檢查)                    |
| allowAnyField       | false                                                               | 繞過欄位列表(公式仍然適用 - WIP)                                                         |
| onLoad              |                                                                     | 在 Note 轉換為 JSON 之前執行的公式                                                |
| onSave              | @SetField(\"Status\";\"Submitted\")                                 | 在 JSON 轉換為 Note 之後、儲存執行之前執行的公式                   |
| readAccessFields    | [ \"Approver\", \"Subject\", \"Requestor\", \"DueDate\", \"Status\", \"Body\" ] | 如果文件中存在,則可讀取的欄位名稱陣列                                      |
| readAccessFormula   | @IsMember(\"[RaiseRequest]\"; @UserNamesList)                       | 用於確定此讀取**模式**是否可用於當前文件和使用者的公式              |
| writeAccessFields   | [ \"Approver\", \"Subject\", \"Requestor\", \"DueDate\", \"Status\", \"Body\" ] | 可以更新的欄位名稱陣列 **注意**:它們區分大小寫,JSON 需要這樣    |
| writeAccessFormula  | Status==\"\"                                                          | 用於確定此**寫入**模式是否可用於當前文件和使用者的公式             |
| deleteAccessFormula | @False                                                              | 用於確定具有刪除存取權限的使用者是否可以刪除當前文件的公式           |
| validationRules     | 公式/訊息對的陣列                                      | 資料庫層級的驗證                                                                         |

## 驗證規則

驗證規則允許確保無論客戶端(其他應用程式、Web 應用程式、行動應用程式、curl)如何都強制執行業務規則。Domino REST API 使用 [`@Formula` 語言](https://help.hcltechsw.com/dom_designer/12.0.0/basic/H_NOTES_FORMULA_LANGUAGE.html)

| 欄位 | 範例                                                    | 目的                             |
| ------- | ---------------------------------------------------------- | ----------------------------------- |
| formula | @IsMember(status;\"Submitted\":\"Approved\":\"Rejected\")  | 具有 true/false 結果的 `@Formula` |
|         | DueDate < @Today                                           |
| message | Status must be either 'Submitted','Approved' or 'Rejected' | 要返回的靜態訊息       |
|         | You can't backdate requests                                |

## 範例

讓我們舉一個批准工作流程的簡單範例,其中請求者提交費用報告以供批准,以更好地理解這一點。

請求者對費用報告的主題、正文和金額欄位具有讀取和寫入存取權限。請求者填寫詳細資訊,然後請求轉到批准者。批准者對同一表單的不同欄位具有不同的存取權限。批准者僅對主題、正文和金額欄位具有讀取存取權限,但對更新批准狀態具有讀取和寫入存取權限。現在,在同一場景中新增稽核員。稽核員僅對主題、正文、金額和批准狀態欄位具有讀取存取權限。但是,稽核員對填寫稽核狀態具有讀取和寫入存取權限,該狀態對請求者或批准者都是不可編輯的。

這種根據使用者的角色為不同使用者分配對文件的存取權限,可以使用表單模式輕鬆完成。可以透過 Project Domino REST API Admin GUI 管理表單模式。

## 進一步閱讀

查看有關 [Admin UI](../../references/usingwebui/index.md) 的頁面並瀏覽[教學](../../tutorial/index.md)。
