# 範例 2:傳出 MIME 內容為純文字

假設您想以純文字格式擷取以下 MIME 內容:

```text
MIME-Version: 1.0
Content-Type: multipart/alternative; 
  boundary="XXXXboundary text"
--XXXXboundary text
Content-Type: text/markdown

**this is the markdown text**
--XXXXboundary text
Content-Type: text/html

<p><strong>this is the html text</strong></p>

--XXXXboundary text
Content-Type: text/plain

this is the plain text
--XXXXboundary text--
```

將 `richTextAs` 查詢參數的值設定為 `plain`,然後擷取包含它的文件。

您應該會在 `richtext` 欄位回應中獲得以下內容:

```json
{
  "type": "text/plain",
  "encoding": "PLAIN",
  "content": "this is the plain text"
}
```

!!!note
    由於儲存的 multipart MIME 中有 `text/plain` 部分,因此會取得該部分並將其作為回應傳回。
