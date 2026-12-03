# 設定 Domino REST API 以使用 Domino 14.5 作為 OIDC 提供者

## 關於此任務 {: #about-this-task}

本指南將引導您在單一 Domino 伺服器上，將 HCL Domino 14.5 設定為 OIDC 提供者，並設定 Domino REST API 信任它。

## 開始之前 {: #before-you-begin}

- 確認已安裝 Domino 14.5。
- 確認已安裝 Domino REST API v1.1.4 或更新版本。

## 程序 {: #procedure}

!!! note

    請確認已在伺服器文件中啟用網際網路網站文件（Internet site documents）。

1. 在 Domino 目錄（`names.nsf`）中建立兩份網際網路網站文件，一份給 OIDC 提供者使用，另一份作為信任它的預留位置網站。

    Domino 至少需要一份對應到該伺服器的網際網路網站文件，作為設定信任的對象。OIDC 提供者本身的網際網路網站文件無法擔任這個角色，所以您需要第二份。

    網際網路網站文件中設定的主機名稱必須指向同一台伺服器，而且在 `certstore.nsf` 中要有可用的 TLS 憑證。

    有關建立網際網路網站文件的詳細資訊，請參閱 Domino 文件中的[準備 OIDC 提供者的網際網路網站文件](https://help.hcl-software.com/domino/14.5.0/admin/secu_configure_domino_as_oidc_provider.html?scLang=en#secu_configure_domino_as_oidc_provider__section_hll_1t5_ncc "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../assets/images/external-link.svg){: style="height:15px;width:15px"}主題。

    展開以下各節，建立網際網路網站文件時可參考其中的圖片。

    ??? example "範例：OIDC 提供者的網際網路網站文件"

        ![Domino OIDC Provider](../../assets/images/domino145oidc1.png)

        ![Domino OIDC Provider](../../assets/images/domino145oidc2.png)

        ![Domino OIDC Provider](../../assets/images/domino145oidc3.png)

    ??? example "範例：預留位置用戶端網站的網際網路網站文件"

        ![Domino OIDC Provider](../../assets/images/domino145oidc4.png)

        ![Domino OIDC Provider](../../assets/images/domino145oidc5.png)

2. 建立 Domino OIDC 提供者。

    詳細步驟請參閱 Domino 文件中[建立 Domino OIDC 提供者](https://help.hcl-software.com/domino/14.5.0/admin/secu_configure_domino_as_oidc_provider.html?scLang=en#secu_configure_domino_as_oidc_provider__section_mf1_1t5_ncc "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../assets/images/external-link.svg){: style="height:15px;width:15px"}的程序。

    建立 Domino OIDC 提供者時，可參考以下範例圖片。

    ![Domino OIDC Provider](../../assets/images/domino145oidc6.png){: style="height:60%;width:60%"}

3. 註冊 OAuth 用戶端。

    詳細步驟請參閱 Domino 文件中[註冊新的 OAuth 用戶端](https://help.hcl-software.com/domino/14.5.0/admin/secu_register_oauth_client.html "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../assets/images/external-link.svg){: style="height:15px;width:15px"}的程序。

    註冊 OAuth 用戶端時，可參考以下範例圖片。

    ![Registered OAuth Client](../../assets/images/domino145oidc7.png){: style="height:60%;width:60%"}

    !!! tip

        - **Audience(s)** 可以設為任意值，只要之後設定 Domino REST API 時使用相同的值即可，如下方範例設定所示。
        - **Scope(s)** 設為 `$DATA` 對 Domino REST API 很實用，因為它讓您能存取所有您有存取權的內容。您也可以縮小範圍，只授予個別應用程式的存取權。
        - **Redirect URI(s)** 可以設為您實際登入流程的目的地。

4. 設定受信任的 OIDC 提供者。

    詳細步驟請參閱 Domino 文件中[設定受信任的 OIDC 提供者](https://help.hcl-software.com/domino/14.5.0/admin/secu_config_http_bearer_auth_t.html?hl=configuring%2Ctrusted%2Coidc%2Cproviders "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../assets/images/external-link.svg){: style="height:15px;width:15px"}的程序。

    設定受信任的 OIDC 提供者時，可參考以下範例圖片。

    ![Trusted OIDC provider](../../assets/images/domino145oidc8.png)

5. 設定 Domino REST API 使用已設定好的受信任 OIDC 提供者。

    1. 使用文字編輯器建立 JSON 檔案。
    2. 將 JSON 物件複製到 JSON 檔案中並設定各項值。詳細說明請參閱下表。

        ```json
        {
            "oidc-idpcat": {
                "domino-oidc-idpcat": {
                    "active": true,
                    "providerUrl": "https://auth.h.test.us/auth/protocol/oidc",
                    "scope": "$DATA",
                    "aud": "some-audience"
                }
            }
        }
        ```

        | 項目 | 說明 |
        | :--- | :--- |
        | `active` | **選用**：若想暫時停用某項設定而不整個刪除，可將其設為 `false`。 |
        | `providerUrl` | 包含 OIDC Domino 伺服器名稱的基底 URL。<br/><br/>範例：`https://auth.h.test.us/auth/protocol/oidc`<br/>此範例依據範例圖片中所示的範例設定。 |
        | `scope` | 預期包含在 OIDC 提供者所發權杖中的 scope，例如 `$DATA`、`email` 等。 |
        | `aud` | 預期包含在權杖中的 audience，可以是字串或字串陣列。請務必使用與已註冊 OAuth 用戶端中相同的值。 |

    3. 將 JSON 檔案儲存在 `keepconfig.d` 目錄中。

        !!! tip

            JSON 檔案請使用能看出用途的檔名。若要進一步了解 `keepconfig.d` 中的 JSON 檔案如何處理，請參閱[設定管理與覆蓋層次結構](../../references/configuration/understandingconfig.md)。

6. 重新啟動 Domino 和 Domino REST API。

## 其他資訊 {: #additional-information}

完成設定後，您可以從 Domino OIDC 提供者取得權杖，並用它存取 Domino REST API 端點。`/api/v1/userinfo` 端點很適合用來測試，因為它不需要額外設定，還會顯示您的登入詳細資料。

您可以在 `notes.ini` 中加入 `DEBUG_OIDCLogin=1` 啟用基本記錄，其中包含權杖驗證的詳細資料。
