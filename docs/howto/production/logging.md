# 提供您自己的日誌配置

## 日誌概覽 {: #logging-overview}

Domino REST API 使用 [Apache log4j2](https://logging.apache.org/log4j/2.x/) 日誌框架。預設情況下,日誌儲存在 Notes/Domino 資料目錄的 `IBM_TECHNICAL_SUPPORT` 子目錄中的 `domino-keep.log` 檔案中。

日誌檔案設定為每天或達到 10 MB 大小時滾動。日誌保留期限為 **30 天**。

預設的 `log4j2.properties` 檔案控制所有這些設定。如果您需要變更日誌記錄,例如修改檔案名稱、調整日誌記錄目的地或修改日誌級別,您可以設定自己的日誌記錄參數。

可以有多個配置檔案,但在任何給定時間只有一個是活動的。

## 關於此任務 {: #about-this-task}

引導您如何建立自己的日誌配置以滿足您的需求,例如臨時調整日誌級別(如 `DEBUG` 和 `TRACE`)或整合工具(如 [LogStash](https://www.elastic.co/guide/en/logstash/current/logging.html#log4j2))。

## 開始之前 {: #before-you-begin}

強烈建議熟悉 [Apache log4j2](https://logging.apache.org/log4j/2.x/)。

## 程序 {: #procedure}

1. 為 `Notes/Domino` 指定配置檔案的位置。您可以選擇任何您喜歡的名稱,而不是 `log4j2.properties`。

    1. 開啟 `notes.ini` 檔案。有關更多資訊,請參閱[編輯 notes.ini 檔案](https://help.hcltechsw.com/domino/14.0.0/admin/conf_editingthenotesinifile_c.html)。

    2. 新增 `KeepLogConfigFile` 參數並使用以下設定,然後儲存。

        - **Windows:** `KeepLogConfigFile=C:\path\to\log4j2.properties`
        - **Linux:** `KeepLogConfigFile=/path/to/log4j2.properties`

2. 在您指定的位置提供您的配置檔案。

!!! note

    您可以在 `keep-core jar` 檔案中找到預設的 `log4j2.properties` 檔案。

## 其他資訊 {: #additional-information}

- "`jar`" 元件包含在您的 Java 安裝中。如果您的路徑沒有指向那裡,請指向您的 `java\bin` 資料夾。
- 如果您想提取預設的 `log4j2.properties` 檔案,請指定您的 `keep-core jar` 檔案的版本
- 從您的 Rest API 目錄中刪除 `log4j2.properties` 檔案,以避免升級時可能出現的問題。
- Domino REST API 的 `log4j.properties` 檔案可能會在沒有事先通知的情況下變更。當您在最近升級後觀察到日誌記錄行為有任何差異時,請提取並檢視更新的 `log4j` 檔案。
- 查看 [Log4J 文件](https://logging.apache.org/log4j/log4j-2.0-beta7/manual/appenders.html)以了解可用設定的詳細資訊。
