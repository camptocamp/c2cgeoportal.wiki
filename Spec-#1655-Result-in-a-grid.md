## Features

* [ ] Result in a grid.
* [ ] A tab per feature type.
* [ ] Be able to merge different type name (same structure).
* [ ] Be able to have some HTML, link, image, open popup, ...
* [ ] Synchronizer the selection with the map.
* [ ] Zoom on the selection.
* [ ] Display witch layer isn't queryable.
* [ ] Display: the maximal number of results, the total number of results, the number of result in the current tab.
* [ ] Be able to sort on a column.
* [ ] Double click on a feature to center on it.
* [ ] To be defined...

## Layout

![screenshot from 2016-04-15 16 23 50](https://cloud.githubusercontent.com/assets/319774/14564554/572a6a48-0327-11e6-98f3-6507373e0163.png)
![screenshot from 2016-04-15 16 24 06](https://cloud.githubusercontent.com/assets/319774/14564555/573c779c-0327-11e6-8d18-412fa32adbab.png)

![screenshot from 2016-04-18 13 24 30](https://cloud.githubusercontent.com/assets/319774/14602572/f3cae038-0568-11e6-8da2-c5e379d9f074.png)

## External Resources

Prototype: https://pgiraud.github.io/ngeo/design_results_grid/examples/contribs/gmf/apps/desktop/

## Architecture

## Configuration

* `globalSelection`: If true, selection state are remembered across all result
tabs when switching tab. Also the "select all", "select none" and "toggle" buttons act on all tabs
and not only the active tab. This also enable global result in export pdf. Default is false.

* `autoSelectFirst`: If true, the first row of every result grid is automatically selected. Default is true.

* `pointRecenterZoom`: Zoom level to use when recentering on point items (optional).

* `maxFeatures`: Maximum total number of features listed in all grids.
Default is 200. If this plugin is combined to plugins that provide a
``maxFeatures`` parameter, such as ``cgxp.plugins.QueryBuilder`` or
``cgxp.plugins.GetFeature``, this value will be superseded by the
value of the provided ``maxFeatures`` parameter.

* `showUnqueriedLayers`: show or hide the unqueried layers in the tabpanel, default is true.

* `concatenateTabs`: Merge each layer in one tab for each given array.
All layers from one array must have only identical attributes.
Exemple: `concatenateTabs: {'tab_title': [layer1, ..., layerN]}`

* `defaultStyle`:  A style properties object to be used to show all features on the map (optional).
Defaults to ``...``.

* `highlightStyle`: A style properties object to be used to show features
on the map when clicking on the rows in the grid (optional).
Defaults to ``...``.

## Implementation Examples

https://github.com/camptocamp/cgxp/blob/master/core/src/script/CGXP/plugins/FeaturesGrid.js
https://geomapfish-demo.camptocamp.net/1.6/theme/Transport?grid

## Exit-criteria

* Select more than one layer in the layer tree.
* Do a query on features of more than one layer.
* The features should be display in deferent tabs.
* In a tab we should have a table.
* We should be able to sort on a column.
* Select a line in the table.
* The corresponding feature should be visible on the map.
* Double click on  a feature.
* The map should center on the feature.
* If using the Ctrl-drag on many features  we should have a message like:
  maximal number of results (200) - number of results: 7454 - 136 results (in the current tab) 


## Documents

