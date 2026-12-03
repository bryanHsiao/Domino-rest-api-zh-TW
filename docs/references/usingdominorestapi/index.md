# 使用 Domino REST API 概覽

Domino REST API 為您的 Domino 伺服器提供 API,可從任何支援 HTTP 和 HTTPS 的地方使用。要開始使用,請執行以下操作:

- 為現有 Domino 資料庫建立資料庫設定(schema),可在 **Admin UI** 和 API 中使用。

    !!! note

        您也可以使用 API 呼叫建立資料庫。

- 啟用您希望透過 API 提供的表單、視圖、資料夾、代理程式和文件項目。這可以透過 **Admin UI** 和 API 完成。
- 透過建立 scope(Rest 映射)來啟動 schema。
- 使用 REST HTTP 工具(如 `curl` 或 `postman`)進行實驗。
- 在 **Admin UI** 中設定應用程式以建立 `client_id` 和 `client_secret`,以便您的應用程式可以使用 OAuth 進行身分驗證。
- 將 REST API 呼叫新增到您的應用程式。
