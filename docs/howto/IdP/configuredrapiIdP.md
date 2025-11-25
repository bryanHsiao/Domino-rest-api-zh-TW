# 配置 Domino Rest API IdP

## 關於此任務

Domino REST API 實作了 OAuth2 提供者。以下是設定和配置 Domino REST API 的 OAuth2 提供者的指南。

## 開始之前

`oauth.nsf` 資料庫存在於您的 Domino 資料目錄中。Domino IdP 使用 `oauth.nsf` 來儲存內容和重新整理資訊。

!!! note

    - 如果您使用 Domino+Domino REST API docker 映像,`oauth.nsf` 應該已經在映像中,但可能尚未完全配置。
    - 如果由於某種原因您需要建立 `oauth.nsf`,請參閱[設定 oauth.nsf](../../references/security//setupoauthnsf.md),並將其儲存在您的 Domino 資料目錄中。

--8<-- "onclientids.md"

## 程序

1. 配置 Domino REST API 以存取 `oauth.nsf`。

      1. 使用文字編輯器建立 `oauth.json` 檔案。
      2. 將以下 JSON 物件複製到 JSON 檔案中。

         ```json
         {
         "oauth": {
            "active": true,
            "database": "oauth.nsf",
            "url": "https://sample.keep.io:8880",
            "authCodeExpiresIn": 120,
            "accessTokenExpiresIn": 3600,
            "refreshTokenExpiresIn": 525600
            }
         }
         ```

         有關更多資訊,請參閱下表:

         | 屬性 | 描述 |
         | :---------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
         | `active`                | **必填** <br><br>它具有一個布林值,指示提供的令牌現在是否處於活動狀態。如果令牌是由此授權伺服器發行的,未被使用者撤銷,並且尚未過期,則該值應為 `true`。 |
         | `database`              | 儲存授權詳細資訊的 `nsf` 檔案。 |
         | `url`                   | 伺服器 URL |
         | `authCodeExpiresIn`     | 程式碼到期時間(以秒為單位)。 |
         | `accessTokenExpiresIn`  | 存取令牌到期時間(以秒為單位)。 |
         | `refreshTokenExpiresIn` | 重新整理令牌到期時間(以秒為單位)。 |

      3. 變更 `url` 參數的值以符合您的 Domino REST API 主機。

         **上述 JSON 物件中指示的 `url` 值僅為範例值**。

      4. **(可選)** 根據需要調整到期時間值。
      5. 將 JSON 檔案儲存在位於 Domino 資料目錄中的 `keepconfig.d` 目錄中。

         如果 `keepconfig.d` 目錄尚不存在,您需要建立它。

      6. 重新啟動 Domino REST API。

2. 為 ACL 項目新增 `OAuthAdmin` 角色。

      請務必徹底檢查 ACL。

      - 預設情況下,配置的存取層級為 `Author`,具有建立資訊的能力但無法刪除它。
      - 所有涉及的伺服器必須至少具有 `Editor` 存取層級並分配 `OAuthAdmin` 角色。如果您**沒有**此角色,您將只能看到您的文件或記錄。
      - 需要疑難排解功能的管理員應具有 `Editor` 存取層級並分配 `OAuthAdmin` 角色。

      - [強制執行一致的 ACL](https://help.hcltechsw.com/domino/14.0.0/admin/conf_enforcingaconsistentaccesscontrollist_t.html?hl=consistent%2Cacl)。
      - 確保資料庫已複製到所有涉及的伺服器。
