If you would like to display the user's current location on the map with a pulsating blue dot, follow these steps:

 1. Instantiate one of the location managers that conforms to the protocol `PWLocationManager`.
 > There are several different location managers provided with the SDK, each with a custom initializer that matches its configuration requirements.

 ```objc
 PWMSELocationManager *locationManager =
 [[PWMSELocationManager alloc] initWithVenueGUID:<#VENUE_GUID#>];
 ```

1. Register the location manager with your map view. Upon doing so, the map view will be the delegate of the location manager and you will have the option of receiving updates using `PWMapViewDelegateProtocol` methods. The relevant methods of this protocol are listed below the sample code.

 ```objc
 [self.mapView registerLocationManagerForIndoorLocationUpdates:locationManager];
 ```

 Relevant delegate methods:
 ```objc
 -(void) mapViewWillStartLocatingIndoorUser:(PWMapView*)mapView
 -(void) mapViewDidStopLocatingIndoorUser:(PWMapView*)mapView
 -(void) mapView:(PWMapView*)mapView didUpdateIndoorUserLocation:(PWIndoorLocation*)userLocation
 -(void) mapView:(PWMapView*)mapView didFailToLocateIndoorUserWithError:(NSError*)error
 -(void) mapView:(PWMapView*)mapView didChangeIndoorUserTrackingMode:(PWIndoorUserTrackingMode)mode animated:(BOOL)animated
 ```

### Blue Dot Smoothing

In order to provide a better user experience while tracking the user location, there are a few other customizable features that are enabled by default.  These include location interpolation and route snapping.

#### Location Interpolation

When the user location changes, instead of moving the blue dot in one large motion, the user's position is displayed at intermediate points to provide a smoother animation in the UI.

Location interpolation is enabled by default, but this feature can be turned off by setting the `usesLocationInterpolation` property on `PWMapView`:

```objc
self.mapView.usesLocationInterpolation = NO;
```


#### Snap-To-Route

If the user location is being displayed while in routing mode, then the location will be "snapped" to the nearest point on the displayed route.  This feature is also optional and is turned on by default.

In order to prevent the route-snapping behavior, one must set the `usesRouteSnapping` property on `PWMapView`:

```objc
self.mapView.usesRouteSnapping = NO;
```

Additionally, the "snapping tolerance" can be adjusted as needed by modifying the `routeSnappingTolerance` property on `PWMapView` using several built-in values.  The default value of `PWRouteSnapperToleranceNormal` is used with the tolerance factor specified in the table below:

| Tolerance | Factor |
|:---------:|:------:|
| PWRouteSnapperToleranceSmall | 1.0 |
| PWRouteSnapperToleranceNormal | 1.5 |
| PWRouteSnapperToleranceLarge | 2.0 |

When determining whether a user location is close enough to a route point or segment to snap, the tolerance factors above are applied to the reported or calculated horizontal accuracy of the user position.  If the horizontal accuracy multiplied by the tolerance factor is less than or equal to the distance to the route, then the location is snapped.
