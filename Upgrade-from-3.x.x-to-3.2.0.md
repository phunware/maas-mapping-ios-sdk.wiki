Before v3.2.0 the `PWMapView` is a subclass of `UIView` and provides almost all the methods like `MKMapView` does, from v3.2.0 `PWMapView` is changed to be subclass of `MKMapView` and you can use all the methods and delegate callbacks that `MKMapView` has, as well as some convenient property, method and delegate callback added, changed or removed.

## PWMapView

***IMPORTANT***

1. The `PWMapView.userLocation` will not be user's indoor location, you can use `PWMapView.indoorUserLocation` instead.

2. The `[PWMapViewDelegate mapView: didChangeUserTrackingMode:]` will not deliver tracking mode changes, you can use `[PWMapViewDelegate mapView: didChangeIndoorUserTrackingMode:]` instead. 

*DEPRECATED*

1. The `PWMapView.zoomLevel`.
2. The `[PWMapView getFloorByFloorId:]`, you can use `[PWMapView floorById:]` replace.
3. The `[PWMapView setCenterCoordinate: zoomLevel: animated:]`, you can use any of`[PWMapView setCamera: animated:]`, `[PWMapView setRegion: animated:]`, `[PWMapView setVisibleMapRect: animated:]` or `[PWMapView setVisibleMapRect: edgePadding: animated:]` instead.
4. The `[PWMapView navigateToCustomLocation:]` and `[PWMapView navigateToPointOfInterest:]`, you can use `[PWMapView setCamera:animated:]` or `[PWMapView setCenter:animated:]` instead.
5. The `[PWMapView viewForPointOfInterest:]`, you can use `[PWMapView viewForAnnotation:]` instead.
6. The `[PWMapView showPointsOfInterest:]`, you can use `[PWMapView showAnnotations: animated:]` instead.
7. The `[PWMapView selectPointOfInterest:] animated:`, you can use `[PWMapView selectAnnotations: animated:]` instead.
8. The method `[PWMapView deselectPointOfInterest:] animated:`, you can use `[PWMapView deselectAnnotations: animated:]` instead.
9. The method `[PWMapView startUpdatingHeading]` and `[PWMapView stopUpdatingHeading]`, you can create your own `CLLocationManager` to get heading update.

*REMOVED*

1. The `[PWMapView setFloor:]` is removed, you can use `PWMapView.currentFloor` instead.

2. Long press on the map to drop a pin will no longer work and the `PWMapView.customLocation` is removed, but you can simply add it with `UILongPressGestureRecognizer` by yourself.
