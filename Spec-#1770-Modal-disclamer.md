## Features

Same as disclamer but in a modal window

## Layout

`validated`

Modal disclaimer is an alternative to standard disclaimer (see https://github.com/camptocamp/c2cgeoportal/wiki/Spec-%231769-Disclaimer). It will be displayed when a layer with disclaimer set is added. Choice of modal or not is done once for the application.

![page_disclaimer_modal 38 1](https://cloud.githubusercontent.com/assets/319774/14310927/e7aae376-fbe4-11e5-9f9a-4f3b008eba2d.png)

## External Resources


## Architecture

- Create a new service like ngeo popup service.
- Maybe change ngeo Modal directive to have HTML template for modal-body (to set content and title).
- Update modal style to override boostrap one and do like ngeo popup
- Modal should be destroyed on closing.

## Configuration

Theme UI Metadata:
* `disclamer`: The text to display

HTML (attributes):
* `title`, `width`, `height`

## Implementation Examples

https://github.com/camptocamp/cgxp/blob/master/core/src/script/CGXP/plugins/ModalDisclaimer.js

Example: http://geoview.bl.ch/ (add the Grundwasserisohypsen theme)

## Exit-criteria

Same as disclamer but in a modal window

## Documents

