# 在 Domino REST API 中使用 ReactJS 託管 SPA
<!--# ReactJS-->

Domino REST API 允許在其 `keepweb.d` 目錄中託管 [SPA](https://en.wikipedia.org/wiki/Single-page_application)。本頁重點介紹使用 [ReactJS](https://react.dev) 實現此功能的程序。

!!! warning "這不是 ReactJS 教學"

    如果您不熟悉 ReactJS,這裡不適合您。相反,請學習[開放標準](https://www.webcomponents.org)。但如果您堅持,請查看這些[教學](https://www.google.com/search?q=react+tutorial+2023)。

## 開始之前

- 您熟悉 [ReactJS](https://react.dev)。

- 您已安裝 NodeJS 和 ReactJs CLI。

## 程序

在以下步驟中,應用程式的名稱(因此也是資料夾名稱)將是 `mydominoreact`。每個應用程式都需要自己的名稱,因此請將 `mydominoreact` 替換為您選擇的名稱。遵循網頁慣例,在名稱中使用小寫字元,不要使用任何特殊字元,特別是不要使用空格或任何方向的斜線。

1. 為確保正確的路徑解析,您需要將 `PUBLIC_URL=/keepweb/mypromydominoreactject` 參數新增到 `.env` 檔案中。

    !!!note
        在您的配置中,`keepweb` 可能是其他名稱。
        
2. 重新配置 React 以使用 [HashRouter](https://reactrouter.com/en/main/router-components/hash-router) 而不是 [BrowserRouter](https://reactrouter.com/en/main/router-components/browser-router)。

3. 確保所有連結都有 `%PUBLIC_URL%` 前綴。例如,對於 favicon.ico,它是 `<link rel="shortcut icon" href="%PUBLIC_URL%/favicon.ico">`。
4. 執行 `npm run build`,或您使用的任何建置程序。
5. 將 `build` 資料夾重新命名為 `mydominoreact` 並複製到 Domino 伺服器上的 `keepweb.d` 資料夾。要避免重新命名步驟,您可以透過在 `.env` 檔案中新增條目 `BUILD_PATH='./mydominoreact'` 來修改您的建置腳本,直接建置到 `mydominoreact`。

<!--## Let's connect

"feedback.md"-->
