Large Layout Ad is mediation of standard units that can be configured from the PubNative dashboard. Large Layout Ad view contains a predefined set of icon, banner, title, description, CTA and disclosure view. You can choose an ad type from PubNative dashboard like video only, banner only or description-banner-icon etc.
You will get a fully created view in Large Layout that can be shown on screen using `show` method. If you want to remove an ad from the screen or you're exiting the activity, you can use `hide` method.

## Getting Started

* Before integrating Large Layout Ads in your app, you’ll need to go through the steps in our Getting started guide, create an account on PubNative and integrate the SDK into your project.
* Add a Large Layout Ad unit to your app in the PubNative dashboard.
* Make sure you have added the ad network SDKs you wish to use in your app.

For Large Layout Ads, first, you need to create a layout, then integrate lifecycle callbacks and load the ad. After these steps, you can start using it.

* [Create Large Layout](https://github.com/pubnative/pubnative-ios-sdk/wiki/Create-Large-Layout)
* [Integrate Lifecycle Callbacks for Large Layout](https://github.com/pubnative/pubnative-ios-sdk/wiki/Integrate-Lifecycle-Callbacks-for-Large-Layout)
* [Load Large Layout Ad](https://github.com/pubnative/pubnative-ios-sdk/wiki/Load-Large-Layout-Ad)
* [Use Large Layout Ad](https://github.com/pubnative/pubnative-ios-sdk/wiki/Use-Large-Layout-Ad)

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
largeLayout.trackDelegate = self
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
largeLayout.trackDelegate = self;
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

You can track the view status with callbacks using `PNLayoutViewDelegate`. But you should set delegate only when Layout already loaded.
You need to set listener as

_Swift:_
```swift
class YourClass: PNLayoutViewDelegate {
//...
largeLayout.viewDelegate = self
//...
func layoutDidShow(_ layout: PNLayout!) {
    // Layout shown
}
    
func layoutDidHide(_ layout: PNLayout!)
    // Layout hidden
}
```

_Objective-C:_
```objective-c
@interface YourClass () <PNLayoutViewDelegate>
//...
largeLayout.viewDelegate = self;
//...
- (void)layoutDidShow:(PNLayout *)layout
{
    // Layout shown
}
- (void)layoutDidHide:(PNLayout *)layout
{
    // Layout hidden
}
```

### 3. Load Ad

To load Large layout Ad

_Swift:_
```swift
largeLayout.load(withAppToken: "<YOUR_APP_TOKEN>", placement: "<YOUR_PLACEMENT>", delegate: self)
```

_Objective-C:_
```objective-c
[largeLayout loadWithAppToken:@"<YOUR_APP_TOKEN>" placement:@"<YOUR_PLACEMENT>" delegate:self];
```
For getting callbacks from `PNLayout`, you should implement `PNLayoutLoadDelegate` for your class. Once an ad is loaded, you will get a fully created view in Large Layout that can be shown on screen using `show` method. If you want to remove an ad from the screen, you can use `hide` method.

### 4. Use the ad

Once the PNLayoutLoadDelegate callback is invoked you can show the ad using the `show` method or hide externally using `hide`. Expect the user to close the ad by itself unless you have a specific need to hide it. If the ad is not ready any interaction with this method will do nothing

_Swift:_
```swift
// Use this to show the full screen interstitial
largeLayout.show()
// Use this to hide the full screen interstitial
largeLayout.hide()
```

_Objective-C:_
```objective-c
// Use this to show the full screen interstitial
[largeLayout show];
// Use this to hide the full screen interstitial
[largeLayout hide];
```