# 釋放暫停的使用者

## 關於此任務 {: #about-this-task}

在存取 **Admin UI** 時輸入錯誤憑證超過預定次數(預設為五次)的使用者將被鎖定 60 分鐘。此程序將指導您識別這些使用者並將他們從鎖定中釋放,以便他們可以存取 **Admin UI** 而無需等待 60 分鐘過去。

## 開始之前 {: #before-you-begin}

您必須有權存取 **Management console**。

!!! note
     - 確保 **Management console** 是安全的。有關更多資訊,請參閱[功能帳戶](../../references/functionalUsers.md)。
     - **Management console** 的憑證不是由配置的 IdP 管理,而是從[功能帳戶的配置](../../references/functionalUsers.md)衍生的。


## 程序 {: #procedure}

1. 登入 **Management console**(連接埠 8889)。

    ![Management console](../../assets/images/mngmntconsole.png)

2. 點擊 **Suspended users**。**Temporary Suspended Users** 頁面開啟。

    **Temporary Suspended Users** 頁面顯示暫停使用者的使用者名稱、第一次失敗嘗試的日期和時間,以及失敗嘗試的次數。

    ![Temporary Suspended Users](../../assets/images/tempuser.png)

3. 點擊與您想要解除封鎖的臨時暫停使用者對應的 **Release**,以便該使用者現在可以存取 **Admin UI** 而無需等待鎖定期結束。 
