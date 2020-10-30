## Questions

## Features

* [ ] Altimetry profiles - Implementation as in map.geoadmin (D3 graph)
* [ ] Two way map interaction

## Layout

`validated`

![selection_058](https://cloud.githubusercontent.com/assets/1792111/16577765/570602c0-4297-11e6-987c-dd9a2d5dbb2f.png)

The best place to show the profile chart is below the map. Note that the "Download image" option will be not available in 2.1 (not available on 1.6).

![screenshot from 2016-06-02 14 31 50](https://cloud.githubusercontent.com/assets/319774/15744848/c92fe3e4-28ce-11e6-8fbe-e7b4faa9d632.png)

See https://github.com/camptocamp/ngeo/compare/master...pgiraud:design_profile?expand=1

### Map - profile interaction

Hovering the chart shows the corresponding values (distance and elevation) on the chart as well as in the map and vice-versa.

Multiples lines:

![selection_060](https://cloud.githubusercontent.com/assets/1792111/16577791/74b16d6e-4297-11e6-9927-891585252a09.png)

Multiples lines (on the map):

![selection_061](https://cloud.githubusercontent.com/assets/1792111/16577814/9ca3d37a-4297-11e6-9922-c73249583e9f.png)

One line:

![selection_062](https://cloud.githubusercontent.com/assets/1792111/16577826/a7142436-4297-11e6-9df5-5e6a84a0e7d9.png)

### When to show a profile chart?

2 options:

 - after a line is drawn using the draw tools
 - with a dedicated tool in a tool panel.

The component responsible for displaying the profile and interacting with the map should be independent from any tool.


## External Resources


## Architecture

The idea is to develop an autonomous profile component. See ngeo example.

For the first implementation, we'll add a new tool in the right panel dedicated to profile. This tool would show how to use the profile component. There would be a simple draw line interaction button available in the tool panel.

In the future, there could be a "display profile" button/link associated to the draw/measure line tool.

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

* Open the measure / edligning panel
* Draw a line
* Click on the profile button
* Move the mouse on the profile
* The distance and elevation will be visible on the profile and on the map at the right place
* Move the mouse on the map along the line
* The distance and elevation will be visible on the profile and on the map at the right place
* Translations are made


## Documents
