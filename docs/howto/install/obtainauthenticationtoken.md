# 從 HCL Container Repository 取得驗證令牌

## 關於此程序 {: #about-this-procedure}

Domino REST API 的容器映像<!--和 Helm charts-->可以從 HCL Container Repository 拉取。這需要您從 HCL Container Repository 取得驗證令牌。此程序將指導您如何取得驗證令牌或密碼。

## 取得驗證令牌 {: #to-obtain-your-authentication-token}

1. 前往 [HCL Container Repository](https://hclcr.io/ "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../assets/images/external-link.svg){: style="height:15px;width:15px"}。

2. 在登入頁面上,點擊 **LOGIN VIA OIDC Provider**,然後使用您的公司電子郵件地址登入。
3. 在 **Projects** 頁面上,點擊您的使用者名稱並選擇 **User Profile**。

    ![User profile](../../assets/images/harborproject.png)

4. 在 **User Profile** 對話框中,透過點擊複製圖示來複製 **CLI secret** 的值。

    ![User profile dialog](../../assets/images/userprofile.png)

5. 儲存 **CLI secret** 值,因為您將在使用 Docker 或 Helm CLI 存取 HCL Container Repository 時將其用作驗證令牌或密碼。
6. 記下您的電子郵件地址或使用者名稱在 **User Profile** 對話框中的確切寫法,因為使用者電子郵件的驗證區分大小寫。
