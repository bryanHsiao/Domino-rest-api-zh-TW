# 功能帳戶

有一系列端點與一般使用者 ID 無關:

- 管理控制台(連接埠 8889)
- 指標端點(連接埠 8890)
- 健康檢查(連接埠 8886)

    !!! tip

        您也可以使用以下環境參數設定對健康檢查(連接埠 8886)的存取:
        
        - HEALTHCHECK_USER
        - HEALTHCHECK_PASSWORD

要啟用對這些端點的存取,您需要功能帳戶。在用戶端上執行時,在本地上下文中使用 Domino REST API 也適用相同的情況。

將這些使用者與您的企業目錄分開有許多原因:

- 當目錄不可用時,它們需要可用。
- 它們不需要存取一般端點。

!!! note

    功能帳戶名稱必須逐字完全相符。Domino REST API 不接受您在 Domino 登入中期望的任何變體。
  
有關設定功能帳戶的資訊,請參閱[設定功能帳戶](../tutorial/installconfig/configuration/setupfunctionalaccount.md)。
