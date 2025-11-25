# 範例:傳出 Rich Text 內容為 Markdown

假設您想以 Markdown 格式擷取以下 Rich Text 內容:

![範例 Rich Text 內容](../../../../assets/images/ExampleRichtextContent.png)

將 `richTextAs` 查詢參數的值設定為 `markdown`,然後擷取包含它的文件。

您應該會在 `richtext` 欄位回應中獲得以下內容:

```json
{
  "type": "text/markdown",
  "encoding": "PLAIN",
  "content": "I AM OVERWRITING THIS!  \\nCan't do anything about it :P  \\nYou have no power here...\\n"
}
```
