## Features

* [ ] Offer the possibility to open a window from an URL, used in the features results.
* [ ] Should have a simlink on: `cgxp.tools.openInfoWindow(url, title, width, height)`

## Layout

`validated`

Parameters are the same as in 1.6.

Content is scrollable if too big for the window.

![page_info_popup 37 1](https://cloud.githubusercontent.com/assets/319774/14310750/efa6cfb4-fbe3-11e5-8b5a-786d4c1c1e2d.png)

## External Resources


## Architecture

We should use the `ngeo.createPopup` service as we already do in the layertree example. https://github.com/camptocamp/ngeo/blob/master/examples/layertree.js

Update ngeo popover service. Add a method to set a remote content. This method will set content with an iframe and with the given size:

```js
infoPopup.setContent(this.sce_.trustAsHtml('<iframe src="http://sitn.ne.ch/production/wsgi/owner?  numcad=57&amp;nummai=485"
    align="left" scrolling="auto" frameborder="0" id="ext-comp-1258" 
    style="width: 431px; height: 468px;">
  </iframe>'));
```

Add a `setSize` method in the popup that override the style `max-width`, `width`, `margin-left` and `max-height` from `ngeo-popup` element.

## Configuration


## Implementation Examples


## Exit-criteria

* Select the layer OSM/OSM function/osm_open
* Do a query on it
* Click open
* The window should open (the content dependencies don't work)
* Translations are made

## Documents

