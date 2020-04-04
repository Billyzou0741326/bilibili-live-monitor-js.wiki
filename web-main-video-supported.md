# 目录

* [投币状态](#投币状态)
* [点赞状态](#点赞状态)
* [收藏状态](#收藏状态)


# 投币状态

[Top](#目录)


| name      | value                                                                             |
|-----------|-----------------------------------------------------------------------------------|
| url       | <http://api.bilibili.com/x/web-interface/archive/coins>                           |
| host      | api.bilibili.com                                                                  |
| path      | /x/web-interface/archive/coins                                                    |
| method    | GET                                                                               |


| param key     | description               |
|---------------|---------------------------|
| bvid          | 视频id                    |


### JSON返回值
```javascript
{
    "code": 0,
    "message": "0",
    "ttl": 1,
    "data": {
        "multiply": 2   // 投过数量
    }
}
```


# 点赞状态

[Top](#目录)


| name      | value                                                                             |
|-----------|-----------------------------------------------------------------------------------|
| url       | <http://api.bilibili.com/x/web-interface/archive/has/like>                        |
| host      | api.bilibili.com                                                                  |
| path      | /x/web-interface/archive/has/like                                                 |
| method    | GET                                                                               |


| param key     | description               |
|---------------|---------------------------|
| aid           | 视频aid                   |


### JSON返回值
```javascript
{
    "code": 0,
    "message": "0",
    "ttl": 1,
    "data": 1       // 1点赞, 2未赞
}
```

# 收藏状态

[Top](#目录)


| name      | value                                                                             |
|-----------|-----------------------------------------------------------------------------------|
| url       | <https://api.bilibili.com/x/v2/fav/video/favoured>                                |
| host      | api.bilibili.com                                                                  |
| path      | /x/v2/fav/video/favoured                                                          |
| method    | GET                                                                               |


| param key     | description               |
|---------------|---------------------------|
| aid           | 视频aid                   |


### JSON返回值
```javascript
{
    "code": 0,
    "message": "0",
    "ttl": 1,
    "data": {
        "count": 1,
        "favoured": true        // true收藏, false未收藏
    }
}
```
