# 範例:傳入 text/markdown + plain + html

假設您想在 `richtext` 欄位中儲存以下 `text/markdown` 內容:

```text
**this is the body text**
```

此外,假設您還想建立 `text/markdown` 內容的 `plain` 和 `html` 替代版本。然後您使用以下 Rich Text JSON:

```json
{
  "type": "text/markdown",
  "encoding": "PLAIN",
  "content": "**this is the body text**",
  "createAdditional": "plain,html"
}
```

!!!note
    `createAdditional` 的多個項目應以逗號分隔。

這會儲存 `multipart/alternative` MIME:

```text
MIME-Version: 1.0
Content-Type: multipart/alternative; 
  boundary="XXXXboundary text"
--XXXXboundary text
Content-Type: text/markdown

**this is the body text**
--XXXXboundary text
Content-Type: text/html

<p><strong>this is the body text</strong></p>

--XXXXboundary text
Content-Type: text/plain

this is the body text
--XXXXboundary text--
```
