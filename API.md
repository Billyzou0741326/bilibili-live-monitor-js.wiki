

# Post账号/密码

| name          |                   |
|---------------|-------------------|
| host          | 127.0.0.1         |
| path          | /info             |
| method        | POST              |
| Content-Type  | application/json  |


### POST数据
```javascript
{
    "username": "",
    "password": ""
}
```

### JSON返回值
```javascript
// 登录成功
{
    "code": 0,
    "msg": "Login success"
}
// 登录失败, 去后端看下情况
{
    "code": 1,
    "msg": "Login failed"
}
```



# 登录状态获取

| name          |                   |
|---------------|-------------------|
| host          | 127.0.0.1         |
| path          | /info             |
| method        | GET               |


### JSON返回值
```javascript
// 未登录
{
    "code": 0,
    "msg": "success",
    "data": {
        "user": {
            "username": "",
            "password": ""
        },
        "app": {
            "access_token": "",
            "refresh_token": ""
        },
        "web": {
            "bili_jct": "",
            "DedeUserID": "",
            "DedeUserID__ckMd5": "",
            "sid": "",
            "SESSDATA": ""
        }
    }
}

// 已登录 (打码)
{
    "code": 0,
    "msg": "success",
    "data": {
        "user": {
            "username": "ct******",
            "password": "******"
        },
        "app": {
            "access_token": "5cf4****************b1eb8ff67bc1",
            "refresh_token": "4ed****************e4c16ae3023c1",
            "mid": 19*****12,
            "expires_in": 2592000
        },
        "web": {
            "bili_jct": "495b****************1bbe2c6f77bc",
            "DedeUserID": "19*****12",
            "DedeUserID__ckMd5": "74***********c78",
            "sid": "a0n0yoe1",
            "SESSDATA": "bb101*****************2Ca1c96dc1"
        }
    }
}
```


# 关闭任务

| name          |                   |
|---------------|-------------------|
| host          | 127.0.0.1         |
| path          | /unregister/task  |
| method        | POST              |
| Content-Type  | application/json  |


### POST数据
```javascript
{
    "taskname": "liveheart"
}
```

### JSON返回值
```javascript
{
    "code": 0,
    "msg": "success"
}
```


# 任务注册/更新

| name          |                   |
|---------------|-------------------|
| host          | 127.0.0.1         |
| path          | /register/task    |
| method        | POST              |
| Content-Type  | application/json  |


### POST数据
```javascript
// 每日任务（daily），无时段
{
    "taskname": "livesign"
}

// 抽奖/宝箱/心跳（scheduled），必填时段
{
    "taskname": "liveheart",
    "timeperiod": {
        "from": {
            "hours": 0,
            "minutes": 0
        },
        "to": {
            "hours": 23,
            "minutes": 59
        }
    }
}
```

### JSON返回值
```javascript
// 成功
{
    "code": 0,
    "msg": "success"
}

// 失败（json语法犯规）
{
    "code": 1,
    "msg": "entity.parse.failed"
}
// 失败（json内容犯规） i.e.缺了taskname，或者scheduled缺了timeperiod、from、to
{
    "code": 1,
    "msg": "JSON format error"
}
```



# 任务状态获取

| name          |                   |
|---------------|-------------------|
| host          | 127.0.0.1         |
| path          | /tasks            |
| method        | GET               |

### JSON返回值
```javascript
// 未注册
{
    "code": 0,
    "msg": "success",
    "data": {
        "pk": {
            "type": "scheduled",
            "status": 0,
            "timeperiod": []
        },
        "gift": {
            "type": "scheduled",
            "status": 0,
            "timeperiod": []
        },
        "storm": {
            "type": "scheduled",
            "status": 0,
            "timeperiod": []
        },
        "guard": {
            "type": "scheduled",
            "status": 0,
            "timeperiod": []
        },
        "livesign": {
            "type": "daily",
            "status": 0,
            "timeperiod": null
        },
        "liveheart": {
            "type": "scheduled",
            "status": 0,
            "timeperiod": []
        },
        "idolclubsign": {
            "type": "daily",
            "status": 0,
            "timeperiod": null
        },
        "mainsharevideo": {
            "type": "daily",
            "status": 0,
            "timeperiod": null
        },
        "mainwatchvideo": {
            "type": "daily",
            "status": 0,
            "timeperiod": null
        },
        "silverbox": {
            "type": "daily",
            "status": 0,
            "timeperiod": null
        },
        "doublewatch": {
            "type": "daily",
            "status": 0,
            "timeperiod": null
        }
    }
}

// 已注册并开启
{
    "code": 0,
    "msg": "success",
    "data": {
        "pk": {
            "type": "scheduled",
            "status": 1,
            "timeperiod": [{
                "from": {
                    "hours": 8,
                    "minutes": 0
                },
                "to": {
                    "hours": 0,
                    "minutes": 45
                }
            }]
        },
        "gift": {
            "type": "scheduled",
            "status": 1,
            "timeperiod": [{
                "from": {
                    "hours": 8,
                    "minutes": 0
                },
                "to": {
                    "hours": 0,
                    "minutes": 45
                }
            }]
        },
        "storm": {
            "type": "scheduled",
            "status": 1,
            "timeperiod": [{
                "from": {
                    "hours": 8,
                    "minutes": 0
                },
                "to": {
                    "hours": 0,
                    "minutes": 45
                }
            }]
        },
        "guard": {
            "type": "scheduled",
            "status": 1,
            "timeperiod": [{
                "from": {
                    "hours": 8,
                    "minutes": 0
                },
                "to": {
                    "hours": 0,
                    "minutes": 45
                }
            }]
        },
        "livesign": {
            "type": "daily",
            "status": 1,
            "timeperiod": null
        },
        "liveheart": {
            "type": "scheduled",
            "status": 1,
            "timeperiod": [{
                "from": {
                    "hours": 8,
                    "minutes": 0
                },
                "to": {
                    "hours": 0,
                    "minutes": 45
                }
            }]
        },
        "idolclubsign": {
            "type": "daily",
            "status": 1,
            "timeperiod": null
        },
        "mainsharevideo": {
            "type": "daily",
            "status": 1,
            "timeperiod": null
        },
        "mainwatchvideo": {
            "type": "daily",
            "status": 1,
            "timeperiod": null
        },
        "silverbox": {
            "type": "daily",
            "status": 1,
            "timeperiod": null
        },
        "doublewatch": {
            "type": "daily",
            "status": 1,
            "timeperiod": null
        }
    }
}
```
