# 範例 1:傳出 MIME 內容為 MIME

假設您想以 MIME 格式擷取以下 MIME 內容:

```text
MIME-Version: 1.0
Content-Type: multipart/mixed;
        boundary="XXXXboundary text"

This is a multipart message in MIME format.

--XXXXboundary text
Content-Type: text/plain

this is the body text

--XXXXboundary text
Content-Type: text/plain;
Content-Disposition: attachment;
        filename="test.txt"

this is the attachment text

--XXXXboundary text--
```

然後將 `richTextAs` 查詢參數的值設定為 `mime`,或將其留空(因為預設為 `mime`),然後擷取包含它的文件。

您應該會在 `richtext` 欄位回應中獲得一個 `multipart/mixed` MIME,其 `content` 以 `BASE64` 編碼。解碼後應產生以下內容:

```text
MIME-Version: 1.0
Content-Type: multipart/mixed;
        boundary="XXXXboundary text"

This is a multipart message in MIME format.

--XXXXboundary text
Content-Type: text/plain

this is the body text

--XXXXboundary text
Content-Type: text/plain;
Content-Disposition: attachment;
        filename="test.txt"

this is the attachment text

--XXXXboundary text--
```
