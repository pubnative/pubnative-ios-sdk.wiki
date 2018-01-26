To load Small Layout Ad;

**Swift:**
```swift
smallLayout.load(withAppToken: "<YOUR_APP_TOKEN>", placement: "<YOUR_PLACEMENT>", delegate: self)
```

**Objective-C:**
```objective-c
[smallLayout loadWithAppToken:@"<YOUR_APP_TOKEN>" placement:@"<YOUR_PLACEMENT>" delegate:self];
```
In order to get callbacks from **PNLayout**, you should implement **PNLayoutLoadDelegate** for your class. Once an ad is loaded, you will get a fully created view that can be placed in any view.

***
**[<- Integrate Lifecycle Callbacks for Small Layout](https://github.com/pubnative/pubnative-ios-sdk/wiki/Integrate-Lifecycle-Callbacks-for-Small-Layout)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-> Use Small Layout Ad](https://github.com/pubnative/pubnative-ios-sdk/wiki/Use-Small-Layout-Ad)**