# 範例:傳入 text/html + plain

假設您想在 `richtext` 欄位中儲存以下 `text/html` 內容:

```text
<b>this is the body text</b>
```

此外,假設您還想建立 `text/html` 內容的 `plain` 替代版本。然後您使用以下 Rich Text JSON:

```json
{
  "type": "text/html",
  "encoding": "PLAIN",
  "content": "<b>this is the body text</b>",
  "createAdditional": "plain"
}
```

這會儲存 `multipart/alternative` MIME:

```text
MIME-Version: 1.0
Content-Type: multipart/alternative; 
  boundary="XXXXboundary text"
--XXXXboundary text
Content-Type: text/html

<b>this is the body text</b>
--XXXXboundary text
Content-Type: text/plain

this is the body text
--XXXXboundary text--
```
