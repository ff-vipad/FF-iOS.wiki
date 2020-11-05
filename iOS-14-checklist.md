#### iOS 14 & Xcode 12

* 应用编译环境升级至 Xcode 12.0 及以上版本;
*  升级 iOS SDK 3.3.0 及以上版本，提供了 iOS 14 与 SKAdNetwork 支持;
* 将凤飞 SKAdNetwork ID 添加到 info.plist 中，以保证 SKAdNetwork 的正确运行;

```objc
<key>SKAdNetworkItems</key>
<array>
    <!---穿山甲 skad id-->
    <dict>
      <key>SKAdNetworkIdentifier</key>
      <string>238da6jt44.skadnetwork</string>
    </dict>
    <dict>
      <key>SKAdNetworkIdentifier</key>
      <string>22mmun2rn5.skadnetwork</string>
    </dict>
    <!-- mobvista skad id -->
    <dict>
      <key>SKAdNetworkIdentifier</key>
      <string>KBD757YWX3.skadnetwork</string>
    </dict>
    <!-- sigmob skad id-->
    <dict>
        <key>SKAdNetworkIdentifier</key>
        <string>58922NB4GD.skadnetwork</string>
    </dict>
</array>
```

##### 关于 iOS 14 AppTrackingTransparency ⚠️⚠️⚠️

> 支持苹果 ATT：从 iOS 14 开始，在应用程序调用 App Tracking Transparency 向用户提跟踪授权请求之前，IDFA 将不可用。 如果应用未提出此请求，应用获取到的 IDFA 将自动清零，可能会导致您的广告收入的降低

⚠️ 要获取 App Tracking Transparency 权限，请更新您的 Info.plist，添加 NSUserTrackingUsageDescription 字段和自定义文案描述。代码示例：
```objc
<key>NSUserTrackingUsageDescription</key>
<string>需要获取您设备的广告标识符，以为您提供更好的广告体验</string>
```

⚠️ 要向用户申请权限时，请调用 `requestTrackingAuthorizationWithCompletionHandler:`，我们建议您申请权限后在请求广告，以便准确获得用户的授权。
```objc
#import <AppTrackingTransparency/ATTrackingManager.h>
@implementation AppDelegate

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    if (@available(iOS 14, *)) {
        [ATTrackingManager requestTrackingAuthorizationWithCompletionHandler:^(ATTrackingManagerAuthorizationStatus status) {
        }];
	}
}
```

#### 请注意：

⚠️ 1. App Tracking Transparency（ATT）适用于请求用户授权，访问与应用相关的数据以跟踪用户或设备。 访问 https://developer.apple.com/documentation/apptrackingtransparency 了解更多信息。

⚠️ 2. SKAdNetwork（SKAN）是 Apple 的归因解决方案，可帮助广告客户在保持用户隐私的同时衡量广告活动。 使用 Apple 的 SKAdNetwork 后，即使 IDFA 不可用，广告网络也可以正确获得应用安装的归因结果。 访问 https://developer.apple.com/documentation/storekit/skadnetwork 了解更多信息。

