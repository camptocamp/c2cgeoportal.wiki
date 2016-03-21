## Features

* [ ] Based on Mapfish Print V3.
* [ ] Generate the form based on the capabilities (support types string, integer, double?, boolean).
* [ ] Rotation.
* [ ] Desktop and tablet.
* [ ] Gets that's done for Luxembourg.
* [ ] The template combobox should be display only if there is more than one template (Same for all other combobox).
* [ ] Convert the WMTS layers into WMS layer base on the `wmsUrl` and `wmsLayers` UI metadata.
* [ ] Support the vector layers.
* [ ] The template without a map should be hidden.
* [ ] It's possible to cancel a print

## Questions
* How to let the user choose an output format ? Buttons can be used if there's a limited number of format (~2)

## Layout

![screenshot from 2016-03-18 15 05 14](https://cloud.githubusercontent.com/assets/319774/13880078/e551299c-ed1a-11e5-8997-59e7ac9fa077.png)

Demo: https://pgiraud.github.io/ngeo/print_layout/examples/contribs/gmf/apps/desktop
Prototype: https://github.com/camptocamp/ngeo/compare/master...pgiraud:print_layout?expand=1

### Additional notes

#### Autoscale

The scale adapts automatically to map zoom when the print panel is open.

Conversely the map zoom adapts to scale when the value is changed in the form.

In other words, print mask should always automatically fit the current view.

#### Rotation
The rotation will be possible either using the slider or by using a rotate interaction on the map (Alt-Shift-Drag). A help tooltip is displayed when hovering the rotation slider.

![screenshot from 2016-03-11 14 23 39](https://cloud.githubusercontent.com/assets/319774/13703527/0c1d7442-e797-11e5-96ae-423d4ffba40d.png)

Rotation of the map is expected to be reset to zero and interaction deactivated when the print panel is closed.

#### Form fields

Since the configuration of fields can differ from one format to an other, the UI may change if the user changes the format. Comment field only for landscape for example.
In this case, values already set for fields that are available in both formats should be kept. Values for fields that don't appear in the second format are lost. And user will have to retype in case the format is set back to first value.

## External Resources

print capabilities: https://geomapfish-demo.camptocamp.net/2.0/wsgi/printproxy/capabilities.json

## Architecture


## Configuration

Constant in the index.html:
* `printURL`: URL of the print proxy.
* `mapserverURL`: URL of the print proxy.
* `fieldsExtraClientConfiguration`: Field configuration
```javascript
          fieldsExtraClientConfiguration: {
              "A4_portrait": {
                  "title": {
                      fieldAttributes: {
                          fieldLabel: "${_("Name")}",
                          emptyText: "${_("Name")}"
                      }
                  },
                  "description": {
                      useTextArea: true,
                      fieldAttributes: {
                          fieldLabel: "${_("Description")}",
                          emptyText: "${_("Description")}",
                          autoCreate: {maxLength: 200}
                      }
                  },
                  "debug": {
                      ignore: true
                  }
              }
          }
```

## Implementation Examples

https://github.com/camptocamp/cgxp/blob/master/core/src/script/CGXP/plugins/Print.js

## Exit-criteria

* Select some layer, do some redlining.
* Open The print panel.
* Fill the fields.
* Rotate the map.
* Do the print.
* See it the result is complete.
* Close the print panel
* The print mask is no more visible
* The map rotation is 0

## Documents

