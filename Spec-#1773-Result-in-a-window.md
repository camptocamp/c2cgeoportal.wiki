## Features

* [ ] Display the query result in a window.
* [ ] Be able to display a specific feature on the map.
* [ ] Group the features by type.
* [ ] The feature should be close and display only one field.
* [ ] The first feature should be open.

## Layout

`validated`

![features_window_-_police_1_ filter _2](https://cloud.githubusercontent.com/assets/319774/14959041/dadb62de-108d-11e6-8f40-f912f7110a0a.png)

We'll use the same component for displaying query results as in the mobile application. The only difference is that the panel cannot be collapsed or expanded.

Also we'll add a filter button with menu allowing user to only show the results for a given layer.

The filter settings are cleared when a new query is done.

![features_window_-_police_1_ filter _2](https://cloud.githubusercontent.com/assets/319774/15537733/50e8bb24-2278-11e6-8389-1cc9b0682584.png)
![features_window_-_police_1_ filter _3](https://cloud.githubusercontent.com/assets/319774/15537732/50e555ba-2278-11e6-9fa8-2bbd0fdb2ec2.png)
![features_window_-_police_2_ filter](https://cloud.githubusercontent.com/assets/319774/15537731/50e5188e-2278-11e6-8c20-7c7cc747c187.png)
![features_window_-_restaurant_1_ filter](https://cloud.githubusercontent.com/assets/319774/15537735/50fa0848-2278-11e6-9353-ae3e50584d6f.png)
![features_window_-_restaurant_1_ filter _1](https://cloud.githubusercontent.com/assets/319774/15537734/50f9c8d8-2278-11e6-97e6-9ea966b72b81.png)

The idea is to keep this simple feature as simple as possible for the end-user.
The "results in a grid" component is better suited for advanced results rendering.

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
* Translations are made

## Documents

