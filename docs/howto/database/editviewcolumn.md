# 編輯 schema 的資料庫視圖

## 關於此任務 {: #about-this-task}

!!! note

    如果資料庫視圖設計符合您的要求,則不需要編輯資料庫視圖。只有當您想要選擇特定欄位或為欄位指定有意義的外部名稱時才需要編輯它。

這些程序將指導您編輯 schema 的資料庫視圖,以便您可以:

- 選擇要包含在視圖中的欄位
- 編輯每個選定欄位的外部名稱
- 將編輯過的視圖重設為其初始狀態

## 開始之前 {: #before-you-begin}

視圖應處於 **Active** 狀態。有關更多資訊,請參閱[啟用視圖](../../references/usingwebui/schemaui.md#activate-a-view)。

## 程序 {: #procedures}

### 編輯視圖 {: #to-edit-a-view}

1. 登入 Domino REST API **Admin UI** 並點擊 **Database Management - REST API**。
2. 在 **Schema Management** 頁面上選擇一個 schema。
3. 從選單列點擊 **Database Views**。 
4. 點擊與您想要編輯的視圖名稱對應的鉛筆圖示。**Edit (view name) Columns** 頁面開啟。
5. 從左側窗格中,選擇您想要包含在視圖中的欄位。選定欄位的名稱應出現在右側窗格的 **Column Name** 下。

    !!! tip

        - 您選擇欄位名稱的順序對應於欄位的順序。
        - 如果您想要新增所有欄位,請點擊 **Add All**。 
        - 要刪除選定的欄位,請點擊對應的垃圾桶圖示。 

    ![Edit view name column](../../assets/images/editviewcolumn.png){: style="height:90%;width:90%"}

6. **(可選)** 透過在 **External Name** 下的對應文字欄位中輸入名稱來設定選定欄位的外部名稱。

    !!!note
        **External Name** 下與選定欄位對應的文字欄位以唯讀格式顯示欄位名稱、欄位標題或欄位的設定外部名稱。

7. 點擊 **Save**。通知會告知您 schema 已成功更新。

更新後的視圖現在僅顯示您選擇的欄位。在 **Database Views** 標籤上,編輯過的視圖會以粗體字型顯示,表示它已被編輯。將滑鼠懸停在它旁邊的問號圖示上,會顯示一則通知,確認已進行變更。

<!--![Updated view](../../assets/images/updateddbview.png){: style="height:80%;width:80%"}-->
![Updated view](../../assets/images/ListOfViews1.png){: style="height:90%;width:90%"}

### 重設編輯過的視圖 {: #to-reset-an-edited-view}

1. 登入 Domino REST API **Admin UI** 並點擊 **Database Management - REST API**。
2. 在 **Schema Management** 頁面上,選擇一個 schema。
3. 從選單列點擊 **Database Views**。
4. 點擊與您想要重設的編輯過視圖名稱對應的鉛筆圖示。**Edit (view name) Columns** 頁面開啟。
5. 點擊 **Reset**。確認對話框出現。
6. 點擊 **Yes**。通知會告知您 schema 已成功更新。

視圖重設為其初始狀態,顯示其所有欄位。
