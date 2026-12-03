<!--## Limitations to client use-->

- 僅供評估使用，請勿用於生產環境。
- 在針對本機 Notes 安裝執行 Domino REST API 期間，無法同時執行 Notes 客戶端。
- Notes 客戶端必須選取 **Don't prompt for a password from other Notes-based programs** 選項。此選項位於 **Security**&nbsp;&rarr;&nbsp;**User Security** 選單中。

    ![Notes security](../../../assets/images/NotesSecurity.png)

- 如果貴組織的政策會停用 **Don't prompt for a password from other Notes-based programs**，您可能需要進入 Notes 啟用此選項，然後立即結束 Notes。下次進入 Notes 時，此設定會再次被停用。
- 第一次執行 `runrestapi` 時，即使已設定 **Don't prompt for a password from other Notes-based programs**，仍可能在執行 Domino REST API 的 Java 視窗中提示您輸入 Notes 密碼。即使提示訊息已被捲動過去，您仍可直接輸入密碼並按 Enter。Notes 之所以提示，是因為 Domino REST API 正在建立執行 API 所需的 2 個資料庫。
