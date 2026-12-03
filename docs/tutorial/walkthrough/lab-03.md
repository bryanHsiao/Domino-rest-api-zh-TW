# Lab 03 - Schema 探索

## 您將學到什麼 {: #what-youll-learn}

- 了解表單模式 (form mode)。
- 了解欄位群組 (field group)。
- 使用公式控制存取權限。

## 開始之前 {: #before-you-begin}

- 您已完成 [Lab 02 - 快速配置](lab-02.md)。
- 您的 Domino 伺服器必須正在運行。

## 程序 {: #procedure}

!!! note

    在開始修改 schema 之前，請使用 **Postman**（如 [如何驗證](#how-to-verify) 中所述）觀察修改 schema 之前和之後的 API 行為。

1. 在 **Admin UI** 中，編輯 `ApprovalsCentral.nsf` 的 `default` schema，並選擇 Equipment 表單。
2. 在 `default` 模式中，將以下欄位新增到名為 *stuff* 的 `field group` (欄位群組) 中。

    - childRN
    - Comments
    - Cost
    - Equipment

3. 新增新模式：dql (需要欄位)，raw (不需要欄位)。
4. 新增一個名為 `decision` 的新模式，包含 4 個欄位：

    | 名稱              |  類型  |   存取權限   |
    | ----------------- | :----: | :--------: |
    | completedApprover | names  | write-only |
    | newHistory        | string | write-only |
    | Status            | string | read-only  |
    | CurrentApprover   | names  | read-only  |

    ![Decision mode](img/DecisionScope1.png){: style="height:80%;width:80%"}

    ![additional modes](img/EquipmentModes1.png){: style="height:50%;width:50%"}

5. 將 **Compute with Form** 開關切換到開啟位置。有關更多資訊，請參閱 [設定 Compute with Form](../../howto/production/computeform.md)。

6. 儲存您的變更。

## 如何驗證 {: #how-to-verify}

- 使用 Postman 在變更前後使用預設模式檢索文件。
- 在建立 "raw" 模式前後嘗試使用 `/raw` 端點。
- 在建立 dql 模式前後嘗試 dql 查詢。
- 觀察新增欄位群組前後的差異。

## 探索事項 {: #things-to-explore}

- [Domino REST API 文件](https://opensource.hcltechsw.com/Domino-rest-api/index.html)

- [Discord 討論區](https://discord.com/invite/jmRHpDRnH4)

- 更改讀取/寫入存取權限的公式以排除您的預設使用者，並在 Postman 中觀察 API 反應。
- 嘗試模式中的 **Test Formula** 按鈕。
- 將 default 的寫入存取權限更改為 `Status = "" | Status = "draft"`。
- 觀察勾選 "compute with form" 時的差異。
- 修改欄位名稱，檢查輸出是否改變。

## 下一步 {: #next-step}

前往 [Lab 04 - 額外的 scope 和 schema](lab-04.md)。

<!--
## Duration 30 min

## What you will learn:

- What's a form mode
- What's a field group
- Formulas to control access

## Prerequisites

- Lab 02 completed
- Domino running

## Steps

Before you start altering the schema, use **Postman**, as outlined in _How to check_ to observe the API behavior before and after.

1. In Admin UI, edit the `default` schema of `ApprovalsCentral.nsf`, and select the Equipment form.
2. In mode `default`, add the following fields to a `field group` named *stuff*.

    - childRN
    - Comments
    - Cost
    - Equipment

3. Add new modes: dql, (needs fields), raw (doesn't need fields).
4. Add a new mode `decision` with 4 fields:

    | Name              |  Type  |   Access   |
    | ----------------- | :----: | :--------: |
    | completedApprover | names  | write-only |
    | newHistory        | string | write-only |
    | Status            | string | read-only  |
    | CurrentApprover   | names  | read-only  |

  Check the box "compute with form"

  ![Decision mode](img/DecisionScope.png){: style="height:80%;width:80%"}

  ![additional modes](img/EquipmentModes.png){: style="height:80%;width:80%"}

  Don't forget to save your changes.

## How to check

- Use Postman to retrieve document using default mode before and after your changes.
- Try to use the "/raw" endpoint before and after creating the "raw" mode.
- Try a dql query before and after the dql mode was created.
- Observe the difference before / after the addition of field groups.

## Things to explore

- [Domino REST API documentation](https://opensource.hcltechsw.com/Domino-rest-api/index.html)

- [Discord discussion](https://discord.com/invite/jmRHpDRnH4)

- Change the formula for read/write access to exclude your default user, observe the API reaction in Postman.
- Try the "Test Formula" button in mode.
- Change the write access for default to `Status = "" | Status = "draft"`.
- Observe the difference when "compute with form" is checked.
- Modify a field Name, do you see the output changing?
-->