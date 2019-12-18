## 小电视参与

| name          | item                                                                          |
|---------------|-------------------------------------------------------------------------------|
| url           | <https://api.live.bilibili.com/xlive/lottery-interface/v4/smalltv/Getaward>   |
| host          | api.live.bilibili.com                                                         |
| path          | /xlive/lottery-interface/v4/smalltv/Getaward                                  |
| method        | POST                                                                          |
| Content-Type  | application/x-www-form-urlencoded                                             |

| key           | value                     |
|---------------|---------------------------|
| access_key    |                           |
| actionKey     | appkey                    |
| appkey        | 1d8b6e7d45233436          |
| build         | 5511400                   |
| channel       | bili                      |
| device        | android                   |
| mobi_app      | android                   |
| platform      | android                   |
| raffleId      | 586324                    |
| roomid        | 21585840                  |
| statistics    |                           |
| ts            | 1576702790                |
| type          | small_tv                  |
| sign          |                           |

### JSON返回值
```javascript
{
    "code": 0,
    "data": {
        "raffleId": 586324,
        "type": "small_tv",
        "gift_id": "1",
        "gift_name": "辣条",
        "gift_num": 5,
        "gift_from": "_Archangle",
        "gift_type": 0,
        "gift_rank": 0,
        "gift_image": "http://i0.hdslb.com/bfs/live/da6656add2b14a93ed9eb55de55d0fd19f0fc7f6.png",
        "sender_type": 0,
        "gift_content": "",
        "toast1": "",
        "toast2": "",
        "award_ex_time": 1579276800
    },
    "message": "",
    "msg": ""
}
```
