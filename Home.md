# AC Live Console 快速入门手册
![](http://b398.photo.store.qq.com/psb?/d6de90af-8926-4d96-86b7-ebb2010a716a/ellcuI5XtwnjQYwF5bDGS4sOprRv749o*daw60Wh2xs!/b/dI4BAAAAAAAA&bo=DwOMAQAAAAARB7E!&rf=viewer_4)

欢迎使用 AC Live Console! 这篇软件入门将阐述该软件的基本工作流程。

-------

## `0110` 设备接入

根据《直播教程》（在本软件中的教程选项卡中查看），目前的设备接入方式大致如下图所示：

![0110 基本设备接入](http://b398.photo.store.qq.com/psb?/d6de90af-8926-4d96-86b7-ebb2010a716a/ellcuI5XtwnjQYwF5bDGS4sOprRv749o*daw60Wh2xs!/b/dI4BAAAAAAAA&bo=DwOMAQAAAAARB7E!&rf=viewer_4)

从 `导播台` 输出 HDMI 信号连接到 `采集卡` 的 HDMI IN 端，再通过 micro-USB 端口输出采集信号源至连上网的 `直播电脑` 。连网这一步需要使用百米网线，对于已知的地方可以采用《直播教程》给出的网口设置联网，对于新的地方，需要向网络信息中心申请网口进行使用。使用 WIFI 路由器需要自行部署。

`直播电脑` 上装入 `OBS` 和 `AC Live Console` 软件，即可进行下一步的操作。

## `0210` 配置推流平台

打开 `AC Live Console` ，输入密码后，进入 `配置` 选项卡，然后从推流平台处选择一个平台，在右端输入相应信息：

![0211 +1流](https://raw.githubusercontent.com/wiki/LogCreative/ACLiveConsole/images/0211.gif)

|类型|说明|示例|
|----|----|----|
|推流地址|直播平台提供的 rtmp 地址|`rtmp://js.live-send.acg.tv/live-js/`|
|推流密钥|直播平台提供的 rtmp 密钥|`?streamname=live_000&key=000`|
|推流代码|由前二者产生的 push 代码|（自动生成或手动定义）|
|流名称|自己给这个流起个名|`我的B站`|
|播流地址|该流的播放地址（可不填）|`https://XXXXXXXX.m3u8`|

点击 `+1流` 就可以添加平台，这样对所有平台录入完成后点击`转换`，之后再点击`写入`即可。

![0212 转换并写入](https://raw.githubusercontent.com/wiki/LogCreative/ACLiveConsole/images/0212.gif)

