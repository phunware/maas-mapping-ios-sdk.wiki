If you would like to display the user's current location on the map with a pulsating blue dot, follow these steps:

1. Instantiate one of the location managers that conforms to the protocol `PWLocationManager`.
 > There are several different location managers provided with the SDK, each with a custom initializer that matches its configuration requirements.

 ```objc
 PWMSELocationManager *locationManager =
 [[PWMSELocationManager alloc] initWithVenueGUID:<#VENUE_GUID#>];
 ```

2. Register the location manager with your map view. Upon doing so, the map view will be the delegate of the location manager and you will have the option of receiving updates using `PWMapViewDelegateProtocol` methods. The relevant methods of this protocol are listed below the sample code.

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

In order to provide a better user experience while tracking the user's location, the user's position can be "smoothed" by enabling the map view's `blueDotSmoothingEnabled` flag.  This feature works by calculating a rolling average location from the reported locations and by then interpolating locations between changes in that average.  This flag is enabled by default, so you don't need to do anything to get this behavior out of the box.


### Snap-to-Route

If the user location is being displayed while in routing mode, then the location will be "snapped" to the nearest point on the displayed route.  This feature is optional but is turned on by default.  When snapping is turned on, the "snapping tolerance" can be adjusted as needed by using one of the predefined tolerance levels.  Below are the valid values for the `routeSnappingTolerance` property on `PWMapView`:

| Tolerance | Factor |
|:---------:|:------:|
| PWRouteSnappingOff | snapping is turned off completely |
| PWRouteSnappingToleranceNormal | 1.0 |
| PWRouteSnappingToleranceMedium | 1.5 |
| PWRouteSnappingToleranceHigh | 2.0 |


When determining whether a user's location is close enough to a route point or segment to snap, the tolerance factors above are applied to the reported or calculated horizontal accuracy of the user's position.  If the horizontal accuracy multiplied by the tolerance factor is less than or equal to the distance to the route, then the location is snapped.

When route snapping starts or stops, there are delegate callbacks indicating those events.
