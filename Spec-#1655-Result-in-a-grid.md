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

![screenshot from 2016-04-19 11 00 12](https://cloud.githubusercontent.com/assets/319774/14633440/e6c7bbd0-061d-11e6-8438-3a5a0a4139c6.png)


### Nb of results

The number of results is displayed in the tab title.

![screenshot from 2016-04-19 09 21 57](https://cloud.githubusercontent.com/assets/319774/14630802/3d7981ba-0610-11e6-963c-fb31b6739528.png)

*New in 2.1*

### Sorting

Each column of the grid table is sortable. Clicking on the column header sorts the column or reverses the sorting order.

![screenshot from 2016-04-19 09 25 16](https://cloud.githubusercontent.com/assets/319774/14630912/ef7ff088-0610-11e6-8ab5-e6e27d1fae66.png)

![grid_-_sorting](https://cloud.githubusercontent.com/assets/319774/14630906/e68dc932-0610-11e6-8975-63713656213b.png)

*Same as in 1.6*

### Selection

#### How to select

Selection of items can be done by clicking on a row.

With Shift-Click user can select consecutive rows.

Behavior to be the same as in gmail.

*Behavior in 1.6: single click selects only one row, ctrl-click adds row to selection or deselects selected row, shift-click can select consecutive rows*

#### Map highlight

The selection of the current tab is displayed on the map by highlighting the selected items.

Only the elements of the current tab are highlighted.

*Behavior in 1.6: When setting `globalSelection` to true, all the selections from all the tabs are highlighted on the map.*

It's better to show on the map what the user can see in the current tab.

#### Retention of the selection

The selection is kept for a tab. This means that if a user makes a selection in one tab, goes to an other tab and gets back to the first one, the selection remains the same.

*Same behavior as in 1.6 when `globalSelection` is true*

#### Programmatic selection

A button with menu allows to select all/none or reverse selection. This applies to the current tab only.

![screenshot from 2016-04-19 09 48 29](https://cloud.githubusercontent.com/assets/319774/14631481/e3203ac0-0613-11e6-8163-35370d376ade.png)

*Behavior in 1.6: When setting `globalSelection` to true the selection applies to all tabs. This causes misleading with actions on selection.*

#### Actions on selection

When there is at least one element selected in the current tab, "zoom to selection" and "export as CSV" links appear.

![screenshot from 2016-04-19 10 01 24](https://cloud.githubusercontent.com/assets/319774/14631841/b0cc15ba-0615-11e6-9de2-a51d72c32e7b.png)

*Behavior in 1.6: the actions are available any time even if there's no selection.*

*When no element is selected, all results for current tab can be exported. This is misleading since the button label is "actions on selection".*

If people want to export results, they will most probably find the "select" button and the associated "export link".

#### Auto select

We don't think that auto selecting the first feature (like in 1.6) is good idea. It's misleading and conflicts with selection retention.

We could possibly propose an "auto select all" feature instead. But it must take retention of selection into account.

#### Max features limit

Each queriable layer is queried individually. Here are the proposed steps for a query:

 - request to get the number of results (hits) for a layer,
 - tab created for the layer,
 - number of results (hits) displayed in the tab title,
 - if number of results > limit (maxFeatures):
  - a "*" is displayed next to the number of results in tab title,
  - information message is displayed in the tab,
  - no request to get the feature
 - if number of results < limit:
  - request is sent to server
  - results are displayed in the grid and in the map.

![screenshot from 2016-04-18 13 24 30](https://cloud.githubusercontent.com/assets/319774/14602572/f3cae038-0568-11e6-8da2-c5e379d9f074.png)

#### Close grid

A close button (top right corner) allows user to close the panel. Results are cleared on the map.

## External Resources

Prototype: https://pgiraud.github.io/ngeo/design_results_grid/examples/contribs/gmf/apps/desktop/

## Architecture

## Configuration

* `globalSelection`: If true, selection state are remembered across all result
tabs when switching tab. Also the "select all", "select none" and "toggle" buttons act on all tabs
and not only the active tab. Default is false.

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

## Technical:
No good library was found for our user case (even Angular-UI grid was not usable). So we will start from scratch.

A ngeo component must be created to handle one grid. This component must be able to:

- Receive array of objects (key, value. One level) as datasource.
- Create and display an array.
- Select/unselect row.
- Select/unselect all row from one previously selected row to a new one by holding “shift” on the second select.
- Select/unselect all row in once.
- Toggle selected rows.
- Export the number of selected rows.
- Notify others components when a row is selected / unselected.
- Sort array by a column (ascending then descending).
- Display image, link (…) in a cell.
- Notify others components double-clicks on a row.

All modification (like sort) should be done on the received datasource directly. So it will be easy to export.
This component should works event if datasources don't come from a feature and don't need a map. 

Another component will be created in `contribs/gmf` to:

- Watches `ngeo.queryResult` service and create datasources for each source.
- Each sources with features will create a `ngeo.grid` component in a bootstrap navigation tab.
- The datasource for each `ngeo.grid` should be the filtered properties of each source 'features.
- This component manage the highlight, selected rows/features highlight, zoom from a selected row/feature on the map, etc.
- Displays whitch layer is queryable, fixes a maximum limit of results.
- Merge different source in one (same structure, see CGXP (concatenateTabs option)).
- Export selected rows as CSV.

## Implementation Examples

https://github.com/camptocamp/cgxp/blob/master/core/src/script/CGXP/plugins/FeaturesGrid.js
https://geomapfish-demo.camptocamp.net/1.6/theme/Transport?grid

## Exit-criteria

1. Select more than one layer in the layer tree.
1. Do a query on features of more than one layer.
1. The features should be display in different tabs.
1. In a tab we should have a table.
1. We should be able to sort on a column.
1. Select a line in the table.
1. The corresponding feature should be visible on the map.
1. Double click on  a feature.
1. The map should center on the feature.
1. If using the Ctrl-drag on many features  we should have a message like: maximal number of results (200) - number of results: 7454 - 136 results (in the current tab) 
1. Translations are made


## Documents


## Remarks about the implementation

Instead of tabs, [nav pills](http://getbootstrap.com/components/#nav-pills) are used because the planned design does not look that good in practice (see the screenshot below).

![gmf-grid](https://cloud.githubusercontent.com/assets/266474/17326175/d25f7a22-58af-11e6-8369-bcd53b6d34b2.png)
