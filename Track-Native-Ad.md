Once you have rendered your ad, you should make the model start tracking your view so we can confirm the impression and handle the clicks, this can be done with the following method from the **PNAdModel**

**Swift:**
```swift
pubnativeAdModel.startTrackingView(<AD_CONTAINER_VIEW>, with: <YOUR_CONTROLLER>)
```

**Objective-C:**
```objective-c
[pubnativeAdModel startTrackingView:<AD_CONTAINER_VIEW> withViewController:<YOUR_CONTROLLER>];
```

If your ad is removed from the screen or you're exiting the ViewController, you'll need to stop the tracking process with the following method:

**Swift:**
```swift
pubnativeAdModel.stopTracking()
```

**Objective-C:**
```objective-c
[pubnativeAdModel stopTracking];
```

You can also set up a `PNAdModelDelegate` to listen for callbacks on the tracking process.

**Swift:**
```swift
class YourClass: PNAdModelDelegate 
{
//...
pubnativeAdModel.delegate = self
//...
func pubantiveAdDidConfirmImpression(ad: PNAdModel!)
{
    //Impression was just recorded
}

func pubnativeAdDidClick(ad: PNAdModel!)
{
    //The ad was clicked, the ad will be opened right after this
}
//...
}
```

**Objective-C:**
```objective-c
@interface YourInterface () PNAdModelDelegate
//...
pubnativeAdModel.delegate = self;
//...
- (void)pubantiveAdDidConfirmImpression:(PNAdModel *)ad
{
    //Impression was just recorded
}

- (void)pubnativeAdDidClick:(PNAdModel *)ad
{
    //The ad was clicked, the ad will be opened right after this
}
//...
```

***
**[<- Fill View With Data](https://github.com/pubnative/pubnative-ios-sdk/wiki/Fill-View-With-Data)**