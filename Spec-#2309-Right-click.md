## Features

* [ ] Bullet point

## Layout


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
* And a coordinate list
* A raster layers list (`*` for all?)


## Implementation Examples

https://github.com/camptocamp/cgxp/blob/master/core/src/script/CGXP/plugins/ContextualData.js

## Exit-criteria

* Right click on the map
* See the coordinates, the elevation, and the Google StreetView link

## Documents

