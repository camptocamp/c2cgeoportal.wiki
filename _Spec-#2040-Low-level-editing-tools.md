## Features

* [ ] Drawing tools that can be used in the Measure, redlining, editing, querybuilder, profile.
* [ ] Drawing point, line, polygon, rectangle, circle, azimut?.
* [ ] Editing the geometries.
* [ ] Move (translate) the geometries.
* [ ] Resize the geometries.
* [ ] Rotate the geometries.
* [ ] Snap on predefined layers if they are visible.

## Layout


## External Resources


## Architecture


## Configuration

[wip] The drawing/ editing tools should be configurable:
```
draw: {
  point: {
    
  },
  line: {

  },
  polygon: {
    snaping: true
  }
}
```
```
edit: {
  line: {
    rotate: false,
    translate: true
  },
  polygon: {
    rotate: true
  },
  circle: {
    resize: true
  }
}
```

## Implementation Examples


## Exit-criteria

* Open the example

* Should snap on the layer every time

* Draw a point
* Edit a point

* Draw a line
* Edit a line
* Move a point
* Add a point
* Move the line
* Rotate the line

* Draw a polygon
* Edit a polygon
* Move a point
* Add a point
* Move the polygon
* Rotate the polygon

* Draw a circle (snapping ?)
* Edit a circle
* Move it (snapping ?)
* Resize it (snapping ?)

* Draw a rectangle
* Edit a rectangle
* move it
* Rotate it

* Translations are made

## Documents

