# Lab 05 - 建立應用程式

!!! tip

    *Application* (應用程式) 是當您想要使用 Domino 內建的 Identity Provider (IdP) 功能時所需的設定。IdP 是基於 **OAuth** 的 Identity 標準的一部分。

## 您將學到什麼 {: #what-youll-learn}

如何為應用程式設定憑證，以便它能以有限的權限 *代表您* 登入。

## 開始之前 {: #before-you-begin}

- 您已完成 [Lab 04 - 額外的 scope 和 schema](lab-04.md)。
- 您的 Domino 伺服器必須正在執行。

## 程序 {: #procedure}

### 建立應用程式 {: #create-an-app}

1. 在 **Admin UI** 中，選擇 **Application Management - OAUTH** 或從導航窗格點擊 **Applications**。
2. 在 **Application Management** 頁面上，點擊 **Add Application**。
3. 如下圖所示填寫欄位。

    ![Create application](img/createApp.png){: style="height:40%;width:40%"}

    !!! note

        - Callback URLs 必須由開發人員或管理員提供，且必須相符。
        - 根據需要新增 scopes。**您可以指定一個或多個目前不存在的 scopes。但是，請確保在應用程式使用之前建立這些 scopes**。

4. 點擊 **Add**。應用程式將儲存在應用程式列表中。

或者，您可以使用 `POST` 到 `/api/setup-v1/admin/application`

```json
{
  "client_name": "XYTraining",
  "description": "The external Training APP",
  "redirect_uris": ["http://localhost:3000/auth/callback"],
  "client_uri": "https://www.spiegel.de",
  "scope": "trainingcorp",
  "logo_uri": "cathedral",
  "status": "isActive",
  "contacts": ["Doctor.Notes@projectkeep.io"]
}
```

### 生成應用程式密碼 (App Secret) {: #generate-app-secret}

- 點擊 **Click to Generate Secret**。

    ![Create a secret](img/Secret01.png)

    生成的密碼將顯示在應用程式上。

    ![See secret](img/Secret02.png)

    !!! note

        寫下或記下 App Secret 和 App Id。

或者，您可以使用 `POST` 到 `/api/setup-v1/admin/application/{{CLIENT_ID}}/secret?force=true`

```json
{
  "client_id": "{{CLIENT_ID}}",
  "status": "isActive"
}
```

!!! warning

    **無法再次檢索 App Secrets**。

    一旦您離開顯示 App Secret 的應用程式畫面，生成的密碼將無法再存取，因為它是使用加鹽雜湊 (salted hashing) 安全儲存的，無法還原為原始形式。

## 如何驗證 {: #how-to-verify}

- 應用程式出現在 **Admin UI** 中。
- 應用程式出現在 Domino REST API 登陸畫面上。

## 探索事項 {: #things-to-explore}

- [Domino REST API 文件](https://opensource.hcltechsw.com/Domino-rest-api/index.html)

- [Discord 討論區](https://discord.com/invite/jmRHpDRnH4)

- 在 Postman 中探索建立/檢索應用程式。
- 重置密碼。
- 在 Postman 中執行 OAuth dance。

## 下一步 {: #next-step}

前往 [Lab 06 - 建立 NodeJS 應用程式](lab-06.md)。

<!--
Rationale: "Application" is the configuration you need when you want to use Domino's build in Identity Provider (IdP) functionality. IdP is part of the **OAuth** based Identity standard

## Duration 10 min

## What you will learn

Configure credentials, so an application can login _on your behalf_ with a limited set of permissions. Needed for lab 6.

## Prerequisites

- Lab 04 completed
- Domino running

## Steps in  creating app in Admin UI

1. Go to **Application** navigation pane and click **Add Application**.
2. Fill in the fields according to below image.

    ![Create application](img/createApp.png)

    - The callback URLs need to be provided by the application developer/admin and need to match
    - Add scopes as desired

    !!! note "Scopes need to exist"
        
        You can specify one or more scopes that don't exist (yet). Just make sure they do once the application shall be used.

3. Click **Add**. The app save in the app list.

Alternative `POST` to `/api/setup-v1/admin/application`

```json
{
  "client_name": "XYTraining",
  "description": "The external Training APP",
  "redirect_uris": ["http://localhost:3000/auth/callback"],
  "client_uri": "https://www.spiegel.de",
  "scope": "trainingcorp",
  "logo_uri": "cathedral",
  "status": "isActive",
  "contacts": ["Doctor.Notes@projectkeep.io"]
}
```

### Generate Application Secret

1. Click **Click to Generate Secret**. 

    ![Create a secret](img/Secret01.png)


2. The generated secret will be shown on the app.

    ![See secret](img/Secret02.png)

    !!!note
        Write or note the App Secret and App Id.


Alternative `POST` to `/api/setup-v1/admin/application/{{CLIENT_ID}}/secret?force=true`

```json
{
  "client_id": "{{CLIENT_ID}}",
  "status": "isActive"
}
```

!!! warning "App Secrets can't be retrieved"

    Once you switch away from the App screen where you saw the "App Secret", it is gone. We store and save it salted and hashed and can't transform it back

## How to check

- App shows up in Admin UI.
- App shows up in landing screen.

## Things to explore

- [Domino REST API documentation](https://opensource.hcltechsw.com/Domino-rest-api/index.html)

- [Discord discussion](https://discord.com/invite/jmRHpDRnH4)

- Explore creating / retrieving app in Postman.
- Reset the secret.
- Do the OAuth dance in Postman.
-->