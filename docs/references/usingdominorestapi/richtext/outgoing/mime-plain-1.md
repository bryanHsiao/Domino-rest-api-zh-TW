# 範例 1:傳出 MIME 內容為純文字

假設您想以純文字格式擷取以下 MIME 內容:

```text
MIME-Version: 1.0
Content-Type: text/plain

this is the body text
```

將 `richTextAs` 查詢參數的值設定為 `plain`,然後擷取包含它的文件。

您應該會在 `richtext` 欄位回應中獲得以下內容:

```json
{
  "type": "text/plain",
  "encoding": "PLAIN",
  "content": "this is the body text"
}
```
