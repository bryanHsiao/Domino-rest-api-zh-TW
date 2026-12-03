# Lab 10 - 配置 JWT

預設情況下，Domino REST API 使用隨機的對稱 JWT 簽署金鑰，該金鑰在每次 API 服務重新啟動時都會變更。這種方法對於測試和單一伺服器使用來說運作良好。但是，它不適合多伺服器操作或 IdP 使用。

## 您將學到什麼 {: #what-youll-learn}

- 了解 Domino REST API 配置如何運作。
- 了解 8880 埠以外的額外端點。
- 如何使用管理控制台 (Management console)。

## 開始之前 {: #before-you-begin}

您的 Domino 伺服器必須正在運行。

## 程序 {: #procedure}

1. 存取 [http://localhost:8889](http://localhost:8889)。

    ![Management console](../../assets/images/mngmntconsole.png){: style="height:70%;width:70%"}

2. 在 **Certificate Name** 欄位中輸入名稱，然後點擊 **Create IdP Certificate**。

    !!! note

        輸入的名稱不應包含空格或特殊字元。

3. 重新啟動 Domino REST API。

## 如何驗證 {: #how-to-verify}

- 檢查 `keepconfig.d` 目錄。您應該會看到與輸入的憑證名稱相符的新檔案。

    例如，如果您輸入 `KeepLabIdP` 作為您的憑證名稱，您應該會在 `keepconfig.d` 中看到以下檔案：
    
    - `KeepLabIdP.json`
    - `KeepLabIdP.cert.pem`
    - `KeepLabIdP.private.key.pem`
    - `KeepLabIdP.public.key.pem`

- 重新啟動 Domino REST API 後，JWT 提供者會變更。有關更多資訊，請參閱 [登入 REST API](lab-01.md)。

當您將這些檔案複製到另一台伺服器時，由第一台伺服器簽發的 JWT 也將被第二台伺服器識別並接受。如果核心 Domino 配置為使用 JWT，這也適用於 Domino HTTP 任務。

檢查 [`http://localhost:8880/.well-known/openid-configuration`](http://localhost:8880/.well-known/openid-configuration)。

![OpenID config](img/Openidconfig.png){: style="height:70%;width:70%"}

## 探索事項 {: #things-to-explore}

- [Domino REST API 文件](https://opensource.hcltechsw.com/Domino-rest-api/index.html)

- [Discord 討論區](https://discord.com/invite/jmRHpDRnH4)

- 將生成的檔案複製到另一台伺服器並嘗試跨伺服器登入。

## 下一步 {: #next-step}

前往 [Lab 11 - Domino REST API 配置](lab-11.md)。

<!--

Out of the box KEEP uses a random symmetrical JWT signing key, that's changed on any reboot of the API. This is OK for test and single server use, but not for multi-server operation or use as IdP.

## Duration 20 min

## What you will learn

- How KEEP configuration works
- Additional endpoints beyond 8880
- Use the management UI

## Prerequisites

- Domino running

## Steps

- Access [http://localhost:8889](http://localhost:8889)

![ManagementConsole](img/ManagementConsole.png)

- Fill in **Certificate Name**, and click **Create IdP Certificate**.
- Restart Domino REST API. 

## How to check

- New files in `keepconfig.d`, such as when you filled in `KeepLabIdP` as Certificate Name, you end up with:
    - `KeepLabIdP.json`
    - `KeepLabIdP.cert.pem`
    - `KeepLabIdP.private.key.pem`
    - `KeepLabIdP.public.key.pem`
- on restart keep: JWT provider changes (see login in KEEP).

When you copy these files to another server, the JWT issued by the first server will be accepted by the second server as well. This extends to the Domino HTTP task if core Domino is configured for JWT.

Check [`http://localhost:8880/.well-known/openid-configuration`](http://localhost:8880/.well-known/openid-configuration).

![OpenID config](img/Openidconfig.png)

## Things to explore

- [Domino REST API documentation](https://opensource.hcltechsw.com/Domino-rest-api/index.html)

- [Discord discussion](https://discord.com/invite/jmRHpDRnH4)

- Copy files generated to another server and try cross login.
-->