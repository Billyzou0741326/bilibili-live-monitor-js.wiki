# 目录
- [app登录](#app登录)
- [app取rsa key](#app取key)
- [app刷新tokens](#app刷新tokens)


# app登录
[Top](#目录)

| name          | ps                                                        |
|---------------|-----------------------------------------------------------|
| url           | <https://passport.bilibili.com/api/v3/oauth2/login>       |
| host          | passport.bilibili.com                                     |
| path          | /api/v3/oauth2/login                                      |
| method        | POST                                                      |
| Content-Type  | application/x-www-form-urlencoded                         |

### data
| key       | value                                     |
|-----------|-------------------------------------------|
| sid       | session id 取自 /api/oauth2/getKey        |
| username  | 用户名                                    |
| password  | rsa key 加密过的密码                      |


### JSON返回值
```javascript
{
    "ts": 1577224816,
    "code": 0,
    "data": {
        "status": 0,
        "token_info": {
            "mid": ,
            "access_token": "",
            "refresh_token": "",
            "expires_in": 2592000
        },
        "cookie_info": {
            "cookies": [
                {
                    "name": "bili_jct",
                    "value": "",
                    "http_only": 0,
                    "expires": 1579816816
                },
                {
                    "name": "DedeUserID",
                    "value": "",
                    "http_only": 0,
                    "expires": 1579816816
                },
                {
                    "name": "DedeUserID__ckMd5",
                    "value": "",
                    "http_only": 0,
                    "expires": 1579816816
                },
                {
                    "name": "sid",
                    "value": "i131u195",
                    "http_only": 0,
                    "expires": 1579816816
                },
                {
                    "name": "SESSDATA",
                    "value": "",
                    "http_only": 1,
                    "expires": 1579816816
                }
            ],
            "domains": [
                ".bilibili.com",
                ".biligame.com",
                ".im9.com",
                ".bigfunapp.cn"
            ]
        },
        "sso": [
            "https://passport.bilibili.com/api/v2/sso",
            "https://passport.biligame.com/api/v2/sso",
            "https://passport.im9.com/api/v2/sso",
            "https://passport.bigfunapp.cn/api/v2/sso"
        ]
    }
}
```

# app取key
[Top](#目录)

| name          | ps                                                        |
|---------------|-----------------------------------------------------------|
| url           | <https://passport.bilibili.com/api/oauth2/getKey>         |
| host          | passport.bilibili.com                                     |
| path          | /api/oauth2/getKey                                        |
| method        | POST                                                      |
| Content-Type  | application/x-www-form-urlencoded                         |


### data
| key       | value                                     |
|-----------|-------------------------------------------|
| sid       | session id 取自 /api/oauth2/getKey        |
| username  | 用户名                                    |
| password  | rsa key 加密过的密码                      |


### JSON返回值
```javascript
{
    "ts": 1577225893,
    "code": 0,
    "data": {
        "hash": "5a2edae53058a20e",
        "key": "-----BEGIN PUBLIC KEY-----\nMIGfMA0GCSqGSIb3DQEBAQUAA4GNADCBiQKBgQDjb4V7EidX/ym28t2ybo0U6t0n\n6p4ej8VjqKHg100va6jkNbNTrLQqMCQCAYtXMXXp2Fwkk6WR+12N9zknLjf+C9sx\n/+l48mjUU8RqahiFD1XT/u2e0m2EN029OhCgkHx3Fc/KlFSIbak93EH/XlYis0w+\nXl69GV6klzgxW6d2xQIDAQAB\n-----END PUBLIC KEY-----\n"
    }
}
```


# app刷新tokens
[Top](#目录)

| name          | ps                                                        |
|---------------|-----------------------------------------------------------|
| url           | <https://passport.bilibili.com/api/oauth2/refreshToken>   |
| host          | passport.bilibili.com                                     |
| path          | /api/oauth2/refreshToken                                  |
| method        | POST                                                      |
| Content-Type  | application/x-www-form-urlencoded                         |


| key           | value                                     |
|---------------|-------------------------------------------|
| access_key    |                                           |
| refresh_token |                                           |


### JSON返回值
```javascript
{
    "ts": 1577308636,
    "code": 0,
    "data": {
        "mid": 198896712,
        "refresh_token": "",        // 可能是旧的 如果没过期
        "access_token": "",         // 同上
        "expires_in": 5122267
    }
}
```
