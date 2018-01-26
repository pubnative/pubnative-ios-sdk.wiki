In order to request an Ad, you need to create a request, fill it with your data and start it providing a callback for the ad response.

You can set up several data before starting the request by using the helper `PNRequest` methods. This is an optional usage but in the long term will seriously improve your ad placement behavior.

Here is a sample on how to use it.

_Swift:_
```swift
let request = PNRequest()
request.start(withAppToken:"<APP_TOKEN>", placementName:"<PLACEMENT_NAME>", delegate: self)
```

_Objective-C:_
```objective-c
PNRequest *request = [[PNRequest alloc] init]
[request startWithAppToken:@"<APP_TOKEN>" placementName:@"<PLACEMENT_NAME>" delegate: self]
```

For getting callbacks from `PNRequest`, you should implement `PNRequestDelegate` for your class:

_Swift:_
```swift
class YourClass: PNRequestDelegate {
//...
func pubnativeRequestDidStart(_ request: PNRequest!) {
    // Request started
}
    
func pubnativeRequest(_ request: PNRequest!, didFail error: Error!) {
    // Request failed
}
    
func pubnativeRequest(_ request: PNRequest!, didLoad ad: PNAdModel!) {
    // Request return the Ad
}
```

_Objective-C:_
```objective-c
@interface YourClass () <PNRequestDelegate>
//...
-(void)pubnativeRequestDidStart:(PNRequest *)request
{
    // Request started
}
-(void)pubnativeRequest:(PNRequest *)request didLoad:(PNAdModel*)ad
{
    // Request return the Ad
}
-(void)pubnativeRequest:(PNRequest *)request didFail:(NSError*)error
{
    // Request failed
}
```

#### Cache Resource

By default, resources would be cached before serving the ad. You can set it to false as follows in order to use URLs to download resources like an icon, banner etc.

_Swift:_
```swift
request.cacheResources = BOOL
```

_Objective-C:_
```objective-c
request.cacheResources = BOOL;
```

***
**[<- Native Ads](https://github.com/pubnative/pubnative-ios-sdk/wiki/Native-Ads)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-> Fill View With Data](https://github.com/pubnative/pubnative-ios-sdk/wiki/Fill-View-With-Data)**