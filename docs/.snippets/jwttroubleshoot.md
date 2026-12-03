變更設定端點時，以下幾個提示可協助您排解設定問題：

- 解碼 JWT 的 payload。

    - 選項 1：將您的 JWT 權杖貼到 [JWT.io](https://jwt.io) 檢查 payload。
    - 選項 2：如果公司政策限制使用外部網站，請擷取 JWT 權杖中兩個點（`.`）之間的字串，然後執行：

        ```bash
        echo [the string] | base64 --decode | jq
        ```

        !!! note

            `| jq` 為選用，僅用於輸出格式化的 JSON。

- 比對 JWT 權杖中的 `iss` 值與 `openid-configuration` 端點的 `issuer` 值。如果兩者不符，請將 `iss` 值加入 `keepconfig.d` 中的設定檔。

- 比對 JWT 權杖中的 `aud` 值與設定檔中定義的 `aud` 值。如有不符，請更新設定檔。

- 檢查 scope（`scp` 或 `scope`）宣告，確認其中包含與 **Admin UI** 應用程式設定相符的預期值。如果有值缺少或不正確，請在 **Admin UI** 的 Domino REST API 應用程式中，或在 IdP 的應用程式設定中更新 scope。
