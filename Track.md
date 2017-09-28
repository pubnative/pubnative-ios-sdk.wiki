### Track ad

For confirming impressions of the ad and handling clicks, the `PNAdModel` has methods to automatically track the ad view items for confirming the impression, and handling to open the offer when the user interacts, you just need to specify the view that contains the ad along with each item to the `startTrackingView` method.

_Swift:_
```swift
pubnativeAdModel.startTrackingView(<AD_CONTAINER_VIEW_GROUP>, withViewController:<CONTROLLER>)
```

_Objective-C:_
```objective-c
[pubnativeAdModel startTrackingView:<AD_CONTAINER_VIEW_GROUP> withViewController:<CONTROLLER>];
```
If your ad is removed from the screen or you're exiting the activity, you'll need to stop the tracking process with the following method:

_Swift:_
```swift
pubnativeAdModel.stopTracking()
```

_Objective-C:_
```objective-c
[pubnativeAdModel stopTracking];
```

You can also set up a `PNAdModelDelegate` to listen for callbacks on the tracking process.

_Swift:_
```swift
class YourClass: PNAdModelDelegate {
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
```

_Objective-C:_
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
```