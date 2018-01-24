# 版本历史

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