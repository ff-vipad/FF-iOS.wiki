#### 一、登录账户下载sdk

* 进入凤飞官网登录凤飞开发者账号;

* 下载最新SDK;

* ##### SDK 包目录结构及使用方式

|  文件夹名称   | 备注  |
|  ----  | ----  |
|  FFAdSDK  | 必须要引入该文件夹中的所有文件；required  |
|FFAdSDKModule| 广告类型支持模块，可根据自己支持模块进行导入;optional|
|FFAdThirdPartyModule| 网盟支持模块，可根据自己支持模块进行导入;optional|
|FFThirdPartySDK|引入你需要集成的第三方平台的sdk; optional|

* ##### Example: 

> 如上所述整个SDK可以被分为以上多层,根据下面的例子进行自己项目引入支持模块，例如您项目支持 穿山甲 的开屏、自渲染、激励视频，Mobvista 的全屏视频、激励视频，引入组合如下:
 
|  文件夹名称   | 选择导入libs（required ）  |
|  ----  | ----  |
|FFAdSDK|FFAdSDK.framework //凤飞sdk <br> FFAdSDK.bundle //凤飞资源包|
|FFAdSDKModule|FFAdSplash.framework  //开屏广告 <br> FFAdNative.framework  //自渲染广告 <br> FFAdRewardVideo.framework  // 激励视频广告<br> FFAdFullScreen.framework  // 全屏视频广告|
|FFAdThirdPartyModule|FFAdTTAdapter.framework //穿山甲sdk 适配包 <br>FFAdMobvistaAdapter.framework // mobvistas dk 适配包|
|FFThirdPartySDK|// 穿山甲sdk<br>BUAdSDK.framework <br>BUFoundation.framework <br> BUAdSDK.bundle  <br> // Mobvista sdk <br>MTGSDK.framework <br> MTGSDKInterstitialVideo.framework <br> MTGSDKReward.framework|

* 飞凤广告形式包和第三方适配包注释：

|  文件夹名称   | 备注  |
|  ----  | ----  |
|  FFAdSDKModule  | FFAdBanner.framework // banner 广告 <br> FFAdDrawVideo.framework // 竖版视频广告 <br> FFAdExpress.framework // 模板信息广告 <br> FFAdFullScreen.framework // 全屏视频广告 <br>  FFAdInsert.framework // 插屏广告 <br> FFAdNative.framework // 自渲染广告 <br> FFAdRewardVideo.framework // 激励视频广告 <br> FFAdSplash.framework // 开屏广告 <br> FFAdStickVideo.framework // 贴片广告 |
|  FFAdThirdPartyModule  | FFAdAdmobAdapter.framework // 谷歌 sdk 适配包 <br> FFAdBaiduAdapter.framework // 百度 sdk 适配包 <br>  FFAdGDTAdapter.framework // 广点 sdk 适配包 <br> FFAdInMobiAdapter.framework // inmobi sdk 适配包 <br> FFAdMobvistaAdapter.framework // mobvista sdk 适配包 <br> FFAdSigmobAdapter.framework // sigmob sdk 适配包 <br> FFAdTTAdapter.framework // 穿山甲 sdk 适配包 <br> FFAdUnityAdAdapter.framework // UnityAd sdk 适配包 |
* ##### 集成SDK

>项目中集成聚合SDK非常方便，从网站获取压缩包，解压完毕。您将在Finder中看到解压后的解压文件夹。 用Xcode中打开您的工程，把FFAdSDK文件夹拖到本地工程中，选择“Copy items if needed”;

* ##### 运行环境配置

> 支持系统 iOS 8.0 及以上;
SDK编译环境 Xcode 9.3;
支持架构：i386, x86-64, armv7, armv7s, arm64

* ##### 配置Xcode

>在项目设置中设置Other Linker Flags的值，并添加“-ObjC”标志；
 在工程中添加 FFAdSDK以及各广告依赖的 framework如下
 
 ```objc
libsqlite3.tbd                   ImageIO.framework 
libz.tbd			 MediaPlayer.framework
libc++.tbd                       MessageUI.framework
Metal.framework                  QuartzCore.framework
MapKit.framework		 EventKit.framework
MobileCoreServices.framework	 EventKitUI.framework
libstdc++.tbd                    Foundation.framework
PassKit.framework                Security.framework
Social.framework	         StoreKit.framework
AudioToolbox.framework	         SystemConfiguration.framework
AddressBook.framework 		 UIKit.framework
AVFoundation.framework		 Twitter.framework
AdSupport.framewok		 AssetsLibrary.framework
CoreGraphics.framework 		 Accounts.framework
CoreLocation.framework		 WebKit.framework
CoreMedia.framework		 libxml2.tbd
CoreMotion.framework		 libz.1.2.5.tbd
CoreTelephony.framework 	 libresolv.tbd
CoreVideo.framework              libbz2.tbd
 ```

* ##### Xcode info.plist相关配置

```objc
/** AllowArbitraryLoads修改值为YES,SDK全面支持HTTPS,但有广告主素材存在非HTTPS情况 */
<key>NSAppTransportSecurity</key>
   <dict>
   <key>NSAllowsArbitraryLoads</key>
	<true/>
   </dict>
/** 地理位置 **/
<key>NSLocationAlwaysUsageDescription</key>
<string></string>
<key>NSLocationWhenInUseUsageDescription</key>
<string>使用定位</string>
/** google admob 用户必须添加字段，value是谷歌平台给用户app生成的值 **/
<key>GADApplicationIdentifier</key>
<string>ca-app-pub-1783451424309499~6604177811</string>
```
