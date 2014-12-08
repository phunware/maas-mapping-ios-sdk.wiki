You can add custom annotations to `PWMapView` that can be configured to your specifications and displayed alongside building annotations.

First, create a class for your custom annotation that conforms to `PWAnnotationProtocol`. Then, add the custom annotation object(s) to `PWMapView`. Finally, override `mapView:viewForAnnotation:` in your controller that manages the map view in order to configure the custom annotation view.
