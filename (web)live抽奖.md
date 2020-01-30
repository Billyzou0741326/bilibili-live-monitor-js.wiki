# 目录
- [抽奖参与](#小电视参与)
- [风暴参与](#节奏风暴参与)
- [天选参与](#天选参与)
- [访问历史](#模仿直播间历史记录)

## 小电视参与
## 舰长参与
## pk参与

Method: **POST**   
<https://api.live.bilibili.com/xlive/lottery-interface/v5/smalltv/join>   
<https://api.live.bilibili.com/xlive/lottery-interface/v3/guard/join>   
<https://api.live.bilibili.com/xlive/lottery-interface/v2/pk/join>   

|    name     |           ps          |
|-------------|-----------------------|
|    id       |         抽奖号         |
|   roomid    |         房间号         |
|    type     |         礼物类别       |
|   visit_id  |                       |
|    csrf     |         cookie之一     |
| csrf_token  |         cookie之一     |


### 小电视返回值
```json
{
    "code": 0,
    "data": {
        "id": 583954,
        "award_id": 1,
        "award_type": 0,
        "award_num": 1,
        "award_image": "http://i0.hdslb.com/bfs/live/da6656add2b14a93ed9eb55de55d0fd19f0fc7f6.png",
        "award_name": "辣条",
        "award_text": "",
        "award_ex_time": 1579104000
    },
    "message": "",
    "msg": ""
}
```

### 舰长返回值
```json
{
    "code": 0,
    "data": {
        "id": 1764718,
        "award_id": 0,
        "award_type": 0,
        "award_num": 5,
        "award_image": "http://i0.hdslb.com/bfs/live/bbe74fe3adad5b6fb2936ecb78be7827f35a7fa4.png",
        "award_name": "粉丝勋章亲密度",
        "award_text": "粉丝勋章亲密度+5（当前佩戴）",
        "award_ex_time": 0
    },
    "message": "ok",
    "msg": "ok"
}
```

### pk返回值
```json
{
    "code": 0,
    "message": "0",
    "ttl": 1,
    "data": {
        "id": 629060,
        "award_id": 1,
        "award_type": 0,
        "award_num": 1,
        "award_image": "https://i0.hdslb.com/bfs/live/da6656add2b14a93ed9eb55de55d0fd19f0fc7f6.png",
        "award_name": "",
        "award_text": "辣条X1",
        "award_ex_time": 1577116800
    }
}
```


## 节奏风暴参与

Method: **POST**   
<https://api.live.bilibili.com/xlive/lottery-interface/v1/storm/Join>

| name              | ps                    |
|-------------------|-----------------------|
| id                | 抽奖号                |
| color             | 弹幕颜色 (0xFFFFFF)   |
| captcha_token     |                       |
| captcha_phrase    |                       |
| roomid            | 房间号                |
| csrf_token        | cookies之一           |
| csrf              | cookies之一           |
| visit_id          |                       |



风暴返回值
```javascript
// 成功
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
```javascript
// 暂未成功
{
    "code": 400,
    "msg": "你错过了奖励，下次要更快一点哦~"
}
```


## 天选参与

Method: **POST**   
<https://api.live.bilibili.com/xlive/lottery-interface/v1/Anchor/Join>

| name              | ps                    |
|-------------------|-----------------------|
| id                | 抽奖号                |
| platform          | pc                    |
| csrf_token        | cookies之一           |
| csrf              | cookies之一           |
| visit_id          |                       |



天选返回值
```javascript
// 成功
{
    "code": 0,
    "data": null,
    "message": "",
    "msg": ""
}
```


## 模仿直播间历史记录

Method: **POST**   
<https://api.live.bilibili.com/room/v1/Room/room_entry_action>

|    name     |           ps          |
|-------------|-----------------------|
|   room_id   |         房间号        |
|  platform   |         平台          |
|   visit_id  |                       |
|    csrf     |         cookie之一    |
| csrf_token  |         cookie之一    |