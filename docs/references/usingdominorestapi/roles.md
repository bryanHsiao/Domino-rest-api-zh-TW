# Domino REST API 角色

每個組織的規模和結構各不相同,由組織決定一個人或團隊是否可以擔任多個角色,或者組織可能有代表每個角色的專業團隊(或兩者兼而有之)。

![Roles in Domino REST API](../../assets/images/DominoAdminDeveloperMXDeveloper.png)

## Domino 開發人員 {: #domino-developer}

此角色建立 **schema**,定義可以在 Domino 資料庫中存取哪些資料。schema 可以使用 Domino REST API、Domino REST API **Admin UI** 或 Domino designer 編輯 schema JSON 檔案來建立。schema 遵循標準繼承規則,因此範本中的 schema 將由從中衍生的資料庫繼承。要建立、更新或刪除 schema,Domino 開發人員必須對應用程式資料庫具有 _Designer_ 存取權限或更高角色。

## Domino/Domino REST API 管理員 {: #dominodomino-rest-api-administrator}

此角色建立並啟用 **scope**,定義如何存取資料。還建立(可選)具有 `client_id` 和 `client_secret` 屬性的 OAuth 相容應用程式。這些活動可以使用 Domino REST API 或 Domino REST API GUI 完成。管理員需要對 `KeepConfig.nsf` 資料庫具有 `Editor`(或至少具有 `[KeepAdmin]` 角色的 `Author`)權限。

## Volt MX 管理員 {: #volt-mx-administrator}

此角色設定 Volt MX 的 foundry 中介軟體,以使用 foundry Domino REST API 適配器與 Domino REST API 互動。需要能夠從 Domino REST API scope 讀取資料,因此最低存取權限為 `Reader`。Domino 適配器將使用者權限編組到 Domino REST API。沒有儲存所有連接的「資料庫使用者」,而是個別使用者權限。

## Volt MX 開發人員 {: #volt-mx-developer}

此角色使用 Volt Iris IDE 開發利用 Domino REST API 端點、Volt MX 服務的應用程式。需要能夠從 Domino REST API scope 讀取資料,因此最低存取權限為 `Reader`。當應用程式想要更新 Notes 中的資料時,將需要更高的存取權限。

您不僅限於 Domino 和 Volt MX 特定角色。傳統開發也是可能的!

<!-- {: .alert .alert-info} -->

## Web 開發人員 {: #web-developer}

此角色使用前端工具(如 VS Code、Bootstrap 或任何選擇的工具和框架)開發利用 Domino REST API 端點、Volt MX 服務的應用程式。需要能夠從 Domino REST API scope 讀取資料,因此最低存取權限為 `Reader`。當應用程式想要更新 Notes 中的資料時,將需要更高的存取權限。

## 行動開發人員 {: #mobile-developer}

此角色使用行動作業系統原生的 SDK(如 Xcode 或 Android Studio)開發應用程式。需要能夠從 Domino REST API scope 讀取資料,因此最低存取權限為 `Reader`。當應用程式想要更新 Notes 中的資料時,將需要更高的存取權限。

**Volt Iris IDE** 允許建立多裝置體驗,而不會迷失在裝置細節中。

<!-- {: .alert .alert-danger} -->
