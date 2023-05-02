# [OGC API](https://ogcapi.ogc.org/) report

## Major changes

All the old API will be rewritten, major changes:
- Based on OpenAPI
- Return (Geo)JSON or images (or binary like pbf)
- Have a Browsable API (Landing pages)

New naming:
- WMS -> OGC API Map
- WFS -> OGC API Feature
- WMTS -> OGC API Tiles
- WMS -> OGC API Map
- ...

Regressions:
- The returned GeoJSON doesn't contain the related layer name.
- The returned GeoJSON doesn't contain the srs event if it's possible to get a geometry in a local srs.
- It's not possible to do a query on OGC API Feature multiple layers.
- It's not possible to do a query on OGC API Map on multiple layers (it should be verifier, it can be a performance issue).
