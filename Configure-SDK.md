There are certain parameters that should be configured in the SDK before doing any type of interaction with it. Ensure to configure these parameters only 1 per session.

***If your app is COPPA compliant:***

_Swift:_
```swift
Pubnative.setCoppaMode(boolean)
```

_Objective-C:_
```objective-c
[Pubnative setCoppa:BOOL];
```

***Add Targeting***

If you want to improve targeting, first configure the PNAdTargetingModel object that you want to give away and then invoke the following method:

_Swift:_
```swift
var targeting = PNAdTargetingModel()
targeting.age = <AGE>
targeting.education = "<EDUCATION>"
targeting.interests = <ARRAY_OF_THE_INTERESTS>
targeting.gender = "<GENDER>"     // "F" for female, "M" for male
Pubnative.setTargeting(targeting)
```

_Objective-C:_
```objective-c
PNAdTargetingModel *targeting = [[PNAdTargetingModel alloc] init];
targeting.age = <AGE>;
targeting.education = "<EDUCATION>";
targeting.interests = <ARRAY_OF_THE_INTERESTS>;
targeting.gender = "<GENDER>";     // "F" for female, "M" for male
[Pubnative setTargeting:targeting];
```

***Test Mode***

For development mode, you should setup TestMode as true for our SDK and disable it in a release. It allows do not track impressions and tracks on the server side from development application:

_Swift:_
```swift
Pubnative.setTestMode(BOOL)
```

_Objective-C:_
```objective-c
[Pubnative setTestMode:BOOL];
```

***Initialise SDK***

In order to initialize request, you must call init() before requesting for ads.

_Swift:_
```swift
Pubnative.initWithAppToken("<YOUR_APP_TOKEN_HERE>")
```

_Objective-C:_
```objective-c
[Pubnative initWithAppToken:@"<YOUR_APP_TOKEN_HERE>"]
```