# 檢查 Domino REST API 設定

--8<-- "future.md"

## 關於此任務

此程序將指導您如何檢查 Domino REST API 設定。

## 開始之前

您必須有權存取 **Management console**。

!!! note

         - 確保 **Management console** 是安全的。有關更多資訊,請參閱[功能帳戶](../../references/functionalUsers.md)。
         - **Management console** 的憑證不是由配置的 IdP 管理,而是從[功能帳戶的配置](../../references/functionalUsers.md)衍生的。

## 程序

<!-- prettier-ignore -->
!!!note
    確保 **Management console** 是安全的。有關更多資訊,請參閱[功能帳戶](../../references/functionalUsers.md)。

1. 登入 **Management console**(連接埠 8889)。

   ![Management console](../../assets/images/mngmntconsole.png)

    <!-- prettier-ignore -->
    !!! note  
         management console 的憑證不是由配置的 IdP 管理,而是從[功能帳戶的配置](../../references/functionalUsers.md)衍生的。

2. 點擊 **Config**。config 標籤開啟,以 JSON 格式顯示 Domino REST API 設定。 