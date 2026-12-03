# JWT 多伺服器

## 關於此任務 {: #about-this-task}

API 使用 JWT Bearer 權杖進行驗證,但由於存取權杖來自不同的權杖伺服器,因此需要變更權杖的驗證。 

本指南將引導您在多台 Domino 伺服器上設定 Domino REST API,使其使用相同的 JWT 金鑰。

## 開始之前 {: #before-you-begin}

您必須有權存取 **Management console**。

!!! note

    - 確保 **Management console** 是安全的。有關更多資訊,請參閱[功能帳戶](../../references/functionalUsers.md)。
    - **Management console** 的憑證不是由設定的 IdP 管理,而是從[功能帳戶的設定](../../references/functionalUsers.md)衍生的。

## 程序 {: #procedure}

1. 登入 Management console(連接埠 8889)。

2. 在 **Certificate Name** 中輸入您想要稱呼此憑證的名稱。不要使用空格或特殊字元。

    - 例如: MultiDomain

3. 點擊 **Create IdP certificate**。

    Domino REST API 在此伺服器的 `keepconfig.d` 目錄中生成 4 個檔案:

    - MultiDomain.cert.pem
    - MultiDomain.json
    - MultiDomain.private.key.pem
    - MultiDomain.public.key.pem

4. 將這 4 個檔案複製到您的其他 Domino 伺服器的 `keepconfig.d` 目錄中。

5. 在所有伺服器上重新啟動 Domino REST API 以套用新設定。這些伺服器現在共享相同的 JWT 金鑰。
