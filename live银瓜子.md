# 目录
- [宝箱状态](#宝箱状态)

## 宝箱状态

Method: **GET**  
<http://api.live.bilibili.com/lottery/v1/SilverBox/getCurrentTask>

### 返回值
```json
{
    "code": 0,
    "msg": "",
    "message": "",
    "data": {
        "minute": 3,
        "silver": 30,
        "time_start": 1576512807,
        "time_end": 1576512987,
        "times": 1,
        "max_times": 3
    }
}
```


## 银瓜子领取

Method: **GET**  
<https://api.live.bilibili.com/lottery/v1/SilverBox/getAward>

| key           | value |
|---------------|--|
| access_key	|  |
| actionKey	| appkey |
| appkey	| 1d8b6e7d45233436 |
| build		| 5511400 |
| channel	| bili |
| device	| android |
| mobi_app	| android |
| platform	| android |
| statistics	|  |
| time_end	|  |
| time_start	|  |
| ts		|  |
| sign		|  |

```json
{
	"code": 0,
	"msg": "ok",
	"message": "ok",
	"data": {
		"silver": "1784648",
		"awardSilver": 80,
		"isEnd": 0
	}
}
```