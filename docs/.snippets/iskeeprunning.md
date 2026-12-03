<!--!!! tip "Check that the REST API is running"-->
除非另有指定，安裝程式會將 `restapi` 加入 `notes.ini` 的 `servertasks` 中。您可以在 Domino 主控台使用 `sh ta` 檢查 REST API 是否正在執行。如果 `restapi` 沒有列在執行中的工作裡，請使用 `load restapi` 載入。Domino 主控台會輸出載入成功或失敗的訊息。
