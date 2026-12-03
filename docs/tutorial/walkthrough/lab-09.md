# Lab 9 - 解鎖額外連接埠

## 您將學到什麼 {: #what-youll-learn}

- 了解指標 (metrics)、健康檢查 (healthcheck) 和管理 (management)。
- 如何設定功能性帳戶 (functional accounts)。

## 開始之前 {: #before-you-begin}

您的 Domino 伺服器必須正在執行。

## 程序 {: #procedure}

1. 在 `keepconfig.d` 目錄中建立一個 JSON 檔案，並為其提供任何檔名，例如 `portmagic.json`。
2. 在 JSON 檔案中新增以下內容：

    ```json
    {
      "DEBUG": true,
      "identity": {
        "healthcheckAPI": {
          "health": {
            "active": true,
            "secret": "FA1D8FC7DAA715F20A3C19F62451DCD011483EFBABE46A1C03F2CF0702365726:0A2AC2338974379073BEF880B2EA9E4FE86651974C83D3958DB73C81047CF3815456678A3EE206975CE17B7874589478A2FC92DCDF2C1794087AED94BF8FD4CA"
          }
        },
        "managementAPI": {
          "Doctor Notes": {
            "active": true,
            "secret": "FA1D8FC7DAA715F20A3C19F62451DCD011483EFBABE46A1C03F2CF0702365726:0A2AC2338974379073BEF880B2EA9E4FE86651974C83D3958DB73C81047CF3815456678A3EE206975CE17B7874589478A2FC92DCDF2C1794087AED94BF8FD4CA"
          }
        },
        "metricsAPI": {
          "metrics": {
            "active": true,
            "secret": "FA1D8FC7DAA715F20A3C19F62451DCD011483EFBABE46A1C03F2CF0702365726:0A2AC2338974379073BEF880B2EA9E4FE86651974C83D3958DB73C81047CF3815456678A3EE206975CE17B7874589478A2FC92DCDF2C1794087AED94BF8FD4CA"
          }
        }
      },
      "metrics": {
        "enabled": true,
        "jvmMetricsEnabled": true
      }
    }
    ```

    !!! note

        - 金鑰 `FA1D8FC7DAA715F20A3C19F62451DCD011483EFBABE46A1C03F2CF0702365726:0A2AC2338974379073BEF880B2EA9E4FE86651974C83D3958DB73C81047CF3815456678A3EE206975CE17B7874589478A2FC92DCDF2C1794087AED94BF8FD4CA` 是對密碼 *supersecret* 進行加鹽 (salting) 的結果。
        - 切勿在生產環境或可從外部存取的伺服器中使用密碼 *supersecret*，因為它很弱且不是一個好的密碼。

3. 重新啟動 Domino REST API。

## 如何驗證 {: #how-to-verify}

要驗證使用功能性帳戶的存取，請導航至以下 URL。系統將提示您進行基本身分驗證 (basic authentication)。輸入 JSON 檔案中指定的鍵對應的使用者名稱和密碼 *supersecret*。

- 健康檢查 (Healthcheck): [http://localhost:8886/health](http://localhost:8886/health)

- 指標 (Metrics): [http://localhost:8890/metrics](http://localhost:8890/metrics)

- 管理 UI (Management UI): [http://localhost:8889/](http://localhost:8889/)

## 探索事項 {: #things-to-explore}

- [Domino REST API 文件](https://opensource.hcltechsw.com/Domino-rest-api/index.html)

- [Discord 討論區](https://discord.com/invite/jmRHpDRnH4)

- [設定管理和覆蓋層次結構](../../references/configuration/understandingconfig.md)

## 下一步 {: #next-step}

前往 [Lab 10 - 設定 JWT](lab-10.md)。


<!--
## Duration 20 min

## What you will learn

- Learn about metrics, healthcheck & management
- Configure the functional accounts

## Prerequisites

- Domino running

## Steps

![config stack](img/ActualConfiguration.svg){: style="height:80%;width:80%"}

- Create a JSON file in `keepconfig.d` with any name, such as `portmagic.json`.
- Add the content like below:

!!! danger "[supersecret] isn't a good password"

    You have to promise never to use that in production or externally reachable servers:

    `FA1D8FC7DAA715F20A3C19F62451DCD011483EFBABE46A1C03F2CF0702365726:0A2AC2338974379073BEF880B2EA9E4FE86651974C83D3958DB73C81047CF3815456678A3EE206975CE17B7874589478A2FC92DCDF2C1794087AED94BF8FD4CA`

```json
{
  "DEBUG": true,
  "identity": {
    "healthcheckAPI": {
      "health": {
        "active": true,
        "secret": "FA1D8FC7DAA715F20A3C19F62451DCD011483EFBABE46A1C03F2CF0702365726:0A2AC2338974379073BEF880B2EA9E4FE86651974C83D3958DB73C81047CF3815456678A3EE206975CE17B7874589478A2FC92DCDF2C1794087AED94BF8FD4CA"
      }
    },
    "managementAPI": {
      "Doctor Notes": {
        "active": true,
        "secret": "FA1D8FC7DAA715F20A3C19F62451DCD011483EFBABE46A1C03F2CF0702365726:0A2AC2338974379073BEF880B2EA9E4FE86651974C83D3958DB73C81047CF3815456678A3EE206975CE17B7874589478A2FC92DCDF2C1794087AED94BF8FD4CA"
      }
    },
    "metricsAPI": {
      "metrics": {
        "active": true,
        "secret": "FA1D8FC7DAA715F20A3C19F62451DCD011483EFBABE46A1C03F2CF0702365726:0A2AC2338974379073BEF880B2EA9E4FE86651974C83D3958DB73C81047CF3815456678A3EE206975CE17B7874589478A2FC92DCDF2C1794087AED94BF8FD4CA"
      }
    }
  },
  "metrics": {
    "enabled": true,
    "jvmMetricsEnabled": true
  }
}
```

- Restart the restapi.

![Enable Ports](img/portenable.png)

## How to check

Navigate to the new URLs, you should be prompted with basic auth. Password is `supersecret` and user is the respective key from the JSON file.

![Ports in use](img/PortUse.png)

- Healthcheck: [http://localhost:8886/health](http://localhost:8886/health)

- Metrics: [http://localhost:8890/metrics](http://localhost:8890/metrics)

- Management UI: [http://localhost:8889/](http://localhost:8889/)

## Things to explore

- [Domino REST API documentation](https://opensource.hcltechsw.com/Domino-rest-api/index.html)

- [Discord discussion](https://discord.com/invite/jmRHpDRnH4)

-->