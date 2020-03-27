# 目录
- [兑换状态](#兑换状态)

# 兑换状态
[Top](目录)

| name          | item                                                                          |
|---------------|-------------------------------------------------------------------------------|
| url           | <https://api.live.bilibili.com/pay/v1/Exchange/getStatus>                     |
| host          | api.live.bilibili.com                                                         |
| path          | //pay/v1/Exchange/getStatus                                                   |
| method        | GET                                                                           |

### 返回值
```javascript
{
    "code": 0,
    "msg": "success",
    "message": "success",
    "data": {
        "silver": 6034450,
        "gold": 37294,
        "coin": 529,
        "bp": 529,
        "coin_2_silver_left": 49,
        "silver_2_coin_left": 0,
        "num": 49,
        "status": 0,
        "vip": 0
    }
}
```
