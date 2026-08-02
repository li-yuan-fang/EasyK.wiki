# 1 快速开始

## 1.1 快速部署

**⚠️在开始之前需要准备好一个可联网的可靠局域网环境，比如让运行EasyK的计算机连上你家的或者KTV的WiFi（插网线也可以）⚠️**

首先运行EasyK.exe，正常启动界面如下。

![启动界面](https://github.com/li-yuan-fang/EasyK/blob/1.1.4/docs/assets/1-1.png)

> 默认HTTP服务器端口为```8086```
> 
> 如服务器端口被占用，默认会自动尝试解决占用问题
> 
> 若无法自动解决，可手动修改配置文件或使用```port```指令（[port指令说明](#321-port)）
> 
> 可参考[配置文件修改指南](#4-配置文件)



将播放器窗口拖拽到需要展开的屏幕上，点击```部署```按钮即可。

> 推荐使用多屏扩展模式
> 
> 可以将播放器放置在HDMI外屏（如KTV的设备）上，本机主屏幕可以做其他用途
> 
> 从1.1.2版本开始，支持自动部署功能，如果在固定场景下（比如家里）使用，推荐使用自动部署功能（[restore指令说明](#325-restore)）。

![多屏扩展模式](https://github.com/li-yuan-fang/EasyK/blob/1.1.4/docs/assets/1-3.png)



**⚠️注意⚠️**

> 点歌网站是部署在局域网的，在点歌之前请确认所使用的点歌设备(比如手机)，和运行EasyK的计算机连接到同一局域网。
> 
> 如果运行EasyK的计算机重新连接了网络，可能会需要刷新一下二维码，打开二维码再关闭即可。



**打开/关闭点歌二维码可以使用```qr```指令（[qr指令说明](#326-qr)）或在点歌界面操作**

> 从1.1.0版本开始，默认部署时立刻打开二维码（可以在[配置文件](#4-配置文件)中关闭）
> 
> 从1.1.1版本开始，支持在点歌界面直接开关二维码
> 
> 从1.1.2版本开始，二维码可以任意拖拽移动位置
> 
> 推荐使用 Chrome 打开
> 
> 当然想偷懒可以直接用微信，只是读取不了剪贴板
> 
> 另外，已知小米浏览器上传视频速度特别慢

## 1.2 点歌方式

![点歌方式](https://github.com/li-yuan-fang/EasyK/blob/1.1.4/docs/assets/1-2.png)

**支持以上三种点歌方式**

**歌名可以随便填，只是给人看的，不影响功能，但不推荐留空**

- 上传视频：可以随便上传手机视频

> 将视频上传到缓存目录（默认为```temp```目录）下，并本地播放

- bilibili：填BV号点歌，不需要手机上传任何内容

> 推荐先使用```bili```指令登录B站账号

- 投屏：DLNA投屏方式，和纯K的一样

> 已测试bilibili、投屏大师、网易云、QQ音乐、酷狗可以正常投屏

**关于DLNA音乐模式的说明**

当投屏的流媒体资源为纯音频流时，会自动开启DLNA音乐模式，即启用内置网页音乐播放器作为图像资源。

默认会缓存DLNA音乐模式下的资源，即在已唱列表里重新点歌时，无需重新用手机投屏，会直接使用上一次拉取的资源播放。

## 1.3 点歌界面使用说明

![点歌界面](https://github.com/li-yuan-fang/EasyK/blob/1.1.4/docs/assets/1-4.png)

![控制面板](https://github.com/li-yuan-fang/EasyK/blob/1.1.4/docs/assets/1-5.png)

### 1.3.1 实时伴奏功能

实时伴奏功能是通过实时算法进行人声去除实现的，对于计算机性能有一定的要求。

> CPU-Z多核分数低于600分的计算机不推荐开启```实时伴奏```功能。

### 1.3.2 歌词选项功能

控制面板上的歌词选项的功能，如```显示假名```、```歌词偏移```等是只在DLNA音乐模式下生效的。

#### 1.3.2.1 双层歌词

![歌词效果对比](https://github.com/li-yuan-fang/EasyK/blob/1.1.4/docs/assets/1-6.png)

默认显示单层歌词，像音乐播放器那样。

不过日语歌似乎更适合双层歌词。

#### 1.3.2.2 显示假名

仅对有提供假名注音的日语歌生效。

#### 1.3.2.3 显示翻译

仅对外语歌生效。

#### 1.3.2.4 显示罗马音

可对有罗马音注音的日语歌及其他有拼音注音的歌生效。

实测大部分粤语歌也支持。

#### 1.3.2.5 歌词延迟

歌词延迟功能可以让歌词提前/延后通过显示。

![歌词偏移](https://github.com/li-yuan-fang/EasyK/blob/1.1.4/docs/assets/1-7.png)

**点击红框位置可以直接输入偏移的数值**

> 正数为提前 负数为延迟

#### 1.3.2.6 歌词对比度

当看不清歌词的时候可以尝试调节对比度。

其操作逻辑类似歌词延迟功能。

### 1.3.3 显示二维码

**⚠️如果显示不了二维码，可能是网络环境较为复杂，无法自动查找对应的网卡，可通过[qr指令](#326-qr)指定正确的网卡，下次再显示二维码会自动记住⚠️**

自1.1.1版本开始允许在控制面板开关点歌二维码，如果你不希望用户能够随便开关二维码，可在[配置文件](#4-配置文件)中更改。

自1.1.2版本开始，可以通过鼠标拖拽移动二维码，可以解决某些KTV屏幕边界吃二维码的问题。

自1.1.4版本开始，可以将鼠标放在二维码窗口上方，按住Ctrl键并同时使用鼠标滚轮缩放二维码窗口尺寸。

### 1.3.4 公平模式

在公平模式下，每个人都有均等的机会轮麦。

例如，当已点列表中有某用户点了很多歌，但后来的用户没有点歌或点歌数量很少，那么在后来的用户点歌时，会自动插队以保证每一轮次（所有人各唱1首歌为1轮次）中所有人轮麦机会均等。

**⚠️当不平衡的随机排序功能被以任意形式触发时，公平模式自动中止⚠️**

> 如果你不希望用户可以直接在控制面板中开关公平模式，可在[配置文件](#4-配置文件)中更改。

### 1.3.5 用户凭据

用户凭据是指```用户名```和```授权码```，主要用于确认用户对点歌系统的访问权限。

> 具体鉴权机制可参考[下一节](#211-基本机制)。

**```用户名```建议每个设备采用不同的用户名。**

> ```用户名```对上传视频点歌功能影响较大，请尽量保证一设备一用户名。
> 
> 但是最少每个人的用户名不一样，否则上传视频可能失败。

### 1.3.6 随机排序

随机排序分为平衡随机和非平衡随机两种，默认采用平衡随机算法，即在保证轮麦机会均等的情况下执行随机算法。

> 如果你希望采用完全随机算法（非平衡随机），可在[配置文件](#4-配置文件)中更改。

## 1.4 一些常见问题

### 1.4.1 首次使用时出现黑屏/白屏

EasyK内置浏览器为CefSharp，计算机开机后首次运行CefSharp时需要加载，所以会有一段时间的黑屏/白屏，暂时无法解决。

### 1.4.2 bilibili有时候无法自动播放

**自1.1.0版本起，该问题仅会在Win7特供版上出现**

由于Chromium框架策略阻止自动播放，故需要模拟点击才能实现自动播放视频。

有时候模拟点击可能失败，需要手动播放。

# 2 进阶内容

## 2.1 鉴权机制

### 2.1.1 基本机制

由于EasyK是设计用在局域网环境下的，所以仅使用简单的Cookie进行授权。

简单来说，就是服务器在收到HTTP请求时，只检查Cookie中名为```key```的项是否与设置```授权码```吻合。

> 当然，如果授权码设置为空，则不检查权限

```授权码```可以通过```pass```指令（[pass指令说明](#322-pass)）或者修改[配置文件](#4-配置文件)来设置。

### 2.1.2 投屏权限

考虑到可能存在的误投屏导致切歌的情况，所以当前播放的[点歌方式](#12-点歌方式)如果不是```投屏```的话，则忽略投屏请求。

> 从v1.0.3版本开始不再使用```403 Forbidden```直接拒绝请求
> 
> 解决了QQ音乐和酷狗音乐强行拒绝投屏导致直接不认设备的问题



当处于```严格模式```时，只有点歌人可以在轮到自己的歌的时候投屏。

投屏权限默认为```严格模式```，可以通过使用```strict```指令（[strict指令说明](#327-strict)）或修改[配置文件](#4-配置文件)来设置。

从实际使用情况来看，推荐使用```严格模式```，以避免多台设备抢占播放控制权的情况发生。

> **⚠️开启严格模式时请不要随意重连WiFi，严格模式通过点歌时的IP地址来识别点歌人，如重连WiFi导致IP改变，则无法投屏。**

## 2.2 实时伴奏

### 2.2.1 计算模式

实时伴奏提供了```傅里叶变换时频分析法``` **(默认)** 和 ```中置声道快速削除``` 两种实现。

> 当伴奏延迟比较明显时可以在配置文件中禁用```use_fourier_transform```以采用```中置声道快速削除```。

实时伴奏在技术上依赖于```音频托管```功能，所以当启用```实时伴奏```时将自动开启```音频托管```功能。

> 当然音频托管必然会带来延迟，当延迟比较明显时建议在配置文件中关闭```dummy_audio```和```allow_accompaniment```以禁用音频托管。

### 2.2.2 削弱参数

```accompaniment_reduction_factor```是人声削弱参数，用于削弱或增强对于疑似人声信号的削除强度。

### 2.2.3 音量增益参数

目前实时伴奏功能对整体音量的削弱比较明显，所以：

自1.1.3版本开始，增加伴奏音量增益功能，具体增益数值可在[配置文件](#4-配置文件)中更改。

自1.1.4版本开始，增加傅里叶变换时频分析法下的响度增益功能，具体增益数值可在[配置文件](#4-配置文件)中更改。

```accompaniment_volume_gain```是伴奏音量增益参数，用于在实时伴奏模式下提高总音量，其单位为音量百分数。

> 叠加伴奏音量增益后的总音量不受100%的限制。
> 
> 例如，当伴奏增益为0.1，面板音量为100%时，实际音量可达到110%。
> 
> 音量增益无论使用哪个模式生成伴奏都可以使用。

```fourier_magnitude_gain```是傅里叶变换时频分析法下的响度增益参数，只在启用傅里叶变换时频分析法时生效。

> 一般来说傅里叶响度增益使用默认的0.01即可。

一般而言，在傅里叶变换模式下，```fourier_magnitude_gain=0.02```、```accompaniment_volume_gain=0.0```就够用了。

但考虑到某些歌曲可能削弱比较严重，保守起见，默认参数的增益仍然以音量增益为主导。

可以根据实际使用情况来调节增益参数。

# 3 命令行

## 3.1 指令一览

```textile
help - 帮助

#系统指令
bili - 登录bilibili
block [ID] - 锁定顶歌
clean [all] - 清理缓存
dlna [名称] - 获取/设置DLNA设备名称
exit [save] - 退出(填写save则保存点歌记录)
fair [true/false] - 查看/开关公平模式
pass [授权码] - 设置/清除授权码
plugin <插件ID> [参数..] - 运行插件指令
port [端口] - 显示/设置HTTP服务器端口
pull - 重新拉取歌词信息(仅限DLNA音乐模式)
qr [auto/list/hide/网卡GUID/网卡MAC] [inside/outside] - 显示/隐藏点歌二维码
reset [now] - 点歌系统复位
restore [info/save/clear] - 自动部署
strict [true/false] - 设置投屏权限是否严格

#点歌指令
book <歌名> <bili/local/dlna> [内容] - 点歌
list - 列出已点歌曲
outdated - 列出已唱歌曲
pause - 暂停
push - 切歌
random [balanced/common] - 随机排序已点歌曲(如不指定算法则按默认配置处理)
remove <ID> - 删除
reorder <ID> - 重新点歌
replay - 重唱当前歌曲
seek <-/+/具体秒数>  - 快进/快退(暂时不支持bilibili)
top <ID> - 顶歌
```

**格式约定    <>表示必填    \[]表示选填**

**如果参数中包含有空格，请使用""将参数包含在内。**

## 3.2 系统指令

### 3.2.1 port

```port [端口]```

若填写```端口```，则更新HTTP服务器端口并重启HTTP服务器。

若不填写```端口```，则显示当前HTTP服务器端口号。

### 3.2.2 pass

```pass [授权码]```

若填写```授权码```，则更新授权码。

若不填写```授权码```，则清除授权码（即切换到无需授权的状态）。

### 3.2.3 bili

```bili```

打开bilIbili登录界面。

**对于Win7特供版：登录后会需要将播放器复位，所以建议在开始点歌前登录，推荐选择```公共网络环境```登录**

### 3.2.4 clean

```clean [all]```

若填写```all```，则无差别清除所有缓存。 **（不推荐）**

若不填写，则只清理缓存目录下不会用到的文件。

### 3.2.5 restore

```restore [info/save/clear]```

若填写`save`保存自动部署配置，下次打开程序时会自动部署到指定的屏幕。

若填写`clear`则关闭自动部署功能。

若填写`info`或不填写任何内容，则自动打印自动部署信息。

### 3.2.6 qr

```qr [auto/list/hide/网卡GUID/网卡MAC] [inside/outside]```

**自1.1.1版本开始，增加二维码设置记忆功能。**

> 即当无法自动识别网卡时，自动使用上一次手动指定的网卡来生成二维码。



#### 第一栏为主要网卡识别方式

由于是在局域网环境下运行，所以需要一个能够被用户访问到的局域网IP地址。

> 即必须指定一个固定的网卡接收用户请求。

如果只有一个物理网卡在上网，一般都能自动识别。

| 主要网卡识别方式 | 含义            | 示例                                     |
|:--------:|:-------------:|:--------------------------------------:|
| auto     | 自动识别          |                                        |
| list     | 打印网卡列表        |                                        |
| hide     | 隐藏二维码         |                                        |
| 网卡GUID   | （网卡的GUID是唯一的） | {7071D863-433D-4E95-B70E-09E5354AE8ED} |
| 网卡MAC    | （网卡的MAC不一定唯一） | 38\:7A\:0E\:00\:00\:00                 |



#### 第二栏为操作对象

- ```inside```表示播放器窗口内置二维码（默认选项）

- ```outside```表示单独窗口的二维码

当```inside```的条件不满足（如播放器未部署）时，会自动转换为```outside```模式。

![inside模式](https://github.com/li-yuan-fang/EasyK/blob/1.1.4/docs/assets/3-1.png)

![outside模式](https://github.com/li-yuan-fang/EasyK/blob/1.1.4/docs/assets/3-2.png)

### 3.2.7 strict

```strict [true/false]```

设置[投屏权限](#212-投屏权限)是否为```严格模式```。

若不填写```true/false```，则显示当前投屏权限。

若填写，则更新投屏权限。

### 3.2.8 plugin

```plugin <插件ID> [参数..]```

具体用途取决于插件。

### 3.2.9 pull

```pull```

指令仅在DLNA音乐模式下生效。

使内置音乐播放器重新拉取音乐信息。

一般用于控制台更新歌词配置后重新拉取歌词。

### 3.2.10 reset

```reset [now]```

复位点歌系统，即停止播放（但不会清除点歌列表）并将播放器窗体恢复至启动时状态。

若填写```now```，则立即复位。

若不填写，则等待当前正在播放的歌曲播放完毕再复位。

### 3.2.11 exit

```exit [save]```

退出点歌系统。

若填写```save```，则保存当前点歌记录，下次启动自动重新加载点歌记录。

> 适合在生产环境下需要重启的情况使用。

### 3.2.12 fair

```fair [true/false]```

查看/设置当前状态是否为```公平模式```。

若不填写```true/false```，则显示当前```公平模式```状态。

若填写```true/false```，则更新```公平模式```状态。

### 3.2.13 block

```block [ID]```

锁定/解锁某首歌的置顶。即将某首歌锁定到第一首的位置，在播放结束之前不允许顶歌/切歌。

> 考虑到某些时候可能需要在结束时放结算曲，所以从1.1.4版本开始增加此功能。

若填写```ID```，则将指定ID的歌曲在已点列表中置顶。

> 歌曲ID可以通过[list指令](#331-list)获得。

若不填写```ID```，则自动推测用户意图。优先级为：解除置顶（如果有） > 锁定第一首歌 > 锁定当前播放歌曲。

### 3.2.14 dlna

```dlna [名称]```

查看或设置DLNA设备名称。

> 即你在投屏软件中看到的EasyK的设备名称。

若不填写```名称```，则显示当前DLNA设备名称。

若填写```名称```，则更新DLNA设备名称。

**⚠️更新可能有延迟，且可能影响投屏功能使用，建议不要在使用过程中更改名称⚠️**

## 3.3 点歌指令

### 3.3.1 list

```list```

列出已点歌曲。

### 3.3.2 book

```book <歌名> <bili/local/dlna> [内容]```

点歌。

| 点歌方式  | 内容      | 说明              | 示例           |
|:-----:|:-------:|:---------------:|:------------:|
| bili  | BV号     |                 | BV1NgyCBrEkp |
| local | 文件名称    | 缓存目录下的文件名称      | "233"        |
|       |         | 绝对路径（开头要加一个"@"） | 本地任意视频文件路径   |
| dlna  | 投屏人IP地址 | 如不填写则任何人都可以投屏   | 192.168.1.2  |

### 3.3.3 book

```top <ID>```

顶歌。

> ID可以通过```list```指令查看

### 3.3.4 push

```push```

切歌。

> 自1.1.4版本开始，控制台的切歌指令变更为强制切歌。
> 
> 即当切歌同步锁因错误被锁死时，可通过控制台切歌指令强制解锁并执行切歌。

### 3.3.5 pause

```pause```

暂停/播放。

### 3.3.6 seek

```seek <-/+/具体秒数>```

快进/快退。

若不填写具体数值，只填写```+```或```-```则默认为5s。

由于使用内置VLC播放器的源不能直接操作进度条，所以这里提供了一个控制台操作的方式。

### 3.3.7 remove

```remove <ID>```

删除点歌列表的歌曲。

### 3.3.8 outdated

```outdated```

列出已唱歌曲。

### 3.3.9 reorder

```reorder <ID>```

重新点歌。

此处的```ID```可以来自```已点列表```也可以来自```已唱列表```。

> 两个列表的ID编制实际上是一样的

### 3.3.10 random

```random [balanced/common]```

对已点列表执行随机排序。

若填写参数```balanced```，则采用平衡随机算法（公平随机）进行排序。

若填写参数```common```，则采用非平衡随机算法（完全随机）进行排序。

若不填写参数，则根据配置文件执行随机排序算法。

### 3.3.11 replay

```replay```

重唱当前歌曲。

# 4 配置文件

配置文件名称为```configs.json```

```json
{
  "debug": false,
  "save_logs": true,
  "temp_folder": "temp",
  "keep_login": true,
  "auto_show_qr": true,
  "alert_duration": 2.0,
  "allow_remote_qr": true,
  "banlanced_book_random": true,
  "allow_remote_fairness": false,
  "fairness_mode": false,
  "save_exit_time": 30.0,
  "async": {
    "completely_sync": false,
    "auto_sync_threshold": 4,
    "async_mode": 0
  },
  "audio": {
    "dummy_audio": true,
    "allow_update_sys_vol": true,
    "allow_accompaniment": true,
    "use_fourier_transform": true,
    "accompaniment_reduction_factor": 0.9,
    "auto_reset_accompaniment": true,
    "fourier_magnitude_gain": 0.01,
    "accompaniment_volume_gain": 0.05
  },
  "web": {
    "auto_debug": true,
    "port": 8086,
    "auto_port_min": 7000,
    "auto_port_max": 9999,
    "key": "",
    "upload": {
      "max_upload_size": -1,
      "chunk_size": 1048576,
      "expire": 1200000000,
      "clean_interval": 10000,
      "flush_count": 10,
      "less_upload_policy": true
    }
  },
  "dlna": {
    "uuid": "",
    "name": "EasyK",
    "ssdp_notify_interval": 1000,
    "ssdp_max_age": 66,
    "event_interval": 100,
    "event_default_expire": 900,
    "event_max_expire": 3600,
    "event_notify_fails": 5,
    "strict_permission": false,
    "prevent_continue_range": 4.0,
    "lyric_colorful": true,
    "lyric_highlight": true,
    "auto_reset_offset": true,
    "lyric_contrast_threshold": 0.21,
    "lyric_intersect": true,
    "music_buffer_enabled": true
  },
  "plugins": {},
  "plugin_common": {
    "kana": true,
    "translated": true,
    "roma": true
  },
  "clean_exit": true
}
```

| 名称                                         | 含义                                | 默认值             |
|:------------------------------------------:|:---------------------------------:|:---------------:|
| debug                                      | Debug模式（打印Debug信息）                | false           |
| save_logs                                  | 保存日志                              | true            |
| temp_folder                                | 缓存目录名称                            | temp            |
| keep_login                                 | 保存登录状态                            | true            |
| restore                                    | 自动部署配置信息                          |                 |
| auto_show_qr                               | 部署后自动打开二维码                        | true            |
| alert_duration                             | 消息提示时长（单位：s）                      | 2.0             |
| allow_remote_qr                            | 是否允许网页端打开/关闭二维码                   | true            |
| banlanced_book_random                      | 是否采用平衡随机排序算法                      | true            |
| allow_remote_fairness                      | 是否允许网页端打开/关闭公平模式                  | false           |
| fairness_mode                              | 公平模式                              | false           |
| save_exit_time                             | 安全退出时间（退出超时则自动保存必要数据强制退出，单位：s）    | 30.0            |
| async.completely_sync                      | 完全采用同步计算（核心数少且性能低的设备可以尝试）         | false           |
| async.auto_sync_threshold                  | 自动切换到同步计算的物理核心数阈值（不推荐更改）          | 4               |
| async.async_mode                           | 异步并发模式（0-无限制 1-按物理核数限制 2-按逻辑核数限制） | 0               |
| audio.dummy_audio                          | 托管音频模式（即子组件的音频由程序统一托管）            | true            |
| audio.allow_update_sys_vol                 | 是否允许更改系统音量                        | true            |
| audio.allow_accompaniment                  | 是否允许开启实时伴奏（会同时开启托管音频）             | true            |
| audio.use_fourier_transform                | 实时伴奏是否使用傅里叶变换（觉得卡顿可以关掉）           | true            |
| audio.accompaniment_reduction_factor       | 人声衰减系数（必须大于0，可以大于1，但不推荐大于1）       | 0.9             |
| audio.auto_reset_accompaniment             | 每首歌结束时自动关闭伴奏                      | true            |
| audio.fourier_magnitude_gain               | 傅里叶响度增益（比例，用小数表示）                 | 0.01            |
| audio.accompaniment_volume_gain            | 伴奏模式下的音量增益（单位为音量，用小数表示）           | 0.05            |
| web.auto_debug | HTTP服务器自动除错功能                     | true            |
| web.port                                   | HTTP服务器端口                         | 8086            |
| web.auto_port_min                          | 自动查找HTTP端口时的下限                    | 7000            |
| web.auto_port_max                          | 自动查找HTTP端口时的上限                    | 9999            |
| web.key                                    | 授权码                               | （空）             |
| web.upload.max_upload_size                 | 上传视频最大大小（单位：字节）                   | -1（无限制）         |
| web.upload.chunk_size                      | 上传视频分块大小（单位：字节）                   | 1048576（1MB）    |
| web.upload.expire                          | 上传视频会话有效期（单位为时刻，1e7时刻=1s）         | 1200000000（2分钟） |
| web.upload.clean_interval                  | 清理无效会话循环周期（单位：ms）                 | 10000（10s）      |
| web.upload.flush_count                     | 每次提交更改的分块数                        | 10              |
| web.upload.less_policy                     | 上传视频采用最少上传策略（时间换空间，低性能设备可关）       | true            |
| dlna.uuid                                  | DLNA设备UUID                        | （自动生成）          |
| dlna.name                                  | DLNA设备名称                          | EasyK           |
| dlna.ssdp_notify_interval                  | SSDP广播间隔（单位：ms）                   | 1000            |
| dlna.ssdp_max_age                          | SSDP信息最大寿命                        | 66              |
| dlna.event_interval                        | 事件广播周期（单位：ms）                     | 1000            |
| dlna.event_default_expire                  | 事件订阅过期时间（单位：s）                    | 900             |
| dlna.event_max_expire                      | 事件订阅最大过期时间（单位：s）                  | 3600            |
| dlna.event_notify_fails                    | 事件推送最大容许连续错误次数（超过则取消订阅）           | 3               |
| dlna.strict_permission                     | 投屏权限严格模式                          | true            |
| dlna.prevent_continue_range                | 倒数多少秒内禁止修改源路径（用于阻止连播功能）           | 4.0             |
| dlna.lyric_colorful                        | 滚动歌词自动着色（DLNA音乐模式）                | true            |
| dlna.lyric_highlight                       | 滚动歌词颜色高亮校正（如果觉得歌词颜色太晃眼可以关掉）       | true            |
| dlna.auto_reset_offset                     | 每首歌结束时自动重置歌词偏移（DLNA音乐模式）          | true            |
| dlna.lyric_contrast_threshold              | 歌词对比度                             | 0.15            |
| dlna.lyric_intersect                       | 双层歌词模式                            | false           |
| dlna.music_buffer_enabled                  | DLNA音乐模式自动缓存（在已点歌曲里重点不需要重新投屏）     | true            |
| plugins                                    | 插件配置（取决于插件）                       |                 |
| plugin_common.kana                         | 是否显示假名（DLNA音乐模式）                  | true            |
| plugin_common.translated                   | 是否显示翻译（DLNA音乐模式）                  | true            |
| plugin_common.roma                         | 是否显示罗马音（DLNA音乐模式）                 | true            |
| clean_exit                                 | 退出点歌系统时清理缓存                       | true            |

# 5 其他

## 5.1 关于管理员权限

管理员权限主要用于开启HTTP服务器端口及HTTP服务器自动除错功能。

> HTTP服务器自动除错功能主要包括调整Hyper-V保留端口段、重启WinNAT服务和自动查找可用端口
> 
> 关于端口占用问题可参考[这篇](https://www.cnblogs.com/Ricklee/p/17901361.html)

## 5.2 特别说明

开发比较仓促，Bug肯定是很多的。

如有未尽事宜及Bug可提交Issue，有空的话会改。
