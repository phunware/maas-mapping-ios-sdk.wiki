Calculating indoor routes simply requires creating a `PWDirections` object by providing a pair of endpoints and, optionally, an accessibility requirement, and then asking that object to perform the calculation.


#### Route Endpoints

Indoor directions can be calculated using any combination of point of interest, custom map point and user location.  Only two points should be provided.  If more than two points are provided, the first and last points will be used as the route enpoints and any additional points will be ignored.

Valid endpoints include:

- Points of interest for the current building that are contained in the PWMapView's `buildingAnnotations` property.
- The current user location, if known, which is stored in PWMapView's `indoorUserLocation` property.
- Any custom location (such as a [pin drop](Creating a route endpoint from a dropped pin)) as long as it conforms to the simple `PWDirectionsWaypointProtocol` interface.

```objc
@protocol PWDirectionsWaypointProtocol <NSObject>

@property (nonatomic, readonly) CLLocationCoordinate2D coordinate;
@property (nonatomic, readonly) PWBuildingFloorIdentifier floorID;

@end
```


#### Routing Options

If provided, an instance of `PWDirectionsOptions` is used in route calculation to restrict the types of routes that should be returned.  Options for route calculation are currently limited to the ability to require any calculated route to be accessible.

```objc
@interface PWDirectionsOptions : NSObject <NSCopying>

@property BOOL requireAccessibleRoutes;

@end
```


#### Creating the Directions object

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

Routes can be calculated either synchronously or asynchronously.  Using either path, a successful calculation will result in the setting of the `route` property on the directions object.  If calculation fails, no route will be produced.  When called asynchronously with a completion handler, an error is made available if needed.  After a successful calculation, the resulting route can be plotted on the map use `PWMapView`'s `-plotRoute:` method.

Synchronous call:

```objc
[directions calculateDirections];

if (directions.route) {
    [map plotRoute:directions.route];
}
```

With an asynchronous calculation, successful operations will produce the route in two places: the directions object's `route` property and the handler's `PWDirectionsResponse` object's `routes` array property.  Either can be used for further processing.  An unsuccessful operation will not populate either with routes and will return an error to the handler.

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
