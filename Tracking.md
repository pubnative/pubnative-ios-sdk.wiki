For confirming impressions of the ad and handling clicks, the `PNAdModel` has methods to automatically track the ad view items for confirming the impression, and handling to open the offer when the user interacts, you just need to specify the view that contains the ad along with each item to the `startTrackingView` method.

**Swift:**
```swift
adModel.startTrackingView(<AD_CONTAINER_VIEW_GROUP>, withViewController:<CONTROLLER>)
```

**Objective-C:**
```objective-c
[adModel startTrackingView:<AD_CONTAINER_VIEW_GROUP> withViewController:<CONTROLLER>];
```
If your ad is removed from the screen or you're exiting the activity, you'll need to stop the tracking process with the following method:

**Swift:**
```swift
adModel.stopTracking()
```

**Objective-C:**
```objective-c
[adModel stopTracking];
```

You can also set up a `PNAdModelDelegate` to listen for callbacks on the tracking process.

**Swift:**
```swift
class YourClass: PNAdModelDelegate 
{
//...
adModel.delegate = self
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
adModel.delegate = self;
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