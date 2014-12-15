In PWMapKit v2.3.0 we introduced a feature to workaround the zoom limitations introduced by Apple in iOS 8. This feature can be enabled with a single call to the PWMapKit class:

```objc
[PWMapKit setShouldUseZoomWorkaround:YES];
```

>**NOTE**: This feature is disabled by default and currently can only be enabled for iOS 8.0 to 8.2.


### What Does It Do?

When the zoom workaround feature is enabled, then once a user zooms into the map at a certain zoom level the building floor asset will render at twice (2x) its intended resolution and the points of interest will be adjusted to use the new zoomed coordinates.


### How Does It Work?

Since all building assets are vector based we can adjust their scale without any loss in visual fidelity.
