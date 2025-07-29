## 基础
API 接口使用 [GraphQL](https://graphql.org/) 实现。相关详细资料介绍可查询官网：
  - https://graphql.org/
  - https://graphql.cn/

### API 接口地址
https://www.xunlusy.com/api/graphql

**使用 API**
GraphQL 对主流语言均有支持，具体可查看 https://graphql.org/code/

### GraphQL IDE
要想查看 API 文档或者进行调试，可使用 IDE 更为方便。往上可用的 GraphQL IDE 非常多，以下仅列一些供参考：
  - [GraphiQL](https://github.com/graphql/graphiql)
  - [GraphQL Playground](https://github.com/graphql/graphql-playground)
  - [Altair](https://altairgraphql.dev/)

### 接口文档
使用任一 GraphQL IDE 访问 API 接口即可查看 API 文档。

## 已登录用户身份认证
对于需要验证已登录用户才能使用的接口，通过设置 `Authorization Header` 完成已登录用户身份认证。


### Authorization Header
`Authorization Header` 字段内容的格式为： `Bearer <encoded JWT token>`

该 token 值由用户登录(`userLogin`, `userSmsLogin`)和注册(`userRegister`)接口中返回结果 `SessionPayload`中的 `token` field 提供

假设返回的 `token` 为：`eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJjbGl`

那么最终的 `Authorization Header` 字段内容为：
```
Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJjbGl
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
| 401  | 用户未登录  | 未在 Authorization Header 设置 token 或该 token 无效|

**需要验证登录用户身份的接口会在接口文档中进行说明。**

以下的示例为用户未登录状态下请求一个要求登录的接口返回的错误结果：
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