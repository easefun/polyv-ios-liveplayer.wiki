# 2.5.x 升级至 2.6.0说明

主要更新代码

LivePlayerViewController

```Objective-C
- (void)initLocalData {
    self.danmuEnable = YES;
    self.channelId = self.channel.channelId.unsignedIntegerValue;
    [PLVLiveManager sharedLiveManager].channelId = self.channelId;
    
    // 初始化 socket 登录对象，参数传空会生成默认参数
    //NSDictionary *authorization = @{@"actor":@"自定义头衔",@"bgColor":@"#000000",@"fColor":@"#ffffff"};
    self.login = [PLVSocketObject socketObjectForLoginWithRoomId:self.channelId nickName:self.nickName avatar:self.avatar userId:self.userIdForSocket accountId:PLVLiveConfig.sharedInstance.userId authorization:nil userType:PLVSocketObjectUserTypeStudent];
    PLVLiveManager.sharedLiveManager.login = self.login;
}

- (void)connectToSocketServer {
    __weak typeof(self)weakSelf = self;
    [PLVLiveAPI getChatTokenWithChannelId:self.channelId role:@"viewer" userId:self.login.userId appld:PLVLiveConfig.sharedInstance.appId appSecret:PLVLiveConfig.sharedInstance.appSecret completion:^(NSDictionary *responseDict, NSError *error) {
        if (error) {
            [PLVUtils showHUDWithTitle:@"聊天室连接失败！" detail:error.localizedDescription view:weakSelf.view];
        } else {
            self.onlineListController.linkMicParams = responseDict;
            
            NSString *socketServerUrl = nil;
            NSString *chatDomain = responseDict[@"chatDomain"];
            if (chatDomain && [chatDomain isKindOfClass:NSString.class]) {
                socketServerUrl = [NSString stringWithFormat:@"https://%@", chatDomain];
            }
            
            // 初始化 socket 并连接
            weakSelf.socketIO = [[PLVSocketIO alloc] initSocketIOWithConnectToken:responseDict[@"token"] url:socketServerUrl enableLog:NO];
            weakSelf.socketIO.delegate = weakSelf;
            [weakSelf.socketIO connect];
            //weakSelf.socketIO.debugMode = YES;
        }
    }];
}

```

```Objective-C
#pragma mark - <PLVSocketIODelegate>

// 此方法可能多次调用，如锁屏后返回会重连聊天室
- (void)socketIO:(PLVSocketIO *)socketIO didConnectWithInfo:(NSString *)info {
    NSLog(@"%@--%@",NSStringFromSelector(_cmd),info);

    // 登录 Socket 服务器
    __weak typeof(self)weakSelf = self;
    PLVSocketObject *loginObject = self.login;

    [socketIO loginSocketServer:loginObject timeout:12.0 callback:^(NSArray *ackArray) {
        NSLog(@"login ackArray: %@",ackArray);
        if (ackArray) {
            NSString *ackStr = [NSString stringWithFormat:@"%@",ackArray.firstObject];
            if (ackStr && ackStr.length > 4) {
                int status = [[ackStr substringToIndex:1] intValue];
                if (status == 2) {
                    weakSelf.loginSuccess = YES;
                    [PLVUtils showHUDWithTitle:@"登录成功" detail:nil view:weakSelf.view];
                    BOOL bannedStatus =  [[ackStr substringWithRange:NSMakeRange(4, 1)] boolValue];
                    PLVLiveManager.sharedLiveManager.banned = !bannedStatus;
                } else {
                    [weakSelf loginToSocketFailed:ackStr];
                }
            } else {
                [weakSelf loginToSocketFailed:ackStr];
            }
        }
    }];
}

/*
登陆LOGIN事件ack返回的数据格式改为一个整数，整数每位表示如下：
第1位：登陆结果，2表示成功，4表示传递参数非法等问题，5表示报错
第2位：房间是否合法，即找不到房间id，或者房间id类型不正确，1表示合法，0表示非法
第3位：头像昵称错误，1表示正确，0表示错误
第4位：是否被踢出，1表示没有被踢出房间，0表示已被踢出房间
第5位：是否被禁言，1表示没有被禁言，0表示被禁言
 */
- (void)loginToSocketFailed:(NSString *)ackStr {
    [self.socketIO disconnect];
    self.loginSuccess = NO;
    [PLVUtils showHUDWithTitle:@"登录失败" detail:ackStr view:self.view];
}

// 公聊消息
- (void)socketIO:(PLVSocketIO *)socketIO didReceivePublicChatMessage:(PLVSocketChatRoomObject *)chatObject {
    if (chatObject.eventType == PLVSocketChatRoomEventType_RELOGIN) {
        __weak typeof(self) weakSelf = self;
        UIAlertController *alertController = [UIAlertController alertControllerWithTitle:@"当前账号已在其他地方登录，您将被退出观看" message:nil preferredStyle:UIAlertControllerStyleAlert];
        [alertController addAction:[UIAlertAction actionWithTitle:@"确定" style:UIAlertActionStyleDefault handler:^(UIAlertAction * _Nonnull action) {
            [weakSelf shutdownViewController];
        }]];
        [self presentViewController:alertController animated:YES completion:nil];
        
        return;
    }
    
    [self.chatroomController addNewChatroomObject:chatObject];
    
    NSString *message = [[PLVLiveManager sharedLiveManager] handleChatroomObject:chatObject completion:^(BOOL isChatroom) {
        [self.chatroomController updateChatroom];
    }];
    if (message && self.danmuEnable) {
        [self.danmuLayer insertDML:message];    // 插入弹幕信息
    }
}

// 私聊消息
- (void)socketIO:(PLVSocketIO *)socketIO didReceivePrivateChatMessage:(PLVSocketChatRoomObject *)chatObject {
    [[PLVLiveManager sharedLiveManager] handleChatroomObject:chatObject completion:^(BOOL isChatroom) {
        if (self.privateChatController) {
            [self.privateChatController updateChatroom];
        }
    }];
}
```

