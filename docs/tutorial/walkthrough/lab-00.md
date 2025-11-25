# Lab 0 - 概覽

## 您將學到什麼

- 如何驗證您的筆記型電腦設置以進行研討會。
- 獲得 Domino REST API 的初步概覽。

## 開始之前

- 您必須擁有一台筆記型電腦。
- 您必須擁有網際網路連線以從下載必要的檔案和工具。
- 您已滿足所有 [先決條件](index.md#prerequisites)，例如在伺服器上安裝了 Domino REST API。

## 程序

1. 驗證 Domino 伺服器。

    確認您擁有一個具有管理員存取權限的運行中 Domino 伺服器。這是練習所必需的。

2. 下載 KEEP 工具。
    - 對於 Mac/Linux，下載 [`keep`](../downloads/keep)。
    - 對於 Windows，下載 [`keep.cmd`](../downloads/keep.cmd)。
  
    如果您計劃在本地運行 Domino REST API，則會使用此工具。

3. 下載資料庫檔案。

    下載 `ApprovalCentral.zip`，其中包含所需的 Domino 資料庫檔案。

4. 下載 Postman [集合](../downloads/dachnug2023.postman_collection.json) 和 [環境](../downloads/dachnug2023.postman_environment.json)。

5. 將下載的集合和環境匯入 Postman。

## 如何驗證

- 以下命令應在您的筆記型電腦上成功執行：

    ```bash
    node -v
    java -version
    curl --version
    ```

- Postman 已安裝並能夠啟動。

- Domino 正在運行且 REST API 已啟用。

    - 如果使用本地安裝的 Domino REST API，請在瀏覽器中開啟 [http://localhost:8880](http://localhost:8880)。
    - 如果連接到基於網際網路的 Domino REST API 伺服器，請開啟您的 Domino REST API 伺服器的網址。

    您應該會看到類似以下的頁面：

    ![Landing page](img/landingPage.png){: style="height:75%;width:75%"}

## 探索事項

- [Domino REST API 文件](https://opensource.hcltechsw.com/Domino-rest-api/index.html)

- [Discord 討論區](https://discord.com/invite/jmRHpDRnH4)

- 開啟 **OpenAPI v3** 磚塊。

## 下一步

前往 [Lab 01 - 登入 REST API](lab-01.md)。

<!--
## Duration 20 min

## What you will learn

- Validate your laptop setup
- Get a first overview of the REST API (presentation by instructor)

## Prerequisites

- Laptop
- Internet connection to download site
- Workshop prerequisites

## Steps (not all are needed)

- Verify that you have a running Domino server with admin access (mandatory).

- Download [`keep`](../downloads/keep) (Mac/Linux) or [`keep.cmd`](../downloads/keep.cmd) (Windows). (This will be used if you're running KEEP locally.)

- Download [ApprovalCentral.zip](../downloads/ApprovalCentral.zip). You need to have an .nsf file to use in the walkthrough.

- Download POSTMAN [collection](../downloads/dachnug2023.postman_collection.json) & POSTMAN [environment](../downloads/dachnug2023.postman_environment.json).
- Import into POSTMAN: environment & collection

## How to check

Commands that should work

```bash
node -v
java -version
curl --version
```

- Postman installed (can start)

- Domino running with REST API active: open [localhost:8880](http://localhost:8880)(if you're using KEEP installed locally) or **web** (your KEEP server if you're connecting to internet) and see:

![Landing page](img/landingPage.png)

## Things to explore

- [Domino REST API documentation](https://opensource.hcltechsw.com/Domino-rest-api/index.html)

- [Discord discussion](https://discord.com/invite/jmRHpDRnH4)

- Open the **OpenAPI v3** tile (a.k.a. Swagger)
-->