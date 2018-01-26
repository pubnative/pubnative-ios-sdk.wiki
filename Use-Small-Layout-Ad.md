Once the load callback is over, this layout returns, as a result, an initialized view that can be used inside your own ad container. Impressions and clicks are tracked directly from the SDK, but you need to call `startTrackingView()` method so the layout starts listening for clicks and checking the ad on the screen. You can extract the view from `smallLayout.viewController.view`.

Any interaction with this method without a previously loaded layout will do nothing.

**Swift:**
```swift
let layoutView = smallLayout.viewController.view
// Inject the view into your view container
smallLayout.startTrackingView()
```

**Objective-C:**
```objective-c
UIView *layoutView = smallLayout.viewController.view;
// Inject the view into your view container
[smallLayout startTrackingView];
```
It is highly recommended that if you have a scrolling view and you want to stop tracking the ad view (which is recommended when the ad disappears from the screen), you can use the `stopTrackingView()` method.

**Swift:**
```swift
smallLayout.stopTrackingView()
```

**Objective-C:**
```objective-c
[smallLayout stopTrackingView];
```
***
**[<- Load Small Layout Ad](https://github.com/pubnative/pubnative-ios-sdk/wiki/Load-Small-Layout-Ad)**