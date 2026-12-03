# 識別具有有效 JWT 權杖的已知使用者

## 關於此任務 {: #about-this-task}

指導您如何識別具有有效 JWT 權杖的已知使用者。 

## 開始之前 {: #before-you-begin}

您必須有權存取 **Management console**。

!!! note
     - 確保 **Management console** 是安全的。有關更多資訊,請參閱[功能帳戶](../../references/functionalUsers.md)。
     - **Management console** 的憑證不是由設定的 IdP 管理,而是從[功能帳戶的設定](../../references/functionalUsers.md)衍生的。

## 程序 {: #procedure}

1. 登入 **Management console**(連接埠 8889)。
   
    ![Management console](../../assets/images/mngmntconsole.png)

2. 點擊 **Users**。**Known users with valid JWT Token** 頁面開啟。 

    ![Known users with valid JWT Token page](../../assets/images/mcuser1.png)

    **Known users with valid JWT Token** 頁面包含以下欄位:
    
    |欄位名稱     |描述|
    |:---|:---|
    |User|它以規範格式顯示擁有或曾經擁有有效 JWT 權杖的已知使用者的使用者名稱。|
    |First seen|它顯示已知使用者首次登入 Domino REST API 的日期和時間。</br></br>後續行指示自已知使用者首次登入 Domino REST API 以來經過了多長時間,基於開啟或重新整理 **Users** 標籤後的伺服器時間。|
    |Last seen|它顯示已知使用者登出 Domino REST API 或關閉 Domino REST API 的日期和時間。</br></br>後續行指示自已知使用者登出或關閉 Domino REST API 以來經過了多長時間,基於開啟或重新整理 **Users** 標籤後的伺服器時間。|
    |Expiry|它顯示使用者的 JWT 權杖有效性開始的日期和時間。</br></br>後續行指示 JWT 權杖將在多長時間後到期或 JWT 權杖已到期多長時間,基於開啟或重新整理 **Users** 標籤後的伺服器時間。|

    !!!note
        如果使用者在權杖到期後存取 Domino REST API,使用者必須經過登入過程。
