# 目录
- [主站任务](#主站任务)

## 主站任务

| name          | item                                                                          |
|---------------|-------------------------------------------------------------------------------|
| url           | <http://account.bilibili.com/home/reward>                                     |
| host          | account.bilibili.com                                                          |
| path          | /home/reward                                                                  |
| method        | GET                                                                           |

返回值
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

