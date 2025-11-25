# 表單和別名處理

Notes 和 Domino 使用表單項目的值來確定在顯示文件時載入哪個表單。表單項目值(或視圖或資料夾中的表單公式)與表單名稱或任何 0:n 別名的第一個相符項確定使用哪個表單來呈現文件。

這符合[模型-視圖-控制器](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller),其中文件具有模型的角色,表單充當視圖(某種程度上)。

![Form and aliases](../../assets/images/FormAndAlias.png)

## REST API 表單處理

REST API 使用文件表單項目中的資訊,透過查看從透過範圍存取的活動架構載入的配置來確定存取。

該方法遵循與 Notes 客戶端或 Domino HTTP 任務相同的原則,只是查找來源是架構而不是設計中的表單列表。

!!! warning "表單項目正規化"

    REST API 會「正規化」表單項目的值。返回的表單項目是找到的表單配置的(最後一個)別名。儲存的文件不會被更改。

![Form and Alias](../../assets/images/FormAndAlias2.png)

## 理由

在當代開發理解中,我們有標籤/值對。為了正規化 Notes 文件,我們遵循此模式,表單名稱為標籤,最後一項為值。

中間的別名被視為我們從 API 使用中移除的「變體」,以簡化外部開發人員的存取。
