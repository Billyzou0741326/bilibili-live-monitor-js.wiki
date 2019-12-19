# 目录
- [主站任务](#主站任务)
- [主站视频分享](#主站视频分享)

### Common项

| key           | value                     |
|---------------|---------------------------|
| access_key    |                           |
| appkey        | 1d8b6e7d45233436          |
| build         | 5511400                   |
| channel       | bili                      |
| mobi_app      | android                   |
| platform      | android                   |
| statistics    |                           |
| ts            | 1576xxxxxx                |
| sign          |                           |

# 主站任务

| name          | item                                                                          |
|---------------|-------------------------------------------------------------------------------|
| url           | <http://account.bilibili.com/home/reward>                                     |
| host          | account.bilibili.com                                                          |
| path          | /home/reward                                                                  |
| method        | GET                                                                           |

### JSON返回值
```javascript
{
    "code": 0,
    "status": true,
    "data": {
        "login": true,              // 登录
        "watch_av": true,           // 观看
        "coins_av": 0,              // 投币
        "share_av": true,           // 分享
        "email": true,
        "tel": true,
        "safequestion": true,
        "identify_card": true,      // 实名 (true的话即可web端领取节奏风暴)
        "level_info": {
            "current_level": 5,
            "current_min": 10800,
            "current_exp": 13590,
            "next_exp": 28800
        }
    }
}
```

# 主站视频分享
[Top](#目录)

| name          | item                                                  |
|---------------|-------------------------------------------------------|
| url           | <http://app.bilibili.com/x/v2/view/share/complete>    |
| host          | app.bilibili.com                                      |
| path          | /x/v2/view/share/complete                             |
| method        | POST                                                  |
| Content-Type  | application/x-www-form-urlencoded                     |

| key               | value                         |
|-------------------|-------------------------------|
| aid               | 视频id                        |
| share_channel     | qq                            |
| share_trace_id    | 32位random ascii text         |
| from              | main.ugc-video-detail.0.0     |

### JSON返回值
```javascript
{
    "code": 0,
    "message": "0",
    "ttl": 1,
    "data": {
        "aid": 70160595,
        "toast": "每天首次分享成功，等级经验值+5"
    }
}
```
