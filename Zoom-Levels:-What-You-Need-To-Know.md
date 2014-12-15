> The terms and values named in this article have been written to be more generic with respect ot the overall mapping solution.  Both the iOS and Android client solutions have their own names for these ideas at the API level.

In the Phunware mapping solution, the visibility of a point of interest (POI) on a map is determined, in part, by the zoom levels associated with it.  There are two different zoom levels that come into play.  

### (Minimum) Zoom Level

This value specifies the first level at which a POI will appear when zooming in from extremely far away.  The larger this value is, the farther in one will have to zoom before it apears on the map.  Using a value of "all levels" will show the POI no matter how far one zooms out.

### Maximum Zoom Level

This value, when specified, indicates the zoom level at which a POI will cease to appear on the map when zooming in.  Using a value of "all levels" means that a POI will never disappear upon continued zooming.

The concrete zoom level values correspond to the "camera distances" associated with the zoom levels used in Google Maps.

|Phunware Zoom Level|Google Maps Zoom Level|
|:-----------------:|:--------------------:|
| 1 | 15 and below |
| 2 | 16 |
| 3 | 17 |
| 4 | 18 |
| 5 | 19 and above |

The following table should illustrate the various use-cases that are available in this type of system.

|Minimum|Maximum|Shows At Levels|
|:-----:|:-----:|:-------------:|
| all | all | All |
| all | 4 | All but 5 |
| 4 | all | 4 and 5 |
| 1 | 3 | 1 through 3 |
| 2 | 2 | Only 2 |
