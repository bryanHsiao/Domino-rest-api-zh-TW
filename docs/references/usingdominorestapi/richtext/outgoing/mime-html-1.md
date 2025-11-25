# 範例 1:傳出 MIME 內容為 HTML

假設您想以 HTML 格式擷取以下 MIME 內容:

```text
MIME-Version: 1.0
Content-Type: text/html

<b>this is the body text</b>
```

將 `richTextAs` 查詢參數的值設定為 `html`,然後擷取包含它的文件。

您應該會在 `richtext` 欄位回應中獲得以下內容:

```json
{
  "type": "text/html",
  "encoding": "PLAIN",
  "content": "<b>this is the body text</b>"
}
```
