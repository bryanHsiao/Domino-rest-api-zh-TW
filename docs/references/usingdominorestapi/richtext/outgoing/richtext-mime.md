# 範例:傳出 Rich Text 內容為 MIME 

假設您想以 MIME 格式擷取以下 Rich Text 內容:

![範例 Rich Text 內容](../../../../assets/images/ExampleRichtextContent.png)

您將 `richTextAs` 查詢參數的值設定為 `mime`,或將其留空(因為預設為 `mime`),然後擷取包含它的文件。

您應該會在 `richtext` 欄位回應中獲得一個 `multipart/mixed` MIME,其 `content` 以 `BASE64` 編碼。解碼後應產生以下內容:

```text
MIME-Version: 1.0
Content-Type: multipart/related; boundary=XXXXboundary text

--XXXXboundary text
Content-type: text/html; charset=UTF-8
Content-Disposition: inline
<html>
 <head></head>
 <body>
  <span style="font-family: monospace ; font-size: 10pt ; font-weight: bold ; color: #000000 ; ">I</span><span style="font-family: monospace ; font-size: 10pt ; font-weight: bold ; color: #000000 ; ">&nbsp;</span><span style="font-family: monospace ; font-size: 10pt ; font-weight: bold ; color: #000000 ; ">AM OVERWRITING THIS!</span>
  <br><span style="font-family: monospace ; font-size: 10pt ; font-style: italic ; color: #FF0000 ; ">Can't do anything about it :P</span>
  <br><span style="font-family: monospace ; font-size: 10pt ; text-decoration: underline ; ">You have no power here...</span>
 </body>
</html>
--XXXXboundary text--
```
