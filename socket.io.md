# Socket.IO 库的使用

## （一）概述

Polyv 直播 SDK 中的聊天室和连麦部分需要使用实时双向的通信的协议，Socket.IO 是一种基于事件驱动的实时通信库，它主要使用 WebSocket协议。

iOS 可运行的官方库目前为 [Swift 版本](https://github.com/socketio/socket.io-client-swift)，国内大多数苹果开发者使用的主要语言是 Objective-C，所以在使用 Swift 库上可能会遇到一些问题。

## （二）兼容情况

Swift 语言虽然经过了几年的快速发展，但目前更新频率仍然较高，所以苹果开发者也经常发现在更新了 Xcode 之后以前的 Swift 库或代码出现不兼容的情况。使用 Socket.IO 库中同样也遇到类似问题，在调试此类错误时往往需要花费较多时间，所以现在将以下几个不同开发版本对应的可用 Socket.IO 版本贴出，其他版本**可能**出现不兼容情况。

**目前在使用中测试得出的版本兼容情况如下：**

Xcode 8.3、8.2 ~ Socket.IO 10.2 版本，`pod 'Socket.IO-Client-Swift', '~>10.0'`  或 `pod 'Socket.IO-Client-Swift', 10.2`

Xcode 9.0 ~ Socket.IO 12.0 版本，`pod 'Socket.IO-Client-Swift', 12.0`。**'~>12.0' 会有问题**

*以上未严格检验测试，以可以在真机上正常编译、运行为标准。*

## （三）添加方式

官方 Socket.IO 库提供了通过 cocopod 方式下载和更新的方式，对大多数开发者开说也是最便捷的使用方式。另外对一些未安装 cocopod 或者其他原因未使用 cocopod 的用户来说，也可以通过下载官方库打包生成 framework ，然后对工程项目做一些配置，同样可以在 Objective-C 上使用。

### 3.1 通过 cocopod 方式

```
use_frameworks!

target 'YourApp' do
   pod 'Socket.IO-Client-Swift', 12.0
end
```
**记得添加 use_frameworks! 哦😯**

查询最新版本链接：https://cocoapods.org/?q=Socket.IO-Client-Swift  

### 3.2 通过下载、打包方式

1. 在官方 Github 上下载使用的 [Release 版本](https://github.com/socketio/socket.io-client-swift/releases)

2. 本地上编译生成 iOS 版本的 framework （真机和虚拟机需要分别编译生成两个版本）

3. 将生成的 SocketIO.framework 添加至项目工程的 **`Embedded Binaries`** 中，同时需要在工程中打开使用 Swift 的标准库（默认关闭）

   Target -> Build Settings -> Aways Embed Swift Standard Libraries 设置 `YES`