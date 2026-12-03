# Lab 08 - 建立 Java 應用程式

## 您將學到什麼 {: #what-youll-learn}

如何使用一個可能作為排程程序來 ETL (擷取、轉換、載入) 資料的範例。

## 開始之前 {: #before-you-begin}

您已經：

- 完成 [Lab 07 - 建立 SPA](lab-07.md)
- 安裝 Java
- 安裝 Maven
- 有網際網路連線

## 程序 {: #procedure}

1. 從 [所有應用程式的原始碼](downloadindex.md#resource-materials) 下載並解壓縮 [apps-src.zip](../downloads/apps-src.zip) 到一個資料夾中。您會得到一個 `src` 資料夾，其中包含您可能使用的所有原始碼專案。

2. 開啟您的 IDE，例如 VS Code 或 Eclipse。

    !!! note

        `src` 資料夾包含 2 個 JavaScript 專案資料夾和 1 個 Java 專案資料夾供您使用。您需要將您將在 IDE 中使用的專案資料夾設為當前或根資料夾。由於這是一個 Java 應用程式，請使用 JavaETL 專案資料夾。

    **使用 VSCode**

    1. 導航至 **File** &rarr; **Open Folder**，並選擇 `src` &rarr; `JavaETL` 資料夾。
    2. 在 `JavaETL` 資料夾內，找到 `config.json` 檔案。
    3. 編輯 `config.json` 並點擊 **Save**。

    **使用 Eclipse**

    1. 導航至 **File** &rarr; **Open File**，並選擇 `src` &rarr; `JavaETL` 資料夾。
    2. 在 `JavaETL` 資料夾內，找到 `config.json` 檔案。
    3. 編輯 `config.json` 並點擊 **Save**。

3. 從您的 **終端機**，選擇您的專案所在的資料夾，例如 `JavaETL`，並運行 `mvn clean install` (可選) 和 `java -jar target/etl.jar`。

## 如何驗證 {: #how-to-verify}

將建立一個名為 `sample.csv` 的檔案，其中包含訓練請求。

## 探索事項 {: #things-to-explore}

- [Domino REST API 文件](https://opensource.hcltechsw.com/Domino-rest-api/index.html)

- [Discord 討論區](https://discord.com/invite/jmRHpDRnH4)

- 修改應用程式以包含上傳資料。

## 下一步 {: #next-step}

前往 [Lab 9 - 解鎖額外連接埠](lab-09.md)。
<!--
## Duration 15 min

## What you will learn

We use an example that could be some scheduled process to ETL data.

## Prerequisites

- Lab 07 completed
- Java installed
- Maven installed
- Internet connection

## Steps

1. Download and unzip the [apps-src.zip](../downloads/apps-src.zip) from the `source for all apps` in a folder. This folder includes all the source projects that the user may work with.

2. Open your IDE such as VS Code, Eclipse.

    There are three folders to work with inside the `src`. There are two JavaScript folders and one Java folder to work with. The user needs to make the project folder to be the current or root folder whenever they use it with the user's IDE. Since it's Java application, use the `JavaETL` folder.

    **Using VSCode**

    1. Navigate to **File** &rarr; **Open Folder**, and select `src` &rarr; `JavaETL` folder.
    2. Inside the `JavaETL` folder, locate the `config.json` file.
    3. Edit `config.json` and click **Save**.

    **Using Eclipse**

    1. Navigate to **File** &rarr; **Open File**, and select `src` &rarr; `JavaETL` folder.
    2. Inside the `JavaETL` folder, locate the `config.json` file.
    3. Edit `config.json` and click **Save**.

3. From your **Terminal**, select the folder where your project is located, such as `JavaETL`, and run `mvn clean install` (optional) and `java -jar target/etl.jar`.

## How to check

File sample.csv created training requests

## Things to explore

- [Domino REST API documentation](https://opensource.hcltechsw.com/Domino-rest-api/index.html)

- [Discord discussion](https://discord.com/invite/jmRHpDRnH4)

- Modify app to upload data.
-->