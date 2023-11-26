## RPC

待发布

## API

### 校验登录令牌

仍然需要前端传来的 `token`，

POST `https://v.ncuos.com/api/v1/public/login/verify`

Form:

| key       | type   | required | desc      |
|-----------|--------|----------|-----------|
| token     | string | √        |           |
| clientIp  | string | x        | 客户端 ip  |
| grantType     | string |√|授权类型，当前模式固定为 `refresh_token`|
|valid|int64|x|RefreshToken 有效时长，秒，默认最小值，7-30 天|
|payload|any|x|自定义 payload，仅在 json 表单中有效，序列化后长度小于 60|

成功：

```json5
{
  "code": 0,
  "data": {
    "id": 8,
    "name": "孙翔宇",
    "avatarUrl": "https://aaa.bbb.com/ccc.png", // 固定为飞书头像
    "groups": [
      "研发",
      "中心"
    ],
    "refresh_token": "xxxx",
    "access_token": "xxxx"
  }
}
```

失败：

```json5
{
    "code": 5,
    "msg": "身份校验失败，权限不足"
}
```