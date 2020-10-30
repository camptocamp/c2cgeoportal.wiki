## Features

* [ ] Display a panel the get the permalink
* [ ] Display a shortened version of the permalink
* [ ] Be able to send an email with the permalink, see: https://camptocamp.github.io/c2cgeoportal/master/developer/webservices.html#shortener

## Layout

`validated`

A new button would be added to the right bar. This button is separated to the others since its behavior is different (ie. it doesn't open the right panel).

![screenshot from 2016-05-02 10 56 39](https://cloud.githubusercontent.com/assets/319774/14950791/ac744fe8-1054-11e6-94be-29bebd58eff3.png)

By clicking on the button, a modal window opens up.

A text field (readonly) shows the permalink short url. The text of this field is selected when the modal is opened. A simple click in this field selects/deselects the text.

User can also type an e-mail address as well as a message so that the link is sent by e-mail. Success and error message are displayed in the modal window.

![screenshot from 2016-05-02 11 01 52](https://cloud.githubusercontent.com/assets/319774/14950860/4c7ad502-1055-11e6-958e-13c9a44b1023.png)

![screenshot from 2016-06-02 14 55 37](https://cloud.githubusercontent.com/assets/319774/15745444/23ec8d8e-28d2-11e6-96ed-95e368b185ef.png)

![screenshot from 2016-05-02 11 06 33](https://cloud.githubusercontent.com/assets/319774/14950982/2259df10-1056-11e6-84e1-0b7a577ccb5b.png)

Modal is closed by clicking anywhere on the mask which surrounds the window.

Using a modal instead of a right panel has two advantages:
 - it prevents issues with the url shortener (ie. not up-to-date urls, or too much url generated),
 - it leaves space for the for fields.

When browser URL limit is exceeded, a warning message is displayed. When server limit is exceeded, an error message is displayed ans the permalink isn't generated.

Prototype: https://pgiraud.github.io/ngeo/design_share/examples/contribs/gmf/apps/desktop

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
* Translations are made

## Documents

