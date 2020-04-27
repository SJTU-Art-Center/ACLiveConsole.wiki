# AC Live Console 快速入门手册
![](images/ACLiveConsoleLogo.png)

欢迎使用 AC Live Console! 这篇软件入门将阐述该软件的基本工作流程。

## 如何获取发布版
前往 https://github.com/LogCreative/ACLiveConsole/releases 获得最新的发布版本。

> 如果 GitHub 下载太慢，可以使用百度网盘的链接下载。

-------
## `0000` 概述

整个网络直播过程大致分为（如果一切顺利的话）

```
01设备接入-->02配置平台-->03测试连接-->04开始直播-->05结束直播
```

>请在直播开始前一天（甚至更早）开始准备。

弹幕电脑的流程大致分为

```
0765设备接入-->0710获取直播间地址-->0750设置弹幕样式-->测试设备（色键效果）
```

本部分详情请见 [06 07 监视器 弹幕](https://github.com/SJTU-Art-Center/ACLiveConsole/wiki/06-07-%E7%9B%91%E8%A7%86%E5%99%A8-%E5%BC%B9%E5%B9%95)。

> 请向舞美商确认相关设备的功能情况：有无色键功能，还是直接悬浮在直播屏上。

局域网建立直播网络的大致流程为

```
局域网建立（路由器架设）-->0810 信号的发送与接收-->0750设置场景样式-->OBS窗口信号捕获-->测试导播功能
```

在了解上一部分内容的基础上，请进入 [`0800` 局域网](https://github.com/SJTU-Art-Center/ACLiveConsole/wiki/08-%E5%B1%80%E5%9F%9F%E7%BD%91)。

> 确认网络情况，相关机构：网络信息中心、公网域名审核单位。

## `0110` 设备接入

根据《直播教程》（在本软件中的教程选项卡中查看），目前的设备接入方式大致如下图所示：

![0110 基本设备接入](images/0110.png)

从 `导播台` 输出 HDMI 信号连接到 `采集卡` 的 HDMI IN 端，再通过 micro-USB 端口输出采集信号源至连上网的 `直播电脑` 。连网这一步需要使用百米网线，对于已知的地方可以采用《直播教程》给出的网口设置联网，对于新的地方，需要向网络信息中心申请网口进行使用。使用 WIFI 路由器需要自行部署。

`直播电脑` 上装入 `OBS` 和 `AC Live Console` 软件，即可进行下一步的操作。

## `0210` 配置推流平台

打开 `AC Live Console` ，输入密码后，进入 `配置` 选项卡，然后从推流平台处选择一个平台，在右端输入相应信息：

![0211 +1流](images/0211.gif)

|类型|说明|示例|
|----|----|----|
|推流地址|直播平台提供的 rtmp 地址|`rtmp://js.live-send.acg.tv/live-js/`|
|推流密钥|直播平台提供的 rtmp 密钥|`?streamname=live_000&key=000`|
|推流代码|由前二者产生的 push 代码|（自动生成或手动定义）|
|流名称|自己给这个流起个名|`我的B站`|
|<s>播流地址</s>|该流的播放地址（可不填）|`https://XXXXXXXX.m3u8`|

点击 `+1流` 就可以添加平台，这样对所有平台录入完成后点击`转换`，之后再点击`写入`即可。

![0212 转换并写入](images/0212.gif)

## `0310` 测试连接

进入`测试`选项卡，点击`开始测试`。如果没有报错，就说明一切正常。

![](images/0311.gif)

## `0410` OBS与推流

打开`OBS`，场景设置见《直播教程》，其中对于推流地址需要更改为：`rtmp://127.0.0.1:1935/live`。

然后进入`AC Live Console`的`推流`选项卡，点击`开始推流`。点击`启动监视`，然后通过点击其中一个箭头按钮选择监视器，在`监视源`中选择`本地推流`，如果图像完整流畅，就说明服务器正在工作，这时候可以查看相关推流平台的直播地址，如果一切正常，推流就完全正常。

![](images/0412.gif)

## `0510` 关闭直播

当你需要关闭直播时，先点击`AC Live Console`的`关闭推流`按钮，然后在`OBS`里点击`停止推流`。

![](images/0511.gif)

## `0520` 定时关闭直播

如果当时不方便关闭直播的话，可以在`推流`选项卡的时钟Clock按钮下面输入分钟数，点击`时钟`按钮就可以让推流直播在这些分钟后自动结束。

![](images/0521.gif)

## `0530` 取消定时关闭直播

设置完`0520`定时关闭后，如果想要取消定时关闭直播，就再次点击`时钟`按钮以取消定时关闭直播。

![](images/0531.gif)

----

如果出现了其他情况，请点击右侧➡的其他页面进一步了解。

Copyright © 2019 - 2020 Art Center, All Rights Reserved under `GNU General Public License v3.0`.

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the GNU General Public License for more details.

You should have received a copy of the GNU General Public License along with this program.  If not, see <https://www.gnu.org/licenses/>.