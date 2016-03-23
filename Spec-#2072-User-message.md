## Features

* [ ] Having a way to display a user notification message

Can be used when:
* geolocation failure
* display the disclaimer.
* query an unqueryable layer (no queryable layer?).
* all? errors.
* ~~when a user is logged in~~ -> should be managed in the login panel
* ~~print failure~~ -> should be managed in the print panel
* ~~map query without results~~ -> should be managed in the results component (window or grid).
* ~~save success in the editing~~ -> should be managed in the dedicated panel.

## Layout

![screenshot from 2016-03-14 14 21 52](https://cloud.githubusercontent.com/assets/319774/13745877/b8711e3c-e9f0-11e5-971f-da76580f7de6.png)
![screenshot from 2016-03-14 14 22 21](https://cloud.githubusercontent.com/assets/319774/13745879/b95d28a4-e9f0-11e5-81d7-95a8c2900d03.png)

Any message (warnings, info, errors) should be displayed with a consistent style throughout the application. Developers should use the [bootstrap helper classes](http://getbootstrap.com/css/#helper-classes-colors) (or [alerts](http://getbootstrap.com/components/#alerts)) as much as possible.

## External Resources

We can get inspiration from the notify service of geoportail v3.
https://github.com/Geoportail-Luxembourg/geoportailv3/blob/master/geoportailv3/static/js/notifyservice.js

## Architecture


## Configuration

All kind of alerts should be supported (ie. http://getbootstrap.com/components/#alerts). The notify service should be able to be called with the type of alert.

## Implementation Examples


## Exit-criteria

* Open the example.
* Click on a button.
* A message will be display.
* Wait.
* The message will be hidden.

## Documents

