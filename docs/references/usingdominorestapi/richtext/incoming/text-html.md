# 範例:傳入 text/html

假設您想在 `richtext` 欄位中儲存以下 `text/html` 內容:

```text
<b>this is the body text</b>
```

您將其用作以下 Rich Text JSON 中的 `content`:

```json
{
  "type": "text/html",
  "encoding": "PLAIN",
  "content": "<b>this is the body text</b>"
}
```

這會儲存 `text/html` MIME:

```text
MIME-Version: 1.0
Content-Type: text/html

<b>this is the body text</b>
```
