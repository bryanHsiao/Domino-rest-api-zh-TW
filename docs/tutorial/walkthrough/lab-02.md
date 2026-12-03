# Lab 02 - 快速配置

## 您將學到什麼 {: #what-youll-learn}

- 如何導航 **Admin UI**。
- 如何使用 **Admin UI** 配置 "Approval Central" 資料庫。
- 區分 *schema* 和 *scope*。

## 開始之前 {: #before-you-begin}

- 您已完成 [Lab 01 - 登入 REST API](lab-01.md)。
- 您的 Domino 伺服器必須正在運行。
- 您已在 Domino 伺服器上部署資料庫 `ApprovalCentral.nsf`。

## 程序 {: #procedure}

本程序將引導您使用 **Admin UI** 中的 **Quick Config** 建立 schema 和 scope。

1. 登入 **Admin UI**。
2. 展開側邊導覽面板並點擊 **Quick Config**。
3. 從 **Available Databases** 中選擇 `ApprovalCentral.nsf`，並填寫表單。

    - **Schema Name**: default
    - **Scope Name**: approvals
    - **Description & Schema Icon**: 自行決定

    ![Quick config](img/QuickConfig.png){: style="height:70%;width:70%"}

4. 點擊 **Add**。

## 替代程序 {: #alternative-procedure}

本程序將引導您使用 curl、Postman 或 KEEP CLI 建立 schema 和 scope。

- 使用 Postman 的 Lab 01 中的請求 **Create QuickConfig for ApprovalCentral**。
- 使用 curl、Postman 或 KEEP cli 發送此 JSON：

  ```json
  {
    "scopeName": "approvals",
    "nsfPath": "ApprovalCentral.nsf",
    "schemaName": "default",
    "create": true
  }
  ```

## 如何驗證 {: #how-to-verify}

在 **Admin UI** 中，您將會發現 schema 和 scope 各有一個項目，如下所示：

![Schema available](img/schemaAvailable.png){: style="height:70%;width:70%"}

![Scope available](img/scopeAvailable.png){: style="height:70%;width:70%"}

您也可以檢查以下 URL：

- {{HOST}}/api/setup-v1/schemas?nsfPath=ApprovalCentral.nsf
- {{HOST}}/api/setup-v1/schema?nsfPath=ApprovalCentral.nsf&configName=default
- {{HOST}}/api/v1/scopes

## 探索事項 {: #things-to-explore}

- [Domino REST API 文件](https://opensource.hcltechsw.com/Domino-rest-api/index.html)

- [Discord 討論區](https://discord.com/invite/jmRHpDRnH4)

- 檢查 Swagger UI 以查看新建立的項目。
- 使用 Postman 使用 `recipe.nsf` 建立第二個快速配置。
- 開啟 Domino Designer 檢查資源。

    ![Schema in Designer](img/schemaInDesigner.png){: style="height:70%;width:70%"}

    ![Schema in Designer](img/schemaInDesigner2.png){: style="height:70%;width:70%"}

## 下一步 {: #next-step}

前往 [Lab 03 - Schema 探索](lab-03.md)。
<!--
## Duration 10 min

## What you will learn:

- Navigate the Admin UI
- Configure the "Approval Central" database using the Admin UI
- Difference between *schema* and *scope*

## Prerequisites

- Lab 01 completed
- Your Domino server running

- Database [ApprovalCentral.nsf](../downloads/ApprovalCentral.zip) deployed to your server.

## Steps in creating a schema and scope in Quick Config

1. Log in to Admin UI.
2. Click on **Quick Config**.

    ![Quick config](img/AdminUIExpanded.png){: style="height:70%;width:70%"}

3. Fill in the form.

    - **Schema Name**: default
    - **Scope Name**: approvals
    - **Description & Schema Icon**: at your discretion

    ![Quick config](img/QuickConfig.png){: style="height:70%;width:70%"}

4. Click **Add**.

### Alternative steps

- Use request in Postman's Lab 01 **Create QuickConfig for ApprovalCentral**
- Use curl, Postman or the KEEP cli to post this JSON:

```json
{
  "scopeName": "approvals",
  "nsfPath": "ApprovalCentral.nsf",
  "schemaName": "default",
  "create": true
}
```

## How to check

In the Admin UI, you will find one entry each for schema and scope:

![Scope available](img/scopeAvailable.png){: style="height:70%;width:70%"}

![Schema available](img/schemaAvailable.png){: style="height:70%;width:70%"}

### URLs to check

- {{HOST}}/api/setup-v1/schemas?nsfPath=ApprovalCentral.nsf
- {{HOST}}/api/setup-v1/schema?nsfPath=ApprovalCentral.nsf&configName=default
- {{HOST}}/api/v1/scopes

## Things to explore

- [Domino REST API documentation](https://opensource.hcltechsw.com/Domino-rest-api/index.html)

- [Discord discussion](https://discord.com/invite/jmRHpDRnH4)

- Check the Swagger UI for the new entry.
- Use POSTMAN to create a second quick config using recipe.nsf.
- Open Domino Designer to check resources.

  ![Schema in Designer](img/schemaInDesigner.png){: style="height:70%;width:70%"}

  ![Schema in Designer](img/schemaInDesigner2.png){: style="height:70%;width:70%"}
-->