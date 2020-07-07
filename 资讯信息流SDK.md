#### 资讯信息流

* ##### 嵌入资讯信息流频道数据

> 在需要嵌入资讯信息流的对象页面创建FFAdInfoChannelMgr，填入内容id(Proid)参数，并在成功和失败回调中做处理，如代码所示:

```objc
#import <FFAdSDK/FFAdInfoChannelMgr.h>
#import <FFAdSDK/FFAdInfoFlowData.h>

@interface FFAdInfoMainCtrl ()<UIScrollViewDelegate,FFAdInfoChannelDelegate>

@property (nonatomic, strong) NSMutableArray        *infoCtrlArr;
@property (nonatomic, strong) FFAdInfoChannelMgr    *channelMgr;

@end

@implementation FFAdInfoMainCtrl

- (void)viewDidLoad {
    
    [super viewDidLoad];
    self.view.backgroundColor = [UIColor whiteColor];
    self.infoCtrlArr = [NSMutableArray array];
    CGFloat naviHeight = self.navigationController ? self.navigationController.navigationBar.height : 30;
    _kUpMargin = [UIApplication sharedApplication].statusBarFrame.size.height + naviHeight;
    self.channelMgr = [FFAdInfoChannelMgr initWithProid:Proid delegate:self];
    [self.channelMgr loadChannelData];
}

/**
 * 讯息流数据s加载 成功
*/
- (void)ffInfoChannelSuccess:(NSArray<FFAdInfoChannelData> *)channelArr
{
    titleArray = channelArr;
    [self createTitleScrollView];
    [self createButtonLine];
    [self createContentScrollview];
}
/**
 * 讯息流数据加载 失败
*/
- (void)ffInfoChannelLoadFail:(NSObject *)error
{
    NSLog(@"获取频道信息失败~")
}

```

* ##### 嵌入资讯信息流数据和广告

> 在需要嵌入资讯信息流的对象页面创建FFAdInfosFlowMgr，填入appid参数，在-(void)loadInfosFlow方法中传入 cid/Proid/action参数，并在成功和失败回调中做处理，如代码所示:

```objc
#import <FFAdSDK/FFAdInfosFlowMgr.h>
#import <FFAdSDK/FFAdInfoFlowData.h>

@interface FFAdInfosFlowCtrl ()<UITableViewDataSource, UITableViewDelegate, FFAdInfosFlowDelegate>

@property (nonatomic, strong) UITableView       *listView;
@property (nonatomic, strong) NSMutableArray    *listArr;
@property (nonatomic, strong) FFAdInfosFlowMgr  *infosFlwoMgr;

@end

@implementation FFAdInfosFlowCtrl

- (void)viewDidLoad {
    [super viewDidLoad];
    [self initConfig];
}

- (void)initConfig
{
    self.view.backgroundColor = [UIColor whiteColor];
    self.listArr = [NSMutableArray array];
    self.listView = [[UITableView alloc] initWithFrame:CGRectZero style:UITableViewStylePlain];
    self.listView.dataSource = self;
    self.listView.delegate = self;
    self.listView.sectionFooterHeight = 0.f;
    self.listView.sectionHeaderHeight = 0.f;
    self.listView.separatorStyle = UITableViewCellSeparatorStyleNone;
    [self.listView registerClass:[FFAdInfosFlowCell class] forCellReuseIdentifier:FFAdInfosFlowCellID];
    [self.view addSubview:self.listView];
    [self.listView mas_makeConstraints:^(MASConstraintMaker *make) {
        make.edges.equalTo(self.view);
    }];
    
    WeakPtr(weakPtr, self);
    MJRefreshNormalHeader *header = [MJRefreshNormalHeader headerWithRefreshingBlock:^{
        [weakPtr.listArr removeAllObjects];
        [weakPtr loadData:DOWN];
    }];
    MJRefreshBackNormalFooter *footer = [MJRefreshBackNormalFooter footerWithRefreshingBlock:^{
        [weakPtr loadData:UP];
    }];
    [header setTitle:@"下拉刷新" forState:MJRefreshStateIdle];
    [header setTitle:@"松手刷新" forState:MJRefreshStatePulling];
    [header setTitle:@"正在刷新数据" forState:MJRefreshStateRefreshing];
    [footer setTitle:@"点击或上拉刷新" forState:MJRefreshStateIdle];
    [footer setTitle:@"加载中 ..." forState:MJRefreshStateRefreshing];
    [footer setTitle:@"(∩_∩) 没有更多数据啦！" forState:MJRefreshStateNoMoreData];
    self.listView.mj_header = header;
    self.listView.mj_footer = footer;
    self.infosFlwoMgr = [FFAdInfosFlowMgr initWithAppId:kAdAppid delegate:self];
    [self loadData:DEFAULT];
}

- (void)loadData:(ActionType )action
{
    [self.infosFlwoMgr loadInfosFlow:self.channelData.cid proid:Proid action:action];
}

- (void)ffInfosFlowLoadSuccess:(NSArray<FFAdInfoFlowData> *)nativeList
{
    for (FFAdInfoFlowData *infoData in nativeList) {
        // 广告形式
        if (infoData.viewType == ad) {
            infoData.index = [nativeList indexOfObject:infoData] + self.listArr.count;
            FFAdNativeMgr *nativeMgr = [FFAdNativeMgr initWithAppId:infoData.appid
                                                        placementId:infoData.adid
                                                           delegate:self
                                                           viewSize:CGSizeMake(SCR_WIDTH, SCR_WIDTH/(375.f/160.f))];
            [self.nativeListDict setObject:infoData forKey:nativeMgr];
        }
    }
    dispatch_async(dispatch_get_main_queue(), ^{
        [self endRefresh];
        [self.listArr addObjectsFromArray:nativeList];
        [self.listView reloadData];
    });
}

- (void)ffInfosFlowLoadFail:(NSObject *)error
{
    [self endRefresh];
    [WHToast showMessage:[NSString stringWithFormat:@"资讯信息加载失败~ errMsg=%@",error] duration:Toat_Duration finishHandler:nil];
}

- (void)endRefresh
{
    [self.listView.mj_header endRefreshing];
    [self.listView.mj_footer endRefreshing];
}

#pragma mark - FFAdNativeViewDelegate -------------------------------
/**
 *  原生广告加载广告数据成功回调，返回为FFAdNativeAd对象的数组
 */
- (void)ffNativeAdLoadSuccess:(FFAdNativeMgr *)nativeAd nativeAdArray:(NSArray *)nativeAdArray
{
    //[WHToast showMessage:@"自渲染信息流加载成功~" duration:Toat_Duration finishHandler:nil];
    dispatch_async(dispatch_get_main_queue(), ^{
        FFAdNativeAd *nativeInfo = nativeAdArray.firstObject;
        FFAdInfoFlowData *infoDataAd = [self.nativeListDict objectForKey:nativeAd];
        if (nativeInfo.data.modelType == FFAdModeTypeVideoAd) {
            FFAdCustomView *adDrawVideoView = [[FFAdCustomView alloc] initWithFrame:CGRectMake(0, 0, SCR_WIDTH, SCR_WIDTH * (9.f/16.f))];
            [adDrawVideoView registerAdView:@[adDrawVideoView]
                                   delegate:self data:nativeInfo
                                         vc:self];
            adDrawVideoView.nativeAdRelatedView.videoAdView.delegate = self;
            adDrawVideoView.nativeAdRelatedView.videoAdView.size = adDrawVideoView.size;
            adDrawVideoView.nativeAdRelatedView.rootViewController = self;
            UILabel *sourceLbl = [[UILabel alloc] init];
            [adDrawVideoView addSubview:sourceLbl];
            sourceLbl.text = nativeInfo.data.source;
            sourceLbl.font = [UIFont systemFontOfSize:9];
            sourceLbl.textColor = UIColorHex(0x2576D1);
            sourceLbl.textAlignment = NSTextAlignmentCenter;
            sourceLbl.layer.borderColor = UIColorHex(0x2576D1).CGColor;
            sourceLbl.layer.borderWidth = 0.4f;
            sourceLbl.layer.cornerRadius = 2.f;
            sourceLbl.frame = CGRectMake(adDrawVideoView.x + 10, adDrawVideoView.height - 25.f, 50.f, 15.f);
            if (self.listArr.count > infoDataAd.index) {
                [self.listArr replaceObjectAtIndex:infoDataAd.index withObject:adDrawVideoView];
            }
        }
        else{
            FFAdCustomView *cumtoView = [[FFAdCustomView alloc] initWithFrame:CGRectMake(0, 0, 1, 1)];
            cumtoView.backgroundColor = [UIColor whiteColor];
            [cumtoView registerAdView:@[cumtoView]
                             delegate:self data:nativeInfo
                                   vc:FFAPPDELEGATE.window.rootViewController];
            if (self.listArr.count > infoDataAd.index) {
                [self.listArr replaceObjectAtIndex:infoDataAd.index withObject:cumtoView];
            }
        }
        [self.listView reloadData];
    });
}

/**
 *  原生广告加载广告数据失败回调
 */
- (void)ffNativeAdLoadFail:(FFAdNativeMgr *)nativeAd error:(NSObject *)error
{
    dispatch_async(dispatch_get_main_queue(), ^{
        [WHToast showMessage:[NSString stringWithFormat:@"自渲染加载失败~ errMsg=%@",error] duration:Toat_Duration finishHandler:nil];
    });
}

- (NSInteger)tableView:(UITableView *)tableView numberOfRowsInSection:(NSInteger)section
{
    return _listArr.count;
}

- (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath
{
    FFAdInfosFlowCell *cell = [tableView dequeueReusableCellWithIdentifier:FFAdInfosFlowCellID];

    FFAdInfoFlowData *bindData = _listArr[indexPath.row];
    cell.model = bindData;
    //BindView 一定要是UIView类型的Adview 比如demo 中的cell.adView
    [_infosFlwoMgr onExposeBindView:cell.adView bindData:bindData];
    if (indexPath.row % 2 == 0) {
        cell.contentView.backgroundColor = UIColorHex(0x296eb1);
    }
    else{
        cell.contentView.backgroundColor = UIColorHex(0xa53134);
    }
    return cell;
    
}

- (void)tableView:(UITableView *)tableView didSelectRowAtIndexPath:(NSIndexPath *)indexPath
{
    FFAdInfosFlowCell *cell = [tableView cellForRowAtIndexPath:indexPath];
    FFAdInfoFlowData *bindData = _listArr[indexPath.row];
    [_infosFlwoMgr onClickHandler:cell bindData:bindData];
}

- (CGFloat)tableView:(UITableView *)tableView heightForRowAtIndexPath:(NSIndexPath *)indexPath
{
    FFAdInfoFlowData *model = _listArr[indexPath.row];
    switch (model.viewType) {
        case bigimg:
        {
            return SCR_WIDTH/(375.f/269.f);
        }
            break;
        case slideimg:
        {
            return SCR_WIDTH/(375.f/151.f);
        }
            break;
        case titleimg:
        {
            return SCR_WIDTH/(375.f/104.f);
        }
            break;
        default:
            break;
    }
    return 0.01f;
}

@end

```

* #####  资讯信息流 Delegate

```
@protocol FFAdInfosFlowDelegate <NSObject>

@optional

/**
 * 讯息流数据s加载 成功
*/
- (void)ffInfosFlowLoadSuccess:(NSArray<FFAdInfoFlowData> *)nativeList;

/**
 * 讯息流数据加载 失败
*/
- (void)ffInfosFlowLoadFail:(NSObject *)error;

/**
 * 讯息流曝光
*/
- (void)ffInfoFlowExposure;

/**
 * 讯息流点击
 */
- (void)ffInfoFlowClicked;

/**
 * 讯息流落地页关闭
 */
- (void)ffInfoFlowDismissDetail;

@end

```

* ##### Model说明


|字段|类型|注释|
|:----      |:-------       |:--- |
|id      |String       |文章ID |
|title      |String       |资讯标题 |
|thumbnail  |String       |资讯图片 |
|view       |String       |展示样式:titleimg 图文，bigimg 大图，slideimg 多图  |
|viewType|NSInteger| 显示type: titleimg = 1, bigimg = 2, 	slideimg = 3|
|iimage     |List<String> |样式slideimg时展示的图片列表   |

* 备注：titleimg图文，slideimg3图，bigimg大图

