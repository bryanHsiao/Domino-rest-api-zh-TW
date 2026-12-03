# 啟用排除的資料庫檔案和目錄

## 關於此任務 {: #about-this-task}

在 **Admin UI** 中定義 schema 時可用的資料庫清單是基於完整的 NSF 檔案清單,但排除了在 `config.json` 中以下 JSON 物件中定義的排除 NSF 檔案和排除目錄中的 NSF 檔案:

```json
{
  "nsfExclusions": {
    "mail/": true,
    "KeepConfig.nsf": true,
    "KeepConfig.ntf": true,
    "KeepAgents.nsf": true,
    "KeepAgents.ntf": true,
    "KeepOAuth.ntf": true,
    "oauth.nsf": true,
    "names.nsf": true,
    "*.ntf": true,
    "help/": true,
    "as_": true,
    "MJ": true,
    "domino/": true
  }
}
```

此程序將指導您如何在定義 schema 時將排除的 NSF 檔案和排除目錄中的 NSF 檔案包含在可用資料庫清單中。

## 程序 {: #procedure}

1. 使用文字編輯器建立 JSON 檔案。
2. 將完整的 JSON 物件複製到 JSON 檔案中。

    ```json
    {
      "nsfExclusions": {
        "mail/": true,
        "KeepConfig.nsf": true,
        "KeepConfig.ntf": true,
        "KeepAgents.nsf": true,
        "KeepAgents.ntf": true,
        "KeepOAuth.ntf": true,
        "oauth.nsf": true,
        "names.nsf": true,
        "*.ntf": true,
        "help/": true,
        "as_": true,
        "MJ": true,
        "domino/": true
      }
    }
    ```

3. 將您想要啟用的檔案或目錄的值設定為 `false`。

    例如,如果您想在 **Admin UI** 中定義 schema 時將 `names.nsf` 包含在可用資料庫清單中,請將其值設定為 `false`。

    ```json
    {
      "nsfExclusions": {
        "mail/": true,
        "KeepConfig.nsf": true,
        "KeepConfig.ntf": true,
        "KeepAgents.nsf": true,
        "KeepAgents.ntf": true,
        "KeepOAuth.ntf": true,
        "oauth.nsf": true,
        "names.nsf": false,
        "*.ntf": true,
        "help/": true,
        "as_": true,
        "MJ": true,
        "domino/": true
      }
    }
    ```

4. 將 JSON 檔案儲存在 `keepconfig.d` 目錄中。

    !!! tip

        使用能夠顯示其用途的檔案名稱作為 JSON 檔案,例如 `enable-names-nsf.json`。要了解更多關於如何處理 `keepconfig.d` 中的 JSON 檔案,請參閱[配置來源和覆蓋過程](../../references/configuration/understandingconfig.md#configuration-sources-and-overlay-process)。

5. 在所有伺服器上重新啟動 Domino REST API。
