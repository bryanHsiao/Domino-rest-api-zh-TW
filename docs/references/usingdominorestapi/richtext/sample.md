# Rich Text

## 傳入

| 提交             | 開關        | 儲存                                                                  | ?   |
| --------------------- | ------------- | ----------------------------------------------------------------------- | --- |
| multipart/mixed       | -             | multipart/mixed                                                         |
| multipart/alternative | -             | multipart/alternative                                                   |
| text/plain            | -             | text/plain                                                              | ?   |
| text/html             | -             | text/html                                                               |
| text/html             | [plain]       | multipart/alternative<br />text/html<br />text/plain                    |
| text/markdown         | -             | text/markdown                                                           |
| text/markdown         | [html]        | multipart/alternative<br />text/html<br />text/markdown                 |
| text/markdown         | [plain]       | multipart/alternative<br />text/plain<br />text/markdown                |
| text/markdown         | [html, plain] | multipart/alternative<br />text/html<br />text/markdown<br />text/plain |

## 擷取

| 內容  | RichTextAs= | 結果          | 方式                                                                             |
| -------- | ----------- | --------------- | ------------------------------------------------------------------------------- |
| Rich Text | mime        | multipart/mixed | 1:1                                                                             |
| Rich Text | html        | text/html       | toMime                                                                          |
| Rich Text | plain       | text/plain      | extractText 呼叫                                                                |
| Rich Text | markdown    | text/markdown   | toMime -> MD 轉換                                                         |
| mime     | mime        | multipart/mixed | 1:1                                                                             |
| mime     | html        | text/html       | 擷取 text/html,備援 text/markdown -> flexmark                           |
| mime     | plain       | text/plain      | 擷取 text/plain,備援 text/html -> JSoup 備援擷取 md -> Flexmark |
| mime     | markdown    | text/markdown   | 擷取 text/markdown 備援 text/html -> flexmark                            |
