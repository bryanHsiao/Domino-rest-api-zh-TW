# Lab 01 - 登入 REST API

## 您將學到什麼 {: #what-youll-learn}

登入 Domino REST API 的四種不同方式。

## 開始之前 {: #before-you-begin}

您已經：

- 完成 [Lab 0 - 概覽](lab-00.md)
- 有一個正在執行且 REST API 已啟用的 Domino 伺服器
- 下載 KEEP 工具：Mac/Linux 用 [`keep`](../downloads/keep) 或 Windows 用 [`keep.cmd`](../downloads/keep.cmd)。

## 程序 {: #procedure}

### 設定權限 {: #set-permissions}

資料庫 `KeepConfig.nsf` 使用群組 `LocalKeepAdmins` 進行存取控制。您需要在您的 Domino 目錄中建立此群組，並將您的使用者帳戶指派給此群組。

!!! note

    以下步驟使用 "KEEP Admin" 和 "passw0rd" 作為憑證。請將其替換為您 Domino 伺服器上的管理員使用者。

### 登入 REST API {: #log-in-to-the-rest-api}

#### 使用命令列登入 {: #log-in-using-the-command-line}

執行以下 curl 命令進行登入。

```bash
curl --location --request POST "http://localhost:8880/api/v1/auth" \
   --header 'Content-Type: application/json' \
   --data-raw '{"username" : "KEEP Admin", "password" : "passw0rd"}'
```

!!! note

    上面的 curl 命令是一行。為了提高可讀性，使用「續行字元」將其分成多行。在 macOS/Linux 上是 `\`。在 Windows 上是 `^`。

或者，使用 `keep login` 命令。

登入成功後，您將收到一個包含 token 的 JSON 回應，您可以在 [jwt.io](https://jwt.io/) 上進行驗證。

![Successful local login](img/localLogin.png){: style="height:70%;width:70%"}

#### 使用 Swagger UI 登入 {: #log-in-using-swagger-ui}

1. 存取 Domino REST API 登陸頁面上的第二個磚塊。

    ![Access to Swagger](img/swagger1.png){: style="height:70%;width:70%"}

2. 確保您擁有正確的連接埠、通訊協定和主機。對於本地安裝，設定如下：

    | 變數 | 必要值 |
    | -------- | -------------- |
    | port     | 8880           |
    | protocol | http           |
    | host     | localhost      |

    ![Access to Swagger](img/swagger2.png){: style="height:70%;width:70%"}

3. 向下捲動至 `authentication` 並展開 `authLogin`。填寫使用者名稱和密碼，然後點擊 **Execute**。

    ![Access to Swagger](../../assets/images/ApiSwaggerLogin.png){: style="height:70%;width:70%"}

4. 將生成的 bearer token 複製到點擊 ![Access to Swagger](img/swagger4.png){: style="height:15%;width:15%"} 按鈕後開啟的表單中。

    ![Access to Swagger](../../assets/images/TokenJwt1.png){: style="height:70%;width:70%"}

5. 點擊 **Authorize**。

#### 登入 Admin UI {: #log-in-to-admin-ui}

1. 存取 Domino REST API 登陸頁面上的第一個磚塊。

    ![Access to Swagger](img/swagger11.png){: style="height:70%;width:70%"}

2. 填寫您的使用者名稱和密碼，然後點擊 **LOGIN**。

    ![Admin Login](../../assets/images/AdminLogin.png){: style="height:70%;width:70%"}

    登入成功後將顯示 **Admin UI**。

    ![Admin UI](../../assets/images/AdminLanding.png){: style="height:70%;width:70%"}

### 使用 Postman 登入 {: #log-in-using-postman}

!!! note

    確保您已下載 Postman [集合](../downloads/dachnug2023.postman_collection.json) 和 [環境](../downloads/dachnug2023.postman_environment.json)，並已將它們匯入 Postman。

- 啟動 Postman，開啟 Lab1 資料夾，並執行標記為 *Login* 的第一個項目。

    登入成功將顯示 bearer token 和 4 個通過的測試。

    ![Postman login](img/PostmanLogin.png){: style="height:60%;width:60%"}

## 如何驗證 {: #how-to-verify}

對於傳回 bearer token 的方法，複製 token 並在 [JWT Token checker](https://jwt.io/) 中進行驗證。請注意，每個 token 都有不同的開始時間和結束時間。

## 探索事項 {: #things-to-explore}

- [Domino REST API 文件](https://opensource.hcltechsw.com/Domino-rest-api/index.html)

- [Discord 討論區](https://discord.com/invite/jmRHpDRnH4)

- 使用 curl 呼叫 `/api` 端點。
- 檢查 Swagger UI 中的不同 OpenAPI 集合。
- 檢查提供無效憑證時會發生什麼。
- 存取一個端點，例如 `/api/v1/scopes`，然後存取登出端點並重試。

## 下一步 {: #next-step}

前往 [Lab 02 - 快速設定](lab-02.md)。
<!--
## Duration 10 min

## What you will learn

Four ways to login to the REST API

## Prerequisites

- Lab 0 completed
- Domino with REST running

- downloaded `keep` or `keep.cmd` [from here](downloadindex.md)

## Steps in logging in to the REST API

### Set permissions

The database `KeepConfig.nsf` uses the group `LocalKeepAdmins` for access control. So create that group in your Domino directory and assign your user to it.

!!! note "Use your own credentials"

    The steps below use "KEEP Admin" and "passw0rd" as credentials.
    Replace those with the admin user on your Domino server.

### Login using the command line

```bash
curl --location --request POST "http://localhost:8880/api/v1/auth" \
   --header 'Content-Type: application/json' \
   --data-raw '{"username" : "KEEP Admin", "password" : "passw0rd"}'
```

!!! note "All on one line"

    The command above is one line. To make it more readable, it is broken
    into multiple lines using the "continuation character". On macOS/Linux
    that is `\`. On Windows, that is `^`.

Alternative type `keep login`

You will, on successful login, receive a JSON response that you can verify on [jwt.io](https://jwt.io/).

![Successful local login](img/localLogin.png){: style="height:80%;width:80%"}

### Login using Swagger UI

The second tile on the landing page provides access to the Swagger UI.

![Access to Swagger](img/swagger1.png){: style="height:80%;width:80%"}

Check you have the correct port, protocol and host. For a local installation, this is the set-up:

| Variable | required value |
| -------- | -------------- |
| port     | 8880           |
| protocol | http           |
| host     | localhost      |

![Access to Swagger](img/swagger2.png){: style="height:80%;width:80%"}

Scroll down to `authentication` and expand `authLogin`. Fill in the username and password, and click **Execute**.

![Access to Swagger](img/swagger3.png){: style="height:80%;width:80%"}

Cppy the resulting bearer into the following form, which opens after clicking ![Access to Swagger](img/swagger4.png){: style="height:15%;width:15%"} button.

![Access to Swagger](img/swagger5.png){: style="height:80%;width:80%"}

### Login to Admin UI

![Admin Login](img/AdminLogin.png){: style="height:80%;width:80%"}

A successful login shows the Admin UI.

![Admin UI](img/AdminUI.png){: style="height:80%;width:80%"}

### Login using Postman

- Download the Postman [collection](../downloads/dachnug2023.postman_collection.json) and [environment](../downloads/dachnug2023.postman_environment.json).

- Open the Lab1 folder, execute the first entry labeled "Login"

The successful login shows the bearer token and 4 passed tests

![Postman login](img/PostmanLogin.png){: style="height:60%;width:60%"}

## How to check

- All methods return the bearer token. Copy the token and paste it in the [JWT Token checker](https://jwt.io/).

- Each token has a different start/end time.

## Things to explore

- [Domino REST API documentation](https://opensource.hcltechsw.com/Domino-rest-api/index.html)

- [Discord discussion](https://discord.com/invite/jmRHpDRnH4)

- Call the `/api` endpoint using curl.
- Check the different OpenAPI collections in the swagger UI.
- Check what happens when invalid credentials are provided.
- Access an endpoint, such as `/api/v1/scopes`, then the logout endpoint and try again.
-->