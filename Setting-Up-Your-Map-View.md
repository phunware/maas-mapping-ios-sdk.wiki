### General configuration

Once you have instantiated a `PWMapView` object, you should make yourself its delegate.  In order to receive callbacks from the map, your code must conform to `PWMapViewDelegateProtocol`

```objc
self.mapView.delegate = self;
```

Any other options that you would like to use can be set as well.  These include the map type (standard, satellite, hybrid), whether or not rotation is enabled and most of the other properties provided by the system class.


### Loading data

Once the map has been loaded and you are ready to display your custom data, you can load a building and its annotations.  You can also add your own annotations: see [[Implementing Custom Annotations]].

To load a building, you need to use its identifier as listed in the portal application.

```objc
[self.mapView loadBuildingWithIdentifier:mainBuildingID];
```

Once the building has finished loading, you will receive a delegate callback to `mapView:didFinishLoadingBuilding:` with the specified building.  All of the building's points of interest will be available in the `buildingAnnotations` array.
