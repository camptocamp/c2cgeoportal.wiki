`validated`

## Features

* [ ] Display a disclamer (small window) when we select a layer.
* [ ] Shouldn't automatically close.
* [ ] Should have a cross to close it.
* [ ] The same disclaimer should be visible only one time.

## Layout

Disclaimer message should be displayed as dismissible alert boxes in the bottom left corner of the map.

![screenshot from 2016-04-06 11 34 28](https://cloud.githubusercontent.com/assets/319774/14312924/dc7e56a4-fbee-11e5-8c6f-baaa7605f50d.png)

## External Resources


## Architecture


## Configuration

Layer UI Metadata:
* `disclamer`: The text to display

## Implementation Examples


## Exit-criteria

* Open Like: https://geomapfish-demo.camptocamp.net/1.6/theme/Transport
* Disclamer appears
* Close disclaimer
* Deselect the layers
* Select an other layer
* No disclamer appears
* Open like: https://geomapfish-demo.camptocamp.net/1.6/theme/Transport?tree_group_layers_Transport=&baselayer_ref=blank
* No disclamer appears
* Select a layer
* Disclamer appears
* Close
* Deselect the layer
* Select an other layer
* no disclamer appears
* Open like: https://geomapfish-demo.camptocamp.net/1.6/theme/Transport?tree_group_layers_Transport=&baselayer_ref=blank
* No disclamer
* Select a base layer layer
* Disclamer

## Documents

