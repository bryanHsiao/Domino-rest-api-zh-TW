# Lab 07 - 建立 SPA

## 您將學到什麼 {: #what-youll-learn}

如何僅使用三個檔案建立一個基於瀏覽器的單頁應用程式 (Single Page Application, SPA)。

## 開始之前 {: #before-you-begin}

- 您已完成 [Lab 06 - 建立 NodeJS 應用程式](lab-06.md)。
- 您的 Domino 伺服器必須正在執行。
- 您擁有網際網路連線。

## 程序 {: #procedure}

1. 在您的 Domino 伺服器上，建立一個新目錄 `[notesdata]/keepweb.d/approvalspa`。
2. 下載 [SPA-source.zip](../downloads/SPA-source.zip)。
3. 將 `SPA-source.zip` 的內容解壓縮到 `approvalspa` 資料夾中。
4. 重新載入 Domino REST API 登陸頁面。

## 如何驗證 {: #how-to-verify}

- 應用程式應該可以運作。
- 應用程式出現在 Domino REST API 登陸頁面上。

![Approval SPA](img/ApprovalSPA.png){: style="height:70%;width:70%"}

## 探索事項 {: #things-to-explore}

- [Domino REST API 文件](https://opensource.hcltechsw.com/Domino-rest-api/index.html)

- [Discord 討論區](https://discord.com/invite/jmRHpDRnH4)

- 在 `keepweb.d` 中建立一個新目錄。建立一個 `manifest.json` 檔案，將其放置在 `keepweb.d` 中的新目錄中，然後查看 Domino REST API 登陸頁面。
- 檢查應用程式原始碼。只有 5 個檔案。

## 下一步 {: #next-step}

前往 [Lab 08 - 建立 Java 應用程式](lab-08.md)。

<!--
## Duration 20 min

## What you will learn

You can create a browser single page application using just 3 files

## Prerequisites

- Lab 06 completed
- Domino running
- Internet connection

## Steps

- Create a new directory `[notesdata]/keepweb.d/approvalspa`

- Download [SPA-source.zip](../downloads/SPA-source.zip)

- Unzip the content into `approvalspa` folder.
- Reload the landing page

## How to check

- Application should work
- Application shows up on landing page

![Approval SPA](img/ApprovalSPA.png)

## Things to explore

- [Domino REST API documentation](https://opensource.hcltechsw.com/Domino-rest-api/index.html)

- [Discord discussion](https://discord.com/invite/jmRHpDRnH4)

- Create a new directory in `keepweb.d` and a `manifest.json` file. Check out the landing page.
- Check the application source code (5 files only).
-->