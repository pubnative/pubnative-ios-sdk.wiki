There are certain parameters that should be configured in the SDK before doing any type of interaction with it. Ensure to configure these parameters only 1 per session.

## If your app is COPPA compliant:

**Swift:**
```swift
Pubnative.setCoppaMode(boolean)
```

**Objective-C:**
```objective-c
[Pubnative setCoppa:BOOL];
```

## Targeting

If you want to improve targeting, first configure the **PNAdTargetingModel** object that you want to pass on and then invoke the following method:

**Swift:**
```swift
var targeting = PNAdTargetingModel()
targeting.age = <AGE>
targeting.education = "<EDUCATION>"
targeting.interests = <ARRAY_OF_THE_INTERESTS>
targeting.gender = "<GENDER>"     // "F" for female, "M" for male
Pubnative.setTargeting(targeting)
```

**Objective-C:**
```objective-c
PNAdTargetingModel *targeting = [[PNAdTargetingModel alloc] init];
targeting.age = <AGE>;
targeting.education = "<EDUCATION>";
targeting.interests = <ARRAY_OF_THE_INTERESTS>;
targeting.gender = "<GENDER>";     // "F" for female, "M" for male
[Pubnative setTargeting:targeting];
```

## Test Mode

In development, you should setup Test Mode as **`true`** for our SDK and disable it in the release. It allows not to track impressions and tracks on the server side of development application:

**Swift:**
```swift
Pubnative.setTestMode(BOOL)
```

**Objective-C:**
```objective-c
[Pubnative setTestMode:BOOL];
```

## Initialise SDK

Add the **PubNative.framework** to your code.

**Swift:**
```swift
import Pubnative
```

**Objective-C:**
```objective-c
#import <Pubnative/Pubnative.h>
```

In order to initialize a request, you must call `init()` before requesting for ads.

**Swift:**
```swift
Pubnative.initWithAppToken("<YOUR_APP_TOKEN_HERE>")
```

**Objective-C:**
```objective-c
[Pubnative initWithAppToken:@"<YOUR_APP_TOKEN_HERE>"];
```

***
**[<- Install PubNative iOS SDK](https://github.com/pubnative/pubnative-ios-sdk/wiki/Install-PubNative-iOS-SDK)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-> Native Ads](https://github.com/pubnative/pubnative-ios-sdk/wiki/Native-Ads)**