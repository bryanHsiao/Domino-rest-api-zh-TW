# 範例 5:傳出 MIME 內容為純文字

假設您想以純文字格式擷取以下 MIME 內容:

```text
MIME-Version: 1.0
Content-Type: multipart/mixed;
        boundary="XXXXboundary text"

This is a multipart message in MIME format.

--XXXXboundary text
Content-Type: application/json;
Content-Disposition: attachment;
        filename="demo1.json"

{"key1":"value1","key2":"value2","key3":"value3"}

--XXXXboundary text
Content-Type: application/json;
Content-Disposition: attachment;
        filename="demo2.json"

{"key1":"value1","key2":"value2","key3":"value3"}
--XXXXboundary text--
```

將 `richTextAs` 查詢參數的值設定為 `plain`,然後擷取包含它的文件。

您應該會在 `richtext` 欄位回應中獲得以下內容:

```json
{
  "type": "text/plain",
  "encoding": "PLAIN",
  "content": "demo1.json Type: application/json Name: demo1.json demo2.json Type: application/json Name: demo2.json"
}
```

!!!note
    由於儲存的 multipart MIME 中沒有 `text/html` 部分,也沒有可備援的 `text/html` 和 `text/markdown` 部分,因此會傳回所有 MIME 部分的純文字轉換。
