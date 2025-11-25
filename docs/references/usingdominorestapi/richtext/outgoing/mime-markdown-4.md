# 範例 4:傳出 MIME 內容為 Markdown

假設您想以 Markdown 格式擷取以下 MIME 內容:

```text
MIME-Version: 1.0
Content-Type: multipart/mixed;
        boundary="XXXXboundary text"

This is a multipart message in MIME format.

--XXXXboundary text
Content-Type: text/plain

this is the plain text

--XXXXboundary text
Content-Type: text/plain;
Content-Disposition: attachment;
        filename="test.txt"

this is the attachment text

--XXXXboundary text--
```

將 `richTextAs` 查詢參數的值設定為 `markdown`,然後擷取包含它的文件。

您應該會在 `richtext` 欄位回應中獲得以下內容:

```json
{
  "type": "text/markdown",
  "encoding": "PLAIN",
  "content": "```\\nthis is the plain text\\r\\n```\\n\\n\\n|-------------------------------------------------------------------------------------------------------------------------|----------------------------------------|\\n| [![Document Icon](/icons/medoc.gif)test.txt](/Demo.nsf/0/2d7369e981bf1c8400258b1d003e1a01/Body/M2/test.txt?OpenElement) | **Type:** text/plain **Name:**test.txt |\\n\\n<br />\\n\\n"
}
```

!!!note
    由於儲存的 multipart MIME 中沒有 `text/markdown` 部分,也沒有可備援的 `text/html` 部分,因此會返回所有 MIME 部分的 Markdown 轉換。
