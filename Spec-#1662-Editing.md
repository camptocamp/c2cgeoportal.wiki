## Features

Simple editing
* [ ] Create, edit, delete an object.
* [ ] Edit the geometry.
* [ ] Edit the attributes.
* [ ] For desktop and tablet.
* [ ] Types: string, multi-line string, combobox, ?
* [ ] Snapping

## Questions
 - Multi geometry support ?
 - Do we want to add a new panel for the edition ? in addition to the drawing panel

## Layout

`validated`

![editing](https://cloud.githubusercontent.com/assets/319774/14776730/a27cd1a4-0ac8-11e6-8b26-1b28ecda2fe2.png)

### Select layer

The user needs to select a layer before he can edit features. Since we're not using an editing dedicated interface anymore, this will avoid confusion by forcing the user to be more aware of his actions. .

_Behavior in 1.6: Any feature of any editable and visible layer can be selected on the map and edited._

![editing_-_select_layer](https://cloud.githubusercontent.com/assets/319774/14776738/a87d9912-0ac8-11e6-8d0c-08553916c615.png)

### Layer selected

Once the layer is selected:
 - the user can select feature on the map or draw a new feature for this layer.
 - a pen icon appears next to the edited layer in the layer tree.
 - the user can stop editing.

![editing_-_layer_selected](https://cloud.githubusercontent.com/assets/319774/14776739/aa11c0c8-0ac8-11e6-9791-daa48d3fb322.png)

### Feature selected

Once the feature is selected:
 - The vertices of the geometry appears on the map.
 - The attributes appears in the right panel. The user can modify them. The type of input depend on the type of attribute.
 - The save button is disabled until a modification is made either on geometry or attributes.

Attribute editing is supposed to work exactly the same as in 1.6. Input can be of type "text", "number", "list of values", etc...

![editing_-_feature_selected](https://cloud.githubusercontent.com/assets/319774/14776743/ac291b2c-0ac8-11e6-8ce6-e3bceea91e63.png)

### Geometry actions

Once the feature is selected an actions menu may appear where the user clicked. See drawing tools.

If relevant, additional actions (like "cut geometry") may appear in the menu.

![editing_-_geometry_actions](https://cloud.githubusercontent.com/assets/319774/14776746/b061052e-0ac8-11e6-9d40-bb7f8f9c054f.png)

### Actions

If relevant, additional actions may be made available to the user.

![editing_-_actions](https://cloud.githubusercontent.com/assets/319774/14776747/b1cd8464-0ac8-11e6-9465-f1530b736aaa.png)

### Cut geometry

(If relevant) Once the user clicked the "cut geometry" button, the user can:
 - directly click on the map to select an other polygon,
 - or activate the draw tool to draw a new polygon.

![editing_-_cut_geometry](https://cloud.githubusercontent.com/assets/319774/14776749/b38e4b1c-0ac8-11e6-9b3f-983a33eeb22f.png)

### Feature modified

Once the feature is modified (either geometry, or attributes), the save button is activated.

![editing_-_feature_modified](https://cloud.githubusercontent.com/assets/319774/14776757/bd04b6a4-0ac8-11e6-8440-bb7904915894.png)

### Unsaved modifications

In case the feature is going to be unselected and there are unsaved modifications, the user is notified.
 - "continue without saving" will go forward without saving modifications,
 - "cancel" will close the modal without going further,
 - "Save" will go forward after saving the modifications.

![editing_-_unsaved_modifications](https://cloud.githubusercontent.com/assets/319774/14776759/c0706bd0-0ac8-11e6-922d-cdb8058d0e9e.png)

### Delete feature

When trying to delete a feature, the user is asked for confirmation.

![editing_-_delete_feature](https://cloud.githubusercontent.com/assets/319774/14776765/c5a6fbb4-0ac8-11e6-810f-635e0aa67b19.png)


## External Resources

demo:
 * https://geomapfish-demo.camptocamp.net/2.0/edit (login username: admin, password: c2c)

## Architecture

The editable layers must be found in the theme; a layer is editable is it had the `editable` attribute.

### Attributes configuration

For each layer, the attributes configuration can be found at (see `layersURL` variable):
 * `layersURL + layerId + '/md.xsd'`

The returned file is a XSD document; this document must be used to build the form.
Example:
 * https://geomapfish-demo.camptocamp.net/2.0/wsgi/layers/71/md.xsd

### Attributes value

To get the attributes value for a specific feature a BBOX query must be made:
 * `layersURL + layerIdList + '?bbox=minx,miny,max,maxy`

Where layerIdList is the comma separated list of the editable layer ids (example: `69,70,71`)
Example:
 * https://geomapfish-demo.camptocamp.net/2.0/wsgi/layers/71,70,69?bbox=545324,155874,545574,156124

The result is a FeatureCollection and the `properties` object contains the attributes values.
FIXME: how to handle multiple results, take the first one?


### Saving changes

Create: 
 * `POST layersURL + layerId`
 * The posted data is a FeatureCollection

Update:
 * `PUT layersURL + layerId`
 * The posted data is a Feature

Delete:
 * `DELETE layersURL + layerId + '/' + featureId`

## Configuration

Constants (index.html):
* `layersURL`: URL to the layers web service.
* `mapserverUrl`: The mapserver proxy URL, required when snapping is used.

Options:
* tolerance ?

Layer UI metadata:
* minResolution: The minimum resolution to get features (snap). If absent the snapping is disable.
* maxResolution: The maximum resolution to get features (snap).

## Snapping

In order to enable snapping on other layers, the snapped layers must be configured with a specific Metadata: `snapping`. The value should be a javascript object "{}" with the following possible properties:
* edge (boolean): whether to allow snapping on edges or not,
* vertex (boolean): whether to allow snapping on vertices or not,
* tolerance (number): the pixel tolerance.

The presence of this metadata (even if empty) tells that the layer is snappable.

Snapping will work for layers that are visible on the map. min & max resolution has to be taken into account.

Technically it's probably easier to create an `ol.interaction.Snapping` per layer.

See how it has been done in CGXP: https://github.com/camptocamp/cgxp/commit/99c5ae5da7204a7b3ad87f8f3bebe950887c12b2

## Implementation Examples

https://github.com/camptocamp/cgxp/blob/master/core/src/script/CGXP/plugins/Editing.js

## Exit-criteria

### Create new feature
* Select an point layer
* Create a new point
* Fill the attributes
* Save -> feature is added to layer

### Select existing feature

* Click on the map on the new feature
* The attributes will be open with the right values
* Move the point
* Save -> modifications are saved

### Cancel modifications

* Click on the map on the feature
* The attributes will be open with the new values
* Move the point
* Cancel -> User is notified that modifications are not saved

### Delete feature

* Click on the map on the feature
* Delete -> feature is not be visible on the map

### Stop editing

* Select layer to edit
* Select feature for this layer
* Stop editing -> Layer is not editable anymore

### Stop editing bis

* Select layer to edit
* Draw feature
* Stop editing -> Message notifying for unsaved changes appears

### Stop editing ter

* Select layer to edit
* Select feature
* Modify attributes or geometry
* Stop editing -> Message notifying for unsaved changes appears

### Miscelaneous

Same for a line layer and a polygon layer

Test also on a tablet.

Same with a snapped layer enable

Translations are made

## Documents
