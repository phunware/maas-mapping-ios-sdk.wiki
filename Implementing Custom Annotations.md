You can add custom annotations to `PWMapView` that can be configured to your specifications and displayed alongside building annotations by using the steps below. 

Create a class for your custom annotation that conforms to `PWAnnotationProtocol`. Then, add the custom annotation object(s) to `PWMapView`. Finally, override `mapView:viewForAnnotation:` in the controller that manages the map view in order to configure the custom annotation view.

### Zoom Workaround

In order to support the zoom workaround for your annotation, there a few changes you need to make:

#####1. Import the zoom workaround header:
````objective-c
#import <PWMapKit/PWMapView+ZoomWorkaround.h>
````
#####2. Override the coordinate with the following method:
````objective-c
- (CLLocationCoordinate2D)coordinate {
    if (self.mapView) {
        return [self.mapView zoomWorkaroundCoordinateFromCoordinate:_coordinate];
    }
    else {
        return _coordinate;
    }
}
````