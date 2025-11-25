# 轉換表

以下是指定傳入 Rich Text 和傳出 Rich Text 如何轉換的表格。

!!!note
    此處顯示的所有傳入和傳出轉換都是預設流程。有關擴充 Rich Text 處理的說明,請參閱[擴充 Rich Text](../../../references/richtextension.md)。

## 傳入 Rich Text

傳入 Rich Text 是在請求主體中指定為 `richtext` 欄位值的 Rich Text JSON。

下表是提交類型及其支援的 `createAdditional` 開關以及其儲存方式的矩陣。

!!!note
    `createAdditional` 是 Rich Text JSON 中的可選屬性,您可以使用它來指定要從原始內容額外建立哪些**替代**類型。它會儲存一個 `multipart/alternative` MIME,其中包含原始內容類型和 `create additional` 屬性中指定的類型。目前,`createAdditional` 的可用值為 ***plain*** 和 ***html***。
    

| 提交類型              | createAdditional | 儲存為                                                               | 範例                                           |
|-----------------------|------------------|-------------------------------------------------------------------------|------------------------------------------------------|
| multipart/mixed       | -                | multipart/mixed                                                         | [範例](./incoming/multipart-mixed.md)          |
| multipart/alternative | -                | multipart/alternative                                                   | [範例](./incoming/multipart-alternative.md)    |
| text/plain            | -                | text/plain                                                              | [範例](./incoming/text-plain.md)               |
| text/html             | -                | text/html                                                               | [範例](./incoming/text-html.md)                |
| text/html             | plain            | - multipart/alternative<br>- text/html                                    | [範例](./incoming/text-html+plain.md)          |
| text/markdown         | -                | text/markdown                                                           | [範例](./incoming/text-markdown.md)            |
| text/markdown         | plain            | - multipart/alternative<br/>- text/markdown<br/>- text/plain                | [範例](./incoming/text-markdown+plain.md)      |
| text/markdown         | html             | - multipart/alternative<br>- text/markdown<br>- text/html                 | [範例](./incoming/text-markdown+html.md)       |
| text/markdown         | plain, html      | - multipart/alternative<br>- text/markdown<br>- text/plain<br>- text/html | [範例](./incoming/text-markdown+plain+html.md) |

!!!warning
    在 Notes 客戶端中更新 `richtext` 欄位可能會改變 Domino REST API 儲存在其中的內容。例如,如果使用 Notes 客戶端更新 `richtext` 欄位,儲存的 `multipart/alternative` 會被覆寫。

## 傳出 Rich Text

傳出 Rich Text 是 `richtext` 欄位的值在回應主體中的顯示方式。

下表顯示 `richtext` 欄位的內容、其不同的 `richTextAs` 值及其對應的結果。

| 內容  | richTextAs | 結果類型     | 備註                                                          | 範例                                                                                                                                                                                                             |
|----------|------------|-----------------|----------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
| Rich Text | mime       | multipart/mixed |                                                                | [範例](./outgoing/richtext-mime.md)                                                                                                                                                                              |
| Rich Text | html       | text/html       |                                                                | [範例](./outgoing/richtext-html.md)                                                                                                                                                                              |
| Rich Text | plain      | text/plain      |                                                                | [範例](./outgoing/richtext-plain.md)                                                                                                                                                                             |
| Rich Text | markdown   | text/markdown   |                                                                | [範例](./outgoing/richtext-markdown.md)                                                                                                                                                                          |
| MIME     | mime       | multipart/mixed |                                                                | [範例 1](./outgoing/mime-mime-1.md)<br>[範例 2](./outgoing/mime-mime-2.md)                                                                                                                                    |
| MIME     | html       | text/html       | 備援:<br/>- text/markdown &rarr; html                          | [範例 1](./outgoing/mime-html-1.md)<br>[範例 2](./outgoing/mime-html-2.md)<br>[範例 3](./outgoing/mime-html-3.md)<br>[範例 4](./outgoing/mime-html-4.md)                                                |
| MIME     | markdown   | text/markdown   | 備援:<br/>- text/html &rarr; markdown                          | [範例 1](./outgoing/mime-markdown-1.md)<br>[範例 2](./outgoing/mime-markdown-2.md)<br>[範例 3](./outgoing/mime-markdown-3.md)<br>[範例 4](./outgoing/mime-markdown-4.md)                                |
| MIME     | plain      | text/plain      | 備援:<br/>- text/html &rarr; plain<br>- text/markdown &rarr; plain | [範例 1](./outgoing/mime-plain-1.md)<br>[範例 2](./outgoing/mime-plain-2.md)<br>[範例 3](./outgoing/mime-plain-3.md)<br>[範例 4](./outgoing/mime-plain-4.md)<br>[範例 5](./outgoing/mime-plain-5.md) |
