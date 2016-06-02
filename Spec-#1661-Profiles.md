## Questions

## Features

* [ ] Altimetry profiles - Implementation as in map.geoadmin (D3 graph)
* [ ] Two way map interaction

## Layout

`validated`

![localhost-3000-contribs-gmf-apps-desktop-theme-osm-lang en baselayer_ref map 4](https://cloud.githubusercontent.com/assets/319774/15744823/98c59d70-28ce-11e6-90bc-cc93e8276060.png)

The best place to show the profile chart is below the map.

![screenshot from 2016-06-02 14 31 50](https://cloud.githubusercontent.com/assets/319774/15744848/c92fe3e4-28ce-11e6-8fbe-e7b4faa9d632.png)

See https://github.com/camptocamp/ngeo/compare/master...pgiraud:design_profile?expand=1

### Map - profile interaction

Hovering the chart shows the corresponding values (distance and elevation) on the chart as well as in the map and vice-versa.

![profile_chart](https://cloud.githubusercontent.com/assets/319774/13945237/fe0a319c-f00b-11e5-9490-ac44c1fa9e64.png)
![profile_line](https://cloud.githubusercontent.com/assets/319774/13945209/c35160a2-f00b-11e5-8622-24ae32643590.png)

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
