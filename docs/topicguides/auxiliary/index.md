---
hide:
  - toc
---

# 輔助服務

雖然 REST API 的主要目的是透過 HTTPS 提供資料(主要是 JSON),但任何完整的系統都附帶一系列輔助服務。HCL Domino REST API 也不例外。請查看詳細資訊。

## [身分提供者 (IdP)](idp.md) {: #identity-provider-idp}

Domino REST API 具有雙重功能。它可以作為您自己的 [OIDC](../../references/security/authentication.md#oidc) 相容身分提供者,也可以配置為接受來自外部身分提供者的驗證,例如 [Keycloak](../../howto/IdP/configuringKeycloak.md)、Okta 或 [Microsoft Entra ID](../../howto/IdP/configuringAD.md)(以前稱為 Azure Active Directory)。

## [webDAV](webdav.md)

Domino REST API 實作 [webDAV](../../references/openapidefinitions.md#webdav) HTTP 擴充功能,以促進 [Office 往返體驗](../../howto/production/roundtrip.md)。

## [OData](odata.md)

[OData](https://www.odata.org/) 或 *Open Data Protocol* 允許相容軟體(例如 Windows 上的 Excel、Salesforce、Power BI)讀取並可能寫入 REST 資料。

## [iCal](ical.md)

iCal 允許讀取和寫入日曆資訊,並且是固定 [PIM Schema](../../references/openapidefinitions.md#pim) 的一部分。

## [健康檢查與指標](healthmetrics.md) {: #health-metrics}

雲端和 Kubernetes 相容的健康監控和系統指標,採用 [Prometheus](https://prometheus.io/) 格式。

## [管理控制台](management.md) {: #management-console}

使用受保護的連接埠和功能帳戶的系統功能。
