## Features

* [ ] Display the query result in a window.
* [ ] Be able to display a specific feature on the map.
* [ ] Group the features by type.
* [ ] The feature should be close and display only one field.
* [ ] The first feature should be open.

## Layout

![features_window](https://cloud.githubusercontent.com/assets/319774/14915764/abc6c2ba-0e15-11e6-87e2-ed9c25fb0103.png)

We'll use the same component for displaying query results as in the mobile application. The only difference is that the panel cannot be collapsed or expanded.

## External Resources


## Architecture

Should we use the same component an on mobile? 

## Configuration

* `defaultStyle`: A style properties object to be used to show all features on the map (optional).
Set `label` to `null` to hide labels.
Defaults to ``...``.

* `highlightStyle`: A style properties object to be used to show features
on the map when hovering the row in the grid (optional).
Set `label` to `null` to hide labels.
Defaults to ``...``.

* `showUnqueriedLayers`: Show or hide the unqueried layers in the tabpanel, default is true.

* `openFeatures`: The number of query results that will be expand in the grid
when loaded, default is 1.

## Implementation Examples

https://github.com/camptocamp/cgxp/blob/master/core/src/script/CGXP/plugins/FeaturesWindow.js

## Exit-criteria

* Do a query.
* A window should be open with the result.
* Only the first feature should be open.
* We should have a way to display a specific feature on the map.

## Documents

