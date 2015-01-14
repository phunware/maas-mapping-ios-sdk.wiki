In order to support a user "dropping a pin" on the map, the following steps should be followed:

#### Pin Property
Declare a property to hold a dropped pin as an annotation.

```objc
@interface MyViewController ()

@property (nonatomic, weak) MKPointAnnotation *droppedPin;

@end
```

#### Gesture Recognizer
Add a long press gesture recognizer to your map view in the storyboard or XIB where it resides.  If you are not using Interface Builder, you can add code similar to the following to your view controller's `viewDidLoad` method:

```objc
UILongPressGestureRecognizer *pinDropRecognizer =
    [[UILongPressGestureRecognizer alloc] initWithTarget:self action:@selector(dropPin:)];
[self.mapView addGestureRecognizer:pinDropRecognizer];
```

#### Dropping Action
Define an action method on your view controller that is called whenever the user performs a tap-and-hold on your map view.  This method makes sure that the correct recognizer is being used.  It then converts the point touched on the map into point annotation that is added to the map view.

```objc
- (void)dropPin:(id)sender {
    UILongPressGestureRecognizer *recognizer = (UILongPressGestureRecognizer*) sender;
    PWMapView *map = self.mapView;

    if (![recognizer.view isEqual:map]) {
        return;
    }

    if (self.droppedPin) {
        [map removeAnnotation:self.droppedPin];
    }

    CGPoint viewPoint = [recognizer locationInView:map];
    CLLocationCoordinate2D coordinate = [map convertPoint:viewPoint
                                     toCoordinateFromView:map];
    MKPointAnnotation *pinAnnotation = [MKPointAnnotation new];
    pinAnnotation.coordinate = coordinate;
    [map addAnnotation:pinAnnotation];
    self.droppedPin = pinAnnotation;
}
```

#### Getting Directions
Once the dropped pin and a destination location have been created, the standard direction-requesting methodology is used.  This could be driven by a POI selection, button tap or other mechanism.

```objc
- (void)routeFromDroppedPinToLocation:(id<PWAnnotationProtocol>)destination {
    CLLocationCoordinate2D coordinate = self.droppedPin.coordinate;
    PWBuildingFloorIdentifier floorID = self.mapView.currentFloor.floorID;
    PWIndoorLocation *location =
    [[PWIndoorLocation alloc] initWithCoordinate:coordinate
                                         floorID:floorID
                                       timestamp:[NSDate date]];
    PWDirectionsRequest *directionsRequest =
    [[PWDirectionsRequest alloc] initWithLocation:location
                                      destination:destination
                                             type:PWDirectionsTypeAny];
    PWDirections *directions = [[PWDirections alloc] initWithRequest:directionsRequest];

    [directions calculateDirectionsWithCompletionHandler:^(PWDirectionsResponse *response, NSError *error) {
        if (!error) {
            //  Handle successful calculation of directions
        }
        else {
            //  Handle unsuccessful calculation of directions
        }
    }];
}
```
