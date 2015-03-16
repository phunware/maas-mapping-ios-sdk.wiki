Calculating indoor routes requires the creation of a `PWDirections` object (by providing a pair of endpoints and an optional accessibility requirement), then a request for that object to perform the calculation.


#### Route Endpoints

Indoor directions can be calculated using any combination of points of interest, custom map points and user locations. Only two points should be provided. If more than two points are provided, the first and last points will be used as the route endpoints and additional points will be ignored.

Valid endpoints include:

- points of interest for the current building contained in PWMapView's `buildingAnnotations` property
- the current user location (if known), stored in PWMapView's `indoorUserLocation` property
- any custom location (such as a "dropped pin") conforming to the simple `PWDirectionsWaypointProtocol` interface

```objc
@protocol PWDirectionsWaypointProtocol <NSObject>

@property (nonatomic, readonly) CLLocationCoordinate2D coordinate;
@property (nonatomic, readonly) PWBuildingFloorIdentifier floorID;

@end
```


#### Routing Options

If provided, `PWDirectionsOptions` is used during the calculation of a route to restrict the types of routes that should be returned. Route calculation options currently include only the ability to specify an accessibility requirement.

```objc
@interface PWDirectionsOptions : NSObject <NSCopying>

@property BOOL requireAccessibleRoutes;

@end
```


#### Creating the Directions Object

```objc
PWBuildingAnnotation *pointOfInterest = ...;
PWIndoorLocation *currentLocation = map.indoorUserLocation;
PWDirectionsOptions *options = [PWDirectionsOptions new];
options.requireAccessibleRoutes = YES;

PWDirections *directions =
[[PWDirections alloc] initWithWaypoints:@[pointOfInterest, currentLocation]
                                options:options];
```


#### Route Calculation

Routes can be calculated synchronously or asynchronously. Successful route calculation (using either method) will set the `route` property on the directions object. Unsuccessful route calculation will produce no routes. When called asynchronously with a completion handler, an error is made available, if needed. After a successful calculation, the resulting route can be plotted on the map using `PWMapView`'s `-plotRoute:` method.

Synchronous call:

```objc
[directions calculateDirections];

if (directions.route) {
    [map plotRoute:directions.route];
}
```

With an asynchronous calculation, successful operations will produce the route in two places: the directions object's `route` property and the handler's `PWDirectionsResponse` object's `routes` array property. Either can be used for further processing. An unsuccessful operation will not populate either with routes and will return an error to the handler.

Asynchronous call:

```objc
[directions calculateDirectionWithCompletionHandler:^(PWDirectionsResponse *response, NSError *error) {
    if (error) {
        [self handlerRoutingError:error];
        return;
    }

    //  Use directions.route or response.routes[0]
    [map plotRoute:directions.route];
}];
```
