# 設定 oauth.nsf

## 關於此任務 {: #about-this-task}

此程序指導您從範本建立和設定 `oauth.nsf`。

## 程序 {: #procedure}

從範本建立 `oauth.nsf`

1. 啟動 Notes 客戶端。
2. 前往 **File > Application > New** 或按 **Ctrl+N**。

    1. 選擇目標伺服器。
    2. 將檔案名稱設定為 `oauth.nsf`。
    3. 根據您的需要設定標題。
    4. 選擇 `KeepOauth.ntf` 作為應用程式範本。

3. 使用您的 Notes 客戶端將角色 `[OAuthAdmin]` 分配給伺服器和您的管理使用者或使用者群組。我們建議使用 `[LocalKeepAdmins]`。
4. 確保有一個類型為 `server` 的存取控制清單 (ACL) 條目,該條目具有 `Manager` 存取權限和 `OAuthAdmin` 角色。確保選擇對應 `OAuthAdmin` 的核取方塊。

    ![Domino REST API oauth.nsf ACL](../../assets/images/keep-oauthnsf-acl.png)

!!! note

    設定 `oauth.nsf` 之後,您必須對其進行配置。有關配置詳細資訊,請參閱[啟用 OAuth](../../tutorial/walkthrough/lab-11.md#enable-oauth)。

## 其他詳細資訊 {: #additional-details}

如果您無法將 Notes 客戶端連接到您的 Domino 伺服器:

1. 將 `oauth.nsf` 新增到您的 Domino REST API 資料庫列表中。
2. 使用 postman 或 curl 新增 `OAuthAdmin` 角色。請參閱以下範例,但請注意,為了清晰起見,已移除標頭:

```json
curl --location --request PUT 'http://yourkeepserver.io:8880/api/admin-v1/acl/entries/CN%3Dyourkeepserver%2FO%3Dyourorg?dataSource=oauth.nsf' \
--data-raw '{
    "name": "CN=yourkeepserver/O=yourorg",
    "level": "MANAGER",
    "roles": ["OAuthAdmin"],
    "type": "SERVER",
    "flags": ["NODELETE"]
}'
```

!!! note

    範例中 URL 中 `/entries/` 之後和 `?dataSource` 之前的部分必須進行 [URL 編碼](https://en.wikipedia.org/wiki/Percent-encoding)。
