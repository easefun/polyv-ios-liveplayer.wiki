## 常见问题

### 1. 运行demo，登录时报"解析加密内容失败"错误信息

需要在工程 build setting 的 Other Link Flags 中配置添加 `-ObjC` 标识

### 2. 工程中 `IJKMediaFramework.framework` 不可用

打开 IJKLivePlayer.xcworkspace (注意：不是 IJKLivePlayer 工程文件)，发现工程中 `IJKMediaFramework.framework` 为红色，直接运行会报`PLVLivePlayerController.h:9:9: 'IJKMediaFramework/IJKMediaFramework.h' file not found`，

重新添加 `IJKMediaFramework.framework` 库
​    
### 3. 编译或运行出错，出错内容含有 "SocketIO.framework" 字符串

检查是否存在新版本或可用版本，使用 cocopod 更新。链接：https://cocoapods.org/?q=Socket.IO-Client-Swift
​    
```
use_frameworks!

target 'YourApp' do
   pod 'Socket.IO-Client-Swift', 12.0
end
```