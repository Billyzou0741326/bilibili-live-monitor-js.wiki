# 目录
- [友爱社列表](#友爱社列表)
- [友爱社签到](#友爱社签到)

# 友爱社列表
[Top](#目录)

| name      | value                                                             |
|-----------|-------------------------------------------------------------------|
| url       | <https://api.vc.bilibili.com/link_group/v1/member/my_groups>      |
| host      | api.vc.bilibili.com                                               |
| path      | /link_group/v1/member/my_groups                                   |
| method    | GET                                                               |


### JSON返回值
```javascript
{
    "code": 0,
    "msg": "",
    "message": "",
    "data": {
        "list": [
            {
                "group_id": 221006445,
                "owner_uid": 4454981,
                "group_type": 0,
                "group_level": 0,
                "group_cover": "https://i2.hdslb.com/bfs/face/48e49865e68124909dad37d61d71ea1c2a3891f2.jpg",
                "group_name": "我丶好期待的应援团①",
                "group_notice": "我是你们的爱抖露我丶好期待，加入我的应援团就是我的人了。民娜，你们愿意此生追随我么⁄(⁄ ⁄•⁄ω⁄•⁄ ⁄)⁄？！",
                "group_status": 0,
                "room_id": 0,
                "is_living": 0,
                "fans_medal_name": "祈愿"
            },
            {
                "group_id": 221007229,
                "owner_uid": 915804,
                "group_type": 0,
                "group_level": 0,
                "group_cover": "https://i0.hdslb.com/bfs/face/abb582be920e7da5cedeea0a80f274aa84180b1e.jpg",
                "group_name": "艾米莉亚EMT的应援团①",
                "group_notice": "我是你们的爱抖露艾米莉亚EMT，加入我的应援团就是我的人了。民娜，你们愿意此生追随我么⁄(⁄ ⁄•⁄ω⁄•⁄ ⁄)⁄？！",
                "group_status": 0,
                "room_id": 0,
                "is_living": 0,
                "fans_medal_name": "亚丝娜"
            },
            {
                "group_id": 221026722,
                "owner_uid": 3084680,
                "group_type": 0,
                "group_level": 0,
                "group_cover": "https://i1.hdslb.com/bfs/face/03adfbd920f1474da5488e6505b9146bae5070f5.jpg",
                "group_name": "某LV6的掀裙佐天的应援团②",
                "group_notice": "我是你们的爱抖露某LV6的掀裙佐天，加入我的应援团就是我的人了。民娜，你们愿意此生追随我么⁄(⁄ ⁄•⁄ω⁄•⁄ ⁄)⁄？！",
                "group_status": 0,
                "room_id": 0,
                "is_living": 0,
                "fans_medal_name": "μ's"
            },
            {
                "group_id": 221049024,
                "owner_uid": 7942270,
                "group_type": 0,
                "group_level": 0,
                "group_cover": "https://i0.hdslb.com/bfs/vc/1ce3ff978f14b21b111bfb0f27d30c65415d5c53.jpg",
                "group_name": "412の楠條希绘的应援团①",
                "group_notice": "这里是412の楠條希绘的应援团",
                "group_status": 0,
                "room_id": 0,
                "is_living": 0,
                "fans_medal_name": "绘里"
            },
            {
                "group_id": 221052743,
                "owner_uid": 246417,
                "group_type": 0,
                "group_level": 0,
                "group_cover": "https://i0.hdslb.com/bfs/face/90b76236b8f60fa8ad137f8441770c2cc6bb473a.jpg",
                "group_name": "伍柒零二的应援团",
                "group_notice": "这里是伍柒零二的应援团",
                "group_status": 0,
                "room_id": 0,
                "is_living": 0,
                "fans_medal_name": "零二"
            }
        ]
    }
}
```

# 友爱社签到
[Top](#目录)

| name          | value                                                                 |
|---------------|-----------------------------------------------------------------------|
| url           | <https://api.vc.bilibili.com/link_setting/v1/link_setting/sign_in>    |
| host          | api.vc.bilibili.com                                                   |
| path          | /link_setting/v1/link_setting/sign_in                                 |
| method        | POST                                                                  |
| Content-Type  | application/x-www-form-urlencoded                                     |

| key           | value                     |
|---------------|---------------------------|
| access_key    |                           |
| appkey        | 1d8b6e7d45233436          |
| build         | 5511400                   |
| channel       | bili                      |
| group_id      |                           |
| mobi_app      | android                   |
| platform      | android                   |
| owner_id      |                           |
| statistics    |                           |
| ts            | 1576xxxxxx                |
| sign          |                           |

### JSON返回值
```javascript
// 领取成功
{
    "code": 0,
    "msg": "ok",
    "message": "ok",
    "data": {
        "add_num": 10,
        "status": 0,
        "_gt_": 0
    }
}
```
```javascript
// 已领取
{
    "code": 0,
    "msg": "ok",
    "message": "ok",
    "data": {
        "add_num": 0,
        "status": 1,
        "_gt_": 0
    }
}
```

