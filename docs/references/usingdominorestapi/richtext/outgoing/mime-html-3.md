# 範例 3:傳出 MIME 內容為 HTML

假設您想以 HTML 格式擷取以下 MIME 內容:

```text
MIME-Version: 1.0
Content-Type: multipart/mixed;
        boundary="XXXXboundary text"

This is a multipart message in MIME format.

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

然後將 `richTextAs` 查詢參數的值設定為 `html`,並擷取包含它的文件。

您應該會在 `richtext` 欄位回應中獲得以下內容:

```json
{
  "type": "text/html",
  "encoding": "PLAIN",
  "content": "<p><strong>this is the markdown text</strong></p>\\n"
}
```

!!!note
    由於儲存的 multipart MIME 中沒有 `text/html` 部分,因此會備援尋找 `text/markdown` 部分,將其轉換為 HTML,然後將其作為回應返回。
