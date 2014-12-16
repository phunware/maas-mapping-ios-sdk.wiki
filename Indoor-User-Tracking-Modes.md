Instead of using the system-provided `userTrackingMode` on `MKMapView`, you should instead use the `indoorUserTrackingMode` property of `PWMapView` with one of the following `PWIndoorUserTrackingMode` values:
 - `PWIndoorUserTrackingModeNone`
 - `PWIndoorUserTrackingModeFollow`
 - `PWIndoorUserTrackingModeFollowWithHeading`

These tracking modes correspond to the system-provided modes.

**Example**
```objc
self.mapView.indoorUserTrackingMode = PWIndoorUserTrackingModeFollowWithHeading;
```
