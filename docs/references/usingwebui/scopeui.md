# Scope 管理

## 概述 {: #overview}

**Admin UI** 中的 **Scope Management** 頁面讓您管理 scope。scope 是透過 REST API 存取 Domino 資料庫時使用的名稱或識別碼,每個 scope 都指向資料庫中的特定 schema。資料庫可以有許多用於不同用例的 schema,schema 可以被多個 scope 指向。

如需 scope 的詳細資訊,請參閱[Schema 與 Scope](../schemacomponents/schemascope.md)和[Scope](../schemacomponents/scopes.md)。

## 存取 Scope Management {: #access-scope-management}

1. 登入 **Admin UI**。
2. 在首頁上,選擇 **Database Management - Activation** 以開啟 **Scope Management** 頁面。

    您也可以點擊側邊導航窗格中的 **Scopes** 來存取 **Scope Management** 頁面。

## 查看 scope {: #view-scopes}

在 **Scope Management** 頁面上,您可以用不同的版面設定查看現有的 scope:

- Stack View
- Card View
- Alphabetical View
- NSF View

![Scopes](../../assets/images/Scopes.png)

使用 **Search** 欄位和搜尋篩選器,依 **Scope Name** 或 **NSF Name** 尋找 scope。

## 新增 scope {: #add-a-scope}

通常是在開發人員建立對應的 schema 之後,由 Domino 管理員建立 scope。

1. 在 **Scope Management** 頁面上,點擊 **Add Scope**。**Add New Scope** 側邊抽屜隨即開啟。

    ![Configure Database](../../assets/images/AddNewDatabase.png){: style="height:70%;width:70%"}
    <!--![Create Database Scope](../../assets/images/CreateDatabaseBlue.png)-->

2. 在 **Available Schema** 下,選擇要與新 scope 關聯的 schema。
3. 在 **Add New Scope** 下,填寫以下欄位:

    - **Scope Name**&mdash;輸入 scope 的名稱。
    - **Description**&mdash;描述此 scope 代表的內容。
    - **Server**&mdash;輸入此 scope 可用的 Domino 伺服器名稱,或留空表示使用當前伺服器。

        伺服器名稱必須是伺服器的階層名稱,例如 MyServer/MyOrg,或規範格式,例如 CN=MyServer/O=MyOrg。

        --8<-- "scopenote.md"

    - **Maximum Access Level**&mdash;選擇透過此 scope 允許的存取層級,預設值為 *Editor*。此設定定義透過 Domino REST API 可取得的最大存取層級,但不會覆寫資料庫 ACL。使用者的實際存取權限取決於其指派的 ACL 權限與 scope 設定的最大存取層級兩者中較低的一方。

        !!! note

            **Maximum Access Level** 防止當使用者授予應用程式存取權限時繼承使用者存取權限的應用程式未經授權地變更 schema 或存取控制清單。要了解更多關於每個存取層級允許什麼以及存取層級分配給誰的資訊,請參閱 [ACL 中的存取層級](https://help.hcltechsw.com/domino/14.0.0/admin/conf_accesslevelsintheacl_c.html)。

    - **Scope Icon** - 選擇一個圖示,以便在視覺上識別此 scope。

4. 點擊 **Add** 以建立 scope。

## 編輯 scope {: #edit-a-scope}

要修改現有的 scope:

1. 在 **Scope Management** 頁面上,點擊您要更新的 scope。
2. 在 **Edit Scope** 窗格中,更新您需要變更的欄位。您可以編輯以下欄位:

    - Description
    - Server
    - Maximum Access Level
    - Scope Icon

3. 點擊 **Update** 以儲存變更。

## 刪除 scope {: #delete-a-scope}

1. 在 **Scope Management** 頁面上,點擊您要刪除的 scope。
2. 在 **Edit Scope** 窗格中,點擊 **Delete**。
3. 在確認對話框中,點擊 **Yes**。

刪除 scope 會移除其 API 存取對應,但不會刪除底層的 schema 或資料庫。刪除之前,請確認沒有任何用戶端應用程式依賴此 scope。
