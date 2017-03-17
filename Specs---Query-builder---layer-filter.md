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

![query_builder_-_1_-_select_layer](https://cloud.githubusercontent.com/assets/25748389/24006804/0c648e64-0a6d-11e7-9ef6-0461e2425e58.png)

A layer can be filterable or not filterable (configuration). If a user has the right to see a layer, then he has the right to filter it and the layer is listed in the drop-down list.

Another way of selecting the layer to be filtered is to choose the option filter in layertree's layer contextual menu:

![screenshot from 2016-11-22 16 22 57](https://cloud.githubusercontent.com/assets/319774/20529430/651d8688-b0d0-11e6-9eb8-299fa6caafc5.png)

The state of the filter tab is kept when tab is closed and then re-opened.

### WFS/WMS Queries

In order to be able to use filters on a WMS layer, the layer must also be capable of answering WFS requests.

Two buttons at the bottom of filters form allow the user to apply filters (TODO: add them to mockups):
 * "Apply filter" - Filters WMS layer and refresh map. When a filter is applied to the map, the filter stays active only when the filter tab is open. When the filter tab is closed, layer data isn't filtered anymore. When filter is applied to the map, if results from a query were displayed, they are removed.
 * "Get data" - Retrieves data via WFS and displays it the same way as if a query was made (grid or window). If results from a previous query were displayed, they are replaced by the result of the filters' WFS request.

WMS filters add an extra complexity to the features of the existing query builder. The filter itself must be implemented, but also the standard query (when a user clicks on the map) must also be updated as results must be filtered.

### Directed Filter

As soon as a layer is choosen, the directed filter form is displayed. Like in existing query builder, it is possible to choose between all, one or none of the filter criterias:


![query_builder_-_2_-_empty](https://cloud.githubusercontent.com/assets/25748389/24006850/2c4f8dc8-0a6d-11e7-8ce9-2e7fd35a8687.png)
![query_builder_-_criteria](https://cloud.githubusercontent.com/assets/25748389/24006881/3be00d9e-0a6d-11e7-9822-41bc29cb8388.png)

Directed filter will be configured by an administrator. The administrator will choose which attribute will be displayed and which type of attribute it is:
 * List of values – user will be able to select one or more values
 * Full-text search – user will be able to enter a keyword
 * Date – user will be able to enter an interval of dates (via two date pickers)
 * Number - user will be able to enter an interval of numbers

Selected value(s) is(are) displayed below the form field:

![query_builder_-_filter_1](https://cloud.githubusercontent.com/assets/25748389/24007008/aced1cac-0a6d-11e7-9f85-caeac314bb84.png)
![query_builder_-_filter_2](https://cloud.githubusercontent.com/assets/25748389/24007009/ad01d91c-0a6d-11e7-9beb-1f7048136622.png)
![query_builder_-_filter_finished](https://cloud.githubusercontent.com/assets/25748389/24007020/b636d082-0a6d-11e7-9c47-f59146f60fdb.png)

Once some criteria have been added, the user is proposed to save the current filter. See below.

### Advanced Filter

Advanced filters implement the features of the existing query builder. The user can select any attribute or the spatial filter:

![query_builder_-_advanced_criteria](https://cloud.githubusercontent.com/assets/25748389/24007075/df9cee66-0a6d-11e7-887d-7cdb377350d7.png)

A cross on the right allows the user to remove a filter (TODO: add this on mockups). This cross does not exist for directed filters, as directed filters cannot be added or removed by user.

#### Attribute Filter

Attribute filters allow user to define advanced rules:

 * List of values – user will be able to select one or more values (identical as directed filters)
 * String - operator (contains, equals, different) followed by a keyword
 * Date – operator (=, <>, <, >, <=, >=) followed by a date (via a date picker)
 * Number - operator (=, <>, <, >, <=, >=) followed by a number

![query_builder_-_advanced_criteria_2](https://cloud.githubusercontent.com/assets/25748389/24007096/e99dca70-0a6d-11e7-90dd-662fda07ef46.png)

#### Spatial Filter

When adding a spatial filter, the user is proposed to choose a "comparison type".

![spatial_filter_comparison_type](https://cloud.githubusercontent.com/assets/25748389/24033399/fe98feac-0aec-11e7-91f5-b0c78cf11380.png)

The following comparison type are available:
 - Is inside of,
 - Contains,
 - Intersects.

![spatial_filter_comparison_type_2](https://cloud.githubusercontent.com/assets/25748389/24033419/1b23b44a-0aed-11e7-8635-ec0c63962f82.png)

Depending of the "comparison type" chosen, the user is then proposed a list of geometry drawing tools.

Point and line are not possible for the "is inside of" comparison type.

![spatial_filter_comparison_type_3](https://cloud.githubusercontent.com/assets/25748389/24033430/2573ccd2-0aed-11e7-94dc-73405f2e1839.png)

Once the user has selected a geometry type, he can drawn the geometry on the map.

![spatial_filter_geometry_button](https://cloud.githubusercontent.com/assets/25748389/24033439/2dd889b2-0aed-11e7-9bd2-684f49a4b939.png)

And then apply the filter to see the result.

![spatial_filter_final](https://cloud.githubusercontent.com/assets/25748389/24033456/3d1be928-0aed-11e7-977a-3d91cea100b0.png)

![spatial_filter_final_2](https://cloud.githubusercontent.com/assets/25748389/24033459/43e0474a-0aed-11e7-8f7e-7c44270f7b78.png)

Once the geometry is drawn or by clicking the "geometry" dropdown button again, the user is able to:
 - modify the geometry. A modify interaction is automatically activated when the dropdown menu is expanded,
 - modify the "comparison type" provided it's compatible with the geometry.

![spatial_filter_modify_comparison](https://cloud.githubusercontent.com/assets/25748389/24033466/4b7f5b58-0aed-11e7-8f6b-ac7099058239.png)

### Saved Filters

The user will be able to save a filter. Everything that was selected (layer, directed filter, advanced filter) is saved in the saved filter. A saved filter can be named and can be deleted. When a saved filter is selected, its filters configuration replaces everything in the form. Saved filters are visible only to the user.

The list filters is specific to the currently chosen layer.

Saved filters are available in a special menu:

![saved](https://cloud.githubusercontent.com/assets/25748389/24007257/5231b59c-0a6e-11e7-88c7-85d43ecf3ea6.png)

The users can save a filter by clicking on the "save" button below the filter criterias. A modal window asks the user to give it a name.

![query_builder_-_save_modal](https://cloud.githubusercontent.com/assets/319774/22784847/03825e7c-eed2-11e6-8336-71a1cceae401.png)

If a filter of the same name is already available, the user is asked to confirm (with a confirm dialog) that he wants to overwrite the already existing filter.

![screenshot from 2017-02-14 17 34 58](https://cloud.githubusercontent.com/assets/319774/22938379/ec59d4f6-f2db-11e6-95ad-2f0dc3b62f28.png)

The filters will be saved in the local storage and will not be exposed by the permalink.

The users can delete the saved filters by clicking on the "manage filters" item in the dropdown menu. A modal window shows with the list of available of filters.

![query_builder_-_manage](https://cloud.githubusercontent.com/assets/319774/22784849/03898350-eed2-11e6-9141-67e26cf25e3f.png)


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

Overview: With this version we should have a GeoMapFish layer available in the layertree, and this layer should be compose with only one WMS layer (no groups), and should be queryable.

A functionality `FilterableLayers` will provide for each users the list of GMF layers who will be present in the interface.

<s>If a `FilterableLayers` is finally a list of WMS layers or a WMS layer group each WMS layer will be added in the interface.</s>

A GeoMapFish layer metadata `EnumeratedAttributes` will provide the list of attribute who is enumerated.

A GeoMapFish layer metadata `DirectedFilterAttributes` will provide let list of attributes who is uses as directed filter.

In the `vars` file we configure:
* The enumerated attributes, see: https://camptocamp.github.io/c2cgeoportal/2.1/integrator/legacy_querier.html#configuration
* The extra DB connexions, see: https://camptocamp.github.io/c2cgeoportal/master/integrator/filter.html#configuration (required to make the i18n string collection).

The full attributes list and types will be configured in the mapfile and provides throw the `WFS/DescribeFeature`, than the server should responds to it.

The displayed elements, attribute (already done) and enumerated attributes (TODO), will be provided by the i18n infrastructure.

## Implementation Examples
### Backend WMS
- API
https://github.com/geonetwork/core-geonetwork/blob/develop/services/src/main/java/org/fao/geonet/api/sld/SldApi.java

- SLD merge
https://github.com/geonetwork/core-geonetwork/blob/develop/core/src/main/java/org/geonetwork/map/wms/SLDUtil.java

## Exit-criteria


## Documents

