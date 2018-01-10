## （一）概述 

- 支持最低系统版本：iOS 8.0

- 使用聊天室功能需要在 AppDeleagte 中配置 AppId 和 AppSecrect 参数

    ```
    AppId 和 AppSecrect 可以在保利威视后台获取，http://my.polyv.net/v2/login  
    ```
    ​
- 建议使用 CocoaPods 方式集成。当前项目中不包含pod依赖库源文件，下载后需要执行`pod install` 或 `pod update` 下载

    ```
    执行 `pod install` 无法下载时，使用`pod update`命令，该命令会先更新本地pods库。完整可运行项目之后会提供下载连接直接下载运行。
    ```

- 使用 cocoaPods 方式集成时，需要在 podfile 后添加以下内容再执行 `pod install`（`pod update`）
  ```ruby
  platform :ios, "8.0"

  use_frameworks!

  target 'IJKLivePlayer' do
    pod 'PolyvLiveAPI', '~> 0.1.0'      # Polyv live api.
    pod 'PolyvSocketAPI', '~> 0.3.0'    # Polyv socket.io api.
    pod 'PolyvIJKPlayer', '~> 0.0.3'    # Polyv ijkPlayer.
  end

  # 以下设置 Pods 子 Target 的 Swift 版本为 4.0
  post_install do |installer|
    installer.pods_project.targets.each do |target|
        target.build_configurations.each do |configuration|
            configuration.build_settings['SWIFT_VERSION'] = "4.0"
        end
    end
  end
  ```

  若不添加，也可以在执行完 `pod install` 后手动设置 Starscream 库的 swift 版本为 4.0，操作如下：

  进入 Project(Pods) -> Target(Starscream) -> Build settings -> Swift Language Version，设置为 "Swift 4.0"

## （二）版本信息

|          | Framework                                | CocoaPods版本                      | 下载                                       | 更多版本 |
| :------- | ----------------------------- | ------------------------------------ | ---------------------------------------- | ---- |
| 直播接口     | PLVLiveAPI.framework                     | pod 'PolyvLiveAPI', '~> 0.1.0'   | [v0.1.2](http://repo.polyv.net/ios/download/liveAPI/0.1.2/PLVLiveAPI.framework.zip) |      |
| Socket接口 | PLVChatManager.framework、SocketIO.framework | pod 'PolyvSocketAPI', '~> 0.2.0' | [v0.2.1](http://repo.polyv.net/ios/download/socketAPI/0.2.1/PLVChatManager.framework.zip) |      |
| 直播播放器    | IJKMediaFramework.framework              | pod 'PolyvIJKPlayer', '~> 0.0.3' | [ff3.3-ijk0.8.0-plv02-171212](http://repo.polyv.net/ios/download/ijkplayer/vod/ff3.3-ijk0.8.0-plv02-171212/IJKMediaFramework.framework-fat.zip) |      |

```
如手动下载Framework包，可存放包至工程 PolyvLiveSDK\lib 目录下，并添加至项目中
```

`IJKMediaFramework.framework`  

[ff3.3-ijk0.8.0-plv02-171212](http://repo.polyv.net/ios/download/ijkplayer/vod/ff3.3-ijk0.8.0-plv02-171212/IJKMediaFramework.framework-fat.zip) 

[ff3.2-ijk0.7.6-20170203-001](http://repo.polyv.net/ios/download/ijkplayer/vod/ff3.2-ijk0.7.6-20170203-001/IJKMediaFramework.framework-fat.zip) 

## （三）文件结构和功能介绍

```
IJKLivePlayer
| -- PolyvLiveSDK（Polyv 直播 SDK）
|        | -- lib
|        |       | -- IJKMediaFramework.framework（IJK 播放器）
|        |       | -- PLVChatManager.framework（聊天室相关接口）
|        |       | -- PLVLiveAPI.framework（直播相关接口）
|        |
|        | -- player
|        |       | -- PLVLivePlayerSkin.bundle（皮肤资源）
|        |       | -- PLVLivePlayerController.h（直播播放器）
|        |       | -- PLVLivePlayerControllerSkin.h（播放器皮肤）
|  
|  -- IJKLivePlayer（SDK DEMO 主体部分）   
        | -- PLVChatRoom（聊天室）
        |       | -- BCKeyBoard（聊天室表情键盘）
        |       | -- PLVTableViewCell.h
        |       | -- PLVChatRoomManager.h（聊天室控制器）
        |
        | -- ZJZDanmu（弹幕）
        | -- LivePlayerViewController.h（初始化播放器、聊天室、弹幕）
        | -- ViewController.h
        | -- AppDelegate.h
        .
```

### 3.1 IJKMediaFramework.framework

`IJKMediaFramework.framework` 已经编译好的 framework，参考 ijkplayer [Build iOS](https://github.com/Bilibili/ijkplayer)。这个编译过程较久，需要耐心等候。PLVLivePlayerSDK 中的`IJKMediaFramework.framework` 对i386、x86_64、armv7、arm64 架构CUP 都支持，可以在虚拟机和真机上进行调试。

此版本framework支持HTTPS地址视频播放；支持HLS AES-126加密视频；修改部分代码修复后台返回前台时视频画面不动的问题，如忽略此问题亦可自行编译

### 3.2 PLVChatManager.framework

POLYV 聊天室相关接口的封装，包括聊天室的连接、接受、发送信息等

### 3.3 PLVLivePlayerController

IJK上二次封装的POLYV直播播放器
`PLVLivePlayerControllerSkin` 为播放器的视图皮肤类
​    
## （四）集成方式