To load Medium Layout Ad;

**Swift:**
```swift
mediumLayout.load(withAppToken: "<YOUR_APP_TOKEN>", placement: "<YOUR_PLACEMENT>", delegate: self)
```

**Objective-C:**
```objective-c
[mediumLayout loadWithAppToken:@"<YOUR_APP_TOKEN>" placement:@"<YOUR_PLACEMENT>" delegate:self];
```
In order to get callbacks from **PNLayout**, you should implement **PNLayoutLoadDelegate** for your class. Once an ad is loaded, you will get a fully created view that can be placed in any View.

***
**[<- Integrate Lifecycle Callbacks for Medium Layout](https://github.com/pubnative/pubnative-ios-sdk/wiki/Integrate-Lifecycle-Callbacks-for-Medium-Layout)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-> Use Medium Layout Ad](https://github.com/pubnative/pubnative-ios-sdk/wiki/Use-Medium-Layout-Ad)**