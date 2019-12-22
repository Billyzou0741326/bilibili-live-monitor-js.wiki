# 友爱社申请列表
| name          | ps                                                                    |
|---------------|-----------------------------------------------------------------------|
| url           | <https://api.live.bilibili.com/activity/v1/UnionFans/getApplyList>    |
| host          | api.live.bilibili.com                                                 |
| path          | /activity/v1/UnionFans/getApplyList                                   |
| method        | GET                                                                   |


| key   | value |
|-------|-------|
| page  | 页数  |


### JSON返回值
```javascript
{
    "code": 0,
    "msg": "ok",
    "message": "ok",
    "data": {
        "totalPage": 1,
        "currentPage": 1,
        "totalApply": "1",
        "list": [
            {
                "apply_id": "8968605",
                "uid": "6345556",
                "time": "2019-12-23 00:14:31",
                "uname": "狐桑le",
                "uface": "https://i0.hdslb.com/bfs/face/73d6b00683ae16824166e8f1465db96dc6dcb8d0.jpg",
                "user_level": 28,
                "medal_level": 15,
                "medal_name": "祈愿"
            }
        ]
    }
}
```


# 友爱社申请通过

| name          | ps                                                                |
|---------------|-------------------------------------------------------------------|
| url           | <https://api.live.bilibili.com/activity/v1/UnionFans/verify>      |
| host          | api.live.bilibili.com                                             |
| path          | /activity/v1/UnionFans/verify                                     |
| method        | POST                                                              |
| Content-Type  |                                                                   |

| key           |
|---------------|
| apply_id      |
| status        |
| csrf_token    |
| csrf          |


### JSON返回值
```javascript
{
    "code": 0,
    "msg": "通过成功",
    "message": "通过成功",
    "data": []
}
```
