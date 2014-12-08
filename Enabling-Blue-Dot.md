
````objective-c
// Instantiate a location manager
PWMSELocationManager *locationManager = [[PWMSELocationManager alloc] initWithVenueGUID:@"VENUE GUID"];

// Register it with the map view
[self.mapView registerLocationManagerForIndoorLocationUpdates:locationManager];
````

**NOTE**: The map view will own the location manager's delegate. To receive location updates from the map view you would need to implement some of the following optional delegate callbacks:
````objective-c
- (void)mapViewWillStartLocatingIndoorUser:(PWMapView *)mapView;
- (void)mapViewDidStopLocatingIndoorUser:(PWMapView *)mapView;
- (void)mapView:(PWMapView *)mapView didUpdateIndoorUserLocation:(PWIndoorLocation *)userLocation;
- (void)mapView:(PWMapView *)mapView didFailToLocateIndoorUserWithError:(NSError *)error;
- (void)mapView:(PWMapView *)mapView didChangeIndoorUserTrackingMode:(PWIndoorUserTrackingMode)mode animated:(BOOL)animated;
````