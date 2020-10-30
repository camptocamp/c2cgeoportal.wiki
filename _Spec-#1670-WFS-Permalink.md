## Features

* [ ] WFS Permalink

* `wfs_layer` The layer
* `wfs_showFeatures` Show the features (else only recenter)
* `wfs_<attribute>`: List of values
* `wfs_ngroups`
* `wfs_<nb>_<attribute>`: List of values

## Layout


## External Resources


## Architecture

### WFS getFeature

- Create a new format for WFS Filter encoding. We decided to implement it in ol3, because we need to update the `writeGetFeature` from WFS format.
- Add support of WFS in `ngeoQuerier`
  - create `wfsSource` object on `ngeoQuerier` sources (no spec yet on this object)
  - add `issueWFSGetFeatureRequest` that parse all layers, check for `wfsSource` on them and call the request.
- See what need to be done as well for the `ngeoQueryResult`, is the format of this object still adapted ?
- Create a `desktopDisplayQueries` directive

### WFS Permalink

- Add a method in permalink service `getWfs` to retrieve `WFS` parameters.
- Create `ngeoQuerier` wfs sources for the queries.
- Implement a method (in a specific service or in `ngeoQuerier`) to transform wfs sources into WFS Filter Encoding and build the XML post content of the GetFeature request.
- Issue the request with the url params filters.

## Configuration

* `WFSTypes`: The types we should we able to query.
* `WFSURL`: The WFS server URL.
* `maxFeatures`: Maximum number of features returned.
* `srsName`: Projection code.
* `pointRecenterZoom`: Zoom level to use when result is a single point feature. If
   not set the map is not zoomed to a specific zoom level. Optional.

## Implementation Examples

https://github.com/camptocamp/cgxp/blob/master/core/src/script/CGXP/plugins/WFSPermalink.js

## Exit-criteria

Example of link that should works
* https://geomapfish-demo.camptocamp.net/1.6/theme/Transport?wfs_layer=fuel&wfs_osm_id=1420918679
* One feature is visible in the result panel and we are center on it.
* https://geomapfish-demo.camptocamp.net/1.6/theme/Transport?wfs_layer=fuel&wfs_osm_id=1420918679,441134960
* Two features are visible in the result panel and we are center on them.
* https://geomapfish-demo.camptocamp.net/sbrunner16/theme/OSM?map_zoom=7&tree_group_layers_Group=osm&wfs_layer=osm_scale&wfs_highway=bus_stop&wfs_name=Grand-Pont&wfs_operator=TL
* Two features are visible in the result panel and we are center on them.
* https://geomapfish-demo.camptocamp.net/sbrunner16/theme/Transport?map_zoom=7&tree_group_layers_Group=osm&wfs_layer=osm_scale&wfs_ngroups=2&wfs_0_ele=380&wfs_0_highway=bus_stop&wfs_0_operator=TL&wfs_1_highway=bus_stop&wfs_1_name=Grand-Pont&wfs_1_operator=TL
* 5 features are visible in the result panel and we are center on them.

## Documents