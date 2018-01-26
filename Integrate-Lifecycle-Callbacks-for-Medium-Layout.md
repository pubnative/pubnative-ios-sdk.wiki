You can track the load process with callbacks using **PNLayoutLoadDelegate**.

**Swift:**
```swift
class YourClass: PNLayoutLoadDelegate 
{
//...
func layoutDidFinishLoading(_ layout: PNLayout!)
{
    // Layout loaded
}

func layout(_ layout: PNLayout!, didFailLoading error: Error!)
{
    // Layout load failed
}
//...
}
```

**Objective-C:**
```objective-c
@interface YourClass () <PNLayoutLoadDelegate>
//...
- (void)layoutDidFinishLoading:(PNLayout *)layout
{
    // Layout loaded
}

- (void)layout:(PNLayout *)layout didFailLoading:(NSError *)error
{
    // Layout load failed
}
//...
```

You can track the tracking process, user interaction and ad behavior with callbacks using **PNLayoutTrackDelegate**. **_But you should set delegate only when Layout has been already loaded._**
You need to set the delegate as;

**Swift:**
```swift
class YourClass: PNLayoutTrackDelegate 
{
//...
mediumLayout.trackDelegate = self
//...
func layoutTrackClick(_ layout: PNLayout!) 
{
    // Layout click tracked
}
    
func layoutTrackImpression(_ layout: PNLayout!) 
{
    // Layout impression tracked
}
//...
}
```

**Objective-C:**
```objective-c
@interface YourClass () <PNLayoutTrackDelegate>
//...
mediumLayout.trackDelegate = self;
//...
- (void)layoutTrackImpression:(PNLayout *)layout
{
    // Layout impression tracked
}

- (void)layoutTrackClick:(PNLayout *)layout
{
    // Layout click tracked
}
//...
```

***
**[<- Create Medium Layout](https://github.com/pubnative/pubnative-ios-sdk/wiki/Create-Medium-Layout)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-> Load Medium Layout Ad](https://github.com/pubnative/pubnative-ios-sdk/wiki/Load-Medium-Layout-Ad)**