# 範例:傳出 Rich Text 內容為純文字

假設您想以純文字格式擷取以下 Rich Text 內容:

![範例 Rich Text 內容](../../../../assets/images/ExampleRichtextContent.png)

將 `richTextAs` 查詢參數的值設定為 `plain`,然後擷取包含它的文件。

您應該會在 `richtext` 欄位回應中獲得以下內容:

```json
{
  "type": "text/plain",
  "encoding": "PLAIN",
  "content": "I AM OVERWRITING THIS!Can't do anything about it :P\\n\\nYou have no power here..."
}
```
