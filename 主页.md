# bilibili-live-monitor-js
## 启发
今年9月之前没怎么碰过Python和JavaScript，也未了解过WebSocket和TCP连接，更没想过舰长和抽奖监听是切实可行的...   
长话短说吧 所有灵感源自[Dawnnnnnn大佬](https://github.com/Dawnnnnnn)的[bilibili-live-tools](https://github.com/Dawnnnnnn/bilibili-live-tools)，当时看了好几天才只看懂建立连接的部分，但也足够了   
后来看到Issues有大佬提到自建服务器，想了下可行性就开始写了，用的是Python（毕竟大佬用的也是2333）   

## 瓶颈
起先用的[Python版](https://github.com/Billyzou0741326/bilibili-live-raffle-monitor)，本以为TCP连接是最省资源的实现方式，所以看到1000连接就占200Mb的时候愣了好久...   
没办法服务器只有400Mb的内存，一开程序，只剩不到60M的内存了，很好很强大   
再后来收到几位大佬的反馈 感觉Python实现的监听实在没法用下去了（我实力不济QaQ）于是这个项目...  

## 方案
目前的情况是JavaScript的连接比较稳定，至少相对Python吧，所以就先这样了    
因为内存占用的着实少，所以我又在想能不能往数据库储存抽奖信息了emmm...  
再往后考虑通过网页形式管理db 当然了这个有点远了

## 功能
监听舰长/提督/总督上舰消息并进行播报   
监听所有分区高能并进行播报   
向0.0.0.0（内网）的8999端口放送舰长和高能信息，另一个[项目](https://github.com/Billyzou0741326/bilibili-raffle)有相应的自动抽奖

## 趋向
想构建以网页形式实时推送高能/舰长信息的UI，但无奈不会Html/CSS（专业是Computer Science而我目前的级别是完全不触及网络的） 所以再过个十年八年的吧   
各种课程也是相当忙的 估计寒假前是没什么时间了