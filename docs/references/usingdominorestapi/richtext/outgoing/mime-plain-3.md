# 範例 3:傳出 MIME 內容為純文字

假設我們想以純文字格式擷取以下 MIME 內容:

```text
MIME-Version: 1.0
Content-Type: multipart/mixed;
        boundary="XXXXboundary text"

This is a multipart message in MIME format.

--XXXXboundary text
Content-Type: text/html

<b>this is the html text</b>

--XXXXboundary text
Content-Type: text/markdown

**this is the markdown text**

--XXXXboundary text
Content-Type: text/plain;
Content-Disposition: attachment;
        filename="test.txt"

this is the attachment text

--XXXXboundary text--
```

將 `richTextAs` 查詢參數的值設定為 `plain`,然後擷取包含它的文件。

您應該會在 `richtext` 欄位回應中獲得以下內容:

```json
{
  "type": "text/plain",
  "encoding": "PLAIN",
  "content": "this is the html text"
}
```

!!!note
    由於儲存的 multipart MIME 中沒有 `text/plain` 部分,因此會備援尋找 `text/html` 部分,將其轉換為純文字,然後將其作為回應返回。
