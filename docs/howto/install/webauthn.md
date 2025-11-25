# 使用 Domino REST API 和 Domino 14 或更高版本配置 WebAuthn

WebAuthn (Passkey) 驗證預設啟用,可以透過 `keepconfig.d` 中的 JSON 檔案配置以與 Domino 14 中的 Passkey 支援整合。 

## 關於此任務

此程序將指導您使用相同的 passkey 登入 Domino REST API 和 Domino 14。

## 先決條件

- 您必須是 Domino REST API WebUI 的管理員。
- 您必須使用 Domino 14 或更高版本。
- passkey 必須由 Domino 管理員建立並儲存為 `passkey.nsf`。

## 程序
    
1. 使用文字/程式碼應用程式(例如 VS Code、Notepad、Notepad++)建立 JSON 檔案。
2. 將名為 `webauthn` 的 JSON 物件複製到 JSON 檔案中。

    ```json
    {
        "webauthn": {
            "attestation": "direct",
            "rpName": "Keep RP",
            "rpId": "domino.URL.com"
        }
    }
    ```
3. 將 `rpId` 參數的值變更為 Domino 目錄中配置的相同 URL。 

    ```json
        {
        "webAuthnActive": true,
        "webauthn": {
            "attestation": "direct",
            "rpName": "Keep RP",
            "rpId": "domino.somecompany.com"
        }
    }
    ```
 
    | 項目           | 描述                          |
    | :-------------- | :-----------------------------------|
    | `attestation`   |可以是 "none"、"indirect"、"direct" 或 "enterprise" 之一  |
    | `rpName`| 這是使用者在登入時可能看到的名稱,取決於他們的使用者介面。預設設定是 "Domino REST API IdP",而核心 Domino HTTP 堆疊使用網站文件的名稱,可以視為 "Production Servers" 或任何其他選擇的名稱。  |
    | `rpId`| `rpId` 只是一個值。將其與 Domino 連接很重要。考慮到存在單一值且 Domino 託管多個網站的情況,這的有用性將根據使用者的要求而有所不同。在預設情況下,如果使用者的伺服器是 "domino.somecompany.com",並且 Domino REST API 在相同的主機名稱上監聽(儘管連接埠可能不同),他們可以使用 Passkey 登入 Domino REST API,並在 Domino HTTP 上應用相同的儲存金鑰,反之亦然。請參閱 HCL Domino 的 [Passkey 驗證](https://help.hcltechsw.com/domino/14.0.0/admin/conf_dominopasskeyauth.html)。 |

4. 將檔案以 `.json` 格式儲存在 `keepconfig.d` 目錄中。

    !!! tip
        使用能夠顯示其用途的檔案名稱作為 JSON 檔案。要了解更多關於如何處理 `keepconfig.d` 中的 JSON 檔案,請參閱[配置管理和覆蓋層次結構](../../references/configuration/understandingconfig.md)。

5. 使用此新配置在所有伺服器上重新啟動 Domino REST API。

!!!note
    - 如果您在設定中停用 `webAuthnActive`,您將無法使用 passkey 驗證。
    - 實際的 WebAuthn 金鑰儲存在每個使用者的裝置中。Domino 和 Domino REST API 僅儲存公開金鑰部分以進行驗證。 