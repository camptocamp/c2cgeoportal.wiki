## Features

* [ ] Offer the possibility to open a window from an URL, used in the features results.
* [ ] Should have a simlink on: `cgxp.tools.openInfoWindow(url, title, width, height)`

## Layout

![page_info_popup 37](https://cloud.githubusercontent.com/assets/319774/14310180/e156fdb0-fbe0-11e5-904a-f51063946519.png)

## External Resources


## Architecture

We should use the `ngeo.createPopup` service as we already do in the layertree example. https://github.com/camptocamp/ngeo/blob/master/examples/layertree.js

## Configuration


## Implementation Examples


## Exit-criteria

* Select the layer OSM/OSM function/osm_open
* Do a query on it
* Click open
* The window should open (the content dependencies don't work)

## Documents

