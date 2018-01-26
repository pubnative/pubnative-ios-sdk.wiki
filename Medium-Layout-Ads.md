Medium Layout Ad is a mediation of standard units that can be configured from the PubNative dashboard. Medium Layout Ad view contains a predefined set of icon, banner, title, description, CTA and disclosure view. You can choose an ad type from PubNative dashboard like video only, banner only or description-banner-icon etc.
Predefined fixed size for Medium layout ad view is **`320 x 250`**.

![Medium Layout](https://cloud.githubusercontent.com/assets/1582526/23458752/713b00d2-fea3-11e6-845c-833240a58d64.png)

## Getting Started

* Before integrating Medium Layout Ads in your app, you’ll need to go through the steps in our Getting started guide, create an account on PubNative and integrate the SDK into your project.
* Add a Medium Layout Ad unit to your app in the PubNative dashboard.
* Make sure you have added the ad network SDKs you wish to use in your app.

For Medium Layout Ads, first, you need to create a layout, then integrate lifecycle callbacks and load the ad. After these steps, you can start using it.

* [Create Medium Layout](https://github.com/pubnative/pubnative-ios-sdk/wiki/Create-Medium-Layout)
* [Integrate Lifecycle Callbacks for Medium Layout](https://github.com/pubnative/pubnative-ios-sdk/wiki/Integrate-Lifecycle-Callbacks-for-Medium-Layout)
* [Load Medium Layout Ad](https://github.com/pubnative/pubnative-ios-sdk/wiki/Load-Medium-Layout-Ad)
* [Use Medium Layout Ad](https://github.com/pubnative/pubnative-ios-sdk/wiki/Use-Medium-Layout-Ad)

***
**[<- Configure the iOS SDK](https://github.com/pubnative/pubnative-ios-sdk/wiki/Configure-the-iOS-SDK)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-> Large Layout Ads](https://github.com/pubnative/pubnative-ios-sdk/wiki/Large-Layout-Ads)**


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
mediumLayout.trackDelegate = self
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
mediumLayout.trackDelegate = self;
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

To load Medium layout Ad

_Swift:_
```swift
mediumLayout.load(withAppToken: "<YOUR_APP_TOKEN>", placement: "<YOUR_PLACEMENT>", delegate: self)
```

_Objective-C:_
```objective-c
[mediumLayout loadWithAppToken:@"<YOUR_APP_TOKEN>" placement:@"<YOUR_PLACEMENT>" delegate:self];
```
For getting callbacks from `PNLayout`, you should implement `PNLayoutLoadDelegate` for your class. Once an ad is loaded, You will get a fully created view that can be placed in any View.

### 4. Use the ad

Once the load callback is over, this layout returns, as a result, an initialized view that can be used inside your own ad container. Impressions and clicks are tracked directly from the SDK, but you need to call `startTrackingView` method so the layout starts listening for clicks and checking the ad on the screen. You can extract the view from `mediumLayout.viewController.view`.

Any interaction with this method without a previously loaded layout will do nothing.

_Swift:_
```swift
let layoutView = mediumLayout.viewController.view
// Inject the view into your view container
mediumLayout.startTrackingView()
```

_Objective-C:_
```
UIView *layoutView = mediumLayout.viewController.view;
// Inject the view into your view container
[mediumLayout startTrackingView];
```
It is highly recommended that if you have a scrolling view and you want to stop tracking the ad view (which is recommended when the ad disappears from the screen), you can use the `stopTrackingView` method

_Swift:_
```swift
mediumLayout.stopTrackingView()
```

_Objective-C:_
```objective-c
[mediumLayout stopTrackingView]
```