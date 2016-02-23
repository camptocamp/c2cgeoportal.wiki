## Features

 * [ ] Drawing tools that can be used in the Measure, redlining, editing, and in the querybuilder (point, line, polygon, rectangle, circle, azimut?).
 * [ ] Design drawing tool to merge the booth tools
 * [ ] Editing the geometries (generic)
 * [ ] Rotate the geometries (generic ?)
 * [ ] Delete the geometries
 * [ ] Export KML
 * [ ] For desktop and tablet (?)

## Layout

[WIP]

### General layout

5 tools available:
 - point,
 - line,
 - polygon,
 - circle,
 - text.

![](http://i.imgur.com/iCq3G43.png)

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

Title and description can be added for an element. A default title is chosen automatically. The default value corresponds to the type of geometry + an iterator (ie. Point 1, Line 1, etc...)

The measure is displayed in the popup.

![](http://i.imgur.com/QzsrzFA.png)

Styling can be managed on the same popup by clicking on the brush icon.

Clicking on "cancel" button gets back to previous styling.

![](http://i.imgur.com/eNtDgYN.png)


[_Link to moqups project._](https://app.moqups.com/camptocamp/ZIt6XluK32)

## External Resources

Inspiration and code should be taken from GeoportailV3. See https://github.com/Geoportail-Luxembourg/geoportailv3/tree/master/geoportailv3/static/js/draw

## Architecture

## Configuration


## Implementation Examples

Prototype: https://github.com/camptocamp/ngeo/compare/master...pgiraud:desktop_draw

## Exit-criteria


## Documents

## Pending questions

Should measurement be optionally displayed on map once the feature is drawn?