## Features

* [x] Design drawing tool to merge the both tools.
* [ ] Measure coordinates, length, area and azimut.
* [x] Delete one or all the geometries.
* [x] Export KML (one or all).
* [x] User option to display the final measure.
* [x] User option to defined on point: Size and color.
* [ ] User option to defined on circle: Radius, stroke size and color.
* [x] User option to defined on line: Stroke size and color.
* [x] User option to defined on polygon: Stroke size and color.
* [x] User option to defined on rectangle: Stroke size and color.
* [x] User option to defined on label: Title, size and color.
* [x] Be able to move, resize (square and circles) and rotate the geometries.
* [ ] For desktop and tablet (?)
* [ ] Add tooltips to buttons with icons.

## Layout

### General layout

6 tools available:
 - point,
 - line,
 - polygon,
 - circle,
 - rectangle,
 - text.

![page_main_layout 0 1](https://cloud.githubusercontent.com/assets/319774/13703650/cba0bcd4-e797-11e5-9fe8-0aa01da70397.png)

Modification of the geometry can be done any time by selecting the feature (either by clicking on the map or by clicking on the element in the list). Selection of features should only be possible when the drawing panel is open (see geoadmin or gmf1.6).
Selection of features should prevent any query on the map. Query should not be possible when drawing is open.

When selecting a feature clicking in items in the list, if the feature is not visible in the current view extent  the map should be centered (with pan animation) to the geometry (mid point for lines, interior point for polygons) with no zoom change.

See example: http://plnkr.co/edit/KNTG7OqGZW2sdGbloubK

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

![draw_-_feature_selected](https://cloud.githubusercontent.com/assets/319774/14488338/0aac2f32-0168-11e6-973f-49178a9cb272.png)


A default label is chosen automatically. The default value corresponds to the type of geometry + an iterator (ie. Point 1, Line 1, etc...).

The label is editable in place (ie. text turns into text input on click).

The measure(s) value is (are) displayed in the panel.

Exports to KML (or GPX) of the currently selected feature can be done via the export button (with dropdown menu if there are several formats available).

Feature can be removed using the "delete" button.

Styles are applied to feature on the map on-the-fly (ie. when changes are made by user in the form).

Feature can be deselected by click-out on the map. The list is shown again.

Also a link to go back to list is available in the panel.

[_Link to moqups project._](https://app.moqups.com/camptocamp/ZIt6XluK32)

#### Additional notes

Tooltip should be used as much as possible to tell the user what each (iconic) button means.

### Style editing

The style editor adapts to type of geometry.

![page_draw_-_style_editing 2](https://cloud.githubusercontent.com/assets/319774/13872953/65255490-ecee-11e5-82ba-da081058a361.png)

When the "display length/area/coordinates" is checked, the measure is displayed on the map using OL3 text.

![draw_-_feature_selected_display_area](https://cloud.githubusercontent.com/assets/319774/14488340/0bbbeda4-0168-11e6-92a1-402c3cecd501.png)

### Geometry editing

#### Selection

Cursor should be pointer when hovering a (non-selected) feature on the map.

![screenshot from 2016-03-07 13 16 18](https://cloud.githubusercontent.com/assets/319774/13569214/f999eedc-e466-11e5-94cb-67d69dbe15c1.png)

A feature can be selected either by clicking on the geometry on the map or by clicking on an item in the list.

Once the feature is clicked (on the map), a contextual menu with actions appears.

If the user selects the feature using the list, a click on the feature allows to show the actions menu.

The action menu is dismissed automatically on any click outside the menu. If dismissed, it can be displayed once again by clicking on the feature.

![screenshot from 2016-04-28 17 52 58](https://cloud.githubusercontent.com/assets/319774/14892218/198323b8-0d6a-11e6-8e1f-24b87b140476.png)

#### Modify vertices

Once a feature is selected, the vertices are displayed (as well as virtual vertices).

Vertices can me moved.

New vertices can be added by simply moving dragging virtual vertices that display at the middle of each segment.

Vertices can be deleted by a simple click without drag. (default OL3 behavior).

![screenshot from 2016-04-28 17 54 16](https://cloud.githubusercontent.com/assets/319774/14892247/3f733e1e-0d6a-11e6-807c-60a7c2cb246c.png)

##### Specific cases

 - Circles:

Circles can be resized. A point should appear when hovering the circle border. When dragging this point, the circle can be resized. (See Geoportail v3).

![screenshot from 2016-03-08 10 19 24](https://cloud.githubusercontent.com/assets/319774/13597170/568cacf0-e517-11e5-98e2-d14385fd7641.png)

Nice-to-have: the vertices (of the real polygon) should be hidden when the circle is selected. Though we need to know that the circle is selected (halo?). To be taken into account in a future evolution.

###### Additional notes for azimut and radius:

We shouldn't propose to display surface for circles, it isn't very relevant. Instead we should propose to display "radius a azimut".

![screenshot from 2016-06-28 18 02 44](https://cloud.githubusercontent.com/assets/319774/16422994/9cea7740-3d5a-11e6-802d-b50caab57635.png)

![screenshot from 2016-06-27 14 25 56](https://cloud.githubusercontent.com/assets/319774/16379671/3692c764-3c73-11e6-901e-1520fab55ee1.png)

When displaying the radius or the azimut, a segment should be displayed showing the radius.
The radius label should be displayed at the middle point of the segment.
The azimut label should be displayed outside of the circle, the label should be positioned so that it never intersects the circle. Ie. align should be "bottom-left" for azimut from 0 to 90°, "top-left" for azimut from 90° to 180°, etc...

When editing a circle, radius and azimut should be displayed only if checkboxes are checked.

When editing a circle, the user can still drag any point in the circle circumference. If the azimut is displayed then the point dragged is directly used for the new azimut.

 - Rectangles:

Vertices of each corner is displayed when feature is selected. Dragging any vertex resizes the rectangle.

![screenshot from 2016-03-07 14 03 08](https://cloud.githubusercontent.com/assets/319774/13570223/5655a57a-e46d-11e5-8cc6-9f39e4947d7c.png)

#### Move

After a selection of a feature, the user can move the feature by clicking on the "move" button in the contextual menu. Once the move interaction is active, the menu disappears, an icon appears at the mid point of the geometry (telling the user that the interaction is active). User can click-drag the feature to move it.

Vertices should stay visible when the move interaction is active.

User should be able to cancel move by pressing "Esc" when the interaction is active or by clicking ou the feature.
Move interaction is deactivated once the control is finished dragging.

![line_move](https://cloud.githubusercontent.com/assets/319774/13749907/a105cfaa-ea03-11e5-9580-d7ff7d281799.png)
![polygon_move](https://cloud.githubusercontent.com/assets/319774/13749912/a4b15bec-ea03-11e5-8a11-0af7fcfab5a4.png)

#### Rotate

After a selection of a feature, the user can rotate the feature by clicking on the "rotate" button in the contextual menu. Once the rotate interaction is active, the menu disappears, an icon appears at the mid point of the geometry (telling the user that the interaction is active). User can click-drag anywhere on the feature to rotate it.

Vertices should stay visible when the rotating interaction is active.

User should be able to cancel rotation by pressing "Esc" when the interaction is active or by clicking somewhere else than the rotate control.
Rotation interaction is deactivated once the control is finished dragging.

![line_rotate](https://cloud.githubusercontent.com/assets/319774/13749909/a21db5c4-ea03-11e5-95aa-7616a2b64b1e.png)
![polygon_rotate](https://cloud.githubusercontent.com/assets/319774/13749915/a6582868-ea03-11e5-8e52-4978ca626c72.png)

## External Resources

Inspiration and code should be taken from GeoportailV3. See https://github.com/Geoportail-Luxembourg/geoportailv3/tree/master/geoportailv3/static/js/draw


Move control (draggable button) should be placed at the flat mid point. See https://github.com/Geoportail-Luxembourg/geoportailv3/blob/bd1ebc56156a047cc0eaebd63ec92b6d326cba5e/geoportailv3/static/js/draw/featurepopupservice.js#L225.


## Architecture

Many services and directives are needed to implement this feature.
Most part of the work should be shared in `ngeo`.

### Service for the datas (drawn features).
As many other features in `ngeo` and `gmf`, we need a structure to store and share datas, here the **features**. We can have in a `value` an array of features, that gonna be 
* feed when drawing 
* changed on action (delete, edit)
* read from the list. 

As it might be a bit more complex than just an array, we could have a `service`, initiazed with some options, that contains the drawn features and several methods to interact with them (add, remove, export, import etc...).
This has to be in ngeo.

### Create feature directive

I would like to have a directive that handles the drawing of a feature, with a type as argument.
For ligne and polygon, we need to use measure interactions instead of drawing interactions.
All of these interactions are bound in a `ngeoBtnGroup`.

### Styling

* A directive that display a style form for a given feature (on init or on editing).
* A structure is defined to match the styling form.
* The style is stored in the feature, but not as a real style (because it's gonna mess the editing style). So either we save an `ol.style.Style` in a property of the feature (not with `setStyle` but `set('style_')`), or we save all form model values in the layer properties (`feature.set('color'); feature.set('width')` ...).

### Editing

Use a select and modify interaction. We need to create a new [modify interaction for the circle](https://github.com/Geoportail-Luxembourg/geoportailv3/blob/master/geoportailv3/static/js/draw/modifycircleinteraction.js).

The styleFn of the select should change the inner feature style (add point on vertex and make it more opaque).

The contextual menu on feature click: probably a directivement for that, maybe we can handle that with simple overlays ?

### Features List

Directly mapped on the angular value/service used for the drawn features. Provides some interaction (hover, click) that will share the context action menu.

### Draw directive

This might be in `gmf`, but i would like that all components of this directive are in `ngeo`. So we might need also a service in `ngeo` that handles most of the actions needed by this directive.

This directive manages the whole picture of drawing, the template, how other directives are displayed etc..

Hopefully, using external angular values for drawn features will avoid to have mendatory objects stored in the controller of this directive, because the directive is specific `gmf` and we want all components of the drawing can work together in an independant way: try to externalize everything you can.

Further analyses will come on monday.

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

Translations are made

## Documents


## Pending questions