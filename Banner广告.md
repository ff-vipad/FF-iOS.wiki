#### 创建横幅广告
* ##### 嵌入Banner对象代码

> 在需要嵌入Banner的对象界面创建FFAdBannerView，填入appid和 广告位id，如

```objc
#import <FFAdSDK/FFAdBannerView.h>
@interface FFAdBannerCtrl ()<FFAdBannerViewDelegate>
@property (nonatomic, strong) FFAdBannerView *bannerView;
@end

@implementation FFAdBannerCtrl

- (void)viewDidLoad {
    [super viewDidLoad];
    _bannerView = [FFAdBannerView initAdViewWithAppId:@"appid" placementId:@"adid" delegate:self];
}

@end
```

* ##### 实现代理

> 查看FFAdBannerView Delegate方法，根据自己需求实现FFAdBannerViewDelegate相关方法，可以更灵活的控制bannerView，如下代码所示: 

```objc
@protocol FFAdBannerViewDelegate<NSObject>

@optional
/**
 *  banner 广告加载成功
 */
- (void)ffBannerViewDidReceived:(UIView *)bannerView;
/**
 *  banner 广告载入失败
 */
- (void)ffBannerViewFailToReceived:(NSObject*)error;

/**
 *  banner 曝光回调
 */
- (void)ffBannerViewWillExposure;

/**
 *  banner 点击回调
 */
- (void)ffBannerViewClicked;

/**
 *  banner 关闭回调
 */
- (void)ffBannerViewWillClose;

@end
```
