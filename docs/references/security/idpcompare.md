# 比較 IdP 選項

您可以使用[內建 IdP](./authentication.md)或[外部 IdP](./authentication.md#oidc)。比較您的配置選項:

| 主題                        | [內部 IdP](../../howto/IdP/configuringCertificates.md) | [外部 (JWT)](../../howto/IdP/configuringIdentityProvider.md#add-your-own-idp) | [外部 (OIDC)](../../howto/IdP/configureoidc.md) | [外部 (OIDC-idpcat)](./authentication.md#oidc-with-idpcat-authentication) |
| :--------------------------- | :--------------------------------------------------------- | :-------------------------------------------------------------------------------- | :-------------------------------------------------- | :---------------------------------------------------------------------------- |
| 首選                    | ./.                                                        | ./.                                                                               | ./.                                                 | Yes                                                                           |
| 單伺服器對稱金鑰 | Yes                                                        | ./.                                                                               | ./.                                                 | ./.                                                                           |
| 私鑰                  | Yes                                                        | ./.                                                                               | ./.                                                 | ./.                                                                           |
| 公鑰                   | Yes                                                        | Yes                                                                               | Yes                                                 | Yes                                                                           |
| 本地金鑰檔案              | Yes                                                        | Yes                                                                               | ./.                                                 | ./.                                                                           |
| 提供者 URL                 | ./.                                                        | Yes                                                                               | Yes                                                 | Yes                                                                           |
| 需要 `clientId`          | ./.                                                        | ./.                                                                               | Yes                                                 | Yes                                                                           |
| 需要 `clientSecret`      | ./.                                                        | ./.                                                                               | Yes                                                 | ./.                                                                           |
| 使用安全 `idpcat.nsf`     | ./.                                                        | ./.                                                                               | ./.                                                 | Yes                                                                           |
| 與核心 Domino 同步     | ./.                                                        | ./.                                                                               | ./.                                                 | Yes                                                                           |

## 使用 `jwt` 的外部 IdP 配置

![external config using jwt](../../assets/images/DRAPIAuth1.png)

## 使用 `oicd` 的外部 IdP 配置

![external config using oicd](../../assets/images/DRAPIAuth2.png)

## 使用 `oicd-idpcat` 的外部 IdP 配置

![external config using oicd-idpcat](../../assets/images/DRAPIAuth3.png)
