# 程式碼範例

Domino REST API 可以由任何語言的任何 HTTP 函式庫呼叫,只需遵循以下簡單步驟:

1. 從您配置的身分提供者取得有效的 [JWT](https://en.wikipedia.org/wiki/JSON_Web_Token) 存取令牌。開箱即用,這將是您啟用 REST 的 Domino 伺服器,使用 `POST` 請求,將 JSON `username` 和 `password` 作為主體發送到 URL `/api/v1/auth`。在結果 JSON 中,`bearer` 是您的 JWT 存取令牌。

2. 從 [OpenAPI 規範](../../references/openapidefinitions.md)中選擇您想要完成的操作,並在 `Authorization` 標頭中提供 bearer 作為 `Bearer [insert bearer here]`。您可以預先檢查 bearer 是否仍然有效。

## 範例應用程式 {: #sample-applications}

查看已實作的原始碼以查看有效的實作

| 提及 | 來源 | 語言 |
|----| ---- | ---- |
| Walkthrough [Lab 06](../../tutorial/walkthrough/lab-06.md) | [Source](../../tutorial/downloads/apps-src.zip) | NodeJS (OAuth) |
| Walkthrough [Lab 07](../../tutorial/walkthrough/lab-07.md) | [Source](../../tutorial/downloads/apps-src.zip) | JavaScript (Browser) |
| Walkthrough [Lab 08](../../tutorial/walkthrough/lab-08.md) | [Source](../../tutorial/downloads/apps-src.zip) | Java |
| The landing page | use `view source` | JavaScript |

<!--Read more details in the sub-pages (menu on the left).-->

## 關於 Postman 使用 {: #on-postman-usage}

Postman 提供為使用者處理驗證,這「只是」一個閃亮的 UI,涵蓋了 `Authorization` 標頭中的內容。對於我們的範例集合,我們採取了不同的方法,遵循上述 2 個步驟。我們使用 [Postman 環境](https://learning.postman.com/docs/sending-requests/managing-environments/)在測試中捕獲 bearer:

1. 設定一個環境並將集合設定為 `No Auth`。

      ![Postman No Auth](../../assets/images/code/pm-collection.png)

2. 建立一個從環境中提取使用者名稱/密碼的登入操作。您必須在那裡新增它們。

      ![Postman Login](../../assets/images/code/pm-login01.png)

3. 使用 Tests 標籤來捕獲 Bearer。

      ![Postman Capture bearer](../../assets/images/code/pm-login02.png)

      這簡化了操作。執行登入操作將不再需要手動複製和貼上 bearer 資訊。

4. 在所有操作中,將 `Authorization` 標頭設定為 `Bearer {{AUTH_KEY}}`。

      ![Postman use bearer](../../assets/images/code/pm-login03.png)

### Postman 提供程式碼 {: #postman-provides-code}

啟用程式碼面板 **&#60;/&#62;** 提供超過 30 種不同程式語言的變體,包括 shell 腳本(curl / PowerShell),如何編寫給定的呼叫。

![Postman provides code](../../assets/images/code/pm-provides-code.png)

<!--
## Let's connect

 "feedback.md"
-->