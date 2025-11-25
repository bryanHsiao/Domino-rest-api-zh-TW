# JWT 多伺服器

## 關於此任務

API 使用 JWT Bearer 令牌進行驗證,但由於存取令牌來自不同的令牌伺服器,因此需要變更令牌的驗證。 

## 開始之前

您必須有權存取 **Management console**。

!!! note
     - 確保 **Management console** 是安全的。有關更多資訊,請參閱[功能帳戶](../../references/functionalUsers.md)。
     - **Management console** 的憑證不是由配置的 IdP 管理,而是從[功能帳戶的配置](../../references/functionalUsers.md)衍生的。

## 程序

1. 登入 Management console(連接埠 8889)。

2. 在 **Certificate Name** 中輸入您想要稱呼此憑證的名稱。不要使用空格或特殊字元。

    - 例如: MultiDomain

3. 點擊 **Create IdP certificate**。
    
    Domino REST API 在此伺服器的 `[notesdata]/keepconfig.d` 目錄中生成 4 個檔案:

    - MultiDomain.cert.pem
    - MultiDomain.json
    - MultiDomain.private.key.pem
    - MultiDomain.public.key.pem

5. 將這 4 個檔案複製到您的其他 Domino 伺服器的 `[notesdata]/keepconfig.d` 目錄中。
6. 使用此新配置在所有伺服器上重新啟動 Domino REST API,現在共享相同的 JWT 金鑰。


