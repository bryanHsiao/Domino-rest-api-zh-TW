# 安全概覽

良好的安全性不是單一手段,而是多種因素的組合。

!!! warning "重要"

    在 Domino REST API 中有多種配置外部 IdP 的方式:`jwt`、`oidc` 和 `oidc-idpcat`。如有疑問,請使用 `oidc-idpcat`。有關詳細資訊,請參閱 [Auth*](authentication.md)。

以下是我們實作的內容:

- 在適當的地方使用[開放標準](../standards.md#standards)。標準享有更多人的審查。

- Domino REST API 使用 [Eclipse Vert.x Framework](https://vertx.io),它支援不同版本的 [SSL 憑證](https://vertx.io/docs/vertx-core/java/#ssl),例如:

    - [PEM](https://en.wikipedia.org/wiki/Privacy-Enhanced_Mail)

    - [PKS](https://en.wikipedia.org/wiki/PKCS_12)

    - [JKS](https://en.wikipedia.org/wiki/Java_KeyStore)

- 所有 Domino REST API 存取都使用簽名的 [JWT](https://jwt.io) 聲明進行授權。完全遵守和尊重[存取控制](../accesscontrol.md)設定。

- 我們支援用於身份提供者設定的公鑰/私鑰。
- 當您執行 Domino REST API 時,資料庫不會自動在 REST 上公開。只有管理員配置的資料庫才會公開。
- 不授予對 REST 資料的匿名存取。
- 對敏感資訊的存取可以限制為提供額外憑證的伺服器。

- 讀取/寫入存取在每個表單、欄位和使用者的基礎上進行控制。有關詳細資訊,請參閱 [The Barbican](../../references/extensibility/barbican.md)。

這是一個流程圖,顯示 Domino REST API 如何處理安全性。

<!-- ![Security flow](../assets/images/KeepDataAccess.png) -->

![Security flow](../../assets/images/WebAuth.png)
