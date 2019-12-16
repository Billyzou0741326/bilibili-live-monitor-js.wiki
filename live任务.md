# 目录
- [直播任务](#直播任务)
- [直播签到](#直播签到)
- [心跳](#心跳)
- [包裹](#辣条包)
- [双端](#双端)
- [绘马](#绘马)

# 直播任务

Method: **GET**  
<http://api.live.bilibili.com/i/api/taskInfo>

### 返回值
```javascript
{
    "code": 0,
    "msg": "ok",
    "message": "ok",
    "data": {
        "box_info": {
            "freeSilverFinish": false,
            "freeSilverTimes": 1,
            "max_times": 3,
            "minute": 3,
            "silver": 30,
            "status": 0,
            "times": 2,
            "times_mobile": 1,
            "times_web": 1,
            "type": 1
        },
        "sign_info": {
            "text": "3000用户经验值,2辣条,600友爱金,100000头衔经验",
            "specialText": "(再签到3天可以获得50根辣条)",
            "status": 1,
            "allDays": 31,
            "curMonth": 12,
            "curYear": 2019,
            "curDay": 17,
            "curDate": "2019-12-17",
            "hadSignDays": 17,
            "newTask": 0,
            "signDaysList": [
                1,
                2,
                3,
                4,
                5,
                6,
                7,
                8,
                9,
                10,
                11,
                12,
                13,
                14,
                15,
                16,
                17
            ],
            "signBonusDaysList": [
                5,
                10
            ]
        },
        "watch_info": {
            "task_id": "single_watch_task",
            "status": 0,
            "progress": {
                "now": 0,
                "max": 1
            },
            "awards": [
                {
                    "name": "银瓜子",
                    "type": "silver",
                    "num": 500
                }
            ]
        },
        "double_watch_info": {
            "task_id": "double_watch_task",
            "status": 2,
            "web_watch": 1,
            "mobile_watch": 1,
            "progress": {
                "now": 2,
                "max": 2
            },
            "awards": [
                {
                    "name": "银瓜子",
                    "type": "silver",
                    "num": 700
                },
                {
                    "name": "友爱金",
                    "type": "union_money",
                    "num": 1000
                },
                {
                    "name": "亲密度",
                    "type": "intimacy",
                    "num": 20
                }
            ]
        },
        "login_info": {
            "mobile_login": 0,
            "web_login": 0
        },
        "live_time_info": {
            "status": false,
            "minute": 0
        }
    }
}
```


# 直播签到
Method: **GET**  
<https://api.live.bilibili.com/sign/doSign>


# 心跳
Method: **POST**  
<https://api.live.bilibili.com/User/userOnlineHeart>

|    name     |           ps          |
|-------------|-----------------------|
|   visit_id  |                        |
|    csrf     |         cookie之一     |
| csrf_token  |         cookie之一     |


# 辣条包
Method: **GET**  
<https://api.live.bilibili.com/xlive/web-room/v1/gift/bag_list>

|    name    |         ps          |
|------------|---------------------|
|     t      |        时间值        |
|  room_id   |        房间号        |

```javascript
{
    "code": 0,
    "message": "0",
    "ttl": 1,
    "data": {
        "list": [
            {
                "bag_id": 161154035,
                "gift_id": 1,
                "gift_name": "辣条",
                "gift_num": 144,
                "gift_type": 0,
                "expire_at": 1577116800,
                "corner_mark": "7天",
                "corner_color": "",
                "count_map": [
                    {
                        "num": 1,
                        "text": ""
                    },
                    {
                        "num": 144,
                        "text": "全部"
                    }
                ],
                "bind_roomid": 0,
                "bind_room_text": "",
                "type": 1,
                "card_image": "",
                "card_gif": "",
                "card_id": 0,
                "card_record_id": 0,
                "is_show_send": false
            },
            {
                "bag_id": 162998549,
                "gift_id": 1,
                "gift_name": "辣条",
                "gift_num": 3700,
                "gift_type": 0,
                "expire_at": 1578412800,
                "corner_mark": "22天",
                "corner_color": "",
                "count_map": [
                    {
                        "num": 1,
                        "text": ""
                    },
                    {
                        "num": 3700,
                        "text": "全部"
                    }
                ],
                "bind_roomid": 0,
                "bind_room_text": "",
                "type": 1,
                "card_image": "",
                "card_gif": "",
                "card_id": 0,
                "card_record_id": 0,
                "is_show_send": false
            },
            {
                "bag_id": 163114592,
                "gift_id": 1,
                "gift_name": "辣条",
                "gift_num": 6600,
                "gift_type": 0,
                "expire_at": 1578499200,
                "corner_mark": "23天",
                "corner_color": "",
                "count_map": [
                    {
                        "num": 1,
                        "text": ""
                    },
                    {
                        "num": 6600,
                        "text": "全部"
                    }
                ],
                "bind_roomid": 0,
                "bind_room_text": "",
                "type": 1,
                "card_image": "",
                "card_gif": "",
                "card_id": 0,
                "card_record_id": 0,
                "is_show_send": false
            },
            {
                "bag_id": 163224596,
                "gift_id": 1,
                "gift_name": "辣条",
                "gift_num": 7600,
                "gift_type": 0,
                "expire_at": 1578585600,
                "corner_mark": "24天",
                "corner_color": "",
                "count_map": [
                    {
                        "num": 1,
                        "text": ""
                    },
                    {
                        "num": 7600,
                        "text": "全部"
                    }
                ],
                "bind_roomid": 0,
                "bind_room_text": "",
                "type": 1,
                "card_image": "",
                "card_gif": "",
                "card_id": 0,
                "card_record_id": 0,
                "is_show_send": false
            },
            {
                "bag_id": 163332454,
                "gift_id": 1,
                "gift_name": "辣条",
                "gift_num": 5000,
                "gift_type": 0,
                "expire_at": 1578672000,
                "corner_mark": "25天",
                "corner_color": "",
                "count_map": [
                    {
                        "num": 1,
                        "text": ""
                    },
                    {
                        "num": 5000,
                        "text": "全部"
                    }
                ],
                "bind_roomid": 0,
                "bind_room_text": "",
                "type": 1,
                "card_image": "",
                "card_gif": "",
                "card_id": 0,
                "card_record_id": 0,
                "is_show_send": false
            },
            {
                "bag_id": 163441413,
                "gift_id": 1,
                "gift_name": "辣条",
                "gift_num": 10600,
                "gift_type": 0,
                "expire_at": 1578758400,
                "corner_mark": "26天",
                "corner_color": "",
                "count_map": [
                    {
                        "num": 1,
                        "text": ""
                    },
                    {
                        "num": 10600,
                        "text": "全部"
                    }
                ],
                "bind_roomid": 0,
                "bind_room_text": "",
                "type": 1,
                "card_image": "",
                "card_gif": "",
                "card_id": 0,
                "card_record_id": 0,
                "is_show_send": false
            },
            {
                "bag_id": 163563488,
                "gift_id": 1,
                "gift_name": "辣条",
                "gift_num": 32600,
                "gift_type": 0,
                "expire_at": 1578844800,
                "corner_mark": "27天",
                "corner_color": "",
                "count_map": [
                    {
                        "num": 1,
                        "text": ""
                    },
                    {
                        "num": 32600,
                        "text": "全部"
                    }
                ],
                "bind_roomid": 0,
                "bind_room_text": "",
                "type": 1,
                "card_image": "",
                "card_gif": "",
                "card_id": 0,
                "card_record_id": 0,
                "is_show_send": false
            },
            {
                "bag_id": 163712750,
                "gift_id": 1,
                "gift_name": "辣条",
                "gift_num": 3800,
                "gift_type": 0,
                "expire_at": 1578931200,
                "corner_mark": "28天",
                "corner_color": "",
                "count_map": [
                    {
                        "num": 1,
                        "text": ""
                    },
                    {
                        "num": 3800,
                        "text": "全部"
                    }
                ],
                "bind_roomid": 0,
                "bind_room_text": "",
                "type": 1,
                "card_image": "",
                "card_gif": "",
                "card_id": 0,
                "card_record_id": 0,
                "is_show_send": false
            },
            {
                "bag_id": 163805625,
                "gift_id": 1,
                "gift_name": "辣条",
                "gift_num": 2700,
                "gift_type": 0,
                "expire_at": 1579017600,
                "corner_mark": "29天",
                "corner_color": "",
                "count_map": [
                    {
                        "num": 1,
                        "text": ""
                    },
                    {
                        "num": 2700,
                        "text": "全部"
                    }
                ],
                "bind_roomid": 0,
                "bind_room_text": "",
                "type": 1,
                "card_image": "",
                "card_gif": "",
                "card_id": 0,
                "card_record_id": 0,
                "is_show_send": false
            },
            {
                "bag_id": 163938851,
                "gift_id": 1,
                "gift_name": "辣条",
                "gift_num": 112,
                "gift_type": 0,
                "expire_at": 1579104000,
                "corner_mark": "30天",
                "corner_color": "",
                "count_map": [
                    {
                        "num": 1,
                        "text": ""
                    },
                    {
                        "num": 112,
                        "text": "全部"
                    }
                ],
                "bind_roomid": 0,
                "bind_room_text": "",
                "type": 1,
                "card_image": "",
                "card_gif": "",
                "card_id": 0,
                "card_record_id": 0,
                "is_show_send": false
            }
        ],
        "time": 0
    }
}
```


# 双端
Method: **POST**  
<http://api.live.bilibili.com/activity/v1/task/receive_award>

|    name    |         ps          |
|------------|---------------------|
|   task_id  |  double_watch_task  |
|    csrf    |                     |
| csrf_token |                     |

```javascript
{
    "code": 0,
    "msg": "success",
    "message": "success",
    "data": {
        "giftlist": []
    }
}
```

# 绘马
Method: **GET**  
<http://api.live.bilibili.com/lottery/v1/Ema/index>

