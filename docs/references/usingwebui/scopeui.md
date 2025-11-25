# 範圍管理

從首頁選擇 **Database Management - Activation** 或從側邊導航窗格選擇 **Scopes** 以存取 **Scope Management** 頁面。

## 查看可用範圍

**Scope Management** 頁面顯示可用的範圍。

![Scopes](../../assets/images/Scopes.png)

您可以以 **Stack View**、**Card View**、**Alphabetical View** 或 **NSF View** 排列範圍。還提供透過 **Scope Name** 或 **NSF Name** 搜尋列表的功能。

## 新增範圍

!!!tip
    範圍指向資料庫中包含的架構。資料庫可以有許多用於不同用例的架構,架構可以被多個範圍指向。

1. 在 **Scope Management** 頁面上,點擊 **Add Scope** 以新增資料庫。

      ![Create Database Scope](../../assets/images/CreateDatabaseBlue.png)

2. 在 **Available Schema** 下,選擇範圍將屬於的架構。
3. 在 **Add New Scope** 下,填寫表單並點擊 **Add**。

    - 對於 **Server** 欄位,輸入範圍可用的伺服器名稱,或留空表示當前伺服器。輸入的名稱值必須是伺服器的階層名稱或規範格式。請參閱以下範例:

        - MyServer/MyOrg
        - CN=MyServer/O=MyOrg

        --8<-- "scopenote.md"

    - 對於 **Maximum Access Level**,預設值為 **Editor**。您可以將其設定為另一個值,以設定使用範圍的任何人擁有的範圍最大存取權限。

![Configure Database](../../assets/images/AddNewDatabase.png)

!!!note
    **Maximum Access Level** 防止當使用者授予應用程式存取權限時繼承使用者存取權限的應用程式未經授權地變更架構或存取控制清單。要了解更多關於每個存取層級允許什麼以及存取層級分配給誰的資訊,請參閱 [ACL 中的存取層級](https://help.hcltechsw.com/domino/14.0.0/admin/conf_accesslevelsintheacl_c.html)。
   
## 編輯範圍

1. 在 **Scope Management** 頁面上,點擊您要編輯的範圍。
2. 在 **Edit Scope** 窗格中,編輯您要變更的詳細資訊。
3. 點擊 **Update**。

!!!note
    您只能編輯 **Description**、**Server**、**Maximum Access Level** 和 **Scope Icon**。

## 刪除範圍

1. 在 **Scope Management** 頁面上,點擊您要刪除的範圍。
2. 在 **Edit Scope** 窗格中,點擊 **Delete**。
3. 在刪除確認對話框中,點擊 **Yes**。
