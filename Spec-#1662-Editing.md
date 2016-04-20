## Features

Simple editing
* [ ] Create, edit, delete an object.
* [ ] Edit the geometry.
* [ ] Edit the attributes.
* [ ] For desktop and tablet.
* [ ] Types: string, multi-line string, combobox, ?
* [ ] Snapping

## Layout


### Feature selected

The save button is disabled until a modification is made either on geometry or attributes.

## External Resources


## Architecture


## Configuration

Constants (index.html):
* layersURL: URL to the layers web service.
* mapserverUrl: The mapserver proxy URL, required when snapping is used.

Layer UI metadata:
* SnapResolutions: The range on witch one the layer should get the features (snap). If absent the snapping is disable.

## Implementation Examples

https://github.com/camptocamp/cgxp/blob/master/core/src/script/CGXP/plugins/Editing.js

## Exit-criteria

* Select an point layer
* Create a new point
* Fill the attributes
* Save
* Click on the map on the new feature
* The attibutes will be open with the right values
* Move the point
* Modify them
* Save
* Click on the map on the feature
* The attibutes will be open with the new values
* Move the point
* Modify them
* Cancel
* Click on the map on the feature
* The attibutes will be open with the old values
* Delete
* The feature will not be visible on the map

Same for a line layer and a polygone layer

Test also on a tablete.

Same with a snapped layer enable

## Documents

