# 目录

* [视频cid](#主站视频详情)


# 主站视频详情
[Top](#目录)

### Request

| name      | value                                                                             |
|-----------|-----------------------------------------------------------------------------------|
| url       | <https://api.bilibili.com/x/player/pagelist>                                      |
| host      | api.live.bilibili.com                                                             |
| path      | /x/player/pagelist                                                                |
| method    | GET                                                                               |

### Params

| name          | ps            |
|---------------|---------------|
| aid/bvid      | 视频aid/bvid  |

### JSON Response

```javascript
{
    "code": 0,
    "message": "0",
    "ttl": 1,
    "data": [
        {
            "cid": 135696634,
            "page": 1,
            "from": "vupload",
            "part": "【またね。】谢拉毕业直播＋哭个锤子【Overidea学院】",
            "duration": 12490,
            "vid": "",
            "weblink": "",
            "dimension": {
                "width": 1920,
                "height": 1080,
                "rotate": 0
            }
        }
    ]
}
```
