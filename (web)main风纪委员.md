# 目录
- [获取案件](#获取案件)
- [案件详情](#案件详情)
- [审批](#审批)


# 获取案件
[Top](#目录)

| name          | ps                                                        |
|---------------|-----------------------------------------------------------|
| url           | <https://api.bilibili.com/x/credit/jury/caseObtain>       |
| host          | api.bilibili.com                                          |
| path          | /x/credit/jury/caseObtain                                 |
| method        | POST                                                      |
| Content-Type  | application/x-www-form-urlencoded                         |


| key           |
|---------------|
| jsonp         |
| csrf          |

### JSON返回
```javascript
{
    "code": 0,
    "message": "0",
    "ttl": 1,
    "data": {
        "id": 713397
    }
}
```

# 案件详情
[Top](#目录)

| name          | ps                                                        |
|---------------|-----------------------------------------------------------|
| url           | <https://api.bilibili.com/x/credit/jury/juryCase>         |
| host          | api.bilibili.com                                          |
| path          | /x/credit/jury/juryCase                                   |
| method        | GET                                                       |

| key           |
|---------------|
| jsonp         |
| cid           |


### JSON返回
```javascript
{
    "code": 0,
    "message": "0",
    "ttl": 1,
    "data": {
        "id": 713397,
        "mid": 13232640,
        "status": 1,
        "statusTitle": "封禁7天",
        "originType": 1,
        "reasonType": 9,
        "originContent": "一个小白你不就懵了吗",
        "punishResult": 2,
        "punishTitle": "在评论中发布引战言论",
        "judgeType": 0,
        "originUrl": "https://www.bilibili.com/video/av78610012/#reply2196452692",
        "blockedDays": 7,
        "putTotal": 205,
        "voteRule": 154,
        "voteBreak": 42,
        "voteDelete": 221,
        "startTime": 1577320515,
        "endTime": 1577406915,
        "ctime": 1577316278,
        "mtime": 1577323621,
        "originTitle": "【阴阳师】双鬼吞暴力斗技，猛男看了都落泪",
        "relationId": "2196452692-1-78610012",
        "face": "http://i2.hdslb.com/bfs/face/63720eb10e5b3d9fe9e2d429ab9619d125ae277f.jpg",
        "uname": "大萌神的死忠",
        "vote": 2,
        "case_type": 0
    }
}
```


# 审批
[Top](#目录)

| name          | ps                                                        |
|---------------|-----------------------------------------------------------|
| url           | <https://api.bilibili.com/x/credit/jury/vode>             |
| host          | api.bilibili.com                                          |
| path          | /x/credit/jury/vote                                       |
| method        | POST                                                      |
| Content-Type  | application/x-www-form-urlencoded                         |


url     https://api.bilibili.com/x/credit/jury/vote

host    api.bilibili.com

method  POST

| key           |                                       |
|---------------|---------------------------------------|
| jsonp         | jsonp                                 |
| cid           |                                       |
| vote          | 1=建议封禁; 2=否决; 4=建议删除        |
| content       |                                       |
| likes         |                                       |
| hates         |                                       |
| attr          |                                       |
| csrf          |                                       |


