# 直播任务 (GET)

<http://api.live.bilibili.com/i/api/taskInfo>

### 返回值
```json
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


# 直播签到 (GET)

<https://api.live.bilibili.com/sign/doSign>


# 心跳 (POST)

<https://api.live.bilibili.com/User/userOnlineHeart>

|    name     |           ps          |
|-------------|-----------------------|
|   visit_id  |                        |
|    csrf     |         cookie之一     |
| csrf_token  |         cookie之一     |


# 辣条包 (GET)

<https://api.live.bilibili.com/xlive/web-room/v1/gift/bag_list>

|    name    |         ps          |
|------------|---------------------|
|     t      |        时间值        |
|  room_id   |        房间号        |


# 双端 (POST)

<http://api.live.bilibili.com/activity/v1/task/receive_award>

|    name    |         ps          |
|------------|---------------------|
|   task_id  |  doubly_watch_task  |
|    csrf    |                     |
| csrf_token |                     |

```json
{
    "code": 0,
    "msg": "success",
    "message": "success",
    "data": {
        "giftlist": []
    }
}
```

# 绘马 (GET)

<http://api.live.bilibili.com/lottery/v1/Ema/index>

