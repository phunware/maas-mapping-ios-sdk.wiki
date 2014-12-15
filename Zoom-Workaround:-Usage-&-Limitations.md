> In PWMapKit v2.3.0 we introduced a feature to workaround the zoom limitations introduced by Apple in iOS 8.

### What Does It Do?

When the zoom workaround feature is enabled, zooming in the map to the furthest zoom level will render the building assets at twice (2x) their normal resolution.  In addition, the points of interest will be repositioned to compensate for the workaround.


### ~~How Does It Work?~~

~~Since all building assets are vector based we can adjust their scale without any loss in visual fidelity.~~


### Usage

This feature can be enabled with a single call to the `PWMapKit` class and can be reversed at any time.  Simply place the following line of code somewhere in your app delegate, view controller or other suitable location.

```objc
[PWMapKit setShouldUseZoomWorkaround:YES];
```

>**NOTE**: This feature is disabled by default and currently can only be enabled for iOS 8.0 to 8.2.

If you are using custom map annotations, then you need to provide a custom accessor for its `coordinate` property to ensure that the zoom workaround is applied if and only if needed.  The needed change is detailed in the article [[Implementing Custom Annotations]].


### Limitations

There is a bit of a flicker/delay when transitioning between the last two zoom levels as the zoom workaround is being applied.  Unfortunately, there is currently no way to smooth this transition.

Custom map overlays will not correctly resize when the zoom workaround is applied, but they will display as expected at lower zoom levels.
