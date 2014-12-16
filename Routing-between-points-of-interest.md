To calculate a route between two points of interest, follow these steps:

 1. Create a `PWDirectionsRequest` object with your starting point and end point using one of these directions types: `PWDirectionsTypeAccessible` or `PWDirectionsTypeAny`.
 1. Then, use the request object to create an instance of `PWDirections`.
 1. Invoke the `calculateDirectionsWithCompletionHandler:` method on the directions object and provide a handler block that accepts a valid directions response or an error as arguments.
 1. Once you have a valid response (which may contain multiple routes), plot a provided route on your map using `-[PWMapView plotRoute:]`.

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

After you have finished with routing, you can remove it from the map by calling `cancelRouting` on your map view:
```objc
[self.mapView cancelRouting];
```