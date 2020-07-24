![](images/+200.png)

[网页版](https://github.com/SJTU-Art-Center/ACLiveConsole/wiki/VOS%E7%BA%BF%E4%B8%8A%E7%9B%B4%E6%92%AD%E6%8A%80%E6%9C%AF%E6%80%BB%E7%BB%93)`的图片可能有墙。`

VOS 已经结束多日，在此做一些关于线上直播的技术总结，希望对以后的晚会有所启示。

## `+200` 相关资料

`+201` 关于 **线下晚会直播电脑** 的相关职能，请自行下载 AC Live Console 查看《直播教程5.0》（刘千禧等）。线上直播的工作由原本线下直播电脑工作发展而来，技术上具有继承性。

`+202` **小场直播岗位培训** 录像：

@视频组/部门培训资料/小场直播岗位培训\
链接：https://pan.baidu.com/s/1FbzBkqgI_Qpr_9IdpwRQ8w 
提取码：2333
里面有比较具体的说明。
```
空降指挥部：
0min-35min 分场地外滩
35min-57min 弹幕电脑
57min-67min 主屏词云
67min-78min 音频电脑与字幕机
78min-88min 导播电脑
88min-100min 设置相关
100min-110min 配置与腾讯云
110min-115min 音控台
115min-133min 瞎bb环节
```

`+203` **AC Live Console** 下载地址：

@视频组/暂时存放点/直播相关/AC Live Console \
https://github.com/SJTU-Art-Center/ACLiveConsole/releases 

`+204` **小场直播** 内部自嗨录像：

@视频组/露天歌会/录像/小场直播内部自嗨录像

`+205` **大场直播** 外滩部分录像：

@视频组/录像/外滩部分

## `+210` 摘要：整体部署图

![](images/+210.jpg)

**直播设备部署图**展示了目前 AC Live Console 的最大连接项，本原型尽可能还原了线下晚会的电脑工作职能。

以**办公室路由器**为网络交换机，所有的电脑应当以有线或无线的形式在同一 [局域网](https://github.com/SJTU-Art-Center/ACLiveConsole/wiki/08-%E5%B1%80%E5%9F%9F%E7%BD%91) 内与网络交换机相连。

*Suggestion 1 办公室的路由器接口大部分已经达到最大拔插次数，需要及时更换，可用网口数量已经不多。连接用的网线需要超过 3m，需要对网线插口水晶头的完整度进行检修。* 

需要与网络交换机直接相连的是**直播主机**，该机器应当作为 [多路推流终端](https://github.com/SJTU-Art-Center/ACLiveConsole/wiki/02-%E9%85%8D%E7%BD%AE) 与 节目编排机器（使用 OBS）。同级的为一台**监控电脑**，用于 [接入腾讯云信号](https://github.com/SJTU-Art-Center/ACLiveConsole/wiki/%E7%BB%99%E5%88%86%E5%9C%BA%E5%9C%B0%E8%B4%9F%E8%B4%A3%E4%BA%BA%E7%9C%8B%E7%9A%84%E5%86%85%E9%83%A8%E6%8E%A8%E6%B5%81%E6%8C%87%E5%8D%97#3-vlc--%E6%8C%82%E6%9C%BA%E4%B8%8E%E6%92%AD%E6%B5%81)，让导播电脑得到播流源。

下一级为各分管电脑，组成**分布式系统**。[**弹幕电脑**](https://github.com/SJTU-Art-Center/ACLiveConsole/wiki/06-07-%E7%9B%91%E8%A7%86%E5%99%A8-%E5%BC%B9%E5%B9%95#0700-%E5%BC%B9%E5%B9%95%E7%94%B5%E8%84%91) 用于 [弹幕叠化](https://github.com/SJTU-Art-Center/ACLiveConsole/wiki/06-07-%E7%9B%91%E8%A7%86%E5%99%A8-%E5%BC%B9%E5%B9%95#0765c-%E5%BC%B9%E5%B9%95%E7%94%B5%E8%84%91---%E6%88%91%E6%83%B3%E8%BE%93%E5%87%BA%E4%B8%80%E4%B8%AA%E5%90%AB%E6%9C%89%E7%BA%AF%E8%89%B2%E8%83%8C%E6%99%AF%E7%9A%84%E5%BC%B9%E5%B9%95) 与 [互动抽奖](https://github.com/SJTU-Art-Center/ACLiveConsole/wiki/06-07-%E7%9B%91%E8%A7%86%E5%99%A8-%E5%BC%B9%E5%B9%95#0767-%E5%BC%B9%E5%B9%95%E6%8A%BD%E5%A5%96)。**导播电脑**用于 [切换](https://github.com/SJTU-Art-Center/ACLiveConsole/wiki/06-07-%E7%9B%91%E8%A7%86%E5%99%A8-%E5%BC%B9%E5%B9%95#0653-%E6%89%8B%E5%8A%A8%E5%8F%A0%E5%8C%96)各机位与各叠化电脑的信号，并进行 [同屏节目制作](https://github.com/SJTU-Art-Center/ACLiveConsole/wiki/06-07-%E7%9B%91%E8%A7%86%E5%99%A8-%E5%BC%B9%E5%B9%95#0655-%E5%90%8C%E5%B1%8F%E8%BF%9E%E7%BA%BF)。**叠化电脑**用于叠化 [主屏词云](https://github.com/SJTU-Art-Center/ACLiveConsole/wiki/06-07-%E7%9B%91%E8%A7%86%E5%99%A8-%E5%BC%B9%E5%B9%95#0768-%E5%BC%B9%E5%B9%95%E8%AF%8D%E4%BA%91) 与 [音频电脑](https://github.com/SJTU-Art-Center/ACLiveConsole/wiki/09-%E9%9F%B3%E9%A2%91%E7%94%B5%E8%84%91-%E5%AD%97%E5%B9%95%E6%9C%BA#0930-%E9%9F%B3%E9%A2%91%E7%94%B5%E8%84%91) 、 [字幕机](https://github.com/SJTU-Art-Center/ACLiveConsole/wiki/09-%E9%9F%B3%E9%A2%91%E7%94%B5%E8%84%91-%E5%AD%97%E5%B9%95%E6%9C%BA#0920-%E5%AD%97%E5%B9%95%E6%9C%BA)，叠化电脑推荐[连接 Surface Dial](https://github.com/SJTU-Art-Center/ACLiveConsole/wiki/09-%E9%9F%B3%E9%A2%91%E7%94%B5%E8%84%91-%E5%AD%97%E5%B9%95%E6%9C%BA#0910-surface-dial-%E4%BA%A4%E4%BA%92)，以发挥 AC Live Console 的最大功能。

而与导播电脑在同一网络下的**信源电脑**，用于处理来自相机或音频调台的数据，并[把信号发送出去](https://github.com/SJTU-Art-Center/ACLiveConsole/wiki/08-%E5%B1%80%E5%9F%9F%E7%BD%91#0810-%E4%BF%A1%E5%8F%B7%E7%9A%84%E5%8F%91%E9%80%81%E4%B8%8E%E6%8E%A5%E6%94%B6)。无人机部分，先图传进入手机，然后可以通过信源电脑在 AC Live Console 上建立服务器，[广播到局域网中](https://github.com/SJTU-Art-Center/ACLiveConsole/wiki/08-%E5%B1%80%E5%9F%9F%E7%BD%91#0830-%E6%97%A0%E4%BA%BA%E6%9C%BA%E7%9A%84%E4%BF%A1%E5%8F%B7%E6%8E%A5%E6%94%B6)。也可以通过[腾讯云](https://github.com/SJTU-Art-Center/ACLiveConsole/wiki/08-%E5%B1%80%E5%9F%9F%E7%BD%91#0844-%E7%A7%BB%E5%8A%A8%E7%AB%AF%E7%9B%B4%E6%8E%A5%E8%85%BE%E8%AE%AF%E4%BA%91)的方式直接通过公网传输。

[分场地部分](https://github.com/SJTU-Art-Center/ACLiveConsole/wiki/%E7%BB%99%E5%88%86%E5%9C%BA%E5%9C%B0%E8%B4%9F%E8%B4%A3%E4%BA%BA%E7%9C%8B%E7%9A%84%E5%86%85%E9%83%A8%E6%8E%A8%E6%B5%81%E6%8C%87%E5%8D%97)为信源电脑处理信号，使用腾讯云传递信号，最后使用 VLC 接收信号。

*Suggestion 2 如果希望让小场直播专业化，推荐购买小型导播台，直接接入相机信号。这种小型导播台相当于多个采集卡，并且要比单买采集卡性价比高很多。[参考链接](https://www.bilibili.com/video/BV12E411N7Wp?t=456)，¥2555。AC Live Console 所推荐的方式适用于有距离的信号传输，¥0（不含流量计费）。*

## `+220` 小场直播技术测试

![](images/+211.jpg)

图中为最终版本的连接示意图。相较于原本的现场导播措施，该方案为**分离式方案**，所有的信号全部上云（办公室局域网除外）。

由于是由不同的网络环境发出信号，延迟参差不齐，需要在接收端进行[校时同步](https://github.com/SJTU-Art-Center/ACLiveConsole/wiki/08-%E5%B1%80%E5%9F%9F%E7%BD%91#0822-obs-%E6%A0%A1%E8%A1%A8)。并且由于电量有限，非有线连接设备会遭遇到**电量不足**的问题，在切换信号上需要演练，在开始前需要尽可能多地准备信源链接。

*Suggestion 3 所有的直播措施应当与电视台标准相同：午夜放送检修，当日全天调试设备，尽早进行技术彩排。准备时间应当留有 4 个小时以上。*

### `+221` 音频

该次小场直播，由于**供电过晚**，下午3时音控台上电（预定于6时30分开场），导致同步工作不能按时进行，并且音控师傅所用的调音台与wkb宿舍里的相同，但是懂的却没有wkb多，这位调音师傅一直在尝试使用该调音台输出数字音频信号，去办公室拿6.5mm-3.5mm线无济于事。最后由wkb证实，不是电脑端3.5mm接口不具有IN的功能，而是这个调音台不具备输出数字音频信号功能。wkb当日正在考试，不能按时到达现场调试音频。

原本想启用带有卡农口的老采集卡获得音频信号，在wkb的建议下，就使用了办公室的老古董小调音台**百灵达**通过**交互USB数据接口**（Interactive-USB 这个线找到费老大劲了，方口转USB 2.0）转接才有数字音频信号，但是调音师一直没有弄好这个新的调音台，音频输出电脑端开场前音频信号一直没有调试成功，最后wkb到场后事情才得以解决，只可惜在办公室监听音质一直有爆音，这一轨由于没有进行同步没有被采用。

关于音频电脑的接入，调音师傅解释为为了*节约开支*，音频为单声道输出至音响，而音频电脑的音频输出为立体声输出，导致输出的音频只有单一声道。这一方案开始还是遭到了调音师傅的狡辩，说为音频文件问题，让我们全部改为单声道输出音频文件（这是扯淡），最后在zzw的劝导下砍掉了一个话筒，才得以双声道输出。

*Suggestion 4 熟悉调音台的接口配置，不懂就问，多尝试，多思考，不能完全相信调音师傅的鬼话。小调音台可以修一修（LINE 4损坏），以后说不定就用上了，便捷的小调音台一个手拿着骑着车就拿过去了。*

### `+222` 视频



## 数据统计

小场 B 站人气值 <1000