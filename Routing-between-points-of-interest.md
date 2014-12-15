To calculate a route between two points of interest, you should follow these steps:

 1. Create a `PWDirectionsRequest` object with your start- and endpoints using one of the directions types: `PWDirectionsTypeAccessible` or `PWDirectionsTypeAny`.
 1. Use the request object to then create an instance of `PWDirections`.
 1. Invoke the `calculateDirectionsWithCompletionHandler:` method on the directions object and provide a handler block that accepts as arguments a valid directions response or an error.
 1. Once you have a valid response (which may contain mutliple routes) you can simply plot a provided route on your map using `-[PWMapView plotRoute:]`.


```objc
id<PWAnnotation> startPoint = ...;
id<PWAnnotation> endPoint = ...;

PWDirectionsRequest *request =
[[PWDirectionsRequest alloc] initWithSource:startPoint
                                destination:endPoint
                                       type:PWDirectionsTypeAny];

PWDirections *directions = [[PWDirections alloc] initWithRequest:request];


__unsafe_unretained typeof(self) weakSelf = self;

[directions calculateDirectionsWithCompletionHandler:^(PWDirectionsResponse *response, NSError *error) {
    if (error) {
        // handle error
    }
    else {
        [weakSelf.mapView plotRoute:response.routes.firstObject];
    }
}];
```

After you have finished with routing and would like to remove it from the map, you can simply call `cancelRouting` on your map view:
```objc
[self.mapView cancelRouting];
```
