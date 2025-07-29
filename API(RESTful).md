## 认证授权
获取授权 token，在请求中设置 `Authorization` header，格式为 `Bearer TOKEN_VALUE`。 假设 token 值为`ffffffffffff`, 则需要设置的 `Authorization` header的值为：`Bearer ffffffffffff`

## 接口

### 查询四川和校园资费开通记录

#### 接口地址
https://www.xunlusy.com/api/sc_hxy_services

#### 请求参数
| 参数名称  | 参数类型 | 参数说明 | 必填/选填 | 参数示例 |
| ------------- | ------------- | -------------- | ----- | ---- |
| phone  | string | 关联的用户手机号 | 必填 | 13000000001 |
| service_id | string | 资费代码 | 必填 | ACAZ123456 |
| time | string | 指定资费记录的开通时间范围下限(不能超过 30 天以前)，ISO 8601 标准格式精确到秒，北京时间，不包含时区信息 | 必填 | 2023-10-01T00:00:00 |

#### 正确返回结果
正确的请求返回 http 200 状态码，返回结果为 JSON 格式，`data` key 下包含符合条件的资费记录数组，每条资费记录包含字段：

- `service_id`: 资费代码
- `create_time`: 资费开通时间，ISO 8601 标准格式精确到秒，北京时间，不包含时区信息

请求示例：
```bash
curl  -H "Authorization: Bearer eyJhbG***********" 'https://www.xunlusy.com/api/sc_hxy_services?service_id=ACAZ45935&time=2025-07-01T00:00:00&phone=13000000001'
```

返回结果示例：
```json
{
  "data": [
    {"service_id":"ACAZ53083","create_time":"2025-06-12T09:49:38"}
  ]
}
```

#### 错误返回结果
若请求出错，将返回 4XX HTTP 状态码，返回的 JSON 格式结果中包含错误信息 `message`，示例如下：
```json
{"message":"参数错误"}
```

