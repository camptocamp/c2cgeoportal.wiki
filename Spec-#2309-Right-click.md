## Features

* [ ] Bullet point

## Layout

After a right click on the map, a popover shows up.
Values (for altitude) should be empty when the popover is displayed and update as soon as responses from the elevation service are received.
Popover is dismissed as soon as the user clicks somewhere in the interface (see geoadmin).

![screenshot from 2016-06-21 11 20 38](https://cloud.githubusercontent.com/assets/319774/16224417/49b526b4-37a2-11e6-9ba1-67cc1f4ad4fd.png)

## External Resources


## Architecture


## Configuration

* A template like this:
```html
Swiss grid (LV03): {coord_21781_eastern} {coord_21781_northern}<br />
Wgs Coord. Label: {coord_4326_eastern} {coord_4326_northern}<br />
Elevation (SRTM): {raster_srtm_value} [m]<br />
Elevation (Aster): {raster_aster_value} [m]<br />
<a href='http://maps.google.ch/?ie=UTF8&ll={coord_4326_northern},{coord_4326_eastern}&layer=c&cbll={coord_4326_northern},{coord_4326_eastern}&cbp=12,57.78,,0,8.1' target='_blank'>Google StreetView</a>
```
* And a projections list
* A raster layers list (not mandatory, all raster layers could be requested, it doesn't hurt)


## Implementation Examples

https://github.com/camptocamp/cgxp/blob/master/core/src/script/CGXP/plugins/ContextualData.js

## Exit-criteria

* Right click on the map
* See the coordinates, the elevation, and the Google StreetView link

## Documents

