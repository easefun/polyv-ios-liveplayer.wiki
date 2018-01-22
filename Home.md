## （一）概述 

- 支持最低系统版本：iOS 8.0

- 使用聊天室等功能需要配置 appId 及 appSecrect

    ```
    appId 和 appSecrect 可以在保利威视后台获取，http://my.polyv.net/v2/login
    ```
- 下载后需要执行`pod update` 或 `pod install` 安装 pod 依赖库源文件

    ```
    执行 `pod install` 无法下载时，使用`pod update`命令，该命令会先更新本地pods库。
    ```


## （二）SDK 及 Framework 版本

当前SDK版本：`v2.2.0-beta2`

|           |                  直播播放器                   |                  直播相关接口                  |              Socket.IO相关接口               |
| :-------: | :--------------------------------------: | :--------------------------------------: | :--------------------------------------: |
| Framework |       IJKMediaFramework.framework        |           PLVLiveAPI.framework           |          PLVSocketAPI.framework          |
| CocoaPods |    `pod 'PolyvIJKPlayer', '~> 0.0.3'`    |     `pod 'PolyvLiveAPI', '~> 0.1.3'`     |    `pod 'PolyvSocketAPI', '~> 0.3.0'`    |
|    下载     | [ff3.3-ijk0.8.0-plv02-171212](http://repo.polyv.net/ios/download/ijkplayer/vod/ff3.3-ijk0.8.0-plv02-171212/IJKMediaFramework.framework-fat.zip) | [v0.1.4](http://repo.polyv.net/ios/download/liveAPI/0.1.4/PLVLiveAPI.framework.zip) | [v0.3.0](http://repo.polyv.net/ios/download/socketAPI/0.3.0/PLVSocketAPI.framework-full.zip) |
|  第三方依赖库   |                    无                     |                    无                     | SocketIO.framework、Starscream.framework  |
|    备注     |                                          |                                          | Pods安装时需要在Podfile中添加 ` use_frameworks!`  |
|   更多版本    | [ff3.2-ijk0.7.6-20170203-001](http://repo.polyv.net/ios/download/ijkplayer/vod/ff3.2-ijk0.7.6-20170203-001/IJKMediaFramework.framework-fat.zip) | [v0.1.2](http://repo.polyv.net/ios/download/liveAPI/0.1.2/PLVLiveAPI.framework.zip)、[v0.1.3](http://repo.polyv.net/ios/download/liveAPI/0.1.3/PLVLiveAPI.framework.zip) | [v0.2.1](http://repo.polyv.net/ios/download/socketAPI/0.2.1/PLVChatManager.framework.zip) |

#### IJKMediaFramework.framework

保利威视 iOS点播、直播播放器。基于[ijkplayer](https://github.com/Bilibili/ijkplayer) ，编译过程参考 ijkplayer Readme.md 中 Build iOS。当前库支持

i386、x86_64、armv7、arm64 架构CUP，可在虚拟机和真机上调试运行。

支持 HTTPS 、支持 HLS AES-126 加密视频等。

#### PLVLiveAPI.framework

保利威视 iOS 直播观看、聊天室相关接口.

#### PLVSocketAPI.framework

保利威视 SocketIO 封装对象接口，用于聊天室、连麦、云课堂、互动课堂消息接收、发送等.


## （三）文件结构

```
IJKLivePlayer
| -- PolyvLiveSDK（Polyv 直播 SDK）
|        | -- lib(可用于存放下载的Framework)
|        | -- player
|        |       | -- PLVLivePlayerSkin.bundle（皮肤资源）
|        |       | -- PLVLivePlayerController.h（直播播放器）
|        |       | -- PLVLivePlayerControllerSkin.h（播放器皮肤）
|  
|  -- IJKLivePlayer（SDK DEMO 主体部分）   
        | -- TabBar
        |       | -- BCKeyBoard（表情键盘）
        |       | -- PLVChatroomController（聊天室/咨询提问控制器）
        |       | -- PLVOnlineListController (在线列表控制器)
        | -- ZJZDanmu（弹幕）
        | -- PLVLiveManager (业务逻辑处理、管理类/单例)
        | -- LivePlayerViewController.h（直播播放器、聊天室、弹幕、在线列表等）
        | -- LoginViewController.h(登录页、首页)
        | -- AppDelegate.h
        .
```


## （四）集成与配置

#### 4.1 通过 CocoaPods 集成 Framework（建议）

- 配置你的 Podfile 文件，添加如下配置信息

```ruby
platform :ios, "8.0"
use_frameworks!

target 'Your App' do    
    pod 'Masonry', '~> 1.1'				# 备注①
    pod 'MBProgressHUD', '~> 1.0.0'
    
    pod 'PolyvIJKPlayer', '~> 0.0.3'    # Polyv ijkPlayer.
    pod 'PolyvLiveAPI', '~> 0.1.3'      # Polyv live api.
    pod 'PolyvSocketAPI', '~> 0.3.0'    # Polyv socket.io api.
end

# 以下设置 Pods 子 Target 的 Swift 版本为 4.0 备注②
post_install do |installer|
    installer.pods_project.targets.each do |target|
        target.build_configurations.each do |configuration|
            configuration.build_settings['SWIFT_VERSION'] = "4.0"
        end
    end
end
```

- 安装 CocoaPods 依赖

  执行 `pod update`  或  `pod install` 命令，首次执行或更新失败时使用 `pod update` ，此命令会更新本地的CocoaPods库。

- Done! 运行你工程的 workspace

备注

```
① “Masonry” 直播播放器的视图类中使用
   ”MBProgressHUD“ demo 使用到的库（网络加载处的等待效果），视项目需求添加

② 如不添加以下信息，也可在执行完 pod update 或 pod install 后手动设置 Starscream 库的 swift 版本为 4.0，操作如下：
进入 Project(Pods) -> Target(Starscream) -> Build settings -> Swift Language Version，设置为 "Swift 4.0"
```

#### 4.2 手动集成Framework

​	手动集成Framework，可以参考版本信息的下载链接直接下载Framework包，然后手动添加至工程项目中，推荐存放至 PolyvLiveSDK目录下的lib文件夹中，然后添加至项目中

- IJKMediaFramework.framework 需要导入以下依赖库

```
 #     Select your Application's target.
 #     Build Phases -> Target Dependencies -> Select IJKMediaFramework
 #     Build Phases -> Link Binary with Libraries -> Add:
 #         AudioToolbox.framework
 #         AVFoundation.framework
 #         CoreGraphics.framework
 #         CoreMedia.framework
 #         CoreVideo.framework
 #         libbz2.tbd
 #         libz.tbd
 #         MediaPlayer.framework
 #         MobileCoreServices.framework
 #         OpenGLES.framework
 #         QuartzCore.framework
 #         UIKit.framework
 #         VideoToolbox.framework
 #         libstdc++.tbd
```

- PLVLiveAPI.framework 直接添加至项目中
- PLVSocketAPI.framework 需要SocketIO.framework、Starscream.framework两个第三方依赖库，该依赖库可以直接使用 pods 添加：` pod 'Socket.IO-Client-Swift', '~> 12.1.3'`  。如手动添加(下载PLVSocketAPI.framework.zip库中包含已打包的SocketIO.framework和Starscream.framework)需要以下配置：
  - 将 SocketIO.framework 及 Starscream.framework 库添加至项目的 `Embeded Binaries` 中
  - 设置 `Build Settings` -> `Always Embed Swift Standard Libraries` 为 `YES`
  - 编译、运行成功 PLVSocektIO 初始化接口即可

#### 4.3 其他配置

- 配置状态栏属性

  在 info.plist 文件中添加 `View controller-based status bar appearance` ，属性 `bool` 值 `NO`，否则在全屏时状态栏不会显示。

**完成以上操作后在真机和虚拟机下分别编译检查是否通过**
​

## （五）其他

### 5.1 关闭iOS 10 下控制台输出的系统调试信息

选择工程 Target -> Edit Scheme -> Run -> Arguments 的Environment Variables 中添加 name `OS_ACTIVITY_MODE` value `disable` 之后点击 close 即可。

### 5.2 程序日志中的版本信息

```
 ff3.2--ijk0.7.2-20161107--001
 ===== custom modules begin =====
 register demuxer : ijklivehook
 ===== custom modules end =====
 2016-12-08 14:04:28.549 PolyvIJKLivePlayer[3004:121765] 
 !!!!!!!!!!
 actual: ff3.2--ijk0.7.2-20161107--001
  expect: ff3.2--ijk0.7.4--20161116--001

 !!!!!!!!!!
 av_version_info: ff3.2--ijk0.7.2-20161107--001
 ijk_version_info: k0.7.5
```

### 5.3 开启/关闭视频硬解码

视频硬解码需要最低 iOS8.0 系统支持。默认在 `PLVLivePlayerController.m` 中初始化开启设备的硬解码，如不使用可以关闭（不建议，占用较多的cpu资源）