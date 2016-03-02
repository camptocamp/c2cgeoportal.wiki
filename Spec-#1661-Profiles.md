## Features

* [ ] Altimetry profiles - Implementation as in map.geoadmin (D3 graph)
* [ ] Two way map interaction
* [ ] For Desktop and tablet.

## Layout

![screenshot from 2016-03-02 14 58 18](https://cloud.githubusercontent.com/assets/319774/13462341/37ac3eb6-e087-11e5-90c8-517292fe0f48.png)


## External Resources


## Architecture


## Configuration

As content in the index.html:
serviceUrl: The url to the profile service.

Other configuration:
* style: The style to be applied to the control vector layer (optional).
* rasterLayers: The list of raster layers.
* nbPoints: The number of points to show in the charts (optional). Defaults to 100.
* noDataValue: The number representing no data values in the raster layers. Default to null.
* markerStyle: The style to be applied to the marker when hovering the chart (optional). e.-g.:
```js
    markerStyle: OpenLayers.Util.applyDefaults({
        pointRadius: 4,
        graphicName: "square",
        fillColor: "yellow",
        fillOpacity: 1,
        strokeWidth: 1,
        strokeOpacity: 1,
        strokeColor: "#333333",
        fontSize: 12,
        fontColor: '#FF0000',
        labelAlign: 'lt',
        labelYOffset: 5
    }, OpenLayers.Feature.Vector.style['default']),
```

## Implementation Examples

GeoAdmin

Luxembourg Geoportail V3

## Exit-criteria


## Documents

## Questions

 - Should the profile be integrated in the draw/measure tools?

> [pgiraud] It's probably better to have a tool panel dedicated to profiles. 2 advantages:
>  - Showing a profile is advanced feature. It's better to isolate it.
>  - Customers with several profile tools will take them into account more easily.