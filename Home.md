Welcome to the polyv-prtc-iossdk-demo wiki!
# 快速集成

##  1 导入SDK
### 1.1 使用 CocoaPods 自动集成
``` 
  platform :ios, '9.0'
  source 'https://github.com/CocoaPods/Specs.git'
  target 'Your App' do
  	use_frameworks!
	pod 'PRTCSDK_iOS', '~> 1.8.0.1'
  end
```
### 1.2 手动导入 SDK 
> 手动导入

* SDK 下载 [PRTCSDK_iOS-1.8.0.1](https://repo.polyv.net/ios/download/prtc/PRTCSDK_iOS-1.8.0.1+210511.zip)

```
Add Files to "Your targets" -> [`pwd`/PRTCSDK_iOS/Framework/PRTCSDK_iOS.framework]
```

> 添加系统依赖库

```
进入 TARGETS > Project Name > General > Frameworks, Libraries, and Embedded Content 菜单
点击 +，分别添加 CFNetwork.framework, Security.framework, OpenGLES.framework, GLKit.framework, VideoToolbox.framework和libicucore.tdb，libc++.tdb
```
### 1.3 工程配置
> Enable Bitcode

- 默认支持Bitcode

> 多媒体权限

```
	<key>NSCameraUsageDescription</key>
	<string>需要访问你的摄像头</string>
	<key>NSMicrophoneUsageDescription</key>
	<string>需要访问你的麦克风</string>
```
 

## 2 初始化 
建议在初始化 App 的同时，初始化 SDK。


### 2.1 导入 SDK 头文件
    //objective-c
    <PRTCSDK_iOS/PRTCSDK_iOS.h> 
    
    //swift
    import PRTCSDK_iOS
### 2.2. 设置 userId 和 roomId，获取AppID；
### 2.3 初始化PRTCEngine 并设置代理以接收相关回调信息；
    //objective-c
    PRTCEngine *engine = [[PRTCEngine alloc] initWithUserId:userId  appId:appId roomId:roomId]];
    engine.delegate = self;
    
     //swift
     PRTCEngine *engine = PRTCEngine.init(userId:userId, appId: appId, roomId:roomId , appKey: appKey, token:token)
     self.engine?.delegate = self
### 2.4 配置参数
初始化完成后，即可调用 SDK相关接口，实现对应功能。使用之前需要对SDK进行相关设置，如果不设置也可以，系统将会采用默认值。
    
    //objective-c
    self.engine.isAutoPublish = YES;//加入房间后将自动发布本地音视频 默认为YES
    self.engine.isAutoSubscribe = YES;//加入房间后将自动订阅远端音视频 默认为YES
    self.engine.isOnlyAudio = NO;//将启用纯音频模式 默认为NO
    self.engine.isDebug = NO;//是否开启日志
    self.engine.videoProfile = PRTCEngine_VideoProfile_360P_1;//设置视频分辨率
    self.engine.streamProfile = PRTCEngine_StreamProfileAll;//设置流权限
    self.engine.isTrackVolume = YES// 开启音量检测，默认为NO
    

    
    //swift
    self.engine?.isAutoPublish = ture;//加入房间后将自动发布本地音视频 默认为ture
    self.engine?.isAutoSubscribe = ture;//加入房间后将自动订阅远端音视频 默认为ture
    self.engine?.isOnlyAudio = false;//将启用纯音频模式 默认为false
    self.engine?.isDebug = false;//是否开启日志
    self.engine?.videoProfile = ._VideoProfile_360P_1;//设置视频分辨率
    self.engine?.streamProfile = .streamProfileAll;//设置流权限

## 3 加入房间

    //objective-c
    [self.engine joinRoomWithcompletionHandler:^(NSData *data, NSUrlResponse *response, NSError error) {
    }];
    
    //swift
    self.engine?.joinRoomWithcompletionHandler({(data, response, error) -> Void in})
## 4 发布本地流
* 自动发布模式下，joinRoom成功后，即可发布本地流，无需再次调用publish接口；
* 手动发布模式下，joinRoom成功后，可通过下述接口发布本地流；
        
        //objective-c
        [self.engine publish];
        
        //swift
        self.engine?.publish()
* 发布过程中可以监听以下事件获取发布状态，根据状态调用渲染或其他接口即可。

        //objective-c
        - (void)PRTCEngine:(PRTCEngine *)manager didChangePublishState:(PRTCEnginePublishState)publishState {
            switch (publishState) {
                        case PRTCEnginePublishStateUnPublish:
                            self.isConnected = NO;
                        break;
                        case PRTCEnginePublishStatePublishing: {
                            [self.bottomButton setTitle:@"正在发布..." forState:UIControlStateNormal];
                        }
                        break;
                        case PRTCEnginePublishStatePublishSucceed:{
                            self.isConnected = YES;
                            [self.view makeToast:@"发布成功" duration:1.5 position:CSToastPositionCenter];
                            [self.bottomButton setTitle:@"发布成功" forState:UIControlStateNormal];
                        }
                        break;
                        case PRTCEnginePublishStateRepublishing: {
                            [self.bottomButton setTitle:@"正在重新发布..." forState:UIControlStateNormal];
                        }
                        break;
                        case PRTCEnginePublishStatePublishFailed: {
                        self.isConnected = NO;
                            [self.bottomButton setTitle:@"开始发布" forState:UIControlStateNormal];
                        }
                        break;
                        case PRTCEnginePublishStatePublishStoped: {
                        self.isConnected = NO;
                            [self.view makeToast:@"发布已停止" duration:1.5 position:CSToastPositionCenter];
                            [self.bottomButton setTitle:@"开始发布" forState:UIControlStateNormal];
                        }
                        break;
                        default:
                        break;
                    }                               
                }
                
        //swift
        func PRTCEngine(_ manager: PRTCEngine, didChange publishState: PRTCEnginePublishState) {
            switch publishState {
                case .unPublish:
                    self.isConnected = false
                case .publishing:
                    CBToast.showToastAction(message: "正在发布...")
                case .publishSucceed:
                    CBToast.showToastAction(message: "发布成功")
                    self.isConnected = true;
                    self.bottomButton?.setTitle("发布成功", for: .normal)
                case .republishing:
                    self.bottomButton?.setTitle("正在重新发布...", for: .normal)
                case .publishFailed:
                    self.isConnected = false;
                    CBToast.showToastAction(message: "开始发布")
                case .publishStoped:
                    self.isConnected = false;
                    CBToast.showToastAction(message: "发布已停止")
                    self.bottomButton?.setTitle("开始发布", for: .normal)
                default:
                break
            }
        }
## 5 取消发布本地流

    //objective-c
    [self.engine unPublish];
    
    //swift
    self.engine?.unPublish()
## 6 订阅远程流
* 自动订阅模式下，joinRoom成功后，即可订阅远程流，无需再次调用subscribeMethod接口；\\
* 手动订阅模式下，joinRoom成功后，可通过下述接口订阅远程流；\\

        //objective-c
        [self.engine subscribeMethod:remoteStream];
        
        //swift
        self.engine?.subscribeMethod(remoteStream)
* 订阅成功，在回调事件中调用渲染接口即可。

        //objective-c
        -(void)PRTCEngine:(PRTCEngine *)channel didSubscribe:(PRTCStream *)stream{
            [self reloadVideos];
        }
        
        //swift
        func PRTCRtcEngine(_ channel: PRTCEngine, didSubscribe stream: PRTCStream) {
            self.reloadVideos()
        }
## 7 取消订阅远程流

    //objective-c
    [self.engine unSubscribeMethod:remoteStream];
    
    //swift
    self.engine?.unSubscribeMethod(remoteStream)
    
## 8 开始视频录制
* 配置视频录制相关参数，开始视频录制

        //objective-c
        PRTCRecordConfig *recordConfig = [PRTCRecordConfig new];
        recordConfig.mainviewid = userId;  //主窗口位置用户id
        recordConfig.mimetype = 3;         //录制类型  1 音频 2 视频 3 音频+视频
        recordConfig.mainviewmt = 1;       //主窗口的媒体类型 1 摄像头 2 桌面
        recordConfig.bucket = @"prtc-test";//存储地址的名称
        recordConfig.region = @"cn-bj";    //所属的region
        recordConfig.watermarkpos = 1;     //水印的位置
        recordConfig.width = 360;          //录制视频的宽
        recordConfig.height = 480;         //录制视频的高
        recordConfig.isaverage = YES;      //是否均分
        recordConfig.waterurl = @"http://prtc-living-test.cn-bj.ufileos.com/test.png";//watertype 2时代表图片水印url 、watertype 3代表水印文字
        recordConfig.watertype = 1;        //1 (时间水印) 、 2 (图片水印) 、 3（文字水印)
        recordConfig.wtemplate = 9;        //模板
        [self.engine startRecord:recordConfig];   

        //swift
        let recordConfig = PRTCRecordConfig.init()
        recordConfig.mainviewid = userId;   //主窗口位置用户id
        recordConfig.mimetype = 3;          //录制类型  1 音频 2 视频 3 音频+视频
        recordConfig.mainviewmt = 1;        //主窗口的媒体类型 1 摄像头 2 桌面
        recordConfig.bucket = "prtc-test";  //存储地址的名称
        recordConfig.region = "cn-bj";      //所属的region
        recordConfig.watermarkpos = 1;      //水印的位置
        recordConfig.width = 360;           //录制视频的宽
        recordConfig.height = 480;          //录制视频的高
        recordConfig.isaverage = YES;       //是否均分
        recordConfig.waterurl = @"http://prtc-living-test.cn-bj.ufileos.com/test.png";//watertype 2时代表图片水印url 、watertype 3代表水印文字
        recordConfig.watertype = 1;         //1 (时间水印) 、 2 (图片水印) 、 3（文字水印)
        recordConfig.wtemplate = 9;         //模板
        self.engine?.startRecord(recordConfig)

* 视频录制开始的回调方法会包含自动生成的视频录制文件存放地址，如下方式获取：

        //objective-c
        -(void)PRTCEngine:(PRTCEngine *)manager startRecord:(NSDictionary *)recordResponse{
            [self.view makeToast:[NSString stringWithFormat:@"视频录制文件:%@",recordResponse[@"FileName"]] duration:3.0     position:CSToastPositionCenter];
        }

        //swift
        func PRTCEngine(_ manager: PRTCEngine, startRecord recordResponse: [AnyHashable : Any]) {
            CBToast.showToastAction(message: NSString(format: "视频录制文件:%@", recordResponse["FileName"] as! CVarArg))
        }  

## 9 停止视频录制
    //objective-c
    [self.manager stopRecord];
    
    //swift
    self.manager?.stopRecord()
    
## 10 离开房间
    //objective-c
    [self.engine leaveRoom];   
    
    //swift
    self.engine?.leaveRoom()
    
# 编译、运行，开始体验吧！