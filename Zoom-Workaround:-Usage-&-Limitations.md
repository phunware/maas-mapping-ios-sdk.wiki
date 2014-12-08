In PWMapKit v2.3.0 we introduced a feature to workaround the zoom limitations introduced by Apple in iOS 8. This feature can be enabled like so:
````objective-c
[PWMapKit setShouldUseZoomWorkaround:YES];
```` 

**NOTE**: This feature is disabled by default and currently can only be enabled for iOS 8.0 to 8.2.

## What Does It Do?
When the zoom workaround feature is enabled once you reach a certain zoom level the building floor asset will render at 2x resolution and the points of interest will be adjusted to new zoomed coordinates.

## How Does It Work?
Since all building assets are vector based we can adjust their scale without any loss in visual fidelity. 

## Limitations