# Lab 04 - 額外的 scope 和 schema

## 您將學到什麼 {: #what-youll-learn}

如何使用不同的 schema 從資料庫公開不同的資訊集。

## 開始之前 {: #before-your-begin}

- 您已完成 [Lab 03 - Schema 探索](lab-03.md)。
- 您的 Domino 伺服器必須正在執行。
- Postman 可用。

## 程序 {: #procedure}

### 建立 schema {: #create-schema}

1. 在 **Admin UI** 中，選擇 **Database Management - REST API** 或從導航窗格點擊 **Schemas**。
2. 在 **Schema Management** 頁面上，點擊 **Add Schema**。
3. 在 **Add New Schema** 對話框中，點擊 **Create Schema**。
4. 從 **Database** 中選擇 `ApprovalCentral.nsf`。
5. 在 **Schema Name** 中填寫 `training`，並填寫其他欄位，如圖所示。

    ![Add Schema](img/AddSchema.png){: style="height:80%;width:80%"}

6. 點擊 **Save Schema**。
7. 在 **Schema Management** 頁面上，將頁面視圖切換為 **NSF View**。

    <!--![NSF View](img/nsfView.png){: style="height:40%;width:40%"}-->

    ![TrainingSchema](img/TrainingSchema.png){: style="height:80%;width:80%"}

8. 點擊 `training` schema 進行編輯。
9. 在 **Database Forms** 下，僅設定表單 `Training`。

    | 欄位     |  類型  |   存取權限   |
    | -------- | :----: | :--------: |
    | Form     | string | read-write |
    | from     | names  | read-write |
    | Training | string | read-write |

10. 將 **Formula for Write Access** 設定為 `@false`
11. 點擊 **Save**。
12. 前往 **Database Views**，然後啟用視圖 `(TrainingApprovals)` 和 `(PendingApprovals)`。

### 建立 scope {: #create-scope}

1. 從導航窗格點擊 **Scopes**。
2. 在 **Scope Management** 頁面上點擊 **Add Scope**。
3. 從 **Available Schema** 中選擇 `ApprovalCentral.nsf` 下的 schema `training`。
4. 將 **Scope Name** 填寫為 `trainingcorp`，並在 **Description** 中輸入詳細資訊。
  
    保持 **Server** 和 **Maximum Level Access** 不變。

5. 點擊 **Add**。新 scope 將新增到您的 scopes 列表中。

    ![Added scope](img/AddScope.png){: style="height:70%;width:70%"}

或者，您可以使用 `POST` 到 `/api/setup-v1/admin/scope`

```json
{
  "apiName": "trainingcorp",
  "createSchema": false,
  "description": "Subset Training for XY Training Inc",
  "iconName": "handshake",
  "isActive": true,
  "nsfPath": "ApprovalCentral.nsf",
  "schemaName": "training",
  "server": "*"
}
```

## 如何驗證 {: #how-to-verify}

- 檢索 `ApprovalCentral.nsf` 的 schema 列表。
- 檢索 scope 列表。
- 檢查 **Admin UI**。
- 登入並限制 scope 為 `trainingcorp`，然後在 Postman 中查看資料。

## 下一步 {: #next-step}

前往 [Lab 05 - 建立應用程式](lab-05.md)。

<!--
Rationale: An external training provider shall get access to Name and Course, but neither cost nor approval flows.

## Duration 10 min

## What you will learn:

A database can expose different sets of information based on different schema.

## Prerequisites

- Lab 03 completed
- Domino running
- Postman available

## Steps for schema and scope exploration

### Create schema

1. In the Admin UI, select "Database Management - REST API"
2. Click **Schemas** from the navigation pane.
3. On the **Schema Management**, click **Add Schema**".
4. Select `ApprovalCentral.nsf` from the **Available Databases**.
5. Fill in Schema Name: `training`

    ![Add Schema](img/AddSchema.png)

6. Switch to the "NSF View"

    ![NSF View](img/nsfView.png)

    ![TrainingSchema](img/TrainingSchema.png)

7. Click to edit the `training` schema.
8. Under the **Database Forms**, configure only  the form `Training`.

    | Field    |  Type  |   Access   |
    | -------- | :----: | :--------: |
    | Form     | string | read-write |
    | from     | names  | read-write |
    | Training | string | read-write |

    Set formula for write access to `@false`

    !!! warning "Important" 
        Don't forget to save.

9. On the **Databse Views**, the view `(TrainingApprovals)`, and `PendingApprovals` must set to `active`.

### Create scope

1. Click **Scopes** from the navigation pane.
2. Click **Add Scope**, on the **Scope Management**
3. Select the schema `training` from the `ApprovalCentral.nsf` from  the **Available Schema**
4. Fill in **Scope Name** as `trainingcorp`. Fill the **Description**.
  
    Leave the **Server** and **Maximum Level Access** as they are. 

5. Click **Add**. It will be added to your scopes list.

    ![Added scope](img/AddScope.png)

Alternative `POST` to `/api/setup-v1/admin/scope`

```json
{
  "apiName": "trainingcorp",
  "createSchema": false,
  "description": "Subset Training for XY Training Inc",
  "iconName": "handshake",
  "isActive": true,
  "nsfPath": "ApprovalCentral.nsf",
  "schemaName": "training",
  "server": "*"
}
```

## How to check

- Retrieve list of schemas for `ApprovalCentral.nsf`.
- Retrieve list of scopes.
- Check Admin UI.
- Login with limit to scope `trainingcorp` and look at data in POSTMAN.

## Things to explore

- [Domino REST API documentation](https://opensource.hcltechsw.com/Domino-rest-api/index.html)

- [Discord discussion](https://discord.com/invite/jmRHpDRnH4)
- Login with a limited scope and try to access the other scope's data.
-->