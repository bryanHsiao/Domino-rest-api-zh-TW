# 將 Domino REST API 配置為 SAML 身分提供者

要能夠存取加密資源,例如電子郵件或應用程式資料庫中的機密文件,需要將 Domino REST API 配置為 SAML 身分提供者。

有兩種情況:

- Domino REST API 是唯一的身分提供者(此功能將在稍後的程式碼發布中提供)。
- Domino REST API 是額外的身分提供者(此功能將在稍後的程式碼發布中提供)。

<!--SAML is already available for you. You just need to add Domino REST API as an Identity Provider. Below is how you can do that and setup websites to use an ID Vault via SAML.-->

## 關於此任務 {: #about-this-task}

由於 SAML 已經可供您使用,此程序將指導您新增 Domino REST API 作為身分提供者並設定網站以透過 SAML 使用 ID Vault。

此程序將指導您配置

## 程序 {: #procedure}

1. 開啟 Domino Administrator。前往 **Current Server Document** 並開啟 **Configuration** 標籤。確保啟用 **Load Internet configurations from Server\Internet Sites documents**。儲存並關閉。

      ![Load Internet Configuration](../../assets/images/SAML-LoadInternetConfigurations.png)

2. 從左側面板中,選擇 **Web**,然後選擇 **Internet Sites**。點擊 **Add Internet Site** 標籤,然後從選單中選擇 **Web**。

      ![Add Internet Site](../../assets/images/SAML-AddInternetSite.png)

      現在在 **Basics** 下輸入以下內容:

      - **Organization Name**(例如: Domino REST API)
      - **Host names or addresses**: 新增您的主機名稱。
      - **Domino servers that host this site**: 新增您的伺服器名稱。

      ![Server Name](../../assets/images/SAML-ServerName.png)

      在 **Domino Web Engine** 標籤下,將 **Session authentication** 設定為 SAML。

      ![Web Engine Tab](../../assets/images/SAML-WebEngineTab.png)

      在 **Security** 標籤下,對於 **TCP Authentication**,停用 **Anonymous**。

      ![TCP Authentication](../../assets/images/SAML-TCPAuthentication.png)

      儲存並關閉。

3. 使用 idpcat.ntf 範本建立 idpcat.nsf 檔案。要執行此操作,點擊 **File**,前往 **Application** 並選擇 **New**。在 **New Application** 彈出視窗中,填寫以下詳細資訊:

      - **Server**: 從下拉清單中選擇您的伺服器。
      - **Title**: 將標題指定為 idpcat。
      - **Template**: 點擊進階範本並選擇 IdP catalog template。

      ![IdP Catalog](../../assets/images/SAML-IdPCatalog.png)

      點擊 **OK**。現在嘗試開啟 Idpconfig。要執行此操作,按 **ctrl+o**,輸入當前伺服器的名稱和檔案名稱為 "idpcat.nsf"。點擊 **Open**。

      ![idpcat](../../assets/images/SAML-idpcat.png)

      點擊 **Add IdP Config**。
      在 **Basics** 標籤下,新增以下內容:

      - **Host names or addresses mapped to this site**: 新增您的主機名稱。
      - **Service provider ID**: 新增您的伺服器 URL。
      - **Single sign-on service URL**: `https://keycloak.quattro.rocks/auth/realms/hcllabs/protocol/saml`

      您的機器上應該有 _descriptor.xml_ 檔案。使用 **Import XML file** 在此處匯入它。

      ![DescriptorXML](../../assets/images/SAML-DescriptorXML.png)

      在 **Client Settings** 標籤下,設定以下內容:

      - **Enable Windows single sign-on**: Yes
      - **Enforce TLS**: No

      ![Enforce TLS](../../assets/images/SAML-EnforceTLS.png)

      在 **Certificate Management** 標籤下,點擊 **Company name**。您應該會看到 **Create SP Certificate** 按鈕。

      ![CreateSPCertificate](../../assets/images/SAML-CreateSPCertificate.png)

      點擊 **Create SP Certificate**。系統會提示您輸入 **Company name**。提供一個唯一的名稱。同時設定以下欄位:
      **Domino URL**: 新增您的服務 URL。

      點擊 **Export SP XML** 並儲存 `ServiceProvider.xml` 以供進一步使用。

      ![Service Provider](../../assets/images/SAML-ServiceProvider.png)

      儲存並關閉。

4. 建立 ID Vault。開啟 **Domino Administrator** 並在右側導航器上展開 **ID Vaults**。

      ![Expand ID Vaults](../../assets/images/SAML-ExpandIDVaults.png)

      點擊 **Create...**。在出現的對話框中,點擊 **Next**。

      ![Create ID Vault Dialog](../../assets/images/SAML-CreateIDVaultDialog.png)

      在下一個畫面上,新增 **ID vault name** 並點擊 **Next**。

      ![ID Vault Name](../../assets/images/SAML-IDVaultName.png)

      在下一個畫面上,設定您的密碼並點擊 **Next**。

      ![ID Vault Password](../../assets/images/SAML-IDVaultPassword.png)

      在下一個畫面上,選擇 **Vault server**。

      ![Vault Server](../../assets/images/SAML-VaultServer.png)

      新增或移除可以存取 vault 的管理員。

      ![Administrator](../../assets/images/SAML-Administrator.png)

      您也可以新增或移除組織。

      ![Organization](../../assets/images/SAML-Organization.png)

      您可以指定誰有權重設密碼。

      ![Password Reset](../../assets/images/SAML-PasswordReset.png)

      點擊 **Next** 並選擇 **Create a new policy assigned to specific people or groups.**

      ![Policy](../../assets/images/SAML-Policy.png)

      您可以新增或移除可以新增或編輯 ID vault 策略設定的人員。

      ![People](../../assets/images/SAML-People.png)

      為 **Forgotten Password Help** 設定提示。

      ![Password Hint](../../assets/images/SAML-PasswordHint.png)

      現在透過點擊 **Create Vault**,將建立 vault。

   您現在需要設定您的 ID Vault。
   開啟您的 vault NSF(例如: `IBMID_VAULT\testsaml.nsf`)。透過選擇檔案點擊 **Open**。

   導航到 **Configuration** 標籤,編輯文件並在 **Web federated login approved IDP configurations** 中新增主機位址。
