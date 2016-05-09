## Features

* [ ] Be able to change the background layers.
* [ ] Have a blank background.

## Layout

`validated`

Let's keep it silly simple for now.
A simple button with a customizable image and a dropdown with the list of available background layers (with thumbnails).

![screenshot from 2016-03-18 13 55 31](https://cloud.githubusercontent.com/assets/319774/13878371/2237f00c-ed11-11e5-974e-0262386fb28e.png)

Demo: https://pgiraud.github.io/ngeo/desktop_background/examples/contribs/gmf/apps/desktop/

## External Resources

The `themeservice::getBgLayers` should be used.

http://geomapfish-demo.camptocamp.net/2.0/wsgi/themes?version=2&background=background
Doc: https://camptocamp.github.io/c2cgeoportal/master/developer/webservices.html

## Architecture

See if mobile background layer directive can be used for desktop.
If so, then change its name to `gmf-backgroundlayerselector` and use the same directive for both mobile and desktop apps.
Eventually some css classes will be specific depending on the app.

## Configuration

The image to be displayed in the button can be changed by the integrator.

## Implementation Examples

Prototype:
https://github.com/camptocamp/ngeo/compare/master...pgiraud:desktop_background?expand=1

## Exit-criteria

* Open the desktop application
* Select an other background
* The background should change
* Select Blank layer
* We should have en blank background
* Translations are made

## Documents

Documents to update: test cases, user doc, dev doc (with checkboxes)

*TODO*