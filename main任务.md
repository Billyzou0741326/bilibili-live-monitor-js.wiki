# 目录
- [主站任务](#主站任务)

## 主站任务

Method: **GET**  
<http://account.bilibili.com/home/reward>

返回值
```javascript
{
    "code": 0,
    "status": true,
    "data": {
        "login": true,		// 登录
        "watch_av": true,	// 观看
        "coins_av": 0,		// 投币
        "share_av": true,	// 分享
        "email": true,
        "tel": true,
        "safequestion": true,
        "identify_card": true,
        "level_info": {
            "current_level": 5,
            "current_min": 10800,
            "current_exp": 13590,
            "next_exp": 28800
        }
    }
}
```