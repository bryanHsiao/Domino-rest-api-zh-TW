# 測試公式

## 關於此任務 {: #about-this-task}

引導您測試使用者是否根據 **Admin UI** 中 **Mode Settings** 的 **Formula for Read Access**、**Formula for Write Access** 和 **Formula for Delete Access** 對資料庫表單具有讀取、寫入和刪除存取權限。

![Mode Settings](../../assets/images/modeformula.png){: style="height:75%;width:75%"}

## 開始之前 {: #before-you-begin}

- 取得要測試其存取權限的使用者的階層式或標準名稱。
- 取得要測試使用者存取權限的資料庫表單的 UNID。
- 前往 **Admin UI** 中的資料庫表單 **Access Mode** 頁面。有關更多資訊,請參閱[變更表單設定](../../references/usingwebui/schemaui.md#change-form-configuration)。

## 程序 {: #procedure}

1. 在 **Mode Settings** 下,點擊 **Test Formulas**。**Test Formulas** 窗格開啟。
2. 選擇與您要測試的公式對應的核取方塊。
3. 在 **User Name** 文字方塊中以階層式格式或標準格式輸入您要測試其存取權限的使用者名稱。
4. 在 **Document Id** 文字方塊中輸入文件或資料庫表單的 UNID。
5. 點擊 **Run Test**。

![Test Formulas](../../assets/images/testformula.png){: style="height:50%;width:50%"}

!!! note

    測試會考慮使用者相對於 Domino 資料庫的已分配存取層級。

## 預期結果 {: #expected-result}

讀取和寫入存取的預設公式是 [`@True`](https://help.hcl-software.com/dom_designer/14.0.0/basic/H_TRUE.html),而刪除存取的預設公式是 [`@False`](https://help.hcl-software.com/dom_designer/14.0.0/basic/H_FALSE.html)。如果測試的使用者對資料庫表單具有讀取和寫入存取權限,但沒有刪除存取權限,則測試結果應如下所示:

![Test Formulas](../../assets/images/testformula1.png){: style="height:50%;width:50%"}

## 其他資訊 {: #additional-information}

您還可以根據 Formula Language 將公式新增到 **On Save Formula** 和 **On Load Formula**,並使用相同的程序對其進行測試。有關更多資訊,請參閱 [Formula Language](https://help.hcl-software.com/dom_designer/14.0.0/basic/H_NOTES_FORMULA_LANGUAGE.html)。
