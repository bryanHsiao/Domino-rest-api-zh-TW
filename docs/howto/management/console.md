# 使用 Domino 控制台

**Domino Console** 讓管理員可以向 Domino 伺服器發送命令並監聽來自 Domino 伺服器的訊息。**Domino Console** 可以從 **Management console** 開啟,並具有_遠端控制台功能_,讓管理員可以從 Domino 伺服器取得即時命令回應和日誌。_遠端控制台功能_還可以即時向其他 Domino 控制台發送和接收訊息,並查看其他 Domino 控制台與 Domino 伺服器之間的互動。

## 關於此任務 {: #about-this-task}

本主題將指導您使用 Domino 控制台的不同功能。

## 開始之前 {: #before-you-begin}

您必須透過將 `DEBUG_ALLOW_REMOTE_CON_SERVER=1` 新增到伺服器的 **notes.ini** 來啟用遠端控制台功能。

## 程序 {: #procedures}

### 開啟 Domino 控制台 {: #open-the-domino-console}

<!-- prettier-ignore -->
!!! note

    確保 **Management console** 是安全的。有關更多資訊,請參閱[功能帳戶](../../references/functionalUsers.md)。

1. 登入 **Management console**(連接埠 8889)。

      ![Management console](../../assets/images/mngmntconsole.png)

      請注意,management console 的憑證不是由設定的 IdP 管理,而是從[功能帳戶的設定](../../references/functionalUsers.md)衍生的。

2. 點擊 **Console**。**Domino Console** 開啟。

      ![Console page](../../assets/images/consolepage.png)

### 顯示 Domino 伺服器命令 {: #show-the-domino-server-commands}

在 **Domino Console** 上,在 **Enter command** 文字方塊中輸入 `help`,然後按 **Enter** 或點擊 **Send**。

命令輸出顯示伺服器命令、其對應的描述、參數(如果有)和正確的語法。

### 查看即時控制台輸出 {: #see-live-console-output}

在 **Domino Console** 上,選擇 **Live** 核取方塊。

命令輸出顯示 `web socket opened` 訊息。當清除 **Live** 核取方塊時,命令輸出顯示 `Live connection closed` 和 `web socket closed` 訊息。

### 向 Domino 伺服器發送命令 {: #send-commands-to-the-domino-server}

在 **Domino Console** 上,在 **Enter command** 文字方塊中輸入 Domino 伺服器命令,然後按 **Enter** 或點擊 **Send**。

<!-- prettier-ignore -->
!!! note

    即使您不選擇 **Live** 核取方塊,也會顯示輸入命令的輸出。

當啟用 _Live_ 功能時,命令輸出顯示來自 Domino 伺服器的對應命令回應。當停用時,命令會執行,但您可能無法取得命令回應。

### 顯示和輸入先前輸入的命令 {: #show-and-enter-previously-entered-commands}

1. 在 **Domino Console** 視窗上,點擊 **Enter command** 文字方塊末尾的 **V**。**Command history** 對話框開啟並顯示先前輸入的命令清單。
2. 從 **Command history** 對話框中顯示的清單中選擇一個命令,以將其輸入到 **Enter command** 文字方塊中。
3. 按 **Enter** 或點擊 **Send**。
