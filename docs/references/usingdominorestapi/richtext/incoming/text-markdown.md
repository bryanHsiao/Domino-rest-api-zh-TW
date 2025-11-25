# 範例:傳入 text/markdown

假設您想在 `richtext` 欄位中儲存以下 `text/markdown` 內容:

```text
**this is the body text**
```

您將其用作以下 Rich Text JSON 中的 `content`:

```json
{
  "type": "text/markdown",
  "encoding": "PLAIN",
  "content": "**this is the body text**"
}
```

這會儲存 `text/markdown` MIME:

```text
MIME-Version: 1.0
Content-Type: text/markdown

**this is the body text**
```
