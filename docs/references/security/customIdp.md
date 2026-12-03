# 自訂身分提供者 (IdP)

Domino REST API 需要 [JWT](https://jwt.io/)([RFC 7519](https://tools.ietf.org/html/rfc7519))格式的存取權杖。只要 Domino REST API 信任所呈現權杖的簽章,權杖如何獲得並不重要。

<!-- prettier-ignore -->
!!! error "注意"

    仔細檢查您信任哪些系統來提供身分。它們掌握著資料存取的鑰匙。

當現有的 IdP 解決方案都不符合您的需求時,您可以使用產生 JWT 權杖的自訂提供者。只要確保這樣的程式碼不會被濫用為未經授權的冒充。

## 範例函式 {: #sample-function}

此函式將給定的使用者名稱和 scope 轉換為簽署的 JWT 權杖。

```js
const template = require('./template.json');
const jwt = require('jsonwebtoken');
const fs = require('fs');
const privateKey = fs.readFileSync('private.key');

const signOptions = {
  algorithm: 'RS256',
  expiresIn: `${template.expSeconds}s`,
  mutatePayload: true
};

const renderJwt = (sub, scope) => {
  const claim = { sub, scope, ...template };
  const bearer = jwt.sign(claim, privateKey, signOptions);
  return { bearer: bearer, ...claim };
};

module.export = { renderJwt };
```

為了清晰起見,省略了錯誤處理。

## 範本 {: #the-template}

```json
{
  "iss": "Joe and the wailors",
  "aud": "Domino",
  "expSeconds": 3000
}
```

## 相依性 {: #dependencies}

這是 `package.json` 的相關部分。

```json
"dependencies": {
    "jsonwebtoken": "^8.5.1"
  }
```

## 您需要的金鑰 {: #keys-you-need}

您需要產生公鑰/私鑰對。

```shell
ssh-keygen -t rsa -b 4096 -m PEM -f private.key
openssl rsa -in private.key -pubout -outform PEM -out public.key.pub
```
