To display native ad on screen, you need to create new class `PNAdModelRenderer` and bind all your views into it and then pass this class into `pubnativeAdModel.renderAd()`:

_Swift:_
```swift
let renderer = PNAdModelRenderer()
renderer.titleView = adTitle               // Ad's title view
renderer.descriptionView = adDescription   // Ad's description view
renderer.iconView = adIcon                 // Ad's icon view
renderer.bannerView = adBanner             // Ad's banner view
renderer.starRatingView = adRating         // Ad's rating view
renderer.callToActionView = adCallToAction // Ad's CTA view
renderer.contentInfoView = contentInfo     //Ad's content info view

pubnativeAdModel.renderAd(renderer)
```

_Objective-C:_
```objective-c
PNAdModelRenderer *renderer = [[PNAdModelRenderer alloc] init];
renderer.titleView = adTitle;               // Ad's title view
renderer.descriptionView = adDescription;   // Ad's description view
renderer.iconView = adIcon;                 // Ad's icon view
renderer.bannerView = adBanner;             // Ad's banner view
renderer.starRatingView = adRating;         // Ad's rating view
renderer.callToActionView = adCallToAction; // Ad's CTA view
renderer.contentInfoView = contentInfo;     //Ad's content info view

[pubnativeAdModel renderAd:renderer];
```

Pubnative AdModel will automatically fill binded views with right data.