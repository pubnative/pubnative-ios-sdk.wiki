Once the load callback is invoked you can show the ad using the `show()` method or hide externally using `hide()`. Expect the user to close the ad by itself unless you have a specific need to hide it. If the ad is not ready any interaction with this method will do nothing.

**Swift:**
```swift
// Use this to show the fullscreen interstitial
largeLayout.show()
// Use this to hide the fullscreen interstitial
largeLayout.hide()
```

**Objective-C:**
```objective-c
// Use this to show the fullscreen interstitial
[largeLayout show];
// Use this to hide the fullscreen interstitial
[largeLayout hide];
```

***
**[<- Load Large Layout Ad](https://github.com/pubnative/pubnative-ios-sdk/wiki/Load-Large-Layout-Ad)**