# Mailbox
- [续期卡礼物箱](#续期卡礼物箱列表)
- [续期卡领取](#续期卡领取)

## 续期卡礼物箱列表
[Top](#Mailbox)

### Request
| key           | value                                                                 |
|---------------|-----------------------------------------------------------------------|
| url           | http://api.live.bilibili.com/xlive/web-room/v1/propMailbox/list       |
| host          | api.live.bilibili.com                                                 |
| path          | /xlive/web-room/v1/propMailbox/list                                   |
| method        | GET                                                                   |


### Params
| key           | value |
|---------------|-------|
| page          | 1     |
| page_size     | 50    |


### JSON Response
```javascript
{
    "code": 0,
    "message": "0",
    "ttl": 1,
    "data": {
        "list": [

        ],
        "page": {
            "page": 1,
            "page_size": 10,
            "total_page": 0,
            "total_count": 0
        },
        "red_notice": 0
    }
}
```


## 续期卡领取
[Top](#Mailbox)

### Request
| key           | value                                                                 |
|---------------|-----------------------------------------------------------------------|
| url           | http://api.live.bilibili.com/xlive/web-room/v1/propMailbox/use        |
| host          | api.live.bilibili.com                                                 |
| path          | /xlive/web-room/v1/propMailbox/use                                    |
| method        | GET                                                                   |


### Params
| key           | value     |
|---------------|-----------|
| mail_id       | 682459    |


### JSON Response
```javascript
{
    "code": 0,
    "message": "0",
    "ttl": 1,
    "data": {}
}
```