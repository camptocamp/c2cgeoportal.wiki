## Features

* [ ] Bullet point

## Layout

The Filters tool will implement existing query builder features:
 * Configurable list of filterable layers
 * Criterias combination type (all, one, none)
 * Automatic build of attributes list (via WFS request)
 * Operators list depends on attribute type
 * Value field type depends on attribute type
 * Spatial filter (point, line, circle, polygon)
 * WFS requests

It will also improve it in several ways:
 * Simplify user experience by adding a directed query, a form that was prepared in advance by an administrator
 * Be able to query either WMS or WFS. WMS queries result in the display of filtered data on the map
 * Add an option to save and re-use a query

### Global Tool Integration

The new tool will be added to the right, like other tools. A drop-down list will ask the user to choose a layer to be filtered:

![query_builder_7](https://cloud.githubusercontent.com/assets/319774/19388370/992eb458-921f-11e6-8422-9dad33fcba39.png)

A layer can be filterable or not filterable (configuration). If a user has the right to see a layer, then he has the right to filter it and the layer is listed in the drop-down list.

Another way of selecting the layer to be filtered is to choose the option filter in layertree's layer contextual menu:

![screenshot from 2016-11-22 16 22 57](https://cloud.githubusercontent.com/assets/319774/20529430/651d8688-b0d0-11e6-9eb8-299fa6caafc5.png)

The state of the filter tab is kept when tab is closed and then re-opened.

### WFS/WMS Queries

Configuration will allow to select if a layer will be queried via WMS (filter) or WFS. 

When a WMS layer is selected and a filter applied, the filter stays active only when the filter tab is open. When the filter tab is closed, layer data isn't filtered anymore [This behavior has to be confirmed].

WMS filters add an extra complexity to the features of the existing query builder. The filter itself must be implemented, but also the standard query (when a user clicks on the map) must also be updated as results must be filtered.

### Directed Filter

As soon as a layer is choosen, the directed filter form is displayed. Like in existing query builder, it is possible to choose between all, one or none of the filter criterias:

![query_builder_8](https://cloud.githubusercontent.com/assets/319774/20531646/b0bb01ae-b0d7-11e6-9400-21e7aec7c3bf.png)
![query_builder_15](https://cloud.githubusercontent.com/assets/319774/20531650/b0ccbf8e-b0d7-11e6-8a9b-702e4c7127d5.png)

Directed filter will be configured by an administrator. The administrator will choose which attribute will be displayed and which type of attribute it is:
 * List of values – user will be able to select one or more values
 * Full-text search – user will be able to enter a keyword
 * Date – user will be able to enter an interval of dates (via two date pickers)

Selected value(s) is(are) displayed below the form field:

![query_builder_9](https://cloud.githubusercontent.com/assets/319774/20531648/b0bbf488-b0d7-11e6-86af-afc4383e63b3.png)
![query_builder_10](https://cloud.githubusercontent.com/assets/319774/20531645/b0bae8a4-b0d7-11e6-8c71-1151a3c12cec.png)
![query_builder_11](https://cloud.githubusercontent.com/assets/319774/20531649/b0bc1742-b0d7-11e6-8dca-8605ce685eb4.png)

### Advanced Filter

Advanced filters implement the features of the existing query builder. The user can select any attribute or the spatial filter:

![query_builder_12](https://cloud.githubusercontent.com/assets/319774/20531647/b0bb4588-b0d7-11e6-9d28-a8485ce999fd.png)

#### Attribute Filter

![query_builder_13](https://cloud.githubusercontent.com/assets/319774/20531651/b0cf82d2-b0d7-11e6-8d7c-2e81bb08ced6.png)

#### Spatial Filter

When adding a spatial filter, the user is proposed to choose a "comparison type".

![spatial_filter_comparison_type](https://cloud.githubusercontent.com/assets/319774/22732192/9581728a-eded-11e6-9105-8547d53d1707.png)

The following comparison type are available:
 - Is inside of,
 - Contains,
 - Intersects.

![spatial_filter_comparison_type_2](https://cloud.githubusercontent.com/assets/319774/22732193/959440c2-eded-11e6-9e80-07f43db61dde.png)

Depending of the "comparison type" chosen, the user is then proposed a list of geometry drawing tools.

Point and line are not possible for the "is inside of" comparison type.

![spatial_filter_comparison_type_3](https://cloud.githubusercontent.com/assets/319774/22732195/959e900e-eded-11e6-979c-f274ccb75ce7.png)

Once the user has selected a geometry type, he can drawn the geometry on the map.

![spatial_filter_geometry_button](https://cloud.githubusercontent.com/assets/319774/22732196/95a1ea92-eded-11e6-92aa-4559ee4fcd96.png)

And then apply the filter to see the result.

![spatial_filter_final](https://cloud.githubusercontent.com/assets/319774/22732194/959e8744-eded-11e6-8a0e-33e843dd849c.png)

![spatial_filter_final_2](https://cloud.githubusercontent.com/assets/319774/22733207/34b552a6-edf1-11e6-980b-8f5f958f19c5.png)

Once the geometry is drawn or by clicking the "geometry" dropdown button again, the user is able to:
 - modify the geometry. A modify interaction is automatically activated when the dropdown menu is expanded,
 - modify the "comparison type" provided it's compatible with the geometry.

![spatial_filter_modify_comparison](https://cloud.githubusercontent.com/assets/319774/22733561/88ab6a84-edf2-11e6-85bb-91ed249d0b9c.png)

### Saved Filters

The user will be able to save a filter. Everything that was selected (layer, directed filter, advanced filter) is saved in the saved filter. A saved filter can be named and can be deleted. When a saved filter is selected, its filters configuration replaces everything in the form. Saved filters are visible only to the user.

Saved filters are available in a special menu:

![query_builder](https://cloud.githubusercontent.com/assets/319774/20531644/b0bae84a-b0d7-11e6-9066-e19dd70422af.png)

![screenshot from 2017-02-09 11 12 58](https://cloud.githubusercontent.com/assets/319774/22779071/88c9820e-eeb9-11e6-860b-6ac3ea4cf927.png)

The filters will be saved in the local storage and will not be exposed by the permalink.

## External Resources

describeFeatureType example :
http://www.ifremer.fr/services/wfs/surveillance_littorale?REQUEST=DescribeFeatureType&SERVICE=WFS&VERSION=1.0.0&TypeName=surval_rephy_historique


## Architecture

### Ui

Nothing special.

Select one layer for filter will trigger 2 requests:
- layer describeFeatureType
- layer filter conf (JSON)

From both response, build the form:
- no format seems to exist to parse describeFeatureType response
- maybe see https://github.com/camptocamp/ngeo/blob/master/src/ol-ext/format/xsdattribute.js for begining of schema format implementation.

Main directive in GMF.
Please create directive as angular [Components](https://docs.angularjs.org/guide/component) (no more directive).

Create a ngeo directive for `QueryBuilderField` that takes
- >type
- =binding
- >?codeList

Keep a structure for form binding, a javascript object stored in main directive controller (kind of array of rules).

From config request, build the first part of the form with `QueryBuilderField` directives.

###Filtering

Service that builds WFS `getFeature` with `ogc:filters` from the rules array.

Use ngeoQuery and query grid to manage the WFS side filters.
Add parameter for filters in `issue` method, look at [ol3 filters](https://openlayers.org/en/latest/apidoc/ol.format.filter.html), or maybe bind filters to the layers.

**Cautious**: The filters need to be bound with the layer, for the `QueryBox `and `GetFeatureInfo` active only on filtered features.


## Configuration

A functionality `FilterableLayers` will provide for each users the list of layers who will be present in the interface.

A layer metadata `EnumeratedAttributes` will provide the list of attribute who is enumerated.

A layer metadata `DirectedFilterAttribute` will provide let list of attributes who is uses as directed filter.

In the `vars` file we configure the enumerated attributes, see: https://camptocamp.github.io/c2cgeoportal/2.1/integrator/legacy_querier.html#configuration

The full attributes list and types will be configured in the mapfile and provides throw the `WFS/DescribeFeature`.

The displayed elements, attribute (already done) and enumerated attributes (TODO), will be provided by the i18n infrastructure.

## Implementation Examples
### Backend WMS
- API
https://github.com/geonetwork/core-geonetwork/blob/develop/services/src/main/java/org/fao/geonet/api/sld/SldApi.java

- SLD merge
https://github.com/geonetwork/core-geonetwork/blob/develop/core/src/main/java/org/geonetwork/map/wms/SLDUtil.java

## Exit-criteria


## Documents

