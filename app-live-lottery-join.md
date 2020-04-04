# 目录
- [高能参与](#小电视参与)
- [大乱斗参与](#pk参与)
- [舰长参与](#舰长参与)
- [风暴参与](#风暴参与)
- [天选参与](#天选参与)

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

# 小电视参与
[Top](#目录)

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
| device        | android                   |
| raffleId      | 586324                    |
| roomid        | 21585840                  |
| type          | small_tv                  |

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


# pk参与
[Top](#目录)

| name          | item                                                                          |
|---------------|-------------------------------------------------------------------------------|
| url           | <https://api.live.bilibili.com/xlive/lottery-interface/v1/pk/join>            |
| host          | api.live.bilibili.com                                                         |
| path          | /xlive/lottery-interface/v1/pk/join                                           |
| method        | POST                                                                          |
| Content-Type  | application/x-www-form-urlencoded                                             |

| key           | value                     |
|---------------|---------------------------|
| access_key    |                           |
| actionKey     | appkey                    |
| device        | android                   |
| id            | 638283                    |
| roomid        | 6615406                   |


### JSON返回值
```javascript
{
    "code": 0,
    "message": "0",
    "ttl": 1,
    "data": {
        "id": 638283,
        "gift_type": 0,
        "award_id": "1",
        "award_text": "辣条X1",
        "award_image": "https://i0.hdslb.com/bfs/live/da6656add2b14a93ed9eb55de55d0fd19f0fc7f6.png",
        "award_num": 1,
        "title": "大乱斗获胜抽奖",
        "award_ex_time": 1577289600
    }
}
```


# 舰长参与
[Top](#目录)

| name          | item                                                                          |
|---------------|-------------------------------------------------------------------------------|
| url           | <https://api.live.bilibili.com/xlive/lottery-interface/v2/Lottery/join>       |
| host          | api.live.bilibili.com                                                         |
| path          | /xlive/lottery-interface/v2/Lottery/join                                      |
| method        | POST                                                                          |
| Content-Type  | application/x-www-form-urlencoded                                             |
| Cookie        |                                                                               |


| key           | value                     |
|---------------|---------------------------|
| access_key    |                           |
| actionKey     | appkey                    |
| device        | android                   |
| id            | 1771465                   |
| roomid        | 927795                    |
| type          | guard                     |


### JSON返回值

```javascript
{
    "code": 0,
    "data": {
        "id": 1771465,
        "type": "guard",
        "award_id": "1",
        "award_type": 2,
        "time": 0,
        "message": "获得辣条X1（赠送后相当于1点粉丝勋章亲密度）",
        "from": "叶璇宝塔",
        "privilege_type": 3,
        "award_list": [
            {
                "name": "获得辣条X1（赠送后相当于1点粉丝勋章亲密度）",
                "img": "https://i0.hdslb.com/bfs/live/d57afb7c5596359970eb430655c6aef501a268ab.png",
                "type": 0,
                "content": ""
            }
        ]
    },
    "message": "ok",
    "msg": "ok"
}
```


# 风暴参与
[Top](#目录)

| name          | item                                                                          |
|---------------|-------------------------------------------------------------------------------|
| url           | <https://api.live.bilibili.com/xlive/lottery-interface/v1/storm/Join>         |
| host          | api.live.bilibili.com                                                         |
| path          | /xlive/lottery-interface/v1/storm/Join                                        |
| method        | POST                                                                          |
| Content-Type  | application/x-www-form-urlencoded                                             |
| Cookie        |                                                                               |


| key           | value                     |
|---------------|---------------------------|
| access_key    |                           |
| actionKey     | appkey                    |
| device        | android                   |
| id            | 1771447847015             |


### JSON返回值
```javascript
{
    "code": 0,
    "message": "0",
    "ttl": 1,
    "data": {
        "gift_id": 39,
        "title": "节奏风暴",
        "content": "<p>你是前 98 位跟风大师<br />恭喜你获得一个亿圆(7天有效期)</p>",
        "mobile_content": "你是前 98 位跟风大师",
        "gift_img": "http://static.hdslb.com/live-static/live-room/images/gift-section/gift-6.png?2017011901",
        "gift_num": 1,
        "gift_name": "亿圆"
    }
}
```


# 天选参与
[Top](#目录)

| name          | item                                                                          |
|---------------|-------------------------------------------------------------------------------|
| url           | <https://api.live.bilibili.com/xlive/lottery-interface/v1/Anchor/Join>        |
| host          | api.live.bilibili.com                                                         |
| path          | /xlive/lottery-interface/v1/Anchor/Join                                       |
| method        | POST                                                                          |
| Content-Type  | application/x-www-form-urlencoded                                             |

| key           | value                     |
|---------------|---------------------------|
| access_key    |                           |
| actionKey     | appkey                    |
| device        | android                   |
| id            | 61389                     |

### JSON返回值
```javascript
{
    "code": 0,
    "message": "",
    "msg": "",
    "data": null
}
```

