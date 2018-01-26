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
largeLayout.trackDelegate = self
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
largeLayout.trackDelegate = self;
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

You can track the view status with callbacks using **PNLayoutViewDelegate**. **_But you should set delegate only when Layout has been already loaded._**
You need to set the delegate as;

**Swift:**
```swift
class YourClass: PNLayoutViewDelegate 
{
//...
largeLayout.viewDelegate = self
//...
func layoutDidShow(_ layout: PNLayout!) 
{
    // Layout shown
}
    
func layoutDidHide(_ layout: PNLayout!)
{
    // Layout hidden
}
//...
}
```

**Objective-C:**
```objective-c
@interface YourClass () <PNLayoutViewDelegate>
//...
largeLayout.viewDelegate = self;
//...
- (void)layoutDidShow:(PNLayout *)layout
{
    // Layout shown
}

- (void)layoutDidHide:(PNLayout *)layout
{
    // Layout hidden
}
//...
```

***
**[<- Create Large Layout](https://github.com/pubnative/pubnative-ios-sdk/wiki/Create-Large-Layout)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-> Load Large Layout Ad](https://github.com/pubnative/pubnative-ios-sdk/wiki/Load-Large-Layout-Ad)**