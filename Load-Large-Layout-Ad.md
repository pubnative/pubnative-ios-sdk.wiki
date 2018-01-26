To load Large Layout Ad;

**Swift:**
```swift
largeLayout.load(withAppToken: "<YOUR_APP_TOKEN>", placement: "<YOUR_PLACEMENT>", delegate: self)
```

**Objective-C:**
```objective-c
[largeLayout loadWithAppToken:@"<YOUR_APP_TOKEN>" placement:@"<YOUR_PLACEMENT>" delegate:self];
```
In order to get callbacks from **PNLayout**, you should implement **PNLayoutLoadDelegate** for your class. Once an ad is loaded, you will get a fully created view in Large Layout that can be shown on screen using `show()` method. If you want to remove an ad from the screen, you can use `hide()` method.

***
**[<- Integrate Lifecycle Callbacks for Large Layout](https://github.com/pubnative/pubnative-ios-sdk/wiki/Integrate-Lifecycle-Callbacks-for-Large-Layout)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-> Use Large Layout Ad](https://github.com/pubnative/pubnative-ios-sdk/wiki/Use-Large-Layout-Ad)**