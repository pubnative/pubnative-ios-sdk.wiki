PubNative Library is used to implement API based native ads in iOS. PubNative SDK is a mediation layer for integrating multiple ad networks inside your app with the remote control using the PubNative Dashboard.  
It means using PubNative Mediation SDK you can integrate PubNative network as well as other multiple ad networks in your app to implement native and standard ads. If you are using [PubNative Library](https://github.com/pubnative/pubnative-ios-library) in your app, you can migrate to [PubNative SDK](https://github.com/pubnative/pubnative-ios-sdk) by following these simple steps.

### Step 1. Requirements

Before migrating from PubNative Library to PubNative SDK, you need to get **`Placement Name`** and **`App Token`** configured in the PubNative Dashboard and OS should be greater than 8.0. (Base SDK supports 8.0 and up. Full-featured SDK supports 9.0 and up.) Other requirements will remain same for PubNative SDK.

### Step 2. Replace Dependency  

If you have imported **PubnativeLibrary.Framework**, remove it from your project and [Download](https://github.com/pubnative/pubnative-ios-sdk/releases) **Pubnative.framework** and add it to your app. For this: 
1. Simply drag and drop the **Pubnative.framework** file to **Embedded Binaries** section on project configuration page.
2. Select your target and navigate to the **Build Phases**. Then, add a **Run Script** step to your build steps.

![](https://github.com/pubnative/pubnative-ios-sdk/blob/master/wiki-images/Add-Run-Script.png)

3. Put it after your step to Embed Frameworks, set it to use `/bin/sh` and enter the following script:

```shell
APP_PATH="${TARGET_BUILD_DIR}/${WRAPPER_NAME}"

find "$APP_PATH" -name 'Pubnative.framework' -type d | while read -r FRAMEWORK
do
    FRAMEWORK_EXECUTABLE_NAME=$(defaults read "$FRAMEWORK/Info.plist" CFBundleExecutable)
    FRAMEWORK_EXECUTABLE_PATH="$FRAMEWORK/$FRAMEWORK_EXECUTABLE_NAME"
    echo "Executable is $FRAMEWORK_EXECUTABLE_PATH"

    EXTRACTED_ARCHS=()

    for ARCH in $ARCHS
    do
        echo "Extracting $ARCH from $FRAMEWORK_EXECUTABLE_NAME"
        lipo -extract "$ARCH" "$FRAMEWORK_EXECUTABLE_PATH" -o "$FRAMEWORK_EXECUTABLE_PATH-$ARCH"
        EXTRACTED_ARCHS+=("$FRAMEWORK_EXECUTABLE_PATH-$ARCH")
    done

    echo "Merging extracted architectures: ${ARCHS}"
    lipo -o "$FRAMEWORK_EXECUTABLE_PATH-merged" -create "${EXTRACTED_ARCHS[@]}"
    rm "${EXTRACTED_ARCHS[@]}"

    echo "Replacing original executable with thinned version"
    rm "$FRAMEWORK_EXECUTABLE_PATH"
    mv "$FRAMEWORK_EXECUTABLE_PATH-merged" "$FRAMEWORK_EXECUTABLE_PATH"

done
```

### Step 3. Change Ad request

Pubnative Library uses **PNAdRequestParameters** and **PNAdRequest** for ad request while PubNative SDK uses **PNRequest**.
You need to replace ad request from **PNAdRequestParameters** and **PNAdRequest** to **PNRequest** as following: 

```objective-c
#import <PubNativeLibrary/Pubnative.h>
PNAdRequestParameters *parameters = [PNAdRequestParameters requestParameters];
parameters.app_token = @"YOUR_APP_TOKEN_HERE";
__weak typeof(self) weakSelf = self;
self.request = [PNAdRequest request:<YOUR_SELECTED_REQUEST_TYPE>
                    withParameters:parameters
                     andCompletion:^(NSArray *ads, NSError *error) {
   if(error) {
       NSLog(@"Pubnative - error requesting ads: %@", [error description]);
   }else{
       NSLog(@"Pubnative - loaded PNNativeAdModel ads: %d", [ads count]);
   }
}];
[self.request startRequest];
```

replace it with

**Swift:**
```swift
let request = PNRequest()
request.startWithAppToken("<APP_TOKEN>", placementName: "<PLACEMENT_NAME>", delegate: self)
```

**Objective-C:**
```objective-c 
PNRequest *request = [[PNRequest alloc] init];
[request startWithAppToken:"<APP_TOKEN>" placementName:"<PLACEMENT_NAME>" delegate: self];
```

_You can set up several data before starting the request by using the helper **PNRequest** methods. You can find more about it [here](https://github.com/pubnative/pubnative-ios-sdk/wiki/Targeting)._

### Step 4. Track Ad

Once the ad rendered on screen, you should make the model start tracking your view so we can confirm the impression and handle the clicks, this can be done with the following method from the **PubnativeAdModel**. you just need to specify the view that contains the ad along with each item to the `startTracking()` method.

Replace

```objective-c
#import <PubNativeLibrary/Pubnative.h>
[PNTrackingManager trackImpressionWithAd:self.ad
                              completion:^(id result, NSError *error)
{
}];
```

with

**Swift:**
```swift
adModel.startTrackingView(<AD_CONTAINER_VIEW_GROUP>, withViewController:<CONTROLLER>)
```

**Objective-C:**
```objective-c
[adModel startTrackingView:<AD_CONTAINER_VIEW_GROUP> withViewController:<CONTROLLER>];
```

You can also set up a delegate on the model to listen for callbacks on the tracking process.

**Swift:**
```swift
class YourClass: PNAdModelDelegate 
{
//...
adModel.delegate = self
//...
func pubantiveAdDidConfirmImpression(ad: PNAdModel!)
{
    //Impression was just recorded
}

func pubnativeAdDidClick(ad: PNAdModel!)
{
    //The ad was clicked, the ad will be opened right after this
}
//...
}
```

**Objective-C:**
```objective-c
@interface YourInterface () PNAdModelDelegate
//...
adModel.delegate = self;
//...
- (void)pubantiveAdDidConfirmImpression:(PNAdModel *)ad
{
    //Impression was just recorded
}

- (void)pubnativeAdDidClick:(PNAdModel *)ad
{
    //The ad was clicked, the ad will be opened right after this
}
//...
```

_You can find more about tracking ad view [here](https://github.com/pubnative/pubnative-ios-sdk/wiki/Tracking)_