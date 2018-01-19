## 常见问题

1. 无法通过 CocoaPods 下载 `PolyvLiveAPI`、或 `PolyvSocketAPI`

```
如果使用 `pod install` 命令，可换成 `pod update` 命令，此命令会先更新本地的 pod 库。
```

2. Podfile 中添加 `use_frameworks!` 该命令导致以前库找不到头文件

```
① Podfile 中添加 `use_frameworks!` 会使pods生成的静态库由.a方式变成.framework，所以在导入库头文件时也可能需要改变下，使用`#import <xxxxxx/xxxxxxx.h>` 这个方式导入pods库头文件，如 `#import <PLVLiveAPI/PLVLiveAPI.h>`

② 如果其他原因不想使用 `use_frameworks!` ，则可以手动下载 PolyvSocketAPI 库，具体下载及配置参看[Wiki](https://github.com/easefun/polyv-ios-liveplayer/wiki) 集成与配置 -> 手动集成Framework
```

3. 运行demo，登录时报"解析加密内容失败"错误信息

```
需要在工程 build setting 的 Other Link Flags 中配置添加 `-ObjC` 标识
```

4. 工程中 `IJKMediaFramework.framework` 不可用

  打开 IJKLivePlayer.xcworkspace (注意：不是 IJKLivePlayer 工程文件)，发现工程中 `IJKMediaFramework.framework` 为红色，直接运行会报`PLVLivePlayerController.h:9:9: 'IJKMediaFramework/IJKMediaFramework.h' file not found`，

```
重新添加 `IJKMediaFramework.framework` 库
```
​
5. 编译或运行出错，出错内容含有 "SocketIO.framework" 字符串

```
手动配置PolyvSocketAPI库话检查是否配置有误
```
​   