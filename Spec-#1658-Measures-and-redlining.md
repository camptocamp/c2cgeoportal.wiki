## Features

* [ ] Design drawing tool to merge the both tools.
* [ ] Measure coordinates, length, area and azimut.
* [ ] Delete one or all the geometries.
* [ ] Export KML (one or all).
* [ ] User option to display the final measure.
* [ ] User option to defined on point: Size and color.
* [ ] User option to defined on circle: Radius, stroke size and color.
* [ ] User option to defined on line: Stroke size and color.
* [ ] User option to defined on polygon: Stroke size and color.
* [ ] User option to defined on rectangle: Stroke size and color.
* [ ] User option to defined on label: Title, size and color.
* [ ] Be able to move, resize (square and circles) and rotate the geometries.
* [ ] For desktop and tablet (?)
* [ ] Add tooltips to buttons with icons.

## Layout

[WIP]

### General layout

5 tools available:
 - point,
 - line,
 - polygon,
 - circle,
 - rectangle,
 - text.

![page_main_layout 0 1](https://cloud.githubusercontent.com/assets/319774/13572271/afdf2786-e479-11e5-9673-5f40650876f5.png)

Modification of the geometry can be done any time by selecting the feature (either by clicking on the map or by clicking on the element in the list). Selection of features should only be possible when the drawing panel is open (see geoadmin or gmf1.6).
Selection of features should prevent any query on the map. Query should not be possible when drawing is open.

### Measure while drawing

Measure is displayed while drawing.
 - length for lines,
 - area for polygons,
 - azimut for circles.

A help message tooltip is displayed.

![](http://i.imgur.com/TkhqePh.png)

![](http://i.imgur.com/ayhiBau.png)

### Attributes and style editing

Drawing panel shows the attributes (label for now) and style editor when a feature is selected or when a new feature is drawn (tools and list are replaced).

![page_feature_selected 1](https://cloud.githubusercontent.com/assets/319774/13669173/d2f673ba-e6c1-11e5-8578-0a7835cb107e.png)

A default label is chosen automatically. The default value corresponds to the type of geometry + an iterator (ie. Point 1, Line 1, etc...).

The label is editable in place (ie. text turns into text input on click).

The measure(s) value is (are) displayed in the panel.

Exports to KML (or GPX) of the currently selected feature can be done via the export button (with dropdown menu if there are several formats available).

Feature can be removed using the "delete" button.

Styles are applied to feature on the map on-the-fly (ie. when changes are made by user in the form).

Feature can be deselected by click-out on the map.

[_Link to moqups project._](https://app.moqups.com/camptocamp/ZIt6XluK32)

#### Additional notes

Tooltip should be used as much as possible to tell the user what each (iconic) button means.

### Style editing

The style editor adapts to type of geometry.

![page_style_editing 2](https://cloud.githubusercontent.com/assets/319774/13669467/0423e13c-e6c4-11e5-96ec-ff8965326578.png)

### Geometry editing

#### Selection

Cursor should be pointer when hovering a (non-selected) feature on the map.

![screenshot from 2016-03-07 13 16 18](https://cloud.githubusercontent.com/assets/319774/13569214/f999eedc-e466-11e5-94cb-67d69dbe15c1.png)

Once the feature is selected, a contextual menu with actions appears.

![page_feature_actions_menu 5](https://cloud.githubusercontent.com/assets/319774/13670123/397a9912-e6c8-11e5-9c9f-1547a5ea10d2.png)

#### Modify vertices

Once a feature is selected, the vertices are displayed. Vertices can me moved. New vertices can be added.

![screenshot from 2016-03-07 13 11 55](https://cloud.githubusercontent.com/assets/319774/13569274/5c2ed95e-e467-11e5-919f-e0d9b25968d3.png)

#### Move

Once a feature is selected, it can be dragged around. Cursor should be "grab" when hovering the selected feature and grabbing while dragging.

![screenshot from 2016-03-07 13 11 55](https://cloud.githubusercontent.com/assets/319774/13569237/21ca4fdc-e467-11e5-8c16-d5e5435bf9bd.png)

![screenshot from 2016-03-07 13 11 55](https://cloud.githubusercontent.com/assets/319774/13569250/35ef2d02-e467-11e5-9709-24977a98dca2.png)

#### Rotate

After a selection of a feature, the user can rotate the feature by clicking on the "rotate" button in the contextual menu. Once the rotation active, the menu disappears, the feature rotates when mouse is moved. User can click to stop rotation.

Vertices should be hidden when the rotating interaction is active.

User should be able to cancel rotation by pressing "Esc" when the interaction is active.

#### Specific cases

 - Circles:

Circles can be resized. A point should appear when hovering the circle border. When dragging this point, the circle can be resized. (See Geoportail v3).

![screenshot from 2016-03-08 10 19 24](https://cloud.githubusercontent.com/assets/319774/13597170/568cacf0-e517-11e5-98e2-d14385fd7641.png)

Nice-to-have: the vertices (of the real polygon) should be hidden when the circle is selected. Though we need to know that the circle is selected (halo?). To be taken into account in a future evolution.

 - Rectangles:

Vertices of each corner is displayed when feature is selected. Dragging any vertex resizes the rectangle.

![screenshot from 2016-03-07 14 03 08](https://cloud.githubusercontent.com/assets/319774/13570223/5655a57a-e46d-11e5-8cc6-9f39e4947d7c.png)

## External Resources

Inspiration and code should be taken from GeoportailV3. See https://github.com/Geoportail-Luxembourg/geoportailv3/tree/master/geoportailv3/static/js/draw

## Architecture

## Configuration

minAzimuth: The minimum azimuth value, e.g. -180, default is 0.

symbolizers: (optional) Styles of the features drawn on the map when measuring.
If provided they will override the default styles.
Possible symbolizer types are "Point", "Line" and "Polygon".
Example:
      symbolizers: {
          "Point": {
              pointRadius: 10,
              graphicName: "square",
              fillColor: "blue",
              strokeWidth: 1,
              strokeColor: "red"
          }
      }

azimuthSymbolizers: (optional) Styles of the features drawn on the map when measuring
azimuths. If provided they will override the default
styles. Possible symbolizer types are "Point", "Line" and "Polygon".
See ``symbolizers`` for an example.

## Implementation Examples

* https://github.com/camptocamp/cgxp/blob/master/core/src/script/CGXP/plugins/Measure.js
* https://github.com/camptocamp/cgxp/blob/master/core/src/script/CGXP/plugins/Redlining.js
* Prototype: https://github.com/camptocamp/ngeo/compare/master...pgiraud:desktop_draw

## Exit-criteria

* Draw a point
* Change his size
* Change his color
* Display coordinate
* Close: should stay

* Draw a line
* Change his color
* Change his stroke size
* Display the length
* Close: should stay

* Draw a polygon
* Change his color
* Change his stroke size
* Display the area
* Close: should stay

* Draw a circle
* Change his color
* Change his stroke size
* Change his radius
* Display the area
* Close: should stay

* Draw a rectangle
* Change his color
* Change his stroke size
* Display the area
* Close: should stay

* Draw a label
* Change his title
* Change his color
* Change his size
* Close: should stay

* Edit a point
* be able to move

* Edit a line
* Be able to move and add points

* Edit a polygon
* Be able to move and add points

* Edit a circle
* Be able to move and resize

* Edit a rectangle
* Be able to move and resize

* Be able to rotate the polygon, the line and the rectangle 

* Be able to extort as a KML

* Be able to remove one feature or all features.

## Documents


## Pending questions