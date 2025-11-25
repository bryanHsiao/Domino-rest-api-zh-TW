# 範例:傳入 text/plain

假設您想在 `richtext` 欄位中儲存以下 `text/plain` 內容:

```text
this is the body text
```

您將其用作以下 Rich Text JSON 中的 `content`:

```json
{
  "type": "text/plain",
  "encoding": "PLAIN",
  "content": "this is the body text"
}
```

這會儲存 `text/plain` MIME:

```text
MIME-Version: 1.0
Content-Type: text/plain

this is the body text
```
