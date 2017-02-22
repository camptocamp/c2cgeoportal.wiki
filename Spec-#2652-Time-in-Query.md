## Features

If layers with time restricted data are queried on the map, the result should only contain the visible features on the map. Or, in other words: the time restriction set on the layer should also be respected for the query on the map.

## Architecture

to check with Yves:

Interval:
 * From = from (>= date_trunc('day',date '2007-01-01'))
 * To = to + resolution - 1s (<= (date_trunc('day',date '2010-03-01') + interval '1 day' - interval '1 second'))

Value:
 * From = val (>= date_trunc('day',date '2007-01-01'))
 * To = val + resolution - 1s (<= (date_trunc('day',date '2007-01-01') + interval '1 day' - interval '1 second'))

=> in fact: "timestamp" between date_trunc('day',date '2008-08-01') and date_trunc('day',date '2008-08-01') + interval '1 day' - interval '1 second'

Column to use is configurable (in case of several time value columns) or autodetection (if only one time value column).

## Configuration

A GeoMapFish layer metadata `TimeAttribute` will provide witch WFS attribute should be used for the time.

We will continue to use the `TIME` in WMS query, we only complete the WFS query.

All those query will not work on raster layers (timeindex), but the WMS GetMap will steal working.
