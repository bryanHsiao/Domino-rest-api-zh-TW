<!-- prettier-ignore -->
!!! warning "注意"

    Domino 伺服器工作透過 `KeepManagementURL` 與 REST API 通訊，其預設值為 `http://localhost:8889`。您可以在 `notes.ini` 中編輯 `KeepManagementURL` 項目（區分大小寫，若不存在請建立）以覆寫此設定。設定 TLS 憑證後，必須確保此項目以 `https://` 開頭，並使用 TLS 憑證所核發的主機名稱；`localhost`、`127.0.0.1` 或 `::1` 都無法使用。設定 TLS 不會變更連接埠。因此，如果 TLS 憑證核發的主機為 `domino.demo.com`，而舊項目不存在或為預設的 `http://localhost:8880`，則新值必須為 `https://domino.demo.com:8889`。
    
<!--For more information, see [Domino REST API task](../../references/usingdominorestapi/restapitask.md) and [ports](../../howto/production/prodports.md).-->
