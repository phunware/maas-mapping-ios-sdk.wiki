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