# Specifications for "ObjectEditing: Access and Centering"

See https://github.com/camptocamp/c2cgeoportal/issues/2593


## Features

 * [ ] Get feature to edit
 * [ ] Set map center
 * [ ] Set user


## Original Description

 * The URL contains a foreign key ID
  * If the foreign key has an entry in the geodata DB, the application zooms on this object
  * If the foreign key is not found, zoom on the coordinates passed in the URL
  * Or on the WFS Permalink in the URL 

![](https://cloud.githubusercontent.com/assets/1632411/19468677/06ef36a2-9518-11e6-91b5-5ed382b70797.png)


## Technical details

We will create a service that will be responsible of doing all of the above actions: `gmf-objecteditingmanager`.  It will be responsible of:

Note: we want to do the permalink in the gmf-permalink directly.


 * reading the url and look for the parameters (the actual names may vary):
  * `openediting_id` (the id of the record)
  * `openediting_layer` (the name of the layer in which to look for the record)
  * `openediting_param` (the name of the id field)
 * preventing the `gmf-permalink` to do its normal biding until it is ready to let it do so
 * fetching the foreign record using the `openediting_id`, `openediting_layer` and `openediting_param` using the GeoMapFish protocol
 * doing the initial zoom of the map on the found feature (if any), else let the `gmf-permalink` do its job


The following is done in the `gmf-objecteditingmanager`:
 * if no record is found, we need to create a feature ourself and make sure the next save transaction will be `put` instead of `post`, i.e. insert instead of update.
 * storing the feature in a angular value service for the `gmf-objectediting` to inject it, i.e. in a `gmfObjectEditingFeature` angular value service.


NOTE: it is not the responsability of the service to decrypt the data received. We assume that the url contains the parameters that we need and that they are ready to be read.
Additionally, we assume we are already logged in (the security spec is responsible for that) and we do have a user / role assigned via a cookie.

NOTE: on the client-side, we'll always have a `ol.Feature` object.  We'll have to set the store the "state" of the feature, i.e. "new" or "existing" to manage how to do the transactions.


## Questions

 * ~~We do not have the layer name or table name of the foreign record. How do we know from where it comes from? This should determine how to fetch the feature.~~ We do, now: `edit_layer`

 * ~~How do we fetch the feature? WFS?~~ No, we'll use the GeoMapFish protocol.