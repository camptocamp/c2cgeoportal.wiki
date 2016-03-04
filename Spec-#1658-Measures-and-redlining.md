## Features

* [ ] Design drawing tool to merge the booth tools.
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
* [ ] Be able to move, resize and rotate the geometries.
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

![page_main_layout 0](https://cloud.githubusercontent.com/assets/319774/13524817/d60691c0-e1fd-11e5-8704-cc55d3a19d8d.png)

Modification of the geometry can be done any time by selecting the feature (either by clicking on the map or by clicking on the element in the list).

### Measure while drawing

Measure is displayed while drawing.
 - length for lines,
 - area for polygons,
 - azimut for circles.

A help message tooltip is displayed.

![](http://i.imgur.com/TkhqePh.png)

![](http://i.imgur.com/ayhiBau.png)

### Popup for attributes and style editing

![page_page_1 1 2](https://cloud.githubusercontent.com/assets/319774/13524820/d731ae9a-e1fd-11e5-9f87-c9a382d12ba4.png)

A default title is chosen automatically. The default value corresponds to the type of geometry + an iterator (ie. Point 1, Line 1, etc...)

The measure(s) value is (are) displayed in the popup.

Exports to KML (or GPX) of the currently selected feature can be done via a dropdown menu within the vertical ellipsis button.

Styles are applied to feature on the map on-the-fly (ie. when changes are made by user in the form).

[_Link to moqups project._](https://app.moqups.com/camptocamp/ZIt6XluK32)

#### Additional notes

Once the popup is closed (using the cross button), the feature keeps being selected. This can help geometry editing. (See google mymaps)

The popup cannot be moved by the user.

The popup should remain as small as possible.

Tooltip should be used as much as possible to tell the user what each (iconic) button means.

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


## Documents


## Pending questions