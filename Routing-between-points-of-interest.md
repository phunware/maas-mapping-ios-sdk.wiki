````objective-c
    // To fetch a route between two points of interest, you would call the following method:
    id<PWAnnotation> start, end;

    PWDirectionsRequest *request = [[PWDirectionsRequest alloc] initWithSource:start
                                                                   destination:end
                                                                          type:PWDirectionsTypeAny];

    PWDirections *directions = [[PWDirections alloc] initWithRequest:request];

    __weak __typeof(self)weakSelf = self;

    [directions calculateDirectionsWithCompletionHandler:^(PWDirectionsResponse *response, NSError *error) {
        if (!error)
        {
            [weakSelf.mapView plotRoute:response.routes.firstObject];
        }
    }];

    // Once you're done with the route, you can remove it from the map:
    [mapView cancelRouting];
````