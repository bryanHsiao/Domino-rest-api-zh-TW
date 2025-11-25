# 範例 4:傳出 MIME 內容為 HTML

假設您想以 HTML 格式擷取以下 MIME 內容:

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

然後將 `richTextAs` 查詢參數的值設定為 `html`,並擷取包含它的文件。

您應該會在 `richtext` 欄位回應中獲得以下內容:

```json
{
  "type": "text/html",
  "encoding": "PLAIN",
  "content": "<pre>this is the plain text\\r\\n</pre>\\r\\n<p>\\r\\n<table border=\\\"1\\\" cellspacing=\\\"2\\\" cellpadding=\\\"4\\\">\\r\\n<tr valign=\\\"middle\\\"><td><a href=\\\"/Demo.nsf/0/e2dc5306e0c6fc2400258b1d003accff/Body/M2/test.txt?OpenElement\\\"><img hspace=\\\"4\\\" align=\\\"middle\\\" src=\\\"/icons/medoc.gif\\\" border=\\\"0\\\" alt=\\\"Document Icon\\\" />test.txt</a></td><td><B>Type: </B>text/plain<br />\\r\\n<B>Name: </B>test.txt</td></tr>\\r\\n</table>\\r\\n</p>\\r\\n"
}
```

!!!note
    由於儲存的 multipart MIME 中沒有 `text/html` 部分,也沒有可備援的 `text/markdown` 部分,因此會返回所有 MIME 部分的 HTML 轉換。
