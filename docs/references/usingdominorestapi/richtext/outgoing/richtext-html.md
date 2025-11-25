# 範例:傳出 Rich Text 內容為 HTML

假設您想以 HTML 格式擷取以下 Rich Text 內容:

![範例 Rich Text 內容](../../../../assets/images/ExampleRichtextContent.png)

將 `richTextAs` 查詢參數的值設定為 `html`,然後擷取包含它的文件。

您應該會在 `richtext` 欄位回應中獲得以下內容:

```json
{
  "type": "text/html",
  "encoding": "PLAIN",
  "content": "<span style=\"font-family: monospace ; font-size: 10pt ; font-weight: bold ; color: #000000 ; \">I</span><span style=\"font-family: monospace ; font-size: 10pt ; font-weight: bold ; color: #000000 ; \">&nbsp;</span><span style=\"font-family: monospace ; font-size: 10pt ; font-weight: bold ; color: #000000 ; \">AM OVERWRITING THIS!</span><br />\\r\\n<span style=\"font-family: monospace ; font-size: 10pt ; font-style: italic ; color: #FF0000 ; \">Can't do anything about it :P</span><br />\\r\\n<span style=\"font-family: monospace ; font-size: 10pt ; text-decoration: underline ; \">You have no power here...</span>"
}
```
