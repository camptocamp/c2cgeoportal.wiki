# Info Bar
## Features

* [ ] Information bar like in Lux.
* [ ] Scale shooser.
* [ ] Coordinate chooser - mouse coordinates.
* [ ] Mouse coordinates
* [ ] Elevation (optional).
* [ ] Display contextual information on right click. (still to be designed!)
* [ ] Desktop.
* [ ] Scale change ??

## Layout

`validated`

https://pgiraud.github.io/ngeo/design_map_info/examples/contribs/gmf/apps/desktop/
Code: https://github.com/camptocamp/ngeo/compare/master...pgiraud:design_map_info?expand=1

Elements in the bar should be static (stay in place) as much as possible (for example update of coordinates should not change the position of other elements). It's weird to see elements moving while hovering the map.
It's important to use a monospace font for mouse position display.

![screenshot from 2016-03-22 11 58 28](https://cloud.githubusercontent.com/assets/319774/13949461/776f11b0-f025-11e5-9813-209040128a23.png)

The info bar is collapsed or open by default (configurable). A button in the bottom right corner of the map allows user to display the info bar.

![screenshot from 2016-03-22 12 00 56](https://cloud.githubusercontent.com/assets/319774/13949506/c1484360-f025-11e5-914b-ada7341b8665.png)

Optional elevation could be displayed like in the image below.

![screenshot from 2016-03-22 12 00 17](https://cloud.githubusercontent.com/assets/319774/13949492/af9dd2ce-f025-11e5-9f8c-538aa137818d.png)

The coordinates system (SRS) can be chosen using a dropup menu. Same applies for the elevation if several services are available.

Integrator can configure the prefix, separator and suffix.

![screenshot from 2016-03-22 12 03 49](https://cloud.githubusercontent.com/assets/319774/13950827/7e6814e6-f02d-11e5-8b45-ba15e358419f.png)

The integrator is able to decide if the info bar is expanded (open) or collapsed (closed) by default when the application is loaded.

## External Resources


## Architecture


## Configuration

 * Open or closed by default
 * Render variables like prefix suffix separatornumDigits like in 1.6

## Implementation Examples


## Exit-criteria

* Be able to see the infobar
* To hide it
* See the scale
* Change the scale
* The map should zoom on the new scale
* See the mouse coordinates
* Change the projection
* The mouse coordinates should use the new projections
* See the elevation
* Change the elevation source
* See the new value
* Right click on the map
* Be able to see and select the coordinates, and the elevation
* Translations are made

## Documents

