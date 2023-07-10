## 基础
API 接口使用 [GraphQL](https://graphql.org/) 实现。相关详细资料介绍可查询官网：
  - https://graphql.org/
  - https://graphql.cn/

### API 接口地址
https://www.xunlusy.com/api

**使用 API**
GraphQL 对主流语言均有支持，具体可查看 https://graphql.org/code/

### GraphQL IDE
要想查看 API 文档或者进行调试，可使用 IDE 更为方便。往上可用的 GraphQL IDE 非常多，以下仅列一些供参考：
  - [GraphiQL](https://github.com/graphql/graphiql)
  - [GraphQL Playground](https://github.com/graphql/graphql-playground)
  - [Altair](https://altairgraphql.dev/)

### 接口文档
使用任一 GraphQL IDE 访问 API 接口即可查看 API 文档。

## 身份认证
身份认证包含两个部分，一个是 API 调用方的身份认证(Client)，另一个是已登录用户的身份认证(User)。这两者我们同时通过设置 `Authorization Header` 完成。

### 分配 credentials
API 调用者会被分配一对 `client_id` 与 `client_secret`，供生成身份认证信息使用。

### Authorization Header
`Authorization Header` 字段内容的格式为： `Bearer <client_id>:<encoded JWT token>`
例如，假设我们有如下信息：

| client_id  | client_secret |
| ------------- | ------------- |
| v5u4jtrh5d3gxokmcnvxsbpoxe  | cxlfmefl5nojmmm5qu7tq3ulku  |

再假设生成的包含身份认证信息的 JWT token 为：`eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJjbGl`

那么最终的 `Authorization Header` 字段内容为：
```
Bearer v5u4jtrh5d3gxokmcnvxsbpoxe:eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9
```

### JWT Token
[Authorization Header](#Authorization-Header) 中提到的 `<encoded JWT token>`（下文简称 token）使用 [JWT](https://jwt.io/) 生成，在 Payload 中包含身份认证信息。

  - 签名算法：HMAC SHA256
  - 使用的 secret： 分配的`client_secret`
  - 定义的承载身份认证信息的 Claims：
    - `client_id`: 即分配的 `client_id`，用以识别 API 调用者身份，必须与 `Authorization Header` 中冒号`:`前设置的 `client_id` 值相同。所有的 API 接口调用均须提供。
    - `user_token` 调用用户登录接口获得的 user_token，用以识别已登录用户的身份，默认半年有效期。只有必须已登录用户才允许调用的 API 接口才需要提供。
  - 一些 JWT [Registered claims](https://tools.ietf.org/html/rfc7519#section-4.1)，如 `exp` 设置整个 token 的过期时间，虽非必须但也建议设置。

下面以 [Authorization Header](#Authorization-Header) 中的 `client_id` 和 `client_secret`，使用 `user_token` 值 `ffIUK83LhliXiPmRcLGTDKwGmDdkD5K97rs3Xx1t9k8` 生成一个完整（包含 `client_id` 与 `user_token`）的 JWT token 示例：
```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJjbGllbnRfaWQiOiJ2NXU0anRyaDVkM2d4b2ttY252eHNicG94ZSIsInVzZXJfdG9rZW4iOiJmZklVSzgzTGhsaVhpUG1SY0xHVERLd0dtRGRrRDVLOTdyczNYeDF0OWs4IiwiYXVkIjoiSm9rZW4iLCJleHAiOjE2ODgzNjAwNTEsImlhdCI6MTY4ODM1Mjg1MSwiaXNzIjoiSm9rZW4iLCJqdGkiOiIydG4zbnU5dTdpcm82cmNrNWMwMDAxazEiLCJuYmYiOjE2ODgzNTI4NTF9.0NnfKlJQ6u91NAJSMeimCQhxJ8w5UP0jXsp77FOVTfc
```
### 发送短信
注册和短信登录需要向用户发送短信验证码。要使用发送短信的接口，需要调用者提供用户通过阿里云人机验证服务后获得的相关参数，关于如何使用阿里云人机验证服务可见[官方文档](https://help.aliyun.com/product/28308.html?spm=a2c4g.193144.0.0)。

### 关于返回数据分页
需要实现分页的数据类型（所有名称符合`xxxConnection`格式的返回类型）均依照 Relay 的 [Connection](https://relay.dev/graphql/connections.htm) 实现了分页。此类型一定会包含四个[分页相关参数](https://relay.dev/graphql/connections.htm#sec-Arguments)：
  - `first`
  - `after`
  - `last`
  - `before`

### 错误信息
请求 API 中产生的错误可以分为三个层面：
  - 客户端层面错误
  - 服务端收到请求但拒绝处理，返回错误
  - 服务端收到请求并处理，内容结果中包含错误

#### 客户端层面错误
GraphQL 会针对语法、请求参数等进行检查，若有错误则不会向服务端发送请求，而直接反馈错误信息。

以下的示例为设置了错误的返回字段后产生的错误结果：
```json
{
  "errors": [
    {
      "locations": [
        {
          "column": 5,
          "line": 4
        }
      ],
      "message": "Cannot query field \"levels\" on type \"Major\". Did you mean \"level\"?"
    },
    {
      "locations": [
        {
          "column": 5,
          "line": 5
        }
      ],
      "message": "Cannot query field \"names\" on type \"Major\". Did you mean \"name\"?"
    }
  ]
}
```

#### 服务端收到请求但拒绝处理，返回错误
若请求的接口未通过身份认证或权限的要求，则服务端会在请求的字段中返回空值结果，并在`errors`字段中返回相应错误。

目前定义的错误代码及错误信息如下：
| code  | message | 说明 |
| ------------- | ------------- | ------------- |
| 400  | 未知的 API 调用方  | 未在 Authorization Header 中正确设置 client_id |
| 401  | 用户未登录  | 未在 Authorization Header 中正确设置 user_token |

**目前所有接口均需验证 API Client 身份（即设置`client_id`），需要验证登录用户身份（即设置`user_token`）的接口会在接口文档中进行说明。**

以下的示例为未在登录状态下（未设置`user_token`）请求一个要求登录的接口返回的错误结果：
```json
{
  "data": {
    "majors": null
  },
  "errors": [
    {
      "code": 401,
      "locations": [
        {
          "column": 3,
          "line": 2
        }
      ],
      "message": "用户未登录",
      "path": [
        "majors"
      ]
    }
  ]
}
```