OGC web site: https://ogcapi.ogc.org/

The first goal of this page is to prepare the Camptocamp-OGC CodeSprint: https://developer.ogc.org/sprints/20/

## Analyze the API that concerns GeoMapFish

### Common https://ogcapi.ogc.org/common/ 
Are we impacted?

### Tiles https://ogcapi.ogc.org/tiles/ (accepted)
We should update TileCloud-chain probably with https://pypi.org/project/pyramid-openapi3/ and https://pypi.org/project/python-openapi/ 
Using it didn't look to give any benefit at medium therm

### Features https://ogcapi.ogc.org/features/ (accepted)
No benefit since we didn’t get JSON geometries with CRS and layer.
See e.g. https://github.com/opengeospatial/ogc-feat-geo-json 
https://www.ogc.org/news/ogc-members-propose-new-features-and-geometries-json-standards-working-group-public-comment-sought/ 
But looks to be abandoned…

### Styles https://ogcapi.ogc.org/styles/ 
Are we impacted by legend?

### Maps https://ogcapi.ogc.org/maps/ 
Using it didn't look to give any benefit at medium therm

### Landing page
It should work to have the benefit of that.

Landing page implementation impact and action:
See how it works with MapServer and QgisServer do we have a page that presents all the projects?

Should we have a URL like `.../mapserv_proxy/<ogs_server_base>/<project>`?

I yes we probably should add a new kind of object in GeoMapFish admin.

## Code sprint action

* Get Status of projects OpenLayers, QgisServer, MapServer, GeoServer
  * QgisServer, MapServer, GeoServer: OGC API Feature implemented
  * OpenLayers: don't looks to have any implementation
* Start landing page of QgisServer ant MapServer:
  * Inspect the requests
  * Try to serve on a custom path
  * Is there a page that serve all the projects (what's the URL of the different projects)
    * QGIS Server
      * Serve page that presents the projects
      * Configuration: `QGIS_SERVER_LANDING_PAGE_PROJECTS_DIRECTORIES=/etc/qgisserver`, `QGIS_SERVER_LANDING_PAGE_PREFIX=/mapserv_proxy/qgis`.
      * Project URL: http://localhost:9092/mapserv_proxy/qgis/index.html#/map/45515f5b2a6cc599e6622882bd9354c8 and http://localhost:9092/mapserv_proxy/qgis/project/45515f5b2a6cc599e6622882bd9354c8/* (should be secured)
      * error 500 on http://localhost:9092/mapserv_proxy/qgis/favicon.ico: Project file error. For OWS services: please provide a SERVICE and a MAP parameter pointing to a valid QGIS project file
      * Error 403 on ULR's: http://localhost:9092/mapserv_proxy/qgis/project/45515f5b2a6cc599e6622882bd9354c8/?&service=WMS&request=GetMap&version=1.1.1&layers=SRTM%2Cpointslabels%2Cpointscopier&styles=&format=image%2Fpng&transparent=true&tileSize=512&dpi=96&width=1556&height=592&srs=EPSG%3A3857&bbox=761045.2721213575%2C5851063.422659529%2C820513.2801272246%2C5873688.783031945, http://localhost:9092/mapserv_proxy/qgis/project/45515f5b2a6cc599e6622882bd9354c8/?SERVICE=WMS&REQUEST=GetLegendGraphics&LAYERS=Aster,Aster%20copier,SRTM,SRTM%20copier,SRTM%20shadow,landuse,landuse_alias,landuse_ingrp,osm_firestations,osm_firestations_dual_restricted,osm_firestations_ingrp,osm_firestations_restricted,osm_firestations_restricted_ingrp,osm_hospitals,osm_hospitals_dual_restricted,osm_hospitals_ingrp,osm_hospitals_restricted,osm_hospitals_restricted_ingrp,points,points_ingrp,pointscopier,pointslabels,railways,railways_ingrp,restricted,time,time_ingrp&FORMAT=application/json
* Tiles: implement it in TileCloud-chain
* Create an index page on /mapserv_proxy (no sub path and no ogcserver in query string) with a link to the landing pages of all the OGC servers.
* Create a table named ‘Base OGC Server’ (if needed)
  * Move into it the field `Base URL` (sub URL will be in OGC Server), Server Type, Auth type (what about `support WFS`)
  * The new API will be /mapserv_proxy/<Base OGC server>/<OGC server>/…
  * The old API will continue to work (/mapserv_proxy?ogcserver=...)
  * The QGIS server plugin should be updated to support the new schema (URL and database)
