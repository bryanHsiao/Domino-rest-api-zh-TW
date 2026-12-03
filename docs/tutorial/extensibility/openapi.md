# 建立 OpenAPI 3.0.x 規範

您可以建立一個 OpenAPI 3.0.x 規範。可以使用記事本完成，但您會想要使用[可用的工具](https://openapi.tools/#gui-editors)。您可以使用 [Swagger Editor](https://editor.swagger.io/)、Redhat 的 [Apicurio](https://www.apicur.io/) 或 [APIGit](https://apigit.com/)。

## 概念 {: #the-idea}

批准擴充功能實作了一個簡化的批准系統，該系統適用於任何相容的資料庫。當資料庫具有視圖 `pendingApprovalsByApprover`，且待批准的文件中具有一組指定的項目時，該資料庫即為相容。

實作了一個基本功能來給您一個概念。該範例可以輕鬆擴充以新增通知、與外部系統通訊等。您甚至可以為沒有文件寫入權限的使用者實作批准。

!!! note

    - OpenApi 的 3.0.x JSON 格式是唯一支援的格式。不支援 YAML 或 3.1.x。
    - 檔案名稱必須以 `openapi.` 開頭並以 `.json` 結尾。

## 端點 {: #endpoints}

擴充功能應允許您檢索待處理批准的清單，批准或拒絕請求，或委派決定。

### 資料格式 {: #data-formats}

在典型的開發週期中，您將從 URL 開始，並將資料格式保留為未指定的 JSON 物件以進行初始迭代。在稍後的迭代中，schema 將被詳細指定並鎖定。

!!! note

    OpenAPI 不需要大量的前期設計，但允許方便地不斷改進迭代。

對於本教學，將呈現最終結構。

#### 待處理批准 {: #pending-approvals}

schema 如下所示。URL（見下文）將傳回它們的陣列。

!!! note

    組合物件定義是一個好習慣。在此範例中，`status` 是一個引用的定義。

```json
{
  "type": "object",
  "properties": {
    "unid": {
      "type": "string",
      "description": "primary key",
      "readOnly": true,
      "minLength": 32,
      "maxLength": 32
    },
    "requestor": {
      "type": "string",
      "description": "person needing an approval",
      "readOnly": true
    },
    "value": {
      "type": "number",
      "description": "value in USD",
      "readOnly": true,
      "format": "float"
    },
    "status": {
      "$ref": "#/components/schemas/ApprovalStatus",
      "description": "Where are we"
    },
    "subject": {
      "type": "string",
      "description": "Description of the request",
      "readOnly": true
    },
    "submission": {
      "type": "string",
      "format": "date",
      "readOnly": true,
      "description": "creation date"
    }
  },
  "required": ["unid", "requestor", "value", "status", "subject", "submission"],
  "additionalProperties": false
}
```

![A pending approval](../../assets/images/PendingApproval.png){: style="height:80%;width:80%"}

#### 決定 {: #decision}

決定提交需要 `unid`、新的 `status`，如果是委派，則需要 `delegee`。批准狀態被重複使用。在生產級應用程式中，您可能會有更多欄位。

```json
{
  "type": "object",
  "properties": {
    "unid": {
      "$ref": "#/components/schemas/unid"
    },
    "status": {
      "$ref": "#/components/schemas/ApprovalStatus"
    },
    "delegee": {
      "type": "string",
      "description": "Person who actually decides"
    }
  },
  "required": ["unid", "status"],
  "additionalProperties": false
}
```

![Approval decision](../../assets/images/ApprovalDecision.png){: style="height:80%;width:80%"}

### URL {: #urls}

對於本教學專案，單個 URL `/approvals`（使用 `GET` 取得清單，使用 `POST` 進行決定）就足夠了。

![Get Approvals](../../assets/images/GetApprovals.png){: style="height:80%;width:80%"}

重要元素包括：

- 安全性：jwt
- 標籤
- 操作 ID

標籤和操作 ID 將在[稍後](configjson.md)形成套件和類別名稱。

```json
{
  "get": {
    "summary": "get the list of approvals for the current user",
    "description": "Retrieves a list of approvals the current user has to decide",
    "operationId": "getApprovals",
    "tags": ["approval"],
    "parameters": [],
    "responses": {
      "200": {
        "$ref": "#/components/responses/approvalList"
      }
    },
    "security": [
      {
        "jwt": []
      }
    ]
  },
  "post": {
    "summary": "submit an approval decision",
    "description": "Submission of approval, rejection or delegation",
    "operationId": "submitDecision",
    "tags": ["approval"],
    "parameters": [],
    "responses": {
      "200": {
        "$ref": "#/components/responses/status"
      },
      "400": {
        "$ref": "#/components/responses/status"
      }
    },
    "security": [
      {
        "jwt": []
      }
    ],
    "requestBody": {
      "$ref": "#/components/requestBodies/DecisionBody"
    }
  },
  "parameters": [
    {
      "in": "query",
      "name": "dataSource",
      "description": "Which database to check",
      "schema": {
        "type": "string"
      },
      "required": true
    }
  ]
}
```

## 安全性 {: #security}

您需要指定可用的驗證。它需要與 DRAPI 的安全規範相符。唯一支援的值是 `jwt`。

![JWT Security](../../assets/images/JWTSecurity.png){: style="height:80%;width:80%"}

## 擴充功能 {: #extensions}

[DRAPI 中定義](../../references/openapidefinitions.md#custom-attributes)了幾個擴充功能，可用於進一步改進 schema。結果如下所示：

![Approval Swagger](../../assets/images/ApprovalSwagger.png){: style="height:80%;width:80%"}.

您可以在[此處參考完整的檔案 `openapi.eoffice.json`](openapi.eoffice.json)。

## 下一步 {: #next}

前往[建立 config.json](configjson.md)。
