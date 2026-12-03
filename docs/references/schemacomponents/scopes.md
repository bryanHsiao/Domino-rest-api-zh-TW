---
#layout: default
title: Scopes
#parent: How the Domino REST API Works
#nav_order: 1
---

# Scopes

當 Domino REST API 存取呈現其 [JWT](https://jwt.io/) 聲明時,它包含一個 `scopes` 元素。
此元素決定 API 存取打算使用哪些資源。

scope 是以空格分隔的值列表。預設情況下,使用 Domino 進行身分驗證以獲得 JWT 權杖的使用者在聲明中具有以下 scope 值:

- MAIL: 存取使用者的郵箱和日曆。
- $DATA: 存取使用者有權存取的任何應用程式。
- $DECRYPT: 如果資料庫已啟用解密,則存取解密加密項目。(需要適當的設定。)
- $SETUP: 存取控制在 `/setup-v1/` URL 空間中執行寫入操作 (CUD) 的端點。當您的應用程式存取在 `/setup-v1/` URL 空間中執行寫入操作 (CUD) 的端點時,請將您的 scope 從 `$DATA` 更新為 `$DATA $SETUP`。

scope 不會**開啟**對資源的存取;這是資料庫 ACL 的工作。scope **限制**存取。

除了 `MAIL`、`$DATA`、`$DECRYPT` 和 `$SETUP` 的預設 scope 外,任何資料庫別名都可以用作 scope 術語。這允許 IdP 在 OIDC 流程中要求使用者提供量身定制的權限,以限制所需的確切存取,而不是擁有完整的使用者範圍。

有關更多資訊,請參閱 [Scope](../../topicguides/understanding.md#databases-schemas-and-scopes)。
