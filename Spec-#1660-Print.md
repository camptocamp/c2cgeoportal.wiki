## Question

* [ ] Queue like in CGXP? Or one job like in Luxembourg?

## Features

* [ ] Based on Mapfish Print V3
* [ ] Generate the form based on the capabilities
* [ ] Rotation
* [ ] Desktop and tablet
* [ ] Gets that's done for Luxembourg

## Layout

![screenshot from 2016-02-25 15 28 33](https://cloud.githubusercontent.com/assets/319774/13322688/df81d99a-dbd5-11e5-8a8c-72d201557af2.png)
![screenshot from 2016-02-25 15 35 25](https://cloud.githubusercontent.com/assets/319774/13322621/92d45f50-dbd5-11e5-8102-6c40e464d9e2.png)

Prototype: https://github.com/camptocamp/ngeo/compare/master...pgiraud:print_layout?expand=1

## External Resources


## Architecture


## Configuration

Constant in the index.html:
* printURL: URL of the print proxy.
* mapserverURL: URL of the print proxy.
* fieldsExtraClientConfiguration: Field configuration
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


## Documents

