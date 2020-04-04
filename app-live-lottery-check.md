# 目录
* [抽奖查询](#抽奖查询)


### Common项
| key           | value                     |
|---------------|---------------------------|
| appkey        | 1d8b6e7d45233436          |
| build         | 5511400                   |
| channel       | bili                      |
| device        | android                   |
| mobi_app      | android                   |
| platform      | android                   |
| statistics    |                           |
| ts            | 1576xxxxxx                |
| sign          |                           |


# 抽奖查询
[Top](#目录)

| name      | value                                                                             |
|-----------|-----------------------------------------------------------------------------------|
| url       | <http://api.live.bilibili.com/xlive/lottery-interface/v1/lottery/getLotteryInfo>  |
| host      | api.live.bilibili.com                                                             |
| path      | /xlive/lottery-interface/v1/lottery/getLotteryInfo                                |
| method    | GET                                                                               |

| key           | value                     |
|---------------|---------------------------|
| actionKey     | appkey                    |
| roomid        | 9591764                   |

### JSON返回值

```javascript
{
    "code": 0,
    "message": "0",
    "ttl": 1,
    "data": {
        "storm": {
            "id": 1778370951759,
            "num": 100,
            "time": 77,
            "content": "前方高能预警，注意这不是演习",
            "hadJoin": 0,
            "storm_gif": "http://static.hdslb.com/live-static/live-room/images/gift-section/mobilegift/2/jiezou.gif?2017011901"
        },
        "guard": [
            {
                "id": 1778301,
                "sender": {
                    "uid": 474657357,
                    "uname": "",
                    "face": ""
                },
                "keyword": "guard",
                "privilege_type": 3,
                "time": 720,
                "status": 1,
                "payflow_id": "gds_b53dc8dc5ef3a94a93_201912"
            }
        ],
        "slive_box": null,
        "activity_box": null,
        "bls_box": null,
        "gift_list": [
            {
                "raffleId": 588783,
                "title": "小电视图抽奖抽奖",
                "type": "GIFT_30406",
                "payflow_id": 1,
                "from_user": {
                    "uname": "Asaki大人",
                    "face": "http://i2.hdslb.com/bfs/face/1aca1fcfa08a88d9748834d0127b36bbbed44f2c.jpg"
                },
                "time_wait": -16,
                "time": 44,
                "max_time": 180,
                "status": 1,
                "asset_animation_pic": "https://i0.hdslb.com/bfs/live/86e7913ad7252d8456a89c80bb6e311070397d38.gif",
                "asset_tips_pic": "http://s1.hdslb.com/bfs/live/157193dea0f7f8f558c35d7aece2d54fbee20c34.png",
                "sender_type": 1
            }
        ],
        "pk": [
            {
                "id": 647682,
                "pk_id": 647682,
                "room_id": 2982247,
                "time": 86,
                "status": 1,
                "asset_icon": "https://i0.hdslb.com/bfs/vc/44c367b09a8271afa22853785849e65797e085a1.png",
                "asset_animation_pic": "https://i0.hdslb.com/bfs/vc/03be4c2912a4bd9f29eca3dac059c0e3e3fc69ce.gif",
                "title": "恭喜主播大乱斗胜利",
                "max_time": 120
            }
        ],
        "danmu": null,
        "danmu_gift": null,
        "anchor": null,
        "icon_tap_time": 13
    }
}
```
