## Features

* [ ] Be able to change the background layers.
* [ ] Have a blank background.

## Layout

Let's keep it silly simple for now.
A simple button with a customizable image and a dropdown with the list of available background layers.

![screenshot from 2016-02-09 09 08 35](https://cloud.githubusercontent.com/assets/319774/12910710/28120796-cf0d-11e5-9da1-29558e605383.png)

## External Resources

The `themeservice::getBgLayers` should be used.

http://geomapfish-demo.camptocamp.net/2.0/wsgi/themes?version=2&background=background
Doc: https://camptocamp.github.io/c2cgeoportal/master/developer/webservices.html

## Architecture

*TODO*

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

## Documents

Documents to update: test cases, user doc, dev doc (with checkboxes)

*TODO*