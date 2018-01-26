Small layout Ad is mediation of standard units that can be configured from the PubNative dashboard. Small layout ad view contains a predefined set of icon, banner, title, description, CTA and disclosure view. You can choose an ad type from PubNative dashboard like banner only, description-banner-icon or, title-icon-description etc.
Predefined fixed size for Small layout ad view is **`320 x 80`**.

![Small Layout](https://cloud.githubusercontent.com/assets/1582526/23458755/764c0fda-fea3-11e6-90b8-5ad35eaf0f6b.png)

## Getting Started

* Before integrating small layout ads in your app, you’ll need to go through the steps in our Getting started guide, create an account on PubNative and integrate the SDK into your project.
* Add a small layout ad unit to your app in the PubNative dashboard.
* Make sure you have added the ad network SDKs you wish to use in your app.

For Small Layout Ads, first, you need to create a layout, then integrate lifecycle callbacks and load the ad. After these steps, you can start using it.

* [Create Small Layout]()
* [Integrate Lifecycle Callbacks for Small Layout]()
* [Load Small Layout Ad]()
* [Use Small Layout Ad]()

***
**[<- Configure the iOS SDK](https://github.com/pubnative/pubnative-ios-sdk/wiki/Configure-the-iOS-SDK)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-> Medium Layout Ads](https://github.com/pubnative/pubnative-ios-sdk/wiki/Medium-Layout-Ads)**

***
## Integration
### 1. Create Layout
You can create predefined small layout ad request using `PNSmallLayout`

_Swift:_
```swift
let smallLayout = PNSmallLayout()
```

_Objective-C:_
```objective-c
PNSmallLayout *smallLayout = [[PNSmallLayout alloc] init];
```

### 2. Integrate lifecycle Callbacks

You can track the load process, user interaction and ad behavior with callbacks using `PNLayoutLoadDelegate`.

_Swift:_
```swift
class YourClass: PNLayoutLoadDelegate {
//...
func layoutDidFinishLoading(_ layout: PNLayout!)
{
    // Layout loaded
}
func layout(_ layout: PNLayout!, didFailLoading error: Error!)
{
    // Layout load failed
}
```

_Objective-C:_
```objective-c
@interface YourClass () <PNLayoutLoadDelegate>
//...
- (void)layoutDidFinishLoading:(PNLayout *)layout
{
    // Layout loaded
}
- (void)layout:(PNLayout *)layout didFailLoading:(NSError *)error
{
    // Layout load failed
}
```

You can track the tracking process, user interaction and ad behavior with callbacks using `PNLayoutTrackDelegate`. But you should set delegate only when Layout already loaded.
You need to set listener as

_Swift:_
```swift
class YourClass: PNLayoutTrackDelegate {
//...
smallLayout.trackDelegate = self
//...
func layoutTrackClick(_ layout: PNLayout!) {
    // Layout click tracked
}
    
func layoutTrackImpression(_ layout: PNLayout!) {
    // Layout impression tracked
}
```

_Objective-C:_
```objective-c
@interface YourClass () <PNLayoutTrackDelegate>
//...
smallLayout.trackDelegate = self;
//...
- (void)layoutTrackImpression:(PNLayout *)layout
{
    // Layout impression tracked
}
- (void)layoutTrackClick:(PNLayout *)layout
{
    // Layout click tracked
}
```

### 3. Load Ad

To load Small layout Ad

_Swift:_
```swift
smallLayout.load(withAppToken: "<YOUR_APP_TOKEN>", placement: "<YOUR_PLACEMENT>", delegate: self)
```

_Objective-C:_
```objective-c
[smallLayout loadWithAppToken:@"<YOUR_APP_TOKEN>" placement:@"<YOUR_PLACEMENT>" delegate:self];
```
For getting callbacks from `PNLayout`, you should implement `PNLayoutLoadDelegate` for your class. Once an ad is loaded, You will get a fully created view that can be placed in any View.

### 4. Use the ad

Once the load callback is over, this layout returns, as a result, an initialized view that can be used inside your own ad container. Impressions and clicks are tracked directly from the SDK, but you need to call `startTrackingView` method so the layout starts listening for clicks and checking the ad on the screen. You can extract the view from `smallLayout.viewController.view`.

Any interaction with this method without a previously loaded layout will do nothing.

_Swift:_
```swift
let layoutView = smallLayout.viewController.view
// Inject the view into your view container
smallLayout.startTrackingView()
```

_Objective-C:_
```
UIView *layoutView = smallLayout.viewController.view;
// Inject the view into your view container
[smallLayout startTrackingView];
```
It is highly recommended that if you have a scrolling view and you want to stop tracking the ad view (which is recommended when the ad disappears from the screen), you can use the `stopTrackingView` method

_Swift:_
```swift
smallLayout.stopTrackingView()
```

_Objective-C:_
```objective-c
[smallLayout stopTrackingView]
```