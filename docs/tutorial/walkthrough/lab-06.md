# Lab 06 - 建立 NodeJS 應用程式

## 您將學到什麼 {: #what-youll-learn}

如何運行一個與 Domino REST API 互動的自訂 NodeJS 應用程式。

## 開始之前 {: #before-you-begin}

- 您已完成 [Lab 05 - 建立應用程式](lab-05.md)。
- 您的 Domino 伺服器必須正在運行。
- 您的機器上已安裝 NodeJS。
- 您擁有網際網路連線。

## 程序 {: #procedure}

1. 從 [所有應用程式的原始碼](downloadindex.md#resource-materials) 下載並解壓縮 [apps-src.zip](../downloads/apps-src.zip) 檔案到一個資料夾中。

    `apps-src.zip` 包含 3 個資料夾。在此活動中，您將使用 *DominoOAuth* 資料夾。

2. 開啟您的 IDE，例如 Visual Studio Code。
3. 從您的 IDE 開啟資料夾 `src`&rarr;`DominoOAuth`。
4. 從 `DominoOAuth` 資料夾中，選擇並編輯 `package.json`，然後儲存您的變更。
5. 從 `DominoOAuth` 資料夾中，選擇並編輯 `setup.json`。新增來自 [Lab 04 - 額外的 scope 和 schema](lab-04.md) 和 [Lab 05 - 建立應用程式](lab-05.md) 的值，並儲存您的變更。

    !!! note

        作為使用者，您必須知道運行 `setup.json` 需要修改哪些欄位。

6. 在您的 IDE 終端機中運行 `npm install`。
7. 運行 `npm start`。您必須啟動瀏覽器進行檢查。

## 如何驗證 {: #how-to-verify}

- 導航至 http://localhost:3000，應用程式的 UI 應該會顯示。
- 檢索資料。

## 探索事項 {: #things-to-explore}

- [Domino REST API 文件](https://opensource.hcltechsw.com/Domino-rest-api/index.html)

- [Discord 討論區](https://discord.com/invite/jmRHpDRnH4)

- 查看原始碼。

## 下一步 {: #next-step}

前往 [Lab 07 - 建立 SPA](lab-07.md)。

<!--
## Duration 15 min

## What you will learn

Run a custom NodeJS application that interacts with the Domino Rest API

## Prerequisites

- Lab 05 completed
- Domino running
- NodeJS installed
- Internet connection

## Steps

1. Download and unzip the [apps-src.zip](../downloads/apps-src.zip) from the `source for all apps` in a folder. The `apps-src.zip` contains 3 independent folder. In this activity will going to use the `DominoOAuth` folder.

2. Open your IDE (vs code, etc)
3. Open the folder `src`&rarr;`DominoOAuth`.
4. From the `DominoOAuth` folder,inside your IDE, select `package.json`
5. Edit the `package.json`.
6. Edit the `setup.json` and add the values from **Lab05-Create Application** and also add values from the **Lab-04-Scope**.

    !!! note

        As a user, you must know what are the needed fields to be modified to run the `setup.json`.

7. On your Terminal in your IDE, run `npm install`
8. Run `npm start`. You must start your browser to check.

## How to check

- Navigate to http://localhost:3000 - UI should show
- Retrieve data

## Things to explore

- [Domino REST API documentation](https://opensource.hcltechsw.com/Domino-rest-api/index.html)

- [Discord discussion](https://discord.com/invite/jmRHpDRnH4)

- Check out the source code.
-->
