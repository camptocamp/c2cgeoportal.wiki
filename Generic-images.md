# Goal

To have a set of generic images for installing a basic GeoMapfish for customers. A GMAAS (GeoMapfish As A Service) on OpenShift.

The customer must be able to configure his instance(s) without needing any image building or any dev machine.

# What needs to be configurable/customizable

Configurable by c2c (at instanciation):
* Hostname
* DB
* S3 buckets (data & tiles)
* SRS
* locales
* image versions

Configurable by the customer:
* logo image
* custom CSS rules (pure CSS that is loaded as is by the browser)
* Javascript callbacks (don't know if it is possible to call OL or NGEO from there because of the minification/compilation of those libs) or settings (pure JS that is loaded as is by the browser)
* print templates (list and content)
* tilecloud chain
* QGIS project
* DB schema versions

Doable by the customer:
* force a reload of the config
* copy the config between 2 envs (release in prod)
* access the DB to add tables
* copy DB schemas
* access to S3 to add rasters

Nice to have:
* add+configure a layer fully from the QGIS client. I.e. have the QGIS layer tree mirrored in the GMF layer tree. With a custom tab in the QGIS layer tree to configure GMF specific stuff (rights, ...)

# Additional requirements

* Easy to upgrade (by c2c)
  * the customer configurations must be backward compatible
  * DB schema upgrades

