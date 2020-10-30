# Specifications for "ObjectEditing: Access and Centering"

See https://github.com/camptocamp/c2cgeoportal/issues/2593


## Features

 * [ ] Get feature to edit
 * [ ] Set map center


## Original Description

 * The URL contains a foreign key ID
  * If the foreign key has an entry in the geodata DB, the application zooms on this object
  * If the foreign key is not found, zoom on the coordinates passed in the URL
  * Or on the WFS Permalink in the URL 

![](https://cloud.githubusercontent.com/assets/1632411/19468677/06ef36a2-9518-11e6-91b5-5ed382b70797.png)


## Technical details

New service: `gmf-objecteditingmanager`

Its responsability is to fetch the feature to edit for the ObjectEditing tool.

Method: `getFeature`:

 * @returns: a promise, in which either an `ol.Feature` or `null` is returned
 * @description:
  * the method reads the following parameters in the url:
   * `openediting_id` (the id of the record)
   * `openediting_layer` (the ~~name~~ **id** of the layer in which to look for the record)
   * `openediting_param` (the name of the id field)
  * if one of the parameters is missing, the promise returns `null`, which means that there's no ObjectEditing to enable in that page
  * if the parameters are set, a request that uses the GeoMapFish protocol is used to fetch the feature
  * if the request returns a feature, it is returned by the promise
  * if the request doesn't return anything, a feature with empty geometry is returned by the promise

The `gmf-objecteditingmanager` service has to be injected by the `gmf-permalink` service. From there on, the permalink will call the `getFeature` method and wait for it to return something.  If a feature with geometry is returned, then it is used to recenter the map on it. Otherwise, the default behavior of the permalink takes place.

The `gmf-objecteditingmanager` service will also be injected in the `gmf-objectediting` directive for it to get the feature.  This will be done in #2594.


NOTE: it is not the responsability of the service to decrypt the data received. We assume that the url contains the parameters that we need and that they are ready to be read.
Additionally, we assume we are already logged in (the security spec is responsible for that) and we do have a user / role assigned via a cookie.


## Questions

 * ~~We do not have the layer name or table name of the foreign record. How do we know from where it comes from? This should determine how to fetch the feature.~~ We do, now: `edit_layer`

 * ~~How do we fetch the feature? WFS?~~ No, we'll use the GeoMapFish protocol.