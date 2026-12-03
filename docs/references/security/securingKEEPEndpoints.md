# 保護 Domino REST API 端點

Domino REST API 使用三個端點:

![Domino REST API Endpoints](../../assets/images/PortUse.png){: style="height:70%;width:70%"}

只有一個必須可供使用者(人類或伺服器)存取。相應地設定您的防火牆,並視需要使用[代理](../../howto/web/httpsproxy.md)。

要能夠安全有效地將 Domino REST API 部署到生產環境中,您必須了解 Domino REST API 設定的工作原理。有關更深入的了解,請參閱[設定概覽](../configuration/index.md)。

Domino REST API 設定包括 Domino REST API 二進位目錄、`keepconfig.d` 和環境變數。

![The call hierarchy](../../assets/images/ActualConfiguration.png){: style="height:70%;width:70%"}

預設設定的範例在這裡,[config.json](../configuration/parameters.md)。每當您進行新的 Domino REST API 安裝時,這些設定和 `projectkeep.jar` 檔案都會被覆寫,但在 `keepconfig.d` 中所做的任何變更都保持不變。

因此,您的設定變更必須位於 `keepconfig.d` 目錄中,以便在重新安裝或更新 Domino REST API 版本時保持不變。

## 端點驗證 {: #endpoint-auth}

- REST API 端點 (8880) 是安全的,需要有效的 JWT 權杖才能存取。此權杖需要從 IdP 獲得。為了方便設定,Domino 可以充當此 IdP。
- 指標端點 (8890) 使用 BASIC 身分驗證,使用者名稱設定在設定變數 `metrics/metricsUser` 中,加鹽和加密的密碼設定在設定變數 `metrics/metricsPassword` 中。請更新這些值,並僅與指標擁有者共享。指標端點是唯讀的。
- 管理端點 (8889) 使用基本身分驗證。它可以為設定的 `managementAPI` 鍵中設定的多個使用者提供服務。

管理端點的憑證**故意不**從目錄服務(Domino 或其他)檢索,以便能夠在單個元件失敗時存取管理 API(作為最後仍能運作的程式碼)。嘗試將此 API 連結到目錄服務將違背管理端點的目的。
{: .alert .alert-danger}

## 要評估和實作的安全領域 {: #areas-of-security-to-assess-and-implement}

- 要開啟和關閉哪些連接埠:

    - 您必須保護管理連接埠 8889 和指標連接埠 8890 免受外部世界的影響。

- 如何處理 HTTPS(透過代理或讓 Domino REST API 處理):

    - 有關透過代理設定 HTTPS 的資訊,請參閱 [HTTPS via Proxy](../../howto/web/httpsproxy.md) 下的範例。

    - Domino REST API 支援三種不同類型的憑證:PEM、JKS 和 PKS。

- 如何處理 JWT 身分驗證權杖:

    - 單伺服器內建,其中每個伺服器發出並使用自己的 JWT 權杖。
    - 多伺服器內建,其中多伺服器環境對相同的 JWT 權杖做出反應。

    - 外部身分提供者,例如 Active Directory、[Keycloak](https://www.keycloak.org/) 等。

- 當部署 Domino 的 ID vault 並正確設定 [KEEP SAML](../../howto/IdP/keepsaml.md) 設定時,Domino REST API 可以存取加密資源。
    
    - 有關如何執行此操作的詳細資訊仍在完善中,一旦確定解決方案,將會立即提供更新。
