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

### Dropbox

![screenshot from 2016-04-25 16 45 50](https://cloud.githubusercontent.com/assets/319774/14787875/aac38140-0b05-11e6-98ee-00a36049e2bb.png)

Modal window.
Shareable URL (already shortened?).
Send link by email (with recipients and message).

### Amazon

![screenshot from 2016-04-25 16 45 10](https://cloud.githubusercontent.com/assets/319774/14787887/b91826ec-0b05-11e6-9e00-30316d3cc421.png)

Modal window.
Shareable permalink (already shortened).
Send link by email (with recipients and message).

### Google maps

![screenshot from 2016-04-25 17 05 45](https://cloud.githubusercontent.com/assets/319774/14788410/fb8f18ee-0b07-11e6-871b-d4414220f84f.png)

Modal window.
URL to copy
Possibility to shorten.

## Exit-criteria

* Click on the button
* Copy the link
* Open a new tab and past the link
* We should be forward to the same URL as we will be, and see the same map

## Documents

