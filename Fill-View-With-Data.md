To display Native Ads, you need to create a renderer instance, (type of **PNAdModelRenderer**) and bind all your view elements into it and then pass this instance to **PNAdModel**'s `renderAd()` method:

**Swift:**
```swift
let renderer = PNAdModelRenderer()
renderer.titleView = adTitle               // Ad's title view
renderer.descriptionView = adDescription   // Ad's description view
renderer.iconView = adIcon                 // Ad's icon view
renderer.bannerView = adBanner             // Ad's banner view
renderer.starRatingView = adRating         // Ad's rating view
renderer.callToActionView = adCallToAction // Ad's CTA view
renderer.contentInfoView = contentInfo     // Ad's content info view

adModel.(renderer)
```

**Objective-C:**
```objective-c
PNAdModelRenderer *renderer = [[PNAdModelRenderer alloc] init];
renderer.titleView = adTitle;               // Ad's title view
renderer.descriptionView = adDescription;   // Ad's description view
renderer.iconView = adIcon;                 // Ad's icon view
renderer.bannerView = adBanner;             // Ad's banner view
renderer.starRatingView = adRating;         // Ad's rating view
renderer.callToActionView = adCallToAction; // Ad's CTA view
renderer.contentInfoView = contentInfo;     // Ad's content info view

[adModel renderAd:renderer];
```

The adModel will automatically fill bounded views with right data.

***
**[<- Request Native Ad](https://github.com/pubnative/pubnative-ios-sdk/wiki/Request-Native-Ad)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-> Track Native Ad](https://github.com/pubnative/pubnative-ios-sdk/wiki/Track-Native-Ad)**