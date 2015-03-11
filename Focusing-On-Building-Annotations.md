Given how `PWMapView` implements building annotations, not all annotations may be present in `mapView.annotations` at any given point in time. As a workaround, use the `showBuildingAnnotation:animated:` method on `PWMapView`.

This method will **only** work with annotations within the `mapView.buildingAnnotations` array. Identical annotations with different pointers will not work (ex. annotations coming from the `PWBuildingManager`). You can circumvent this issue with the method below. This method will return the appropriate annotation from the `mapView.buildingAnnotations` array when given a building annotation identifier:

````objective-c
- (PWBuildingAnnotation *)buildingAnnotationWithIdentifier:(PWAnnotationIdentifier)annotationIdentifier
{
    PWBuildingAnnotation *matchingAnnotation = nil;
    
    for (PWBuildingAnnotation *buildingAnnotation in self.mapView.buildingAnnotations) {
        if (buildingAnnotation.annotationID == annotationIdentifier) {
            matchingAnnotation = buildingAnnotation;
            break;
        }
    }
    
    return matchingAnnotation;
}
````

You can then show a given building annotation like so:
````objective-c
// Fetch the appropriate map building annotation.
PWBuildingAnnotation *mapBuildingAnnotation = [self buildingAnnotationWithidentifier:buildingAnnotation.annotationID];

if (mapBuildingAnnotation) {
    // Show that building annotation on the map.
    [self.mapView showBuildingAnnotation:mapBuildingAnnotation animated:YES];
}
````