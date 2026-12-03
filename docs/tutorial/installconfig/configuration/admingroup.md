# 管理資料庫

作為 Domino REST API 安裝的一部分，會在 Domino 伺服器上建立以下資料庫：

|資料庫名稱|資料庫檔案名稱|描述|
|:---|:---|:---|
|Domino Keep Configuration|keepconfig.nsf|儲存 scope 配置和 OAuth 應用程式資訊的資料庫。|
|Domino Keep Agent Scheduler|keepagents.nsf|儲存用於追蹤代理處理的文件的資料庫。該文件是在透過 Domino REST API 非同步執行代理時建立的。|
|Domino Keep OAuth|oauth.nsf|儲存 OAuth refresh token 的資料庫。|

這些資料庫必須像其他生產資料庫一樣進行保護和管理。

## 關於此任務 {: #about-this-task}

本程序引導您配置 Domino REST API 資料庫，以像其他生產資料庫一樣保護和管理它們。

## 設定管理員權限 {: #set-administrator-permission}

對於作為 Domino REST API 安裝的一部分建立的資料庫，`LocalKeepAdmins` 群組會自動添加到這些資料庫的 ACL 中。`LocalKeepAdmins` 群組預設對 `KeepConfig.nsf` 具有 *Editor* 存取層級。

要利用 `LocalKeepsAdmins` 群組提供管理員權限，請將應為 Domino REST API 管理員的使用者添加到 `LocalKeepAdmins` 群組中。有關更多資訊，請參閱 HCL Domino 文件中的[配置資料庫 ACL](https://help.hcl-software.com/domino/14.0.0/admin/conf_configuringadatabaseacl_t.html "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../../assets/images/external-link.svg){: style="height:15px;width:15px"}。

## 更新存取控制清單 {: #update-access-control-list}

作為 Domino REST API 安裝的一部分建立的資料庫必須更新其 [ACL](https://help.hcl-software.com/domino/14.0.0/admin/conf_thedatabaseaccesscontrollist_c.html "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../../assets/images/external-link.svg){: style="height:15px;width:15px"} 以符合您組織的安全性要求，方法是添加您的管理和伺服器群組。也建議您將安裝 Domino REST API 的 Domino 伺服器添加為管理伺服器。

- Domino Keep Agent Scheduler - `keepagents.nsf`

    此資料庫的預設存取層級為 *Reader*。對於那些管理執行環境代理的使用者，他們必須對此資料庫具有至少 *Editor* 的存取層級。

- Domino Keep OAuth - `oauth.nsf`

    此資料庫的預設存取層級為 *Author*，不帶刪除標誌，以允許使用者使用 **Admin UI** 撤銷其同意。

- Domino Keep Configuration - `keepconfig.nsf`

    此資料庫的預設存取層級為 *Reader*。

有關更新存取控制清單的更多資訊，請參閱 HCL Domino 文件中的[配置資料庫 ACL](https://help.hcl-software.com/domino/14.0.0/admin/conf_configuringadatabaseacl_t.html "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../../assets/images/external-link.svg){: style="height:15px;width:15px"}。

要了解有關存取控制清單的更多資訊，請參閱：

- [ACL 中的存取層級](https://help.hcl-software.com/domino/14.0.0/admin/conf_accesslevelsintheacl_c.html "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../../assets/images/external-link.svg){: style="height:15px;width:15px"}
- [ACL 中的存取層級權限](https://help.hcl-software.com/domino/14.0.0/admin/conf_accesslevelprivilegesintheacl_c.html "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../../assets/images/external-link.svg){: style="height:15px;width:15px"}

## 簽署資料庫 {: #sign-the-databases}

與添加到 Domino 伺服器的任何資料庫一樣，建議您簽署作為 Domino REST API 安裝的一部分建立的資料庫，以保證其完整性。您可以使用伺服器的 ID 或您組織的簽署 ID 來簽署資料庫。使用 Domino Administrator 客戶端，選擇 `keepagents.nsf`、`keepconfig.nsf` 和 `oauth.nsf`，並使用相應的 ID 檔案簽署它們。

有關簽署資料庫程序的更多具體資訊，請參閱[簽署資料庫或模板](https://help.hcl-software.com/domino/14.0.0/admin/admn_signingadatabaseortemplate_t.html "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../../assets/images/external-link.svg){: style="height:15px;width:15px"}。

## 下一步 {: #next-step}

前往[讓資料庫可透過 REST API 存取](exposedb.md)。
