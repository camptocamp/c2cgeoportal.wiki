## Questions

 - Should the profile be integrated in the draw/measure tools?

> [pgiraud] It's probably better to have a tool panel dedicated to profiles. 2 advantages:
>  - Showing a profile is advanced feature. It's better to isolate it.
>  - Customers with several profile tools will take them into account more easily.

## Features

* [ ] Altimetry profiles - Implementation as in map.geoadmin (D3 graph)
* [ ] Two way map interaction
* [ ] For Desktop and tablet.

## Layout

![screenshot from 2016-03-02 15 23 29](https://cloud.githubusercontent.com/assets/319774/13463054/c12ec2c8-e08a-11e5-98f7-360633bcc617.png)

The best place to show the profile chart is below the map.

See https://github.com/camptocamp/ngeo/compare/master...pgiraud:design_profile?expand=1

### Map - profile interaction

Hovering the chart shows the corresponding values (distance and elevation) on the chart as well as in the map and vice-versa.

![profile_chart](https://cloud.githubusercontent.com/assets/319774/13945237/fe0a319c-f00b-11e5-9490-ac44c1fa9e64.png)
![profile_line](https://cloud.githubusercontent.com/assets/319774/13945209/c35160a2-f00b-11e5-8622-24ae32643590.png)

### When to show a profile chart?

2 options (see questions):

 - after a line is drawn using the draw tools

![screenshot from 2016-03-02 15 31 26](https://cloud.githubusercontent.com/assets/319774/13463287/d87665fc-e08b-11e5-9adc-c5bd305e0671.png)

 - with a dedicated tool in a tool panel.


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

