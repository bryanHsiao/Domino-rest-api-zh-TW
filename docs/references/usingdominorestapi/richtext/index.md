# 富文本與 Domino REST API

<!-- prettier-ignore -->
!!! info "背景"
    [富文本 (RTF)](https://en.wikipedia.org/wiki/Rich_Text_Format) 由 Microsoft 於 1987 年制定規範。Notes/Domino 使用類似的規範。它本質上是一種容器格式,設計用於承載[純文本](https://www.youtube.com/watch?v=_mZBa3sqTrI)、格式化文本、圖像、附件、嵌入對象和版面配置資訊。它是[空白字元敏感](https://twitter.com/jordwalke/status/1272431278868987904)的,這是一個花俏的術語,表示能夠透過重複按空白鍵來「格式化」內容。

    當今類似這些功能的容器格式有 [ECMA-376 (ISO/IEC-29500)](https://www.ecma-international.org/publications-and-standards/standards/ecma-376/) (又稱 Office Open XML)、[ISO/IEC 26300:2006](http://www.oasis-open.org/committees/download.php/19274/OpenDocument-v1.0ed2-cs1.pdf) (又稱 Open Document Format),這兩者都基於 XML,以及廣泛用於電子郵件的 [MIME (RFC 1341)](https://datatracker.ietf.org/doc/html/rfc1341)。XML 格式主要用於文書處理器,並非網頁原生格式,而 MIME 不規定(畢竟它是**多用途**的)其內容部分,**且**也不是網頁瀏覽器的原生格式。

## 定義富文本

您想在 Domino REST API 中存取的任何欄位都需要使用正確的資料格式[在架構中定義](../../../howto/database/enablingadb.md)。

```json
{
  "name": "Body",
  "type": "string",
  "format": "richtext"
}
```

這使得 API 能夠正確處理富文本的讀取和寫入。

## 讀取富文本

有 6 種方式可以擷取富文本:

- 作為一般 `/document/{unid}` URL 的一部分,或使用 `&documents=true` 的清單操作
- 使用 `/query` URL
- 使用 `/richtext/markdown/{unid}` 端點,它會回傳 markdown,雖然會有損失但易於處理

- 使用 `/richtext/mime/{unid}` 端點,它會回傳 Notes 富文本的 [MIME](https://datatracker.ietf.org/doc/html/rfc1341) 表示
- 使用 `/bulk/unid` URL
- 使用 `/richtext/plain/{unid}` 端點,它會回傳純文本串流

預設情況下,以下 API 會以 MIME 格式回傳富文本,但您可以使用 `richTextAs=` URL 參數指定不同的格式。有效的格式為 `html`、`mime`、`md` 和 `plain`。

- `/document/{unid}`
- `/query`
- `/bulk/unid`
- `/bulk/create`
- `/bulk/update`
- `/lists/{name}` (使用 `documents=true` 參數時)

請求回應可能包含下表中識別的參數。

## 寫入富文本

<!-- prettier-ignore -->
!!! note "注意"
    **網頁上沒有富文本**。
    Domino REST API **不會**嘗試以原始的 Lotus Notes (約 1989 年) 富文本格式寫回資料,而是使用具有多部分內容的 [MIME](https://datatracker.ietf.org/doc/html/rfc1341)。
    Notes 用戶端可以處理並呈現此內容以供顯示,但無法在不先轉換的情況下進行編輯。請盡量避免在兩端同時編輯。

作為 `POST /document/{unid}` 的一部分提交到 `richtext` 欄位需要如下所示:

```json
{
  "Body": {
    "type": "[Valid-Content-Type]",
    "encoding": "[BASE64|PLAIN]",
    "headers": "Valid MIME Header values",
    "content": "actual content, eventually encoded"
  }
}
```

|參數|詳細資訊|
|----|----| |type|其值必須是有效的內容類型。可以是 `text/[subtype]`、`image/[subtype]` 或 `multipart/[subtype]`。</br></br>- `text/[subtype]` 主要是 `html`,但也可以是 `css` 或 `javascript`。</br></br>- `image/[subtype]` 可以是 API 中可用的任何圖像類型。但為了在 Notes 用戶端中呈現,請使用 `jpg`、`png` 或 `svg`。</br></br>- `multipart/[subtype]` 可以是 `mixed` 或 `form-data`,兩者有細微差異,請參閱下面的範例。|
|encoding|其值可以是 `PLAIN` 或 `BASE64`。使用 `PLAIN` 時,您必須跳脫所有引號,因此我們建議使用 `BASE64`。|
|headers| [MIME](https://datatracker.ietf.org/doc/html/rfc1341) 標頭,例如用於確定附件名稱。</br></br>範例: `"Content-Disposition: inline; filename=\"KEEPLogo.png\";",`|
|content|Base64 編碼的內容|

## 範例

將檔案拉入您的 MIME 需要 `multipart/form-data`,如下所示:

```bash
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

If your consuming service can't deal with the Rich Text JSON structure, you can wrap the JSON structure into a Base64 encoded String.

So you have the `content` element, which most likely is already Base64 encoded wrapped a second time into Base64. To clarify, you start with:

```json
{
  "type": "image/png",
  "encoding": "base64",
  "headers": "header values",
  "content": "-Encoded base64 here-"
}
```

Then convert this to Base64:

<div>
Conversion result
<div style="word-break: break-all; overflow-wrap: break-word; white-space: pre-wrap;">
ewogICJ0eXBlIjogImltYWdlL3BuZyIsCiAgImVuY29kaW5nIjogImJhc2U2NCIsCiAgImNvbnRlbnQiOiAiLUVuY29kZWQgYmFzZTY0IGhlcmUtIgp9
</div></div>

To finally submit it as String (other fields omitted for clarity):

```json
{
  "Body": "ewogICJ0eXBlIjogImltYWdlL3BuZyIsCiAgImVuY29kaW5nIjogImJhc2U2NCIsCiAgImNvbnRlbnQiOiAiLUVuY29kZWQgYmFzZTY0IGhlcmUtIgp9",
  "Form" : "Main Document",
  ...
}
```

YMMV

### Reading back attachments submitted through MIME

The name of any attachment can be seen, when your form mode contains the virtual field `$FILES` (case sensitive) and you retrieve the document using the `/document` endpoint. Using the `/attachments/{unid}/{attachmentName}` endpoint, they can be retrieved in their binary format.

<!-- prettier-ignore -->
!!! note
     Currently, the attachments aren't picked up by the `@AttachmentNames` formula until they get saved in Notes client once - working on it.

### Further reading

To be successful in composing MIME payloads, make yourself familiar with the specification and more explanations:

- [W3C Multipart specification](https://www.w3.org/Protocols/rfc1341/7_2_Multipart.html)

- [Mozilla Developer Network on MIME types](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types)

- [MIME and eMail by Tyler Makin](https://gist.github.com/tylermakin/d820f65eb3c9dd98d58721c7fb1939a8)

- [MIME type sniffing by WHATWG](https://mimesniff.spec.whatwg.org/#understanding-mime-types)

- [Java code examples with MIME](https://www.programcreek.com/java-api-examples/?api=org.apache.http.entity.mime.MIME)

- [Oracle definition on MIME](https://docs.oracle.com/cd/E19146-01/819-2630/abumi/index.html)

- [Wikipedia on MultiPart](https://en.wikipedia.org/wiki/MIME#Multipart_subtypes)
