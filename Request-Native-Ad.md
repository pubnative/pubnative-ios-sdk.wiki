In order to request an ad, you need to create a request, fill it with your data and start it providing a callback for the ad response.

You can set up several data before starting the request by using the **PNRequest** helper methods. This is an optional usage but in the long term, it will seriously improve your ad placement behavior.

**Swift:**
```swift
let request = PNRequest()
request.start(withAppToken:"<APP_TOKEN>", placementName:"<PLACEMENT_NAME>", delegate: self)
```

**Objective-C:**
```objective-c
PNRequest *request = [[PNRequest alloc] init];
[request startWithAppToken:@"<APP_TOKEN>" placementName:@"<PLACEMENT_NAME>" delegate: self];
```

For getting callbacks from **PNRequest**, you should implement **PNRequestDelegate** for your class:

**Swift:**
```swift
class YourClass: PNRequestDelegate
{
//...
func pubnativeRequestDidStart(_ request: PNRequest!) 
{
    // Request started
}
    
func pubnativeRequest(_ request: PNRequest!, didFail error: Error!) 
{
    // Request failed
}
    
func pubnativeRequest(_ request: PNRequest!, didLoad ad: PNAdModel!) 
{
    // Request return the Ad
}
//...
}
```

**Objective-C:**
```objective-c
@interface YourClass () <PNRequestDelegate>
//...
-(void)pubnativeRequestDidStart:(PNRequest *)request
{
    // Request started
}

-(void)pubnativeRequest:(PNRequest *)request didLoad:(PNAdModel *)ad
{
    // Request return the Ad
}

-(void)pubnativeRequest:(PNRequest *)request didFail:(NSError *)error
{
    // Request failed
}
//...
```

## Cache Resource

By default, resources would be cached before serving the ad. You can set it to false as follows in order to use URLs to download resources like an icon, banner etc.

**Swift:**
```swift
request.cacheResources = Bool
```

**Objective-C:**
```objective-c
request.cacheResources = BOOL;
```

***
**[<- Native Ads](https://github.com/pubnative/pubnative-ios-sdk/wiki/Native-Ads)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-> Fill View With Data](https://github.com/pubnative/pubnative-ios-sdk/wiki/Fill-View-With-Data)**