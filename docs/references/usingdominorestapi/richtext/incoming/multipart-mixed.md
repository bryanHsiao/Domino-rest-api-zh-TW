# 範例:傳入 multipart/mixed 

假設您想在 `richtext` 欄位中儲存以下 `multipart/mixed` MIME:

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

您首先將其轉換為 `BASE64` 編碼,並將其用作以下 Rich Text JSON 中的 `content`:

```json
{
  "type": "multipart/mixed",
  "encoding": "BASE64",
  "content": "TUlNRS1WZXJzaW9uOiAxLjANCkNvbnRlbnQtVHlwZTogbXVsdGlwYXJ0L21peGVkOw0KICAgICAgICBib3VuZGFyeT0iWFhYWGJvdW5kYXJ5IHRleHQiDQoNClRoaXMgaXMgYSBtdWx0aXBhcnQgbWVzc2FnZSBpbiBNSU1FIGZvcm1hdC4NCg0KLS1YWFhYYm91bmRhcnkgdGV4dA0KQ29udGVudC1UeXBlOiB0ZXh0L3BsYWluDQoNCnRoaXMgaXMgdGhlIGJvZHkgdGV4dA0KDQotLVhYWFhib3VuZGFyeSB0ZXh0DQpDb250ZW50LVR5cGU6IHRleHQvcGxhaW47DQpDb250ZW50LURpc3Bvc2l0aW9uOiBhdHRhY2htZW50Ow0KICAgICAgICBmaWxlbmFtZT0idGVzdC50eHQiDQoNCnRoaXMgaXMgdGhlIGF0dGFjaG1lbnQgdGV4dA0KDQotLVhYWFhib3VuZGFyeSB0ZXh0LS0="
}
```

使用上述 Rich Text JSON,它將儲存以下 MIME:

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

儲存的 MIME 是您想要儲存的 MIME 的 `1:1` 版本。
