# 目录
- [抽奖参与](#小电视参与)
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



## 模仿直播间历史记录

Method: **POST**  
<https://api.live.bilibili.com/room/v1/Room/room_entry_action>

|    name     |           ps          |
|-------------|-----------------------|
|   room_id   |         房间号         |
|  platform   |         平台           |
|   visit_id  |                        |
|    csrf     |         cookie之一     |
| csrf_token  |         cookie之一     |


