## 小电视参与 (POST)
## 舰长参与
## pk参与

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



## 模仿直播间历史记录 (POST)

<https://api.live.bilibili.com/room/v1/Room/room_entry_action>

|    name     |           ps          |
|-------------|-----------------------|
|   room_id   |         房间号         |
|  platform   |         平台           |
|   visit_id  |                        |
|    csrf     |         cookie之一     |
| csrf_token  |         cookie之一     |


## 直播签到 (GET)

<https://api.live.bilibili.com/sign/doSign>


## 心跳 (POST)

<https://api.live.bilibili.com/User/userOnlineHeart>

|    name     |           ps          |
|-------------|-----------------------|
|   visit_id  |                        |
|    csrf     |         cookie之一     |
| csrf_token  |         cookie之一     |

## 辣条包 (GET)

<https://api.live.bilibili.com/xlive/web-room/v1/gift/bag_list>

|    name    |         ps          |
|------------|---------------------|
|     t      |        时间值        |
|  room_id   |        房间号        |


## 双端 (POST)

<http://api.live.bilibili.com/activity/v1/task/receive_award>

|    name    |         ps          |
|------------|---------------------|
|   task_id  |  doubly_watch_task  |
|    csrf    |                     |
| csrf_token |                     |


## 绘马 (GET)

<http://api.live.bilibili.com/lottery/v1/Ema/index>

