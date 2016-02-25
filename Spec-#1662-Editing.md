## Features

Simple editing
* [ ] Create, edit, delete an object.
* [ ] Edit the geometry.
* [ ] Edit the attributes.
* [ ] For desktop and tablet.
* [ ] Types: string, multi-line string, combobox, ?
* [ ] Snapping

## Layout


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


## Documents

