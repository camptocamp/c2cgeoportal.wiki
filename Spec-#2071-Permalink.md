## Features

* [ ] Display a panel the get the permalink
* [ ] Display a shortened version of the permalink
* [ ] Be able to send an email with the permalink, see: https://camptocamp.github.io/c2cgeoportal/master/developer/webservices.html#shortener

## Layout


## External Resources

https://camptocamp.github.io/c2cgeoportal/master/developer/webservices.html

## Architecture


## Configuration

Constants (index.html):
 * `shortenerCreateURL`: URL of the service used to create the short URL. If not specified, the permalink will not be shortened.

Attribute (index.html):
 * `email`: Display the optional email field and send button, default is `false`.


## Implementation Examples

https://github.com/camptocamp/cgxp/blob/master/core/src/script/CGXP/plugins/Permalink.js

## Exit-criteria

* Click on the button
* Copy the link
* Open a new tab and past the link
* We should be forward to the same URL as we will be, and see the same map

## Documents

