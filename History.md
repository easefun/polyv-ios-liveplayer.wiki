# 版本历史

## polyv-ios-liveplayer v2.3.0
### 更新须知
此次直播SDK升级主要为播放器部分，不影响聊天室和在线列表模块，部分接口不提供向下兼容。更多说明可参考 [Wiki 文档](https://github.com/easefun/polyv-ios-liveplayer/wiki)。

### 新增
- 新增暖场视频/图片播放逻辑
- 新增自定义后台统计参数设置

### 更新
- PolyvIJKPlayer 播放器库升级至0.1.0
- **PolyvLiveAPI 直播接口库升级至0.3.0， 提供更多直播相关接口（基本不兼容0.1版本接口）**

### 问题/优化
- 多处细节优化；已知问题修复

Pods库版本：
```ruby
platform :ios, "8.0"
use_frameworks!

target 'IJKLivePlayer' do
  pod 'PolyvIJKPlayer', '~> 0.1.0'    # Polyv ijkPlayer.
  pod 'PolyvLiveAPI', '~> 0.3.0'      # Polyv live api.
  pod 'PolyvSocketAPI', '~> 0.3.0'    # Polyv socket.io api.
end
```

#### My Build Environment
    macOS 10.13.2
    Xcode 9.2

#### 完整可运行代码
  Pods项目：[v2.3.0](http://repo.polyv.net/ios/download/livesdk-demo/liveplayer_2.3.0+180320.zip)
  非Pods项目：[v2.3.0 withoutPods](http://repo.polyv.net/ios/download/livesdk-demo/liveplayer-withoutPods_2.3.0+180320.zip)
手机安装：[蒲公英地址](https://www.pgyer.com/Cibx)

## polyv-ios-liveplayer v2.2.1

### 问题修复
- 修复使用中文键盘时自动补正功能导致输入框位置错误的问题
- 修复在iPhone 5s iOS 11下，进入观看页当前显示表情键盘时退出可能存在的问题

### 更新
- 第三方依赖库 MBProgressHUD 更新至 1.1.0 版本

**可直接运行代码下载**

Pods：[v2.2.1](http://repo.polyv.net/ios/download/livesdk-demo/polyv-ios-liveplayer_2.2.1+180308.zip)

## [polyv-ios-liveplayer v2.2.0-beta2](https://github.com/easefun/polyv-ios-liveplayer/releases/tag/v2.2.0-beta2)

### 新增
- 新增咨询提问功能
- 新增在线列表功能

### 更新
- 提供CocoaPods集成方式集成API及Socket相关接口

Pods库版本：

```ruby
  pod 'PolyvIJKPlayer', '~> 0.0.3'    # Polyv ijkPlayer.
  pod 'PolyvLiveAPI', '~> 0.1.3'      # Polyv live api.
  pod 'PolyvSocketAPI', '~> 0.3.0'    # Polyv socket.io api.
```

#### My Build Environment
    macOS 10.13.2
    Xcode 9.2

#### 完整可运行代码
   
  Pods项目：[v2.2.0-beta2](http://repo.polyv.net/ios/download/livesdk-demo/2.2.0-beat2/polyv-ios-liveplayer.zip)
  
  非Pods项目：[v2.2.0-beta2 withoutPods](http://repo.polyv.net/ios/download/livesdk-demo/2.2.0-beat2/polyv-ios-live-withoutPods.zip)

## [polyv-ios-liveplayer v2.1.2](https://github.com/easefun/polyv-ios-liveplayer/releases/tag/v2.1.2)

### 问题修复
- 更正设置 FFmpeg 的一个参数错误
- 项目提交至App Store时，移除项目中一个bundle的info.plist验证可能存在问题的文件

### 项目结构调整
- 移除项目中lib库（SocketIO.framework、PLVChatManager.framework、PLVLiveAPI.framework、IJKMediaFramework.framework.zip )，改用 Pod 方式添加

### 当前各部分Pods版本
- 直播接口：0.1.2
`pod 'PolyvLiveAPI', '~> 0.1.0'`
- Socket相关接口：0.2.1
`pod 'PolyvSocketAPI', '~> 0.2.0'`
- 直播播放器：0.0.3
`pod 'PolyvIJKPlayer', '~> 0.0.3'`

直接下载：

`IJKMediaFramework.framework` 
[ff3.3-ijk0.8.0-plv02-171212](http://repo.polyv.net/ios/download/ijkplayer/vod/ff3.3-ijk0.8.0-plv02-171212/IJKMediaFramework.framework-fat.zip)

## [polyv-ios-liveplayer v2.1.1](https://github.com/easefun/polyv-ios-liveplayer/releases/tag/v2.1.1)

- 更新 README.md 文档 
- 更新 SocketIO 库至 12.0 版本，支持 Xcode 9.0

`IJKMediaFramework.framework` 
[ff3.2-ijk0.7.6-20170203-001](http://repo.polyv.net/ios/download/ijkplayer/vod/ff3.2-ijk0.7.6-20170203-001/IJKMediaFramework.framework-fat.zip)


## [polyv-ios-liveplayer v2.1.0](https://github.com/easefun/polyv-ios-liveplayer/releases/tag/v2.1.0)

- 更新 SocketIO 库的使用方式
- 修复聊天室气泡背景不显示问题

## [polyv-ios-liveplayer v2.0](https://github.com/easefun/polyv-ios-liveplayer/releases/tag/v2.0)

- 优化文件目录，调整工程结构
- 更新 IJKMediaFramework.framework 库至 `0.7.7.1`；支持HTTPS视频地址播放

## [polyv-ios-liveplayer v2.0-beta](https://github.com/easefun/polyv-ios-liveplayer/releases/tag/v2.0-beta)

- 新增弹幕功能
- 新增聊天室，可发送、接受实时聊天信息
- 直播播放器基于 IJKPlayer，支持多种格式视频，直播视频格式为FLV
- IJKMediaFramework.framework 库版本号 `0.7.5.170105`

## [polyv-ios-liveplayer v1.0](https://github.com/easefun/polyv-ios-liveplayer/releases/tag/v1.0)

v1.0 简介：

```
直播播放器基于 MPMoviePlayerController 的封装，使用 userId 和channel 获取直播观看地址即可观看保利威视的直播视频，直播视频流为 HLS
```