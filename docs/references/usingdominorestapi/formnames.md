# 表單和別名處理

Notes 和 Domino 使用表單項目的值來確定在顯示文件時載入哪個表單。表單項目值(或視圖或資料夾中的表單公式)與表單名稱或任何 0:n 別名的第一個相符項確定使用哪個表單來呈現文件。

這符合[模型-視圖-控制器](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller),其中文件具有模型的角色,表單充當視圖(某種程度上)。

![Form and aliases](../../assets/images/FormAndAlias.png)

## REST API 表單處理 {: #rest-api-form-handling}

REST API 使用文件表單項目中的資訊,透過查看從透過 scope 存取的活動 schema 載入的設定來確定存取。

該方法遵循與 Notes 用戶端或 Domino HTTP 任務相同的原則,只是查找來源是 schema 而不是設計中的表單列表。

!!! warning

    REST API 會*正規化*表單項目的值。傳回的表單項目對應到找到的表單設定的最後一個別名。儲存的文件本身保持不變。

![Form and Alias](../../assets/images/FormAndAlias2.png)

## 理由 {: #the-rationale}

在當代開發理解中,有標籤/值對。為了正規化 Notes 文件,請遵循此模式,表單名稱為標籤,最後一項為值。

中間的別名被視為變體,並從 API 使用中排除,以簡化外部開發人員的存取。
