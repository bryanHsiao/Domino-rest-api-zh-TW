# 範例:傳入 multipart/alternative 

假設您想在 `richtext` 欄位中儲存以下 `multipart/alternative` MIME:

```text
MIME-Version: 1.0
Content-Type: multipart/alternative;
        boundary="XXXXboundary text"

This is a multipart message in MIME format.

--XXXXboundary text
Content-Type: text/plain

this is the body text

--XXXXboundary text
Content-Type: text/html

<b>this is the body text</b>

--XXXXboundary text--
```

您首先將其轉換為 `BASE64` 編碼,並將其用作以下 Rich Text JSON 中的 `content`:

```json
{
  "type": "multipart/alternative",
  "encoding": "BASE64",
  "content": "TUlNRS1WZXJzaW9uOiAxLjANCkNvbnRlbnQtVHlwZTogbXVsdGlwYXJ0L2FsdGVybmF0aXZlOw0KICAgICAgICBib3VuZGFyeT0iWFhYWGJvdW5kYXJ5IHRleHQiDQoNClRoaXMgaXMgYSBtdWx0aXBhcnQgbWVzc2FnZSBpbiBNSU1FIGZvcm1hdC4NCg0KLS1YWFhYYm91bmRhcnkgdGV4dA0KQ29udGVudC1UeXBlOiB0ZXh0L3BsYWluDQoNCnRoaXMgaXMgdGhlIGJvZHkgdGV4dA0KDQotLVhYWFhib3VuZGFyeSB0ZXh0DQpDb250ZW50LVR5cGU6IHRleHQvaHRtbA0KDQo8Yj50aGlzIGlzIHRoZSBib2R5IHRleHQ8L2I+DQoNCi0tWFhYWGJvdW5kYXJ5IHRleHQtLQ=="
}
```

使用上述 Rich Text JSON,它將儲存以下 MIME:

```text
MIME-Version: 1.0
Content-Type: multipart/alternative;
        boundary="XXXXboundary text"

This is a multipart message in MIME format.

--XXXXboundary text
Content-Type: text/plain

this is the body text

--XXXXboundary text
Content-Type: text/html

<b>this is the body text</b>

--XXXXboundary text--
```

儲存的 MIME 是您想要儲存的 MIME 的 `1:1` 版本。
