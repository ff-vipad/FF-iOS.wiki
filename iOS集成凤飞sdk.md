![](http://atwiki.staff.ifeng.com/Public/Uploads/2020-03-06/5e61d116912a1.png)#### 一、注册账户

* 登录 http://admin.vipads.com.cn 注册凤飞开发者账号

>打开主页面左侧菜单栏“余量配置”->“应用配置”,查找账户下注册是的“应用id”;  
打开主页面左侧菜单栏“余量配置”->“广告位配置”,查找账户下注册是的“广告位id”;

#### 二、获取SDK及集成
* 登录 https://vipads.com.cn/home 注册凤飞开发者账号

>打开主页面左侧菜单栏“系统设置”->“SDK下载”，选择下载聚合iOS SDK是专为苹果客户端开发者免费提供的移动广告优化工具，旨在帮助开发者轻松实现广告收益最大化。

* ##### SDK 包目录结构及使用方式

|  文件夹名称   | 备注  |
|  ----  | ----  |
|  FFAdSDK  | 必须要引入该文件夹中的所有文件；required  |
|FFAdSDKModule| 广告类型支持模块，可根据自己支持模块进行导入;optional|
|FFThirdPartySDK|引入你需要集成的第三方平台的sdk; optional|

* ##### Example: 

> 如上所述整个SDK可以被分为三层,根据下面的例子进行自己项目引入支持模块，例如您项目支持 穿山甲 的开屏、自渲染、激励视频，Mobvista 的全屏视频、激励视频，引入组合如下:
 
|  文件夹名称   | 选择导入libs（required ）  |
|  ----  | ----  |
|FFAdSDK|FFAdSDK.framework <br> FFAdSDK.bundle|
|FFAdSDKModule|FFAdSplash.framework <br> FFAdNative.framework <br> FFAdRewardVideo.framework <br> FFAdFullScreen.framework <br>FFAdTTAdapter.framework<br>FFAdMobvistaAdapter.framework|
|FFAdSDK|BUAdSDK.framework <br> BUAdSDK.bundle  <br> MTGSDK.framework <br> MTGSDKInterstitialVideo.framework <br> MTGSDKReward.framework|

* ##### 集成SDK

>项目中集成聚合SDK非常方便，从网站获取压缩包，解压完毕。您将在Finder中看到解压后的解压文件夹。 用Xcode中打开您的工程，把FFAdSDK文件夹拖到本地工程中，选择“Copy items if needed”，如下图:

<img src="![](http://atwiki.staff.ifeng.com/Public/Uploads/2020-03-06/5e61d116912a1.png)" width="75%">

* ##### 配置Xcode

>在项目设置中设置Other Linker Flags的值，并添加“-ObjC”标志；
 在工程中添加 FFAdSDK以及各广告依赖的 framework如下
 
 ```objc
libsqlite3.tbd										ImageIO.framework 
libz.tbd												MediaPlayer.framework
libc++.tbd											MessageUI.framework
Metal.framework								  QuartzCore.framework
MapKit.framework							    EventKit.framework
MobileCoreServices.framework			  EventKitUI.framework
libstdc++.tbd 									   Foundation.framework
PassKit.framework 							   Security.framework
Social.framework								  StoreKit.framework
AudioToolbox.framework					   SystemConfiguration.framework
AddressBook.framework 					   UIKit.framework
AVFoundation.framework					  Twitter.framework
AdSupport.framewok							AssetsLibrary.framework
CoreGraphics.framework 					 Accounts.framework
CoreLocation.framework					  WebKit.framework
CoreMedia.framework						   libxml2.tbd
CoreMotion.framework						 libz.1.2.5.tbd
CoreTelephony.framework 				   libresolv.tbd
CoreVideo.framework 
 ```

* ##### Xcode info.plist相关配置

```objc
/** 地理位置 **/
<key>NSLocationAlwaysUsageDescription</key>
<string></string>
<key>NSLocationWhenInUseUsageDescription</key>
<string>使用定位</string>
/** google admob 用户必须添加字段，value是谷歌平台给用户app生成的值 **/
<key>GADApplicationIdentifier</key>
<string>ca-app-pub-1783451424309499~6604177811</string>
```
