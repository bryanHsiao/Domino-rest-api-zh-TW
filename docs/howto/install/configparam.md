# 修改 Domino REST API 的配置

## 關於此任務 {: #about-this-task}

Domino REST API 預先配置了允許您立即開始使用的設定。此任務將指導您如何透過修改配置參數來修改設定。

## 開始之前 {: #before-you-begin}

- 您必須有權存取 **Management console** 才能查看預先配置的設定。

    !!! note

         - 確保 **Management console** 是安全的。有關更多資訊,請參閱[功能帳戶](../../references/functionalUsers.md)。
         - **Management console** 的憑證不是由配置的 IdP 管理,而是從[功能帳戶的配置](../../references/functionalUsers.md)衍生的。

- 透過查看以下主題,更好地了解核心配置概念和參數,以實現 Domino REST API 的有效管理和自訂:

    - [配置管理和覆蓋層次結構](../../references/configuration/understandingconfig.md)

    - [配置參數](../../references/configuration/parameters.md)

## 程序 {: #procedure}

1. 登入 **Management console**(連接埠 8889)。

    ![Management console](../../assets/images/mngmntconsole.png)

2. 點擊 **Config** 以查看預先配置的設定。

3. 識別並複製您需要修改以變更預先配置設定的配置項目。

4. 使用文字編輯器建立 JSON 檔案,並將複製的配置項目貼到 JSON 檔案中。

    !!! note

        - 確保您複製到 JSON 檔案中的配置項目的結構與您在 **Config** 標籤中觀察到的結構完全匹配。
        - 在 JSON 檔案中僅包含您打算修改的項目

    以下是與 Domino REST API 的指標端點相關的配置項目範例。

    ```json
    {
      "metrics" : {
        "enabled" : true,
        "jvmMetricsEnabled" : false
       } 
    }
    ```

5. 修改參數的值並將 JSON 檔案儲存在 `keepconfig.d` 目錄中。

    以下範例顯示了將 `enabled` 參數的值修改為 `false` 以停用 Domino REST API 的 `metrics` 端點後的配置項目。在此範例中,當您不想透過使用指標伺服器(例如 [Grafana](https://grafana.com/))來利用 [Prometheus](https://prometheus.io/) 格式的執行時指標時,會停用指標端點。

    ```json
    {
      "metrics" : {
         "enabled": false,
         "jvmMetricsEnabled": false
       }
    }
    ```

    !!! tip

        使用能夠顯示其用途的檔案名稱作為 JSON 檔案,例如 `enable-names-nsf.json`。要了解更多關於如何處理 `keepconfig.d` 中的 JSON 檔案,請參閱[配置來源和覆蓋過程](../../references/configuration/understandingconfig.md#configuration-sources-and-overlay-process)。

6. 在所有伺服器上重新啟動 Domino REST API。

## 預期結果 {: #expected-result}

更新的配置將在您下次啟動 Domino REST API 時生效。

## 其他範例 {: #additional-example}

在此其他範例中,可以透過停用 `TLSv1.2` 並啟用 `TLSv1.3` 來交換協定。

您將在 **Management Console** 的 **Config** 標籤中看到的預設配置項目如下所示:

```json
{
  "enabledProtocols": {
    "TLSv1.3": false,
    "TLSv1.2": true
  }
}
```

要透過交換協定來更新配置,應將以下配置項目新增到 JSON 檔案中,然後將其儲存在 `keepconfig.d` 目錄中。

```json
{
  "enabledProtocols": {
    "TLSv1.3": true,
    "TLSv1.2": false
  }
}
```

更新的配置將在重新啟動 Domino REST API 後生效。
