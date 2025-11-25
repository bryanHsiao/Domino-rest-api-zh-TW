# 功能帳戶

有一系列端點與一般使用者 ID 無關:

- 管理控制台(端口 8889)
- 指標端點(端口 8890)
- 健康檢查(端口 8886)

    !!! tip

        您也可以使用以下環境參數配置對健康檢查(端口 8886)的存取:
        
        - HEALTHCHECK_USER
        - HEALTHCHECK_PASSWORD

要啟用對這些端點的存取,您需要功能帳戶。在客戶端上執行時,在本地上下文中使用 Domino REST API 也適用相同的情況。

將這些使用者與您的企業目錄分開有許多原因:

- 當目錄不可用時,它們需要可用。
- 它們不需要存取一般端點。

!!! note

    功能帳戶名稱是逐字的。Domino REST API 不接受您在 Domino 登入中期望的任何變體。
  

有關設定功能帳戶的資訊,請參閱[設定功能帳戶](../tutorial/installconfig/configuration/setupfunctionalaccount.md)。

<!--
## Functional users configuration file

Create a file `functionalUsers.json` in the directory `[NotesData]/keepconfig.d`. Add the following JSON structure:

![Functional Users](../assets/images/FunctionalUsers.png)

```json
{
  "identity": {
    "healthcheckAPI": {},
    "managementAPI": {},
    "metricsAPI": {},
    "singleDbModeUsers": {}
  }
}
```

In each of the sections you specify a user object in the same way:

![Functional User](../assets/images/FunctionalUser.png)

**Example 1**

```json
{
  "metrics": {
    "active": true,
    "secret": "13549ED65AD8760294B9DC898C44F8ABEED399ABB1CA7DC51E8CCFF461D56D13:32BDC8A5DF60FCE424299543DFFF408F500DB1B1EEC4FAB848AA0ED794F5D89AA65A5449EC36BF9CBF53980E4B7DF2B3A3581186E409F5B69BC0C16E51237CC8"
  }
}
```

**Example 2**

```json
{
  "John Doe": {
    "active": true,
    "CN": "CN=John Doe/O=Mauraders",
    "secret": "E4B321EBA91B7F92D9BF5EAFA5322824FEC2287B8A6C133D7C31EFB706A2BA30:1A57478185E7AF3A98F01ECA08F0BA881DBC88BEC60AE8C6F1B1CC5CC55C11A20F676E082BF2D28BB96DB5A8CFB091C767C035B380DB4CBC7D1001EA8BE01663"
  }
}
```

| Key      | Purpose                                                                      |
| -------- | ---------------------------------------------------------------------------- |
| JSON key | UserId for authentication, case sensitive, no variations. In the examples, `metrics` and `John Doe` are JSON keys. You can use other values for the JSON key.               |
| active   | true/false to temporarily disable an account.                                |
| CN       | **Optional**: Common name in X500 format. When defined, the name is for display only. You still need to login using the JSON key as your username. |
| secret   | Salted and encrypted password.                                               |

## Obtain salted passwords

The management endpoint (Port 8889) has, besides others, a utility function to salt and encrypt passwords. To access the management endpoint, you need to have a salted password already. To solve this, create a file `tempmanagement.json` in your `keepconfig.d` directory and copy in the following content:

```json
{
  "identity": {
    "managementAPI": {
      "Doctor Notes": {
        "active": true,
        "secret": "E4B321EBA91B7F92D9BF5EAFA5322824FEC2287B8A6C133D7C31EFB706A2BA30:1A57478185E7AF3A98F01ECA08F0BA881DBC88BEC60AE8C6F1B1CC5CC55C11A20F676E082BF2D28BB96DB5A8CFB091C767C035B380DB4CBC7D1001EA8BE01663"
      }
    }
  }
}
```

This creates the user "Doctor Notes" with the password `password` to access the management console.


!!! tip

    **Don't leave default passwords in your system**.
    When done with creating new salted passwords, securely back-up `tempmanagement.json` to prevent unauthorized access, and then restart Domino REST API. 
-->