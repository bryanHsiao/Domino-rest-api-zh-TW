# 將 DRAPI 部署到多個伺服器

Domino REST API 設計為能夠在多個伺服器之間共享配置。要成功做到這一點,您需要仔細規劃並遵循此處概述的步驟。
配置共享不僅適用於緊密耦合的系統,還適用於僅在同一組織中甚至跨網域邊界的伺服器(只要信任和複製設定正確且正常運作)。

!!! warning "並非所有內容都共享"

    `KeepConfig.nsf` 中的設定(主要是範圍和 oauth 應用程式)會複製。`keepconfig.d` 和 `keepweb.d` 中的配置設定是針對每個伺服器的。當您想要共享這些設定時,需要手動複製它們。

!!!info "我們正在努力改進配置共享。"

## 規劃

您需要了解以下內容才能正確規劃:

- 參與的伺服器如何複製?您需要平衡及時性(以避免複製衝突)與資源消耗。重新審視[這些考慮因素](https://www.wissel.net/blog/2009/06/picking-your-routing-and-replication-architecture.html)。
- 身分來源是什麼:DRAPI 的登入/身分提供者還是某些外部提供者,如 [Keycloak](https://www.keycloak.org/)、[Microsoft Entra](https://www.microsoft.com/en-us/security/business/microsoft-entra)(以前稱為 "Azure Active Directory")、[Okta](https://www.okta.com/) 或其他符合 [OIDC](https://openid.net/developers/how-connect-works/) 的身分服務?
- 您是否有或計劃 DRAPI 擴充功能?
- 您計劃將哪些 [SPA](https://developer.mozilla.org/en-US/docs/Glossary/SPA) 部署到 `keepweb.d`?

## 安裝

- 遵循[此處概述的步驟](../../tutorial/installconfig/index.md)在您的主伺服器上安裝 DRAPI。我們將其稱為中樞(hub)。
- 使用 Domino 控制台命令 `load restapi` 在中樞上啟動 DRAPI。這將建立資料庫 `KeepConfig.nsf`。當您升級 DRAPI 時,需要從 `KeepConfig.ntf` 重新整理 `KeepConfig.nsf` 的設計。
- 使用 Domino 管理員在所有參與的伺服器上建立 `KeepConfig.nsf` 的副本。您必須保留名稱和位置。
- 如果其中一個參與的伺服器已經有一個具有不同複製 ID 的 `KeepConfig.nsf`,您必須移除它。如果它沒有配置項目,只需刪除它。當有配置項目或您不確定時,請重新命名它並稍後處理。
- 在參與的伺服器(以下稱為分支 spoke)和中樞之間建立和/或驗證排程(或叢集)複製。
- 現在在分支上安裝 DRAPI。

## 配置

您需要配置三個區域:

- TLS 以保護 Web 流量
- OIDC/OAuth
- 共享 JWT 金鑰以登入 DRAPI(如果不使用外部 IdP)

所有這些都會將其配置項目寫入 `keepconfig.d`。目前,在伺服器之間手動複製它們,直到有更方便的解決方案可用。請小心只複製您想要共享的設定。

### TLS 以保護 Web 流量

**強烈**建議的方式是使用 [Domino Certificate Manager](../production/dominohttps.md)。這是最安全的選項,也是最少的工作量。建立一個檔案 `keepconfig.d\DominoCertMgr.json`,內容如下:

```json
{
  "TLSCertStore": true
}
```

將檔案複製到所有參與的伺服器。這將導致每個伺服器嘗試尋找與其伺服器文件中配置的完全限定網域名稱匹配的憑證。

您有[其他選項](../production/httpsprod.md),但它們需要更多工作。

### OIDC/OAuth

- 要啟用 DRAPI 的 OAuth 支援,[請遵循這些步驟](../IdP/configuredrapiIdP.md)。您可能希望將 JSON 檔案拆分為兩個,並取出唯一的伺服器特定項目 `url` - 除非所有參與的伺服器都位於提供相同 URL 的代理後面。
- 對於通用 IdP,請遵循[這些步驟](../IdP/configuringIdentityProvider.md),對於 Microsoft Entra ID(以前稱為 Azure Active Directory),請遵循[這些步驟](../IdP/configuringAD.md)。

### 共享 JWT 金鑰以登入 DRAPI

當使用 DRAPI 作為您的 JWT 提供者,而不是像 Keycloak 這樣的外部身分提供者時,跨伺服器共享 JWT 發行憑證可能很有用。最好的方法是將它們儲存在 Domino Certificate Manager 中。要做到這一點,建立一個檔案 `keepconfig.d\DominoCertMgr.json`,內容如下:

```json
{
  "JWTCertStore": true,
  "JWTCertStoreName": "MyCertForKeep"
}
```

`MyCertForKeep` 需要與 certstore.nsf 中現有的憑證鏈匹配。

您可以使用 DRAPI 生成憑證鏈,使用 Management Console 來[生成 JWT 的金鑰](../../references/security/encryption.md#using-the-management-console-for-encryption-operations)。截至 2025 年,您應該偏好 [EC](https://en.wikipedia.org/wiki/Elliptic-curve_cryptography) 憑證。這將使用 Domino 伺服器的通用名稱在憑證存儲中建立憑證,並配置本地伺服器使用它。

要啟用其他伺服器對此憑證的存取,請開啟[憑證存儲資料庫](https://help.hcl-software.com/domino/14.0.0/admin/secu_le_using_certificate_manager.html)並找到新建立的憑證文件。在該文件中,修改 **Servers with access\*\*** 欄位以包含將存取它的其他 Domino 伺服器,然後點擊 **Submit Request**。這會導致 Certificate Manager 以與每個命名伺服器相容的方式加密憑證。

然後,在每個伺服器上將 `KeepCertStoreNameJWT` notes.ini 參數設定為第一個伺服器的通用名稱,例如 `MyServer`。

或者,要在沒有憑證存儲的情況下共享憑證,請遵循[範例](../../references/security/encryption.md#example-of-how-to-create-and-set-up-domino-rest-api-on-multiple-domino-servers-to-use-the-same-jwt-keys)並跨伺服器複製 4 個檔案。

## 限制管理員存取

您不需要在分支伺服器上存取 Admin UI,這只會增加心不在焉的管理員造成複製衝突的可能性。功能演練 [Lab 11](../../tutorial/walkthrough/lab-11.md#disable-admin-endpoints-and-ui) 概述了停用 Admin UI 和 Admin 端點的步驟。建立一個檔案 `keepconfig.d/disableadmin.json` 並將其複製到所有分支,但不要複製到中樞。

```json
{
  "versions": {
    "setup": {
      "active": false
    },
    "admin": {
      "active": false
    },
    "admin-server": {
      "active": false
    }
  },
  "verticles": {
    "Design": {
      "active": false
    },
    "KeepAdmin": {
      "active": false
    },
    "AdminAccess": {
      "active": false
    }
  },
  "webapps": {
    "webjars": {
      "active": false
    }
  }
}
```

!!! warning "Swagger UI"

    這也會停用 Swagger UI。因此請使用像 [Bruno](https://www.usebruno.com/) 這樣的工具。

<!--## Let's connect

"feedback.md"
-->