# 1 快速开始

<div id="g1" />

## 1.1 快速部署

<div id="g1-1" />

首先运行EasyK.exe，正常启动界面如下。

![启动界面](https://github.com/li-yuan-fang/EasyK/blob/master/docs/assets/1-1.png)

> 默认HTTP服务器端口为```8086```

> 如服务器端口被占用，请手动修改

> 可参考[配置文件修改指南](#g4)



将播放器窗口拖拽到需要展开的屏幕上，点击```部署```按钮即可。

> 推荐使用多屏扩展模式

> 可以将播放器放置在HDMI外屏（如KTV的设备）上，本机主屏幕可以做其他用途

![多屏扩展模式](https://github.com/li-yuan-fang/EasyK/blob/master/docs/assets/1-3.png)



**打开点歌二维码可以使用```qr```指令（[qr指令说明](#g3-2-5)）**

> 推荐使用 Chrome 打开

> 当然想偷懒可以直接用微信，只是读取不了剪贴板

> 已知小米浏览器上传视频速度特别慢

## 1.2 点歌方式

<div id="g1-2" />

![点歌方式](https://github.com/li-yuan-fang/EasyK/blob/master/docs/assets/1-2.png)

**支持以上三种点歌方式**

- 上传视频：可以随便上传手机视频

> 将视频上传到缓存目录（默认为```temp```目录）下，并本地播放

- bilibili：填BV号点歌，不需要手机上传任何内容

> 推荐先使用```bili```指令登录B站账号

- 投屏：DLNA投屏方式，和纯K的一样

> 已测试bilibili、投屏大师、网易云、QQ音乐、酷狗可以正常投屏

# 2 鉴权机制

<div id="g2" />

## 2.1 基本鉴权机制

<div id="g2-1" />

由于EasyK是设计用在局域网环境下的，所以仅使用简单的Cookie进行授权。

简单来说，就是服务器在收到HTTP请求时，只检查Cookie中名为```key```的项是否与设置```授权码```吻合。

> 当然，如果授权码设置为空，则不检查权限

```授权码```可以通过```pass```指令或者修改[配置文件](#g4)来设置。

## 2.2 投屏权限

<div id="g2-2" />

考虑到可能存在的误投屏导致切歌的情况，所以当前播放的[点歌方式](#g1-2)如果不是```投屏```的话，则使用```403 Forbidden```拒绝投屏请求。

> QQ音乐和酷狗似乎会将拒绝请求的设备从设备列表中移除，需要重启解决



为了防止投屏顶掉其他人的歌的情况发生，投屏权限可以设置为```严格模式```。

当处于```严格模式```时，只有点歌人可以在轮到自己的歌的时候投屏。

投屏权限默认为```普通模式```，可以通过使用```strict```指令（[strict指令说明](#g3-2-6)）或修改[配置文件](#g4)来设置。

> **注意：开启严格模式时请不要随意重连WiFi，严格模式通过点歌时的IP地址来识别点歌人，如重连WiFi导致IP改变，则无法投屏。**

# 3 命令行

<div id="g3" />

## 3.1 指令一览

<div id="g3-1" />

```textile
help - 帮助

#系统指令
pass [授权码] - 设置/清除授权码
bili - 登录bilibili
clean [all] - 清理缓存
lock - 更改播放器置顶锁定状态
qr [auto/list/hide/网卡GUID/网卡MAC] [inside/outside] - 显示/隐藏点歌二维码
strict [true/false] - 设置投屏权限是否严格
reset [now] - 点歌系统复位
exit - 退出

#点歌指令
list - 列出已点歌曲
book <歌名> <bili/local/dlna> [内容] - 点歌
top <ID> - 顶歌
push - 切歌
pause - 暂停
seek <prev/next>  - 快进/快退(暂时不支持bilibili)
remove <ID> - 删除
outdated - 列出已唱歌曲
reorder <ID> - 重新点歌
```

**一般格式：<>表示必填，\[]表示选填**

**如果参数中包含有空格，请使用""将参数包含在内**

## 3.2 系统指令

<div id="g3-2" />

### 3.2.1 pass

<div id="g3-2-1" />

```pass [授权码]```

若填写```授权码```，则更新授权码。

若不填写```授权码```，则清除授权码（即切换到无需授权的状态）。

**注意：更改授权码后，二维码不会自动更新，请使用qr指令更新二维码**

### 3.2.2 bili

<div id="g3-2-2" />

```bili```

打开bilIbili登录界面

推荐选择```公共网络环境```登录

### 3.2.3 clean

<div id="g3-2-3" />

```clean [all]```

若填写```all```，则无差别清除所有缓存（不推荐）。

若不填写，则只清理缓存目录下不会用到的文件。

### 3.2.4 lock

<div id="g3-2-4" />

```lock```

更改播放器窗口的置顶锁定状态，并返回新的锁定状态。

若锁定，则播放器窗口始终置于屏幕最顶层。

### 3.2.5 qr

<div id="g3-2-5" />

```qr [auto/list/hide/网卡GUID/网卡MAC] [inside/outside]```



#### 第一栏为主要网卡识别方式

由于是在局域网环境下运行，所以需要一个能够被用户访问到的局域网IP地址（即必须指定一个固定的网卡接收用户请求）

如果只有一个物理网卡在上网，一般都能自动识别

| 主要网卡识别方式 | 含义     | 示例                                     |
|:--------:|:------:|:--------------------------------------:|
| auto     | 自动识别   |                                        |
| list     | 打印网卡列表 |                                        |
| hide     | 隐藏二维码  |                                        |
| 网卡GUID   |        | {7071D863-433D-4E95-B70E-09E5354AE8ED} |
| 网卡MAC    |        | 38\:7A\:0E\:00\:00\:00                 |



#### 第二栏为操作对象

- ```inside```表示播放器窗口内置二维码（默认选项）

- ```outside```表示单独窗口的二维码

当```inside```的条件不满足（如播放器未部署）时，会自动转换为```outside```模式。

![inside模式](https://github.com/li-yuan-fang/EasyK/blob/master/docs/assets/3-1.png)

![outside模式](https://github.com/li-yuan-fang/EasyK/blob/master/docs/assets/3-2.png)

### 3.2.6 strict

<div id="g3-2-6" />

```strict [true/false]```

设置投屏权限是否为```严格模式```。

若不填写```true/false```，则显示当前投屏权限。

若填写，则更新投屏权限。

### 3.2.7 reset

<div id="g3-2-7" />

```reset [now]```

复位点歌系统，即停止播放（但不会清除点歌列表）并将播放器窗体恢复至启动时状态。

若填写```now```，则立即复位。

若不填写，则等待当前正在播放的歌曲播放完毕再复位。

### 3.2.8 exit

<div id="g3-2-8" />

```exit```

退出点歌系统。

## 3.3 点歌指令

<div id="g3-3" />

### 3.3.1 list

<div id="g3-3-1" />

```list```

列出已点歌曲。

### 3.3.2 book

<div id="g3-3-2" />

```book <歌名> <bili/local/dlna> [内容]```

点歌。

| 点歌方式  | 内容      | 说明            | 示例           |
|:-----:|:-------:|:-------------:|:------------:|
| bili  | BV号     |               | BV1NgyCBrEkp |
| local | 文件名称    | 缓存目录下的文件名称    | "233"        |
|       |         | 绝对路径          | 本地任意视频文件路径   |
| dlna  | 投屏人IP地址 | 如不填写则任何人都可以投屏 | 192.168.1.2  |

### 3.3.3 book

<div id="g3-3-3" />

```top <ID>```

顶歌。

> ID可以通过```list```指令查看

### 3.3.4 push

<div id="g3-3-4" />

```push```

切歌。

### 3.3.5 pause

<div id="g3-3-5" />

```pause```

暂停/播放。

### 3.3.6 seek

<div id="g3-3-6" />

```seek <prev/next>```

快进/快退5s。

```prev```表示快退，```next```表示快进。

由于使用内置VLC播放器的源不能直接操作进度条，所以这里提供了一个控制台操作的方式。

### 3.3.7 remove

<div id="g3-3-7" />

```remove <ID>```

删除点歌列表的歌曲。

### 3.3.8 outdated

<div id="g3-3-8" />

```outdated```

列出已唱歌曲。

### 3.3.9 reorder

<div id="g3-3-9" />

```reorder <ID>```

重新点歌。

此处的```ID```可以来自```已点列表```也可以来自```已唱列表```。

> 两个列表的ID编制实际上是一样的

# 4 配置文件

<div id="g4" />

配置文件名称为```configs.json```

```json
{
  "debug": false,
  "temp_folder": "temp",
  "allow_volume": true,
  "web": {
    "port": 8086,
    "key": "",
    "upload": {
      "chunk_size": 1048576,
      "expire": 1200000000,
      "clean_interval": 10000,
      "flush_count": 10
    }
  },
  "dlna": {
    "uuid": "",
    "ssdp_notify_interval": 1000,
    "ssdp_max_age": 66,
    "event_interval": 1000,
    "event_default_expire": 900,
    "event_max_expire": 3600,
    "event_notify_fails": 5,
    "strict_permission": false,
    "prevent_continue_range": 4.0
  },
  "clean_exit": true
}
```

| 名称                          | 含义                                                  | 默认值             |
|:---------------------------:|:---------------------------------------------------:|:---------------:|
| debug                       | Debug模式（打印Debug信息）                                  | false           |
| temp_folder                 | 缓存目录名称                                              | temp            |
| allow_volume                | 允许用户更改系统音量                                          | true            |
| web.port                    | HTTP服务器端口                                           | 8086            |
| web.key                     | 授权码                                                 | （空）             |
| web.upload.chunk_size       | 上传视频分块大小（单位为字节，需要同步调整前端分块逻辑）                        | 1048576（1MB）    |
| web.upload.expire           | 上传视频会话有效期（单位为时刻，1e7时刻=1s）                           | 1200000000（2分钟） |
| web.upload.clean_interval   | 清理无效会话循环周期（单位：ms）                                   | 10000（10s）      |
| web.upload.flush_count      | 每次提交更改的分块数                                          | 10              |
| dlna.uuid                   | DLNA设备UUID                                          | （自动生成）          |
| dlna.ssdp_notify_interval   | SSDP广播间隔（单位：ms）                                     | 1000            |
| dlna.ssdp_max_age           | SSDP信息最大寿命                                          | 66              |
| dlna.event_interval         | 事件广播周期（单位：ms）                                       | 1000            |
| dlna.event_default_expire   | 事件订阅过期时间（单位：s）                                      | 900             |
| dlna.event_max_expire       | 事件订阅最大过期时间（单位：s）                                    | 3600            |
| dlna.event_notify_fails     | 事件推送最大容许连续错误次数（超过则取消订阅）                             | 5               |
| dlna.strict_permission      | 投屏权限严格模式                                            | false           |
| dlna.prevent_continue_range | 倒数多少秒内禁止修改源路径（用于阻止连播功能） | 4.0             |
| clean_exit                  | 退出点歌系统时清理缓存                                         | true            |

# 5 其他

<div id="g5" />

开发比较仓促，Bug肯定是很多的。

如有未尽事宜及Bug可提交Issue，有空的话会改。
